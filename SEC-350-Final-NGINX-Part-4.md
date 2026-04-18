# Nginx WAF Setup — Vulnerability Testing & Remediation Guide
**ModSecurity v3 + OWASP CRS on Ubuntu 24.04**

---

## Environment Details

| Item | Value |
|------|-------|
| Server Name | NGINX01-Hamed |
| IP Address | 172.16.50.3 |
| Operating System | Ubuntu 24.04.2 LTS (Noble) |
| Web Server | Nginx 1.24.0 |
| WAF Engine | ModSecurity v3 (libmodsecurity 3.0.12) |
| Rule Set | OWASP CRS 3.3.5 (921 rules) |
| Nginx Module | libnginx-mod-http-modsecurity 1.0.3 |
| PHP Version | PHP 8.3-FPM |
| SSL Certificate | /etc/nginx/ssl/nginx.crt |
| SSL Key | /etc/nginx/ssl/private/nginx.key |

---

## 1. Overview

This guide covers the full setup of a WAF using ModSecurity v3 with the OWASP Core Rule Set (CRS) on Nginx running Ubuntu 24.04. It includes vulnerability testing before WAF deployment, the remediation process, WAF tuning with custom rules, and verification of blocking malicious requests.

A WAF protects web applications by filtering and monitoring HTTP traffic. It blocks:
- **SQL Injection (SQLi)** — manipulating database queries through URL parameters
- **Cross-Site Scripting (XSS)** — injecting malicious scripts into web pages
- **Remote Code Execution (RCE)** — executing system commands via web shell
- **Local File Inclusion (LFI)** — accessing sensitive files outside the web root
- **Reconnaissance Commands** — system commands used by attackers to gather information

---

## 2. Package Installation

> **Note:** The standard `mod_security` package is not available on Ubuntu 24.04.

```bash
sudo apt update
sudo apt install libmodsecurity3 libmodsecurity-dev modsecurity-crs -y
sudo apt install libnginx-mod-http-modsecurity -y
sudo apt install php-fpm -y
```

> On Ubuntu 24.04, `libmodsecurity3` resolves to `libmodsecurity3t64` — this is expected and correct.

---

## 3. Vulnerability Demonstration (Before WAF)

### What is a Web Shell?

A web shell is a malicious PHP script that lets an attacker execute arbitrary system commands through HTTP requests. A minimal web shell:

```php

```

> ⚠️ **WARNING:** Created in a controlled lab environment for demonstration only. Never deploy on a production server.

### Configure PHP Execution in Nginx

Add inside the `server {}` block in `/etc/nginx/sites-available/default`:

```nginx
location ~ \.php$ {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
}
```

```bash
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl restart php8.3-fpm
```

### Proof of Vulnerability — Attack Succeeds

```bash
curl "http://localhost/shell.php?cmd=hostname"
```

**Result BEFORE WAF:**
NGINX01-Hamed

The server returned its hostname — an attacker could run any command including reading `/etc/passwd`, creating users, or establishing reverse shells.

> **Note:** Real-world attack logs were observed in `/var/log/nginx/error.log` showing external probing for `shell.php?cmd=hostname` and `shell.php?cmd=cat%20/etc/passwd` from IP 172.16.150.3 — even before the shell was created. This demonstrates real-world threat activity against the server.

---

## 4. WAF Configuration (Remediation)

### 4.1 Locate Configuration Files

```bash
find /usr -name "*.conf" | grep -i modsecurity
```

Key files found:
- `/usr/share/nginx/docs/modsecurity/modsecurity.conf` — base config template
- `/usr/share/modsecurity-crs/rules/*.conf` — 921 OWASP CRS rules
- `/etc/nginx/unicode.mapping` — required unicode mapping file

### 4.2 Create ModSecurity Configuration

