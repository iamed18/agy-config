---
trigger: model_decision
description: Post-quantum cryptography (PQC) policy, algorithm tiers, and live-verification guardrails (aligned with Dec 2026 NSA/CISA/NIST guidance); read whenever configuring, coding, auditing, or reviewing TLS/HTTPS, SSH, VPNs, certificates, keys, auth, encryption, or network security.
---

# Post-Quantum Security Posture

Default to post-quantum-ready cryptography across infrastructure, networking, and application design (aligned with the Dec 2026 USG Joint Statement on PQC — NSA, CISA, NIST, ODNI, ONCD):

- **Algorithm tiers:**
  - **Forbid / remediate immediately:** Legacy **DSA**, deprecated **IKE/DH groups (22, 23, 24)**, and **elliptic-curve pairing-based** crypto.
  - **Key exchange (confidentiality / HNDL):** Require **NIST PQC** (`ML-KEM`) or hybrid PQ (`X25519MLKEM768`, `mlkem768x25519-sha256`) wherever supported, and 256-bit symmetric `PresharedKey`s on classical-handshake VPNs (e.g., WireGuard).
  - **Signatures, certificates, and auth keys:** Treat **`P-256` (`ECDH`/`ECDSA`)** and **`Ed25519`** as accelerated-transition algorithms. Prefer **NIST PQC (`ML-DSA` / `SLH-DSA`)** when supported, or **`P-384` / `P-521`** as the minimum interim elliptic curve until pure PQC ecosystems mature. Prefer **AES-256-GCM** / **SHA-384+** for long-lived confidentiality.
- **Prioritize by exposure:** Upgrade **internet-facing ingress/VPNs**, **core trust/authentication infrastructure**, and **long-term confidential data** ("harvest now, decrypt later") ahead of isolated internal LANs.
- **Never trust defaults — verify negotiated crypto live:** Always inspect the actual negotiated TLS group, certificate curve, SSH KEX, and tunnel/VPN parameters after changes. OS and daemon defaults routinely downgrade silently (e.g., clients ordering `ecdh-sha2-nistp256` ahead of `mlkem768x25519-sha256`, or tunnels retaining `P-256` fallbacks unless strict PQ mode is enabled).
- **Flag vendor-bound exceptions explicitly:** When an external protocol or third-party API mandates classical crypto (such as `P-256`), note the constraint explicitly rather than overlooking it.
- For step-by-step audit commands and per-tool hardening recipes (TLS/Caddy/`cloudflared`, OpenSSH, WireGuard, app crypto), read the `post-quantum-hardening` skill.
