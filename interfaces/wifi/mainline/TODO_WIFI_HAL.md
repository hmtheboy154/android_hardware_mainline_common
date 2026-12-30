# Mainline Wi-Fi HAL (`interfaces/wifi/mainline`) — Development TODO

This document tracks remaining work, known bugs, and high-value improvements for the pure-`cfg80211`/`nl80211` Wi-Fi Vendor HAL (`interfaces/wifi/mainline/` + `wlanaddr/`) in `hardware/mainline/common`.

## Guiding Principles

- **Stay driver-agnostic:** Never hardcode chip, driver, or device names. Discover hardware capabilities dynamically via `nl80211` / `ethtool` / kernel interfaces, or configure per-device quirks via system properties.
- **Never fake offloads to pass tests:** Keep returning `WIFI_ERROR_NOT_SUPPORTED` (or version `0` for APF) for features the kernel/driver cannot actually perform. Lying to Android breaks real workflows (e.g., fake keepalive offload drops VPN tunnels; fake APF causes battery drain/wakeups).
- **Reuse AOSP's AIDL service:** Keep `ChipLibrary.cpp` minimal on top of `android.hardware.wifi-service-lib` so AIDL upgrades stay low-maintenance.

---

## P0 — Correctness, Dynamic Concurrency & SELinux

### 1. Read interface concurrency combinations dynamically from `nl80211`
- [ ] Implement `wifi_get_supported_iface_concurrency_matrix` in `ChipLibrary.cpp` using `NL80211_CMD_GET_WIPHY` → `NL80211_ATTR_INTERFACE_COMBINATIONS` (`NL80211_IFACE_COMB_LIMITS`, `NL80211_IFACE_LIMIT_TYPES`, `NL80211_IFACE_LIMIT_MAX`, `NL80211_IFACE_COMB_MAXNUM`), capped to interface types the HAL can actually create.
- [ ] Handle simple single-interface `cfg80211` drivers that do **not** advertise `NL80211_ATTR_INTERFACE_COMBINATIONS`: fall back to `NL80211_ATTR_SUPPORTED_IFTYPES` (`NL80211_IFTYPE_STATION`, `NL80211_IFTYPE_AP`) to report turn-taking combinations (`{{{STA}, 1}}, {{{AP}, 1}}` or `{{{STA}, 1}}`).
- [ ] **Avoid AOSP's `kV1Sta` vs `kV3` mode-ID mismatch:** Override `WifiFeatureFlags::getChipModes()` in `service.cpp` to return a `chip_mode_ids::kV3` initial fallback (e.g. `{{{STA}, 1}}, {{{AP}, 1}}`).
  - *Why:* `WifiChip::retrieveDynamicIfaceCombination()` (`hardware/interfaces/wifi/aidl/default/wifi_chip.cpp`) replaces `modes_` with a single mode hardcoded to `chip_mode_ids::kV3`, while `configureChipInternal()` still sets `current_mode_id_ = mode_id` from the caller. If a device does not set `WIFI_HAL_INTERFACE_COMBINATIONS` (or `WIFI_HIDL_FEATURE_DUAL_INTERFACE`), AOSP defaults to V1 (`kV1Sta`/`kV1Ap`), making `current_mode_id_` invalid immediately after `configureChip()` and failing `createStaIface()` with `ERROR_NOT_AVAILABLE`.
- [ ] Update `interfaces/wifi/mainline/AGENTS.md` and `README.md` once runtime discovery is in place (removing the note that `WIFI_HAL_INTERFACE_COMBINATIONS` cannot be read at runtime).

### 2. SELinux Enforcing Support
- [ ] Verify and add missing rules in `sepolicy/vendor/hal_wifi_default.te` (in `device/mainline/common`), especially `allowxperm hal_wifi_default self:udp_socket ioctl SIOCETHTOOL;` (used by both `ChipLibrary.cpp`'s `ETHTOOL_GDRVINFO` and `InterfaceTool::GetFactoryMacAddress()`'s `ETHTOOL_GPERMADDR`).
- [ ] Add dedicated SELinux policy for `wlanaddr` (`CAP_NET_ADMIN`, `netlink_route_socket`, `udp_socket` ioctls `SIOCSIFHWADDR` / `SIOCGIFFLAGS` / `SIOCSIFFLAGS`).
- [ ] Test boot, STA, SoftAP, STA+AP, MAC randomization, and rebootless APEX updates in **SELinux enforcing** mode with zero `avc: denied` logs.

