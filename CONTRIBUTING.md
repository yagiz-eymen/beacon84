# Contributing to AEMG (Open Architecture & RFC)

Thank you for exploring **Android Emergency Mesh Gateway (AEMG)**! This repository is an open, Apache-2.0 licensed architecture proposal and engineering RFC—anyone is welcome to critique, extend, benchmark, or adapt it for humanitarian, academic, or OS-level work.

## Ways You Can Help

1. **Critique the Protocol & Radio Assumptions**
   - Identify edge cases in `BLE 5.0 Extended Advertising`, `Wi-Fi Aware`, or `RACH/RRC` backoff coexistence.
   - Share empirical indoor/rubble RF attenuation measurements or battery-drain data.
2. **Cryptography & Privacy Review**
   - Review the `84-byte` v2 `Encrypt-then-MAC` hop-masking invariant in [`docs/WIRE_PROTOCOL_84B_SPEC.md`](docs/WIRE_PROTOCOL_84B_SPEC.md).
   - Propose refinements for `X25519` framing, ephemeral ID rotation, or anti-Sybil attestation.
3. **Simulation & Modeling Improvements**
   - Suggest more realistic urban mobility, building blockage, carrier-specific outage profiles, or 3GPP `ACB` comparisons.
4. **Cross-Domain Adaptations**
   - Share how the concept could assist search-and-rescue drones, municipal Wi-Fi relays, LoRa bridges, or campus emergency apps.

## How to Participate

- Open an issue using the [Open Collaboration template](.github/ISSUE_TEMPLATE/open_collaboration.md).
- For specification edits, fork the repo, keep changes concise and well-sourced (with peer-reviewed or official regulatory references where citing real-world data), and open a Pull Request.
- Areas of particular value include `BLE 5.0 Coded PHY` / `4×21B` fragmentation testing, automotive `112 eCall / TCU` opt-in safety review, and shared e-scooter `LTE-M` relay modeling.
- By contributing, you agree that your contributions will be licensed under the **[Apache License, Version 2.0](LICENSE)**.

## Ground Rules

- Keep discussions constructive, technical, and evidence-based.
- Never submit private personal data, proprietary vendor secrets, or unverified disaster statistics.
- Please do not use unsolicited `@mentions` of external organizations or maintainers; let the technical merits speak for themselves.
