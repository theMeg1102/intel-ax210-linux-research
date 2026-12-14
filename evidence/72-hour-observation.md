# 72-hour operational observation — 2.4 GHz

**Scope:** retrospective documentation of operator-supplied observations. Not an independent laboratory reproduction, a root-cause determination or proof of future stability.

- Period: **2026-12-10 11:21 through 2026-12-13 11:25** (local time).
- AX210, Ubuntu 26.04.1, kernel `7.0.0-48-generic`, native `iwlwifi` / `iwlmvm`.
- **Canonical/Ubuntu-packaged firmware:** `89.123cf747.0`. Manual firmware overrides had been removed.
- Connection: **2.4 GHz**, 2417 MHz, Wi-Fi 4, WPA3 SAE with PMF. Runtime `disable_11ax=Y`, `11n_disable=0`.
- An IPv4 lease was obtained; wired Ethernet retained priority. Specific SSID, BSSID, local IPs and private topology are intentionally omitted.

| Probe / observation | Recorded result |
|---|---:|
| Monitoring samples | **863** |
| Gateway ICMP responses | **4315/4315** |
| External ICMP responses | **4308/4315** |
| External packet loss | **7/4315 (0.162%)** |
| WPA state | `COMPLETED` across the sampled window |
| Association | Same BSSID across samples |
| Driver microcode errors, queue stalls or resets | None matching in monitoring samples |
| Additional 2026-12-13 kernel fault audit | No matching entries |

**Limitations:** no independent inbound-LAN check, automatic failover/failback acceptance test, reboot-persistence validation, or isolation of band, AP, firmware and feature-flag contributions. The saved network profile still designated 5 GHz, making persistence after reboot **unproven**. ICMP loss does not isolate an RF or firmware cause. A 72-hour clean run is not a universal fix.

The 5 GHz / 160 MHz failure remains unresolved. The 80 MHz comparison did not confirm negotiated link width before a firmware fault, and thus cannot isolate a width-related cause.
