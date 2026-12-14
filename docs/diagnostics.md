# test host AX210 — verified baseline and observations

## Hardware and service boundary
- test host: Ubuntu 26.04.1 LTS; kernel `7.0.0-48-generic`, package version `7.0.0-48.48`.
- AX210 160 MHz PCI ID `8086:2725`, subsystem `8086:0024`, `iwlwifi` + `iwlmvm`, MAC intentionally not recorded.
- Ethernet Realtek `eno1`, static 192.0.2.77/24, default route via 192.0.2.1 metric 100. Wi-Fi DHCPv4 metric 600, UseDNS false; no observed service regression in controlled tests.
- Network stack: `systemd-networkd` + `netplan` + dedicated `netplan-wpa-wlp3s0.service`; no NetworkManager.
- Current firmware from Canonical package: `89.123cf747.0`, package `linux-firmware-intel-wireless`. Prior manual Intel override `89.a67023b2.0` and PNVM removed from updates after backup to a local backup. Firmware package and previous overrides SHA-256 verified by operator.

## Experiments, already conducted
| Experiment | Result | Limits |
|---|---|---|
| iPad WPA2 hotspot, 2.4 GHz, AX enabled | DHCPv4 198.51.100.2/28; 20/20 gateway packets and 20/20 internet packets; short test no SW errors | Different AP/band/channel width; a local subnet overlap observed during the historical test; not a long-term stability test |
| `Mesh-A` WPA3 SAE 5 GHz 5200 MHz, 160 MHz, firmware Intel `89.a67023b2.0` | WPA completed, no DHCPv4; TX queues 2/3 stuck, SW errors and resets | AX and later AC conditions tested |
| `Mesh-B` WPA2 5 GHz 5200 MHz, 160 MHz, Intel firmware, AC only | WPA completed, no DHCPv4; TX queue hangs and resets | Eliminates WPA3 alone as necessary cause |
| `Mesh-B` WPA2 2.4 GHz, AC-only setting | Several APs rejected authentication status 37 | No stable association/data traffic; not a useful negative card-stability test |
| Temporary VHT capability mask `0x4c` | Accepted in profile but **channel remained 160 MHz**; crashes persisted | Does not test 80 MHz |
| `Mesh-A` WPA3 5 GHz 5200 MHz, 160 MHz, Canonical `89.123cf747.0`, AX disabled | WPA completed, no DHCPv4; queue stuck and **3 resets** at 21:36:04/20/37 on 2026-12-08 | 60-second test; both firmware revisions fail |
| Latest post-test safety checks | Wi-Fi soft-blocked, Ethernet available, no observed service regression | Does not prove later machine state without rereading |

## Relevant log strings
```text
Queue 2 is stuck 2 5
Queue 3 is stuck 0 16
Microcode SW error detected. Restarting 0x0.
0x60000000 | FSEQ_ERROR_CODE
Device error - SW reset
restart completed
```

Do not infer from these alone that proprietary firmware is root cause: the driver's watchdog may force the NMI as a **response** to stalled TX; source verification pending.

## Method
Make one variable change at a time, verify actual negotiated link width and route, bind any Wi-Fi connectivity test to `wlp3s0`, keep Ethernet the default and confirm end state. Preserve full logs locally on test host; commit only redacted observations here.
