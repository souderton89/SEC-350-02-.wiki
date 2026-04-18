# RDP via SSH Tunnel Guide — Group Policy & Passwordless Access

**Secure RDP through Jump Server using SSH Tunnel**

---

## Overview

This guide covers enabling RDP on domain machines via Group Policy and accessing them securely through an SSH tunnel on the Jump Server. RDP is never exposed directly to the internet — all traffic is tunneled through SSH.

**MITRE ATT&CK Technique:** T1021.001 — Remote Desktop Protocol  
**MITRE ATT&CK Technique:** T1133 — External Remote Services

---

## Environment Details

| Item | Value |
|------|-------|
| Domain | hamed.local |
| Domain Controller | MGMT02 |
| Jump Server | 10.0.17.119 |
| Jump Admin Account | hamed-jump |
| Target Machine IP | 172.16.200.11 |
| RDP Port | 3389 |
| SSH Tunnel Local Port | 3390 |

---

## Part 1 — Enable RDP via Group Policy (On MGMT02)

### Step 1 — Open Group Policy Management

```cmd
gpmc.msc
```

### Step 2 — Create a New GPO

1. Right-click your domain or target OU
2. Select **Create a GPO and link it here**
3. Name it: `Enable Remote Desktop`
4. Right-click the GPO → **Edit**

### Step 3 — Enable RDP Connections

Navigate to:
Computer Configuration → Policies → Administrative Templates →
Windows Components → Remote Desktop Services →
Remote Desktop Session Host → Connections

Find **"Allow users to connect remotely using Remote Desktop Services"** → Set to **Enabled**

### Step 4 — Open Firewall Port via GPO

Navigate to:
Computer Configuration → Policies → Windows Settings →
Security Settings → Windows Firewall with Advanced Security →
Inbound Rules

Create a new inbound rule:
- **Rule Type:** Port
- **Protocol:** TCP
- **Port:** 3389
- **Action:** Allow the connection
- **Profile:** Domain, Private
- **Name:** Allow RDP

### Step 5 — Add Users to Remote Desktop Users Group

Navigate to:
Computer Configuration → Policies → Windows Settings →
Security Settings → Restricted Groups

Add group: **Remote Desktop Users**  
Add your domain user: `hamed.local\hamed-adm`

### Step 6 — Apply the Policy

On the target machine run:
```cmd
gpupdate /force
```

### Step 7 — Verify RDP is Listening

```cmd
netstat -an | findstr 3389
```

Expected output:
TCP    0.0.0.0:3389    0.0.0.0:0    LISTENING

If port is not listening, enable RDP directly:
```cmd
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
```

Or test connectivity from another machine:
```powershell
Test-NetConnection -ComputerName 172.16.200.11 -Port 3389
```

Expected: `TcpTestSucceeded : True`

---

## Part 2 — SSH Tunnel Setup (On Traveler)

Since RDP is not exposed to the internet, access is tunneled securely through the Jump Server using passwordless SSH.

### Step 1 — Create the SSH Tunnel

Open PowerShell on Traveler:

```powershell
ssh -N -L 3390:172.16.200.11:3389 -i C:\Users\hamed\.ssh\DDT4 hamed-jump@10.0.17.119
```

**What this command does:**

| Flag | Meaning |
|------|---------|
| `-N` | No command execution — tunnel only |
| `-L 3390:172.16.200.11:3389` | Forward local port 3390 to target RDP port 3389 via jump server |
| `-i C:\Users\hamed\.ssh\DDT4` | Use SSH private key (passwordless) |
| `hamed-jump@10.0.17.119` | Connect to jump server as hamed-jump |

Keep this terminal open — the tunnel stays active as long as it runs.

### Step 2 — Connect via RDP

Open **Remote Desktop Connection** (`mstsc`) and connect to:
127.0.0.1:3390

### Step 3 — Enter Domain Credentials

When prompted use the domain format:
hamed.local\hamed-adm

> **Important:** Always use `domain\username` format — not just the username alone. Without the domain prefix, Windows will try local authentication and fail.

---

## Part 3 — How the Tunnel Works
Traveler (localhost:3390)
↓ SSH encrypted tunnel
Jump Server (10.0.17.119)
↓ internal forwarding
Target Machine (172.16.200.11:3389)

- RDP traffic is **never exposed** to the internet
- All traffic is **encrypted** by SSH
- Authentication uses **passwordless SSH certificate** from CA
- Only users with valid SSH certs can establish the tunnel

---

## Part 4 — MITRE ATT&CK Mapping

| Technique | ID | Description |
|-----------|-----|-------------|
| External Remote Services | T1133 | SSH Jump Server as external access point |
| Remote Desktop Protocol | T1021.001 | RDP tunneled through SSH for internal access |

### How This Appears in Wazuh

Once connected, Wazuh will log:
- SSH authentication events on the Jump Server
- RDP session events on the target machine
- Any failed login attempts (credential mismatches)

Check Wazuh logs:
```bash
sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -i rdp
sudo tail -f /var/ossec/logs/alerts/alerts.log | grep -i ssh
```

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `netstat` shows no port 3389 | RDP not enabled | Run `gpupdate /force` or set registry key manually |
| Credentials did not work | Missing domain prefix | Use `hamed.local\hamed-adm` not just `hamed-adm` |
| SSH tunnel fails | Wrong key or jump account locked | Verify `hamed-jump` account and SSH cert are valid |
| RDP connects but black screen | GPO not fully applied | Wait 5 mins and retry or reboot target machine |
| Port 3389 blocked | Firewall rule not applied | Check GPO firewall rule or add manually via `wf.msc` |

---

## Verification Checklist

| Requirement | How to Verify | Status |
|-------------|--------------|--------|
| GPO created and linked | `gpmc.msc` shows GPO linked to OU | ✅ Done |
| RDP enabled via GPO | `gpupdate /force` applied | ✅ Done |
| Port 3389 listening | `netstat -an \| findstr 3389` | ✅ Done |
| SSH tunnel established | `ssh -N -L` command running | ✅ Done |
| RDP accessible via tunnel | `mstsc` connects to 127.0.0.1:3390 | ✅ Done |
| Domain credentials work | Login with `hamed.local\hamed-adm` | ✅ Done |
| Wazuh picks up SSH events | Check Wazuh dashboard alerts | ⏳ Pending |
| Wazuh picks up RDP events | Check Wazuh dashboard alerts | ⏳ Pending |