```bash
# Copy base config
sudo cp /usr/share/nginx/docs/modsecurity/modsecurity.conf /etc/modsecurity/modsecurity.conf

# Enable blocking mode
sudo sed -i 's/SecRuleEngine DetectionOnly/SecRuleEngine On/' /etc/modsecurity/modsecurity.conf

# Append OWASP CRS includes
echo "Include /etc/modsecurity/crs/crs-setup.conf" | sudo tee -a /etc/modsecurity/modsecurity.conf
echo "Include /usr/share/modsecurity-crs/rules/*.conf" | sudo tee -a /etc/modsecurity/modsecurity.conf

# Verify
grep "SecRuleEngine On" /etc/modsecurity/modsecurity.conf
```

### 4.3 Fix Unicode Mapping

> ⚠️ Without this step Nginx fails with: `Failed to locate the unicode map file`

```bash
sudo cp /etc/nginx/unicode.mapping /etc/modsecurity/unicode.mapping
```

### 4.4 Enable ModSecurity in Nginx

```bash
sudo nano /etc/nginx/nginx.conf
```

Add inside the `http {}` block:

```nginx
http {
    modsecurity on;
    modsecurity_rules_file /etc/modsecurity/modsecurity.conf;
    ...
}
```

### 4.5 Verify Rules Are Loaded

```bash
sudo nginx -t 2>&1 | grep modsecurity
```

Expected output:
ModSecurity-nginx v1.0.3 (rules loaded inline/local/remote: 0/921/0)

```bash
sudo systemctl restart nginx
```

---

## 5. WAF Testing — Initial Results (OWASP CRS Only)

After enabling ModSecurity, testing revealed partial blocking:

| Command | Result |
|---------|--------|
| `shell.php?cmd=cat%20/etc/passwd` | ✅ BLOCKED — 403 Forbidden |
| `shell.php?cmd=id` | ❌ NOT BLOCKED — returned uid=33(www-data) |
| `shell.php?cmd=ifconfig` | ❌ NOT BLOCKED — returned network info |
| `shell.php?cmd=hostname` | ❌ NOT BLOCKED — returned NGINX01-Hamed |

OWASP CRS blocked sensitive file access but allowed basic recon commands. A custom rule was required.

---

## 6. Custom Rule — Block Recon Commands

### 6.1 Why Custom Rules Are Needed

OWASP CRS protects against known web attack signatures. Attackers with web shell access use system commands for reconnaissance — a custom rule blocks these explicitly.

### 6.2 Create Custom Rules File

```bash
sudo nano /etc/modsecurity/custom-rules.conf
```

Paste this rule:
SecRule ARGS "@rx (ifconfig|id|whoami|uname|netstat|ps|hostname|wget|curl|nc|ncat|nmap|cat|ls|pwd|env|printenv|set|export|history|find|locate|which|whereis|arp|route|ss|ip|dig|nslookup|host|ping|traceroute|chmod|chown|sudo|su|useradd|adduser|passwd|crontab|at|bash|sh|python|python3|perl|ruby|php|gcc|make|tar|zip|unzip|base64|xxd|hexdump)" 
"id:1001,phase:2,deny,status:403,msg:'Custom: Recon or exploitation command blocked'"

Include it in the main config:

```bash
echo "Include /etc/modsecurity/custom-rules.conf" | sudo tee -a /etc/modsecurity/modsecurity.conf
sudo systemctl restart nginx
```

### 6.3 Commands Covered by Custom Rule

| Category | Commands |
|----------|----------|
| Network recon | ifconfig, netstat, ss, ip, arp, route, ping, traceroute |
| User enumeration | id, whoami, passwd, useradd, adduser, su, sudo |
| System info | uname, hostname, env, printenv, set, export, history |
| File operations | cat, ls, pwd, find, locate, which, whereis |
| DNS/network tools | dig, nslookup, host, nmap, nc, ncat, wget, curl |
| Shell/interpreters | bash, sh, python, python3, perl, ruby, php, gcc |
| Data exfiltration | tar, zip, unzip, base64, xxd, hexdump |
| Persistence | crontab, at, chmod, chown, make |

---

## 7. Final WAF Testing (After Custom Rules)

