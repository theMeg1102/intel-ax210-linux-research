# Evidence provenance and publication boundaries

This is a **new documentation-only public-facing copy**, based on redacted technical notes in a separately maintained private repository. Its Git history must not include the private repository's commits.

- **Operator observations:** logged association states, kernel messages, firmware build, monitoring counts and runtime parameters as reported by the system operator.
- **Source analysis:** comparison with public Linux source and locally inspected Ubuntu `7.0.0-48.48` source package. The local package hash/identity were documented; independent authentication against official signed archive metadata was incomplete.
- **Hypotheses:** TX queue lifecycle and firmware aggregation offload were investigated; neither was demonstrated to be the root cause.
- **Third parties:** Intel, Canonical, Linux and OEM are named solely to describe hardware, distribution packages and cited evidence. The repository does **not** redistribute firmware, vendor drivers, captured traffic or proprietary binaries.
- **Privacy:** SSIDs, original BSSIDs, private IP addresses, internal services, filesystem paths, credential material and host-specific identifiers are excluded or replaced. Addresses in RFC 5737 example ranges are illustrative and should not be used for deployment.
- **Publication limitation:** the 72-hour monitoring summary is preserved, but raw packet captures and original private Git history are not made public; readers cannot independently reproduce every reported number from this repository alone.

The native module option `11n_disable=2` cannot be assumed to disable all firmware-managed TX aggregation on AX210. No validated patch, definitive 5 GHz correction or operating-system-wide recommendation resulted.
