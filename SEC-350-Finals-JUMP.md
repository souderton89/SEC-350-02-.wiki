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

The goal is to prove that no default/pre-existing guest account can be used to log in — only your named accounts should be accessible.

### Check if default guest account exists

```bash
sudo passwd -l guest
```

If the output is `passwd: user 'guest' does not exist`, the account was never created. This itself is valid evidence.

### Check for pre-existing accounts (e.g., champuser)

Your professor may have pre-created a default account (e.g., `champuser`) to simulate a default guest account. Check and lock it:

```bash
# Lock the pre-existing default account
sudo passwd -l champuser

# Verify it is locked (should show 'L' in the second field)
sudo passwd -S champuser
```

Example output confirming locked status:
```
champuser L 2025-05-21 0 99999 7 -1
```

> **Evidence:** The `L` flag in `passwd -S` output confirms the account is locked and cannot be used for login — no password will be accepted, even if someone knows the username.

### What "locked" means

A locked account still exists in the system but is **deadbolted** — SSH and login attempts will be rejected regardless of what password is tried. This is a security best practice to prevent attackers from exploiting known default accounts.

### Note on your named guest account (hamed-guest)

Your named guest account (`hamed-guest`) will also show `L` in `passwd -S` — this is **expected and correct**. Since it uses **passwordless SSH key authentication**, the password lock does not affect it. The SSH certificate bypasses password authentication entirely.

```bash
# Verify hamed-guest status
sudo passwd -S hamed-guest
# Output: hamed-guest L ... (L is fine — SSH key auth is used instead)
```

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

PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com
PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com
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
| Default guest account locked/absent | `sudo passwd -S champuser` shows `L`, or `sudo passwd -l guest` shows user does not exist |
| hamed-guest passwordless SSH works | `ssh jump-guest` connects without password prompt |
| hamed-adm passwordless SSH works | `ssh jump-adm` connects without password prompt |

