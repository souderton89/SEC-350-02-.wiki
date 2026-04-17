# Jump Server SSH Certificate Authentication Guide

## Overview

This guide covers:
- Creating named guest and admin jump accounts
- Locking down the default guest account
- Passwordless SSH from Traveler to guest jump account using cert from CA
- Passwordless SSH from MGMT VM to admin jump account using cert from CA

---

## Jump Server Details

| Item | Value |
|------|-------|
| Jump Server IP | 10.0.17.119 |
| Guest Account | hamed-guest |
| Admin Account | hamed-adm |
| OS | Ubuntu/Debian |

---

## Step 1 — Create Named Jump Accounts (on Jump Server)

```bash
# Create guest jump account
sudo useradd -m -s /bin/bash hamed-guest

# Create admin jump account
sudo useradd -m -s /bin/bash hamed-adm

# Create .ssh directories
sudo mkdir -p /home/hamed-guest/.ssh
sudo mkdir -p /home/hamed-adm/.ssh

# Set correct permissions
sudo chmod 700 /home/hamed-guest/.ssh
sudo chmod 700 /home/hamed-adm/.ssh
sudo chown -R hamed-guest:hamed-guest /home/hamed-guest/.ssh
sudo chown -R hamed-adm:hamed-adm /home/hamed-adm/.ssh
```

---

## Step 2 — Lock Down the Default Guest Account (Evidence)

```bash
# Lock the default guest account
sudo passwd -l guest

# Verify it is locked (should show 'L' in the second field)
sudo passwd -S guest
```

> **Evidence:** The `L` flag in `passwd -S` output confirms the account is locked and cannot be used for login.

---

## Step 3 — Configure Jump Server to Trust the CA

Copy the CA public key to the jump server, then edit `/etc/ssh/sshd_config`:

```bash
sudo nano /etc/ssh/sshd_config
```

Add the following lines:

```
TrustedUserCAKeys /etc/ssh/ca.pub
PasswordAuthentication no
```

Restart SSH:

```bash
sudo systemctl restart sshd
```

---

## Step 4 — Generate Keypairs on Traveler (Windows)

Open PowerShell on the Traveler machine:

```powershell
# Guest key
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\guest_key"

# Admin key (uses default id_rsa)
ssh-keygen -t rsa -f "$env:USERPROFILE\.ssh\id_rsa"
```

---

## Step 5 — Sign Public Keys with CA (Windows Git Bash on DC)

```bash
# Sign guest key - principal must match account name
TZ=UTC ssh-keygen -s ~/Desktop/ssh_ca \
  -I "hamed-guest" \
  -n hamed-guest \
  -V -5h:+52w \
  /c/Users/hamed/.ssh/guest_key.pub

# Sign admin key
TZ=UTC ssh-keygen -s ~/Desktop/ssh_ca \
  -I "hamed-adm" \
  -n hamed-adm \
  -V -5h:+52w \
  /c/Users/hamed/.ssh/id_rsa.pub
```

This produces:
- `guest_key-cert.pub`
- `id_rsa-cert.pub`

---

## Step 6 — Configure SSH Config on Traveler (Windows)

Create/edit `C:\Users\hamed\.ssh\config` (no file extension):

```
Host jump-guest
    HostName 10.0.17.119
    User hamed-guest
    IdentityFile C:\Users\hamed\.ssh\guest_key

Host jump-adm
    HostName 10.0.17.119
    User hamed-adm
    IdentityFile C:\Users\hamed\.ssh\id_rsa
```

---

## Step 7 — Test Passwordless SSH

### Traveler → Guest Jump Account
```powershell
ssh jump-guest
```

### MGMT VM → Admin Jump Account
```powershell
ssh jump-adm
```

Both should connect **without prompting for a password**.

---

## Verification Checklist

| Requirement | How to Verify |
|-------------|--------------|
| Named guest account exists | `id hamed-guest` on jump server |
| Named admin account exists | `id hamed-adm` on jump server |
