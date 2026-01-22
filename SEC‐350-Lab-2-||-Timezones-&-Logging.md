## SEC350 Lab 2 – Timezones & Centralized Logging (Complete Guide)
Purpose of This Lab
This lab walks through configuring accurate timestamps and centralized logging using rsyslog. You will ensure logs across multiple systems use consistent timestamps, forward logs to a central log server, and verify authentication logs are properly collected for security monitoring.

## Draiw.io
https://app.diagrams.net/#G1OggBadDAhAg22VLc18fqspQhbc3P3gkq#%7B%22pageId%22%3A%22HGdGVCfENq-A5st4Z69z%22%7D 

Systems Involved
RW01 – Router / gateway system
LOG01-Hamed – Centralized log server
WEB01-Hamed – Web server sending logs
VyOS – Router providing NAT, DNS, and syslog forwarding
Why High-Precision Timestamps Matter
Accurate timestamps are critical in security investigations. Without consistent timestamps, correlating events across systems becomes unreliable. By default, rsyslog may not use high-precision timestamps, which can lead to confusion during incident analysis.
## Step 1 – Modify rsyslog Configuration (RW01)
We comment out a specific line in the main rsyslog.conf file to enable high-precision timestamps.

This step ensures rsyslog does not override timestamp precision defaults.

After making the change, restart rsyslog:

systemctl restart rsyslog

Restarting the service reloads the configuration so changes take effect.
## Step 2 – Repeat rsyslog Configuration (LOG01 & WEB01)
The same rsyslog configuration change must be applied to LOG01 and WEB01. This ensures all systems generate logs with consistent timestamp formats.

After editing the configuration file, restart rsyslog on each system:

systemctl restart rsyslog
## Step 3 – Configure NAT on VyOS
NAT is required so internal systems can communicate externally.

Commands explained:
set nat source rule 20 description "NAT FROM LAN TO WAN" – describes the rule
set nat source rule 20 outbound-interface name eth0 – defines the WAN interface
set nat source rule 20 source address 172.16.150.0/29 – internal subnet
set nat source rule 20 translation address masquerade – hides internal IPs behind the router

commit – applies configuration
save – saves configuration permanently
## Step 4 – Configure DNS Forwarding on VyOS
DNS forwarding allows internal hosts to resolve domain names.

set service dns forwarding listen-address 172.16.50.2 – VyOS listens on this IP
set service dns forwarding allow-from 172.16.50.0/29 – allows client subnet
set service dns forwarding system – uses system resolvers

commit
save
## Step 5 – Prepare LOG01 for Remote Logging
Navigate to the rsyslog configuration directory:

cd /etc/rsyslog.d

Download the SEC350 rsyslog configuration file:

``sudo apt install wget tree -y``
sudo wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf

View the file to confirm contents:

cat 03-sec350.conf

Restart rsyslog so the new configuration loads:

systemctl restart rsyslog
## Step 6 – Test Logging from WEB01
Send a test log message from WEB01:

logger -t I am testing rsyslog from web01

The logger command manually generates a syslog message with a custom tag.
## Step 7 – Verify Logs on LOG01
List received logs:

ls -lR --color /var/log/remote-syslog/

Check the WEB01 directory:

ls /var/log/remote-syslog/WEB01-Hamed

You should see a file named:
2026.01.21.I.log

View the contents:

cat /var/log/remote-syslog/WEB01-Hamed/2026.01.21.I.log
Step 8 – Configure WEB01 to Send authpriv Logs
authpriv includes authentication and authorization logs such as SSH and sudo.

Configuration meaning:
authpriv – authentication logs
* – all severities
@172.16.50.5 – send via UDP to LOG01

After configuration, attempt an SSH login with an incorrect password. The failed login should appear on LOG01.
Step 9 – Configure VyOS Remote Syslog
Set VyOS user password:

set system login user vyos authentication plaintext-password "PASSWORD"

Configure syslog forwarding:

set system syslog remote 172.16.50.5 facility authpriv level info

commit
save

This sends VyOS authentication logs to the centralized log server.
Final Outcome
At the end of this lab, all systems forward authentication logs to LOG01, timestamps are consistent, and centralized monitoring is operational. This configuration supports forensic analysis, intrusion detection, and SOC workflows.