### 3. Fix Known Bugs & Edge Cases
- [ ] **Factory MAC collision across multiple secondary interfaces (`service.cpp`):**
  - `FactoryAddressInterfaceTool::GetFactoryMacAddress()` currently flips the same bit (`0x02`/`0x04`) for *every* `interface != station`. If >1 secondary interface exists (e.g., Bridged Dual-Band AP `wlan1` + `wlan2`, Dual-STA, or P2P), they get identical factory MACs; on multi-radio setups (e.g., built-in `wlan0` + USB `wlan1`), `wlan1`'s own permanent MAC is ignored.
  - Fix: Query `InterfaceTool::GetFactoryMacAddress(interface)` first; only derive a locally-administered MAC when empty or equal to the station MAC, and vary the derived byte per interface so multiple virtual interfaces get distinct addresses.
- [ ] **Orphaned virtual interfaces after HAL restart / rebootless APEX update (`ChipLibrary.cpp`):**
  - `added` lives only in RAM. If the service restarts or updates via APEX while a virtual AP interface (e.g. `wlan1`) exists, the new process won't know it created `wlan1` and `deleteInterface()` will leak it until reboot.
  - Fix: Track owned virtual interfaces reliably across restarts without violating the rule against deleting driver-created interfaces.
- [ ] **Shared station interface left `DOWN` after Hotspot teardown (`ChipLibrary.cpp`):**
  - In turn-taking mode (STA and AP sharing `wlan0`), `deleteInterface()` brings `wlan0` down to restore `station_address` and leaves it down, relying implicitly on `wpa_supplicant` to bring it back up. Verify whether restoring previous `IFF_UP` state (or explicitly bringing it up after restoring MAC) is cleaner across drivers and framework flows.
- [ ] **`wlanaddr.c` robustness:**
  - Bring the target interface `DOWN` before calling `SIOCSIFHWADDR` (and restore `UP` if it was previously up), as many `mac80211` drivers return `-EBUSY` on `SIOCSIFHWADDR` while `IFF_UP` is set.
  - Add an optional timeout flag so `wlanaddr` does not hang indefinitely on generic builds where the expected interface never appears.
- [ ] **Input validation & error codes (`ChipLibrary.cpp`):**
  - Check `if (index == 0)` before issuing `NL80211_CMD_GET_WIPHY` in `getFeatures()`.
  - Validate `code` in `setCountryCode()` (non-null, valid 2-character ASCII alpha2) and return `WIFI_ERROR_INVALID_ARGS` instead of `WIFI_ERROR_UNKNOWN`.
  - Handle drivers/virtual interfaces where `SIOCETHTOOL` (`ETHTOOL_GDRVINFO`) fails or returns empty fields gracefully so `requestChipDebugInfo()` / VTS does not unexpectedly fail.
  - Protect mutable global state (`names`, `added`, `station_address`, `present`) with a mutex.

---

## P1 — Pure-`cfg80211` Feature Additions

All items below can be implemented honestly using standard upstream Linux `nl80211` APIs with **zero** vendor commands:

- [ ] **Usable & Valid Channels (`wifi_get_usable_channels`, `wifi_get_valid_channels`):**
  - Query `NL80211_ATTR_WIPHY_BANDS` via `NL80211_CMD_GET_WIPHY` across 2.4 GHz, 5 GHz, and 6 GHz.
  - Respect frequency flags (`NL80211_FREQUENCY_ATTR_DISABLED`, `NO_IR`, `RADAR` / DFS) and channel bandwidths.
  - Improves SoftAP/P2P/STA channel selection (especially after `setCountryCode`) and satisfies additional `VtsHalWifiChipTargetTest` cases.
- [ ] **Basic Link Layer Stats (`wifi_set_link_stats`, `wifi_get_link_stats`, `wifi_clear_link_stats` + `WIFI_FEATURE_LINK_LAYER_STATS`):**
  - Collect real per-station stats via `NL80211_CMD_GET_STATION` (TX/RX packets, TX retries, TX failed, RSSI, bitrate, beacons) and channel utilization via `NL80211_CMD_GET_SURVEY` (`TIME`, `TIME_BUSY`, `TIME_RX`, `TIME_TX`, `NOISE`).
  - Feeds Android Wi-Fi network scoring, bad-link detection, and `BatteryStats` radio accounting.
- [ ] **Driver Readiness Wait (`wifi_wait_for_driver_ready`):**
  - Wait (with a bounded timeout) via `NETLINK_ROUTE` (`RTMGRP_LINK`) for the station interface (`wifi.interface`) to appear before `WifiLegacyHal::start()` brings it up and enumerates interfaces. Prevents boot races on drivers whose firmware loads asynchronously.
