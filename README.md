# Intel AX210 on Ubuntu / AMD Phoenix: firmware resets and a validated 2.4 GHz workaround

**Independent technical case study — December 2026**

**Outcome:** 2.4 GHz operation was stable during a 72-hour observation. **The 5 GHz root cause remains unresolved.** This is neither a kernel patch nor a universal solution.

## Setup and observed failure

- Hardware: Intel AX210 (`8086:2725`, subsystem `8086:0024`) on an AMD Phoenix host.
- OS: Ubuntu 26.04.1 LTS; kernel `7.0.0-48-generic`.
- Driver: distribution-provided `iwlwifi` / `iwlmvm`.
- Firmware baseline: **Ubuntu/Canonical-packaged** `89.123cf747.0` (API 89).
- Alternate tested firmware: Intel `89.a67023b2.0`.

At 5 GHz / observed 160 MHz, association could complete before TX queue stalls (`Queue 2/3 is stuck`), firmware errors/resets, and DHCPv4 failure. Errors were reproduced with both firmware revisions. The Canonical-packaged firmware is an important **controlled distribution baseline**, **not** an independently demonstrated fix or cause.

## Bounded 2.4 GHz result

The observed working configuration used 2.4 GHz (2417 MHz, Wi-Fi 4), WPA3 SAE with PMF, the native driver, Canonical-packaged firmware, `disable_11ax=Y` and `11n_disable=0`. **No individual variable was isolated**; no causal attribution is warranted.

| 72-hour measurement | Result |
|---|---:|
| Window | 10 Dec 2026 11:21 — 13 Dec 2026 11:25 (local) |
| Completed samples | **863** |
| Gateway ICMP | **4315/4315** |
| External ICMP | **4308/4315** |
| External packet loss | **7/4315 = 0.162%** |
| WPA association | `COMPLETED`; same association in observed samples |
| Matching driver fault events | None in samples or subsequent targeted kernel log audit |

These are operator-reported results, not independently reproduced raw measurements. This supports **operational stability in the tested configuration only**. The 5 GHz defect is still unresolved; 80 MHz testing was inconclusive because a firmware fault preceded confirmation of negotiated link width. No patch, hardware replacement, or definitive repair is demonstrated.

**Important limitation:** the 2.4 GHz restriction and AX-disable setting were runtime-only; the persisted Wi-Fi profile still specified 5 GHz, so reboot persistence and failover were **not** verified. Do not deploy these settings to a production system without a local recovery and rollback plan.

## Evidence and analysis

- [Validated 72-hour observation](evidence/72-hour-observation.md)
- [Diagnostics and comparison matrix](docs/diagnostics.md)
- [Hypotheses and alternative explanations](docs/hypotheses.md)
- [Kernel/firmware source analysis](docs/source-analysis.md)
- [Provenance and limits](evidence/provenance.md)

This publication omits the private investigation's administrative history, identifying network context, original raw logs, and firmware binaries. Example IPs in technical matrices use reserved documentation ranges.

## License

Original documentation © 2026 **theMeg1102**. [CC BY 4.0](LICENSE), applying **only to original material**. Referenced Linux, Canonical, Intel, OEM and other third-party materials remain under their own licenses. Technical product names do not imply sponsorship or endorsement. Provided as-is without warranty.
