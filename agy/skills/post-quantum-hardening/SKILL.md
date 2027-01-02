---
name: post-quantum-hardening
description: >-
  Audit and harden TLS/HTTPS, reverse proxies (Caddy/NGINX), Cloudflare Tunnels,
  OpenSSH, VPNs (WireGuard/IPsec), and application cryptography for post-quantum
  security (ML-KEM, ML-DSA, P-384 interim curves, WireGuard PQ PSKs). Activate
  when performing security audits, configuring ingress/SSH/VPN/certificates, or
  remediating classical P-256/Ed25519/DH weaknesses.
---

# Post-Quantum Hardening & Verification Playbook

## 1. TLS / Reverse Proxies / Ingress

### Live Verification (Always Check Both Key Exchange and Cert Curve)
```bash
echo | openssl s_client -connect <host>:443 -servername <sni> \
  -groups X25519MLKEM768:X25519 2>&1 \
  | grep -iE "Protocol|Cipher|Peer signature|Negotiated TLS1.3 group|Verify return code"

echo | openssl s_client -connect <host>:443 -servername <sni> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -text \
  | grep -E "subject=|issuer=|notBefore=|notAfter=|Public Key Algorithm|ASN1 OID|NIST CURVE"
```
- **Target:** `Negotiated TLS1.3 group: X25519MLKEM768` (or `SecP384r1MLKEM1024`) and certificate curve **`P-384` (`secp384r1`)** (or `ML-DSA` when CA-supported).

### Caddy (Bump Managed ACME Certs from P-256 → P-384)
1. Add `key_type p384` inside the global options block `{ ... }` of `/etc/caddy/Caddyfile`.
2. Validate **with environment secrets loaded** (never print the env file):
   ```bash
   set -a; . /etc/caddy/<provider>.env; set +a
   caddy validate --config /etc/caddy/Caddyfile
   ```
3. To force immediate re-issuance (instead of waiting for renewal), back up the existing cert directory in Caddy's storage, move it aside, restart Caddy, verify `NIST CURVE: P-384` via `openssl`, and **delete the old P-256 key backup** once verified.

### Cloudflare Tunnel (`cloudflared`)
- Modern `cloudflared` prefers `X25519MLKEM768` by default but keeps `CurveP256` as a fallback unless strict PQ mode is enabled.
- Add `Environment="TUNNEL_POST_QUANTUM=true"` to `cloudflared.service` (`systemctl daemon-reload && systemctl restart cloudflared`).
- Verify in `journalctl -u cloudflared` that all tunnel connections register over QUIC with PQ-only curve preferences (no `CurveP256` listed).

## 2. OpenSSH (Client & Server)

### Live Verification
```bash
ssh -vv -o BatchMode=yes <user>@<host> true 2>&1 \
  | grep -iE "remote software version|kex: algorithm:"
```
- **Common Pitfall:** Even when both client and server support `mlkem768x25519-sha256` (OpenSSH 9.9+/10.x), some OS builds (including macOS OpenSSH) place `ecdh-sha2-nistp256` **first** in default `KexAlgorithms`, silently downgrading every connection.

### Client Hardening (`~/.ssh/config`, `chmod 600`)
```sshconfig
Host *
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,ecdh-sha2-nistp384,ecdh-sha2-nistp521
```
- Verify live against internal hosts and external Git hosts (`ssh -vv -T git@github.com`).
- **Auth keys:** For newly provisioned high-value keys where supported, prefer `ecdsa-sha2-nistp384` (`ssh-keygen -t ecdsa -b 384`) over `ed25519` as an interim step until OpenSSH ships ML-DSA user/host keys. Disable password authentication and unused `sshd` instances on internal containers.

## 3. VPNs (WireGuard & IPsec)

### WireGuard Post-Quantum PSK Audit (Never Print Key Values)
```bash
wg show <iface> preshared-keys \
  | awk '{print "peer " NR ": psk=" ($2 != "(none)" ? "SET" : "NONE")}'
```
- Standard WireGuard relies on Curve25519 (`X25519`). Adding a unique random 256-bit `PresharedKey` (`wg genpsk`) per peer mixes symmetric PQ entropy into the Noise IKpsk2 handshake to mitigate harvest-now-decrypt-later attacks.
- Confirm `/etc/wireguard/*.conf` is `chmod 600` (`root:root`) and `/etc/wireguard` is `chmod 700`.

### IPsec / IKEv2
- Immediately remove deprecated DH groups **22, 23, 24** and legacy DSA/SHA-1/MODP-1024; require IKEv2 with PPK (RFC 8784) / ML-KEM (RFC 9370) or minimum DH group 20 (P-384) / 21 (P-521) with AES-256-GCM.

## 4. Application & Code Review Checklist
- Flag new code or IaC hardcoding **DSA**, **RSA < 3072**, **P-256 (`secp256r1`)**, or **Ed25519** where `ML-KEM`/`ML-DSA` or `P-384` is supported.
- Prefer **AES-256-GCM** or **ChaCha20-Poly1305** and **SHA-384/SHA-512** for long-lived encrypted storage or backups.
- When an upstream vendor/spec mandates `P-256` or classical auth, document the vendor constraint explicitly in the design/audit notes.