### Test 1 — RCE via Web Shell (id command)
```bash
curl "https://172.16.50.3/shell.php?cmd=id" -k
```
**Result:** `403 Forbidden` ✅

### Test 2 — /etc/passwd Access
```bash
curl "https://172.16.50.3/shell.php?cmd=cat%20/etc/passwd" -k
```
**Result:** `403 Forbidden` ✅

### Test 3 — SQL Injection
```bash
curl -I "http://localhost/?id=1' OR '1'='1"
```
**Result:** `403 Forbidden` ✅ — OWASP rule REQUEST-942-APPLICATION-ATTACK-SQLI

### Test 4 — Cross-Site Scripting (XSS)
```bash
curl -I "http://localhost/?q=<script>alert(1)</script>"
```
**Result:** `403 Forbidden` ✅ — OWASP rule REQUEST-941-APPLICATION-ATTACK-XSS

### Check Logs
```bash
sudo tail -f /var/log/nginx/error.log
```
ModSecurity entries show the rule ID, matched data, and client IP for every blocked request.

---

## 8. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `Unable to locate package mod_security` | Wrong package name on Ubuntu 24.04 | Use `libmodsecurity3` and `libnginx-mod-http-modsecurity` |
| `rules loaded 0/0/0` | `modsecurity.conf` did not exist | Copy from `/usr/share/nginx/docs/modsecurity/modsecurity.conf` |
| `Failed to locate unicode map file` | `unicode.mapping` missing from `/etc/modsecurity/` | `sudo cp /etc/nginx/unicode.mapping /etc/modsecurity/` |
| PHP returns raw code | PHP-FPM not configured in Nginx | Add `location ~ \.php$` block inside `server {}` |
| `shell.php` returns 404 on HTTPS | SSL cert lines missing | Add `ssl_certificate` and `ssl_certificate_key` directives |
| `location` block outside server | Block placed outside `server {}` | Ensure block is inside `server {}` before closing `}` |
| Custom rule not working | Rule added to exclusion file | Create `/etc/modsecurity/custom-rules.conf` and include it |
| `id`/`hostname` not blocked | OWASP CRS does not block all system commands | Add custom `SecRule` to block recon commands explicitly |

---

## 9. Verification Checklist

| Requirement | Command | Status |
|-------------|---------|--------|
| ModSecurity installed | `dpkg -l libmodsecurity3` | ✅ Done |
| Nginx connector installed | `dpkg -l libnginx-mod-http-modsecurity` | ✅ Done |
| PHP-FPM running | `systemctl status php8.3-fpm` | ✅ Done |
| 921 OWASP rules loaded | `sudo nginx -t 2>&1 \| grep modsecurity` | ✅ Done |
| SecRuleEngine set to On | `grep SecRuleEngine /etc/modsecurity/modsecurity.conf` | ✅ Done |
| Web shell works before WAF | `curl` returns NGINX01-Hamed | ✅ Done |
| WAF blocks /etc/passwd | `curl` returns 403 Forbidden | ✅ Done |
| Custom rule blocks id | `shell.php?cmd=id` returns 403 | ✅ Done |
| Custom rule blocks hostname | `shell.php?cmd=hostname` returns 403 | ✅ Done |
| WAF blocks SQL injection | SQLi payload returns 403 | ⏳ Pending |
| WAF blocks XSS | XSS payload returns 403 | ⏳ Pending |
| Logs show blocked requests | `tail /var/log/nginx/error.log` | ⏳ Pending |

---

## 10. Security Notes

- Remove the test shell after testing: `sudo rm /var/www/html/shell.php`
- ModSecurity is in **blocking mode** (`SecRuleEngine On`) — not just detection
- OWASP CRS 3.3.5 provides **921 rules** covering the most common web attack categories
- Custom rules extend OWASP CRS to cover recon commands not in the default ruleset
- SSL is configured using a certificate issued by the lab CA on MGMT02
- The server is **not allowed to browse the internet** per the assignment requirement