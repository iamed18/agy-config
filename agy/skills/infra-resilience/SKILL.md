---
name: infra-resilience
description: >-
  Guardrails, failure patterns, and verification drills for self-hosted network
  and server infrastructure work (Linux/systemd, Proxmox, UniFi/DHCP/DNS,
  reverse proxies, and macOS network CLI). Activate whenever planning,
  deploying, modifying, or troubleshooting networking, DNS, ingress, hypervisor
  boot order, or host network configuration.
---

# Infrastructure Resilience & Safe Change Runbook

## 1. Survive Cold Reboots (Never Trust Hot-Start Alone)
A service working after `systemctl start` on a running host proves nothing about cold-boot behavior.
- **Systemd + `ifupdown2` boot race (Debian/Proxmox LXCs):** `ifupdown2`'s `networking.service` can omit `Before=network.target network-online.target`, letting daemons start before static IPs exist on `eth0`.
  - Add `/etc/systemd/system/networking.service.d/order.conf` with `Before=network.target network-online.target`.
  - For `dnsmasq` (or any daemon binding a specific IP), prefer dynamic binding (`bind-dynamic` instead of `bind-interfaces`) and order explicitly with `After=networking.service`.
- **No `Restart=no` on critical infra daemons:** Add a systemd drop-in (`Restart=on-failure`, `RestartSec=2s`, `StartLimitIntervalSec=60`, `StartLimitBurst=10`) to DNS, proxy, tunnel, and VPN units.
- **Hypervisor guest boot priority:** Give foundational network guests (DNS, ingress, reverse proxy) `startup: order=1,up=5`, core controllers/automation `order=2`, and app workloads `order=3` so DNS never boots last behind slow/MMP-recovering guests.
- **Mandatory cold-reboot proof:** After changing boot-critical services, execute a real container/VM reboot and verify `systemctl --failed` is empty, listeners are bound (`ss -tulnp`), and queries/health checks succeed with zero manual intervention.

## 2. Eliminate Single Points of Failure & Prove Failover Live
- **Never advertise a single self-hosted DNS server via DHCP:** Always pair a local split-DNS server (`dns_1`) with a resilient fallback (`dns_2`, typically each subnet/VLAN's gateway router) so reboots or host maintenance never blackhole LAN DNS.
- **Pin static DHCP reservations before RF/network churn:** Before changing Wi-Fi channels/power or restarting APs/switches, pin DHCP reservations for every device referenced by IP in port forwards, proxies, or automation configs.
- **Live failover drill:** Whenever adding failover (e.g., secondary DNS), test it live by briefly stopping the primary service, confirming clients resolve automatically via secondary, restarting the primary, and confirming normal routing resumes.

## 3. macOS Network CLI Guardrails
- **Never run `ipconfig set <iface> DHCP`** to renew DHCP on macOS: it mutates low-level `IPConfiguration` outside `configd`'s Network Service layer, detaching the interface from System Settings and dropping its service priority.
- **Always use `networksetup` for macOS network changes:**
  - Verify device-to-service mapping first with `networksetup -listallhardwareports` and `networksetup -listnetworkserviceorder`. Never assume `en0` is Wi-Fi (desktop Macs with built-in Ethernet assign `en0` to Ethernet and `en1` to Wi-Fi).
  - Safely renew DHCP by toggling the service (`sudo networksetup -setnetworkserviceenabled "<Service>" off && sudo networksetup -setnetworkserviceenabled "<Service>" on`) or via System Settings → Renew DHCP Lease.
- **Verify the full macOS network stack:** Check `networksetup -getinfo "<Service>"`, `scutil --nwi`, and `scutil --dns` across *all* active interfaces (a secondary active interface can retain a stale DHCP lease).

## 4. Secret & Log Hygiene on Infra Hosts
- Never pass env-dumping flags (such as `caddy run --environ`) in systemd units that load `EnvironmentFile=` secrets.
- After restarting or rebooting a service, grep `journalctl -b -u <service>` to confirm no API tokens or credentials appear in logs.
