# VyOS Firewall — Block SSH from DMZ

## Environment
| Interface | IP | Role |
|---|---|---|
| eth0 | 192.168.50.12/24 | WAN |
| eth1 | 172.16.55.2/28 | DMZ |
| eth2 | 172.16.55.2/28 | LAN |

> **VyOS Version:** 2025.11 (Circinus) — uses `firewall ipv4` syntax

---

## Problem
DMZ devices were able to SSH into:
- The firewall itself (`172.16.50.2`, `172.16.55.2`)
- The WAN gateway (`192.168.50.1`)

---

## Solution — Two Rules Required

### Rule 1 — Block SSH to the Firewall (input chain)
Prevents DMZ devices from SSHing directly into any firewall interface.

```bash
configure

set firewall ipv4 input filter rule 10 action drop
set firewall ipv4 input filter rule 10 protocol tcp
set firewall ipv4 input filter rule 10 destination port 22
set firewall ipv4 input filter rule 10 inbound-interface name eth1
set firewall ipv4 input filter rule 10 description "Block SSH from DMZ to firewall"

commit
save
exit
```

### Rule 2 — Block SSH Forwarded Through Firewall (forward chain)
Prevents DMZ devices from SSHing to any external host (WAN gateway, internet, etc).

```bash
configure

set firewall ipv4 forward filter rule 10 action drop
set firewall ipv4 forward filter rule 10 protocol tcp
set firewall ipv4 forward filter rule 10 destination port 22
set firewall ipv4 forward filter rule 10 inbound-interface name eth1
set firewall ipv4 forward filter rule 10 description "Block all SSH from DMZ"

commit
save
exit
```

---

## Why Two Rules?

| Rule | Chain | Blocks |
|---|---|---|
| input rule 10 | input filter | SSH to firewall interfaces |
| forward rule 10 | forward filter | SSH to all other hosts via firewall |

A single rule is not enough — `input` only covers traffic **destined for the firewall itself**, while `forward` covers traffic **passing through** the firewall to other hosts.

---

## Verification
Test from a DMZ device:
```bash
ssh user@172.19.20.2   # Should time out
ssh user@172.19.155.2   # Should time out  
ssh user@192.168.12.2  # Should time out
```
All three should fail with no fingerprint prompt.