- [ ] **Support creating STA and P2P virtual interfaces (`createInterface`):**
  - Allow `WIFI_INTERFACE_TYPE_STA` (`NL80211_IFTYPE_STATION`) for Dual-STA when advertised by the driver's interface combinations.
  - Validate and enable **Wi-Fi Direct (P2P)** (`p2p-dev-wlan0` / `NL80211_IFTYPE_P2P_DEVICE` or dedicated `p2p0`) and advertise `P2P` in the dynamic concurrency matrix when supported by the wiphy.
  - Validate **Bridged Dual-Band SoftAP (`AP_BRIDGED`)** once per-interface MAC derivation is fixed and the driver supports ≥2 concurrent APs across ≥2 channels.
- [ ] **Expand `getFeatures()` capability detection:**
  - Check 6 GHz (`NL80211_BAND_6GHZ`) / 60 GHz (`NL80211_BAND_60GHZ` → `WIFI_FEATURE_INFRA_60G`).
  - Check `NL80211_ATTR_EXT_FEATURES` where applicable (e.g., P2P MAC randomization → `WIFI_FEATURE_P2P_RAND_MAC`).

---

## P2 — Generalization & Maintainability

- [ ] **Dynamic interface/wiphy enumeration & USB Wi-Fi hotplug:**
  - Enumerate interfaces via `NL80211_CMD_GET_INTERFACE` instead of assuming a single static `wifi.interface` (`wlan0`).
  - Support hotplugged USB Wi-Fi adapters and multi-radio PC/tablet/SBC setups cleanly.
- [ ] **Netlink diagnostics & connection reuse:**
  - Log actual `libnl` error codes (`nl_geterror(err)`) when `sendCommand()` fails to simplify debugging across different kernel versions and drivers.
  - Consider avoiding recreating/resolving a brand-new `nl_sock` + `nl80211` genl family on every single call if polling (e.g., `wifi_get_link_stats`) is added.
- [ ] **AIDL version portability:**
  - `Android.bp` currently links `android.hardware.wifi-V4-ndk` (Android 17). Document (or keep clean) how downstream trees on Android 14–16 select `V1`/`V2`/`V3`.

---

## Testing & Verification Matrix

- [ ] **Real SoftAP client test:** Associate external client devices (phone/laptop) to 2.4 GHz and 5 GHz SoftAP and verify DHCP + bidirectional traffic in both concurrent (STA+AP) and turn-taking modes.
- [ ] **Multi-driver hardware matrix:** Test across diverse upstream Linux drivers:
  - `ath10k` / `ath11k` / `ath12k` / `wcn36xx` (Qualcomm mainline)
  - `iwlwifi` (Intel x86/laptops)
  - `rtw88` / `rtw89` (Realtek)
  - `mt76` (MediaTek)
  - `brcmfmac` (Broadcom / RPi / SBCs)
  - Single-interface-only USB Wi-Fi drivers (no `NL80211_ATTR_INTERFACE_COMBINATIONS`)
- [ ] **32-bit userspace:** Verify build and runtime on 32-bit targets (`arm`, `x86`).
- [ ] **SELinux enforcing:** Verify zero denials across all flows above.
- [ ] **Stress & lifecycle tests:**
  - Repeated STA ↔ AP switching and Wi-Fi toggle loops.
  - HAL crash/restart and rebootless APEX update while Wi-Fi and SoftAP are active.
  - System suspend/resume recovery.
- [ ] **VTS (`VtsHalWifi*TargetTest`):** Track pass/skip/fail counts across changes; all failures should be strictly limited to genuinely unsupported offload requirements (e.g., APF/NAN on launch API ≥ 34/36+ test profiles).

---

## Explicit Non-Goals (Out of Scope for Pure `cfg80211`)

These rely on vendor-specific firmware offload commands (`NL80211_CMD_VENDOR`) that do not exist generically in upstream Linux `cfg80211`. Do **not** stub them as succeeding:

- **APF (Android Packet Filter)** — keep reporting `version = 0, max_len = 0` unless a real kernel/firmware APF path exists.
- **Wi-Fi Aware (NAN)** — no generic upstream `cfg80211` NAN data-path/discovery interface.
- **Wi-Fi RTT (802.11mc / 802.11az)** — firmware-specific ranging offload.
- **Keepalive offload (`mkeep_alive`), ND offload, firmware roaming control, GSCAN/EPNO firmware offload, TWT.**
- **SAR / TX power limits, thermal mitigation, cellular/BT coex unsafe channels, low-latency/VoIP firmware modes.**
