# Hypothesis register — avoid unbounded retries

Status terms: OPEN / DISFAVORED / EXCLUDED-AS-SOLE-CAUSE / VERIFIED.

| ID | Hypothesis | Evidence | Current status | Discriminating next evidence |
|---|---|---|---|---|
| H1 | Only Intel firmware `89.a67023b2.0` regressed | Canonical `89.123cf747.0` produces same 5 GHz/160 MHz hangs | EXCLUDED-AS-SOLE-CAUSE | None; do not repeat this A/B |
| H2 | WPA3 SAE causes failure | WPA2 `Mesh-B` 5 GHz reproduces hang | EXCLUDED-AS-SOLE-CAUSE | None |
| H3 | 802.11ax alone causes failure | `disable_11ax=Y` + VHT 160 MHz still reproduces | EXCLUDED-AS-SOLE-CAUSE | None |
| H4 | 160 MHz path / device-AP interoperability | All verified crashing sessions at 160 MHz; 2.4 GHz hotspot succeeded | OPEN, plausible | **Actual** 80 MHz AP comparison, not merely VHT mask |
| H5 | Mesh firmware/protocol interoperability | Failed on two Mesh SSIDs; no independent 5 GHz AP test | OPEN | Independently controlled 5 GHz AP or validated Mesh settings |
| H6 | AX210 physical partial fault | Band/config dependent failure is possible; 2.4 GHz success doesn't exclude | OPEN | Controlled alternate AP/80 MHz, cold power cycle, or independent card |
| H7 | Driver PCIe TX queue / watchdog bug | `Queue 2/3 is stuck` precedes `Microcode SW error`; same timings across firmware | OPEN, strong symptom-level evidence | Exact source call path and upstream fix match, trace data if safe |
| H8 | DHCP or Netplan primary cause | WPA association succeeds but Linux microcode resets recur; iPad DHCP succeeds | DISFAVORED as primary cause | Revisit only if queue hang solved |
| H9 | Unsupported older API causes workaround | Older files locally present, but ABI bounds of exact driver unverified | OPEN, low priority | Check exact kernel source min/max and revision constraints |

A hypothesis is not verified by a merely plausible explanation. Record source citations, dates, ABI details and experiment outcome before promoting to VERIFIED. Maximum 3 attempts per hypothesis, three cycles in the historical research phase. No covert resets.

## Phase II cycle 2 additions
H10: TX AMPDU-dependent stall — OPEN, first documentary attempt; historical MVM native bit 2 candidate, exact AX210 path unverified. H7 documentary budget 3/3 exhausted; H9 2/3. OEM package retrieval 1/3, dynamic folder inventory unavailable. No new host attempts.

Phase II closed with no verified patch. Later operator observations support only a bounded 2.4 GHz workaround; see [72-hour observation](../evidence/72-hour-observation.md). The 5 GHz failure remains unresolved.

Phase III was subsequently closed after a separate source-inspection step. No aggregation-disabling option was validated as a remedy; see [source analysis](source-analysis.md) and [provenance](../evidence/provenance.md). This paragraph supersedes the earlier cycle-2 blocked-state description.
