🔥 SEC350 – Lab 5: Wazuh + WAF (ModSecurity)
## Lab Overview

In this lab we:

Modify VyOS firewall rules

Temporarily allow internet access for updates

Install ModSecurity (Layer 7 firewall) on Apache

Test a PHP webshell

Trigger a ModSecurity alert

Verify logs in Apache

Confirm detection inside Wazuh

## PART 1 – Allow Established Traffic Back Through Firewall

📍 On FW01

We must allow established connections from DMZ → WAN to return back through WAN → DMZ.

If this rule does not exist, responses from the internet will be blocked.

🔹 Commands
set firewall ipv4 name WAN-to-DMZ rule 1 action accept


👉 This creates rule 1 in the WAN-to-DMZ firewall.
👉 It allows matching traffic.

set firewall ipv4 name WAN-to-DMZ rule 1 state established


👉 This tells VyOS:

Only allow packets that are part of an already established connection.

Not brand-new inbound connections.

Only return traffic.

This is a stateful firewall rule.

commit


👉 Applies the changes to the running configuration.

save


👉 Saves the configuration permanently.

If you forget save, the rule disappears after reboot.

## PART 2 – Temporary Rule for Software Updates

📍 On FW01

We need a temporary rule to allow WEB01 to access the internet for updates.

⚠ This rule is intentionally wide open.
⚠ It must be removed after updates.

🔹 Commands
set firewall ipv4 name DMZ-to-WAN rule 999 action accept


👉 Creates rule 999.
👉 Accepts all traffic.

Rule number 999 is used because:

It is high number

It runs last

Easy to delete later

set firewall ipv4 name DMZ-to-WAN rule 999 description "Allow web01 to internet"


👉 Adds a description for documentation.

(Note: You had this line twice in the doc — only one is needed.)

commit
save


👉 Applies and saves.

Now WEB01 can access the internet.

## PART 3 – Install ModSecurity on WEB01

📍 On WEB01

We install:

mod_security → Apache WAF module

mod_security_crs → Core Rule Set

php → To run webshell

supporting PHP modules

🔹 Installation Command
sudo dnf install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y

What this does:

dnf install → Installs packages

mod_security → Apache Layer 7 firewall

mod_security_crs → OWASP Core Rule Set

php-* → Allows PHP execution (needed for webshell)

-y → Automatically say yes

🔐 IMPORTANT

After installation, remove rule 999.

📍 Back on FW01:

delete firewall ipv4 name DMZ-to-WAN rule 999
commit
save


👉 This locks the firewall back down.

Never leave temporary wide-open rules active.

## Deliverable 1 – Verify ModSecurity is Loaded

📍 On WEB01

sudo systemctl restart httpd


👉 Restarts Apache so modules load.

sudo httpd -M | grep security2


👉 Lists Apache modules.
👉 Filters for security2 (ModSecurity module name).

You should see:

security2_module (shared)

sudo cat /var/log/httpd/error_log | grep ModSecurity


👉 Searches Apache logs for ModSecurity entries.
👉 Confirms it initialized properly.

📸 Screenshot should show:

security2_module loaded

ModSecurity messages in error_log

## Deliverable 2 – Access WEB01 from RW01

📍 On RW01

Show:

hostname


👉 Proves you're on rw01.

Then browse to web01.

If ModSecurity blocks IP-based browsing:

You may need to:

Configure Apache ServerName

Allow IP in URL

Or modify host header settings

📸 Screenshot must show:

rw01 hostname

Browser accessing web01

## Deliverable 3 – Execute PHP Webshell

📍 On WEB01

You use the webshell to execute:

ifconfig

hostname

whoami

Example:

/sbin/ifconfig
/bin/hostname
/usr/bin/whoami


⚠ Sometimes full paths are required.

This proves Remote Code Execution (RCE) is working.

📸 Screenshot should show:

Command entered

Output returned

Proof of remote execution

## Deliverable 4 – Run Suspicious Command

You attempt to run a malicious-style command inside the webshell.

ModSecurity should block it.

Instead of executing:

You will see an error.

Possibly HTTP 403.

This means Layer 7 firewall detected attack pattern.

## Deliverable 5 – Check Apache Logs

📍 On WEB01

Search:

sudo cat /var/log/httpd/error_log


Look for:

ModSecurity warnings

Rule ID

Attack type

Severity

📸 Screenshot must show:

Matching log entry

Associated rule ID

## Deliverable 6 – Find Alert in Wazuh

📍 On Wazuh Dashboard

You should see:

Two types of events:

1️⃣ 404 events from Apache
2️⃣ ModSecurity alerts

The ModSecurity alert will show:

Rule ID

Severity

Description

Source IP

URI

📸 Screenshot must show:

ModSecurity alert

Not just 404 logs