# Nginx WAF (ModSecurity) Setup Guide

## Overview

This guide covers deploying and testing ModSecurity as a WAF on Nginx (Ubuntu).

---

## Server Details

| Item | Value |
|------|-------|
| Server | NGINX01 |
| OS | Ubuntu 24.04 |
| WAF | ModSecurity v3 + OWASP CRS |

---

## Step 1 — Install Packages (Done)

```bash
sudo apt update
sudo apt install libmodsecurity3 libmodsecurity-dev modsecurity-crs -y
sudo apt install libnginx-mod-http-modsecurity -y
```

---

## Step 2 — Enable ModSecurity in Nginx

```bash
sudo nano /etc/nginx/nginx.conf
```

Add inside the `http {}` block:
modsecurity on;
modsecurity_rules_file /etc/nginx/modsecurity.conf;

---

## Step 3 — Configure ModSecurity

Copy the default config:

```bash
sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
```

Edit it:

```bash
sudo nano /etc/modsecurity/modsecurity.conf
```

Change detection mode to blocking:
Find this line and change DetectionOnly to On
SecRuleEngine On

---

## Step 4 — Enable OWASP Core Rule Set (CRS)

```bash
sudo cp /usr/share/modsecurity-crs/crs-setup.conf.example /etc/modsecurity/crs-setup.conf

sudo nano /etc/nginx/modsecurity.conf
```

Add at the bottom:
Include /etc/modsecurity/crs-setup.conf
Include /usr/share/modsecurity-crs/rules/*.conf

---

## Step 5 — Link Config to Nginx Site

```bash
sudo nano /etc/nginx/sites-available/default
```

Add inside the `server {}` block:
modsecurity on;
modsecurity_rules_file /etc/modsecurity/modsecurity.conf;

---

## Step 6 — Restart Nginx

```bash
sudo nginx -t
sudo systemctl restart nginx
```

---

## Step 7 — Test the WAF

Send a malicious request simulating a SQL injection attack:

```bash
curl -I "http://localhost/?id=1' OR '1'='1"
```

Expected response:
HTTP/1.1 403 Forbidden

A 403 means ModSecurity blocked the request — WAF is working.

Also test XSS:

```bash
curl -I "http://localhost/?q=<script>alert(1)</script>"
```

Again expect `403 Forbidden`.

---

## Step 8 — Verify in Logs

```bash
sudo tail -f /var/log/nginx/error.log
```

You should see ModSecurity entries showing the rule that triggered and blocked the request.

---

## Verification Checklist

| Requirement | How to Verify |
|-------------|--------------|
| ModSecurity installed | `dpkg -l libmodsecurity3` |
| Nginx connector installed | `dpkg -l libnginx-mod-http-modsecurity` |
| OWASP CRS enabled | Check `/etc/modsecurity/modsecurity.conf` includes CRS rules |
| WAF blocking mode on | `SecRuleEngine On` in modsecurity.conf |
| WAF blocks SQL injection | `curl` returns 403 |
| WAF blocks XSS | `curl` returns 403 |
| Logs show blocked requests | `tail /var/log/nginx/error.log` |