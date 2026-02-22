✅ LAB 06 – Port Forwarding & Jump Boxes

Beginner-Friendly + Technically Accurate Guide

## Part 1 – Removing the Static Route on rw01
🔎 What the Lab Is Testing

The lab states that rw01 knows too much about the internal DMZ network 

Copy of Lab 06 __ Port Forwardi…

That means:

rw01 should NOT have a direct static route to the DMZ.

Instead, traffic should go through NAT on fw01.

🔧 What You Did (Correct Concept)

You removed the static route from rw01.

To verify:

ip route
What This Command Does

Shows current routing table

Confirms DMZ network route is gone

If you still saw something like:

172.16.50.0/29 via ...

That means the route still exists.

## Part 2 – Port Forwarding HTTP (TCP/80 → web01)
🔎 What the Lab Wants 

Copy of Lab 06 __ Port Forwardi…

Forward traffic hitting:

fw01 WAN interface (eth0)

Destination port 80

To:

web01 (172.16.50.3)

Port 80

VyOS NAT Destination Rule

You configured:

set nat destination rule 10 description "HTTP—---->DMZ"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp 
set nat destination rule 10 translation port 80
🔍 What Each Line Means

set nat destination rule 10 description
→ Label for organization.

inbound-interface name eth0
→ Traffic must arrive on WAN.

translation address 172.16.50.3
→ Send traffic to web01.

destination port 80
→ Match incoming port 80 traffic.

protocol tcp
→ Only match TCP.

translation port 80
→ Keep same port internally.

🔥 What This Accomplishes

When someone runs:

curl http://<fw01-eth0-ip>

It is silently redirected to web01.

This satisfies Deliverable 2 

Copy of Lab 06 __ Port Forwardi…

## Part 3 – Creating the Jump Box

Lab Requirements 

Copy of Lab 06 __ Port Forwardi…

:

IP: 172.16.50.4/29

Network: DMZ

Hostname: jump-yourname

Named sudo user

Can curl web01

Netplan Configuration (Example)
sudo nano /etc/netplan/01-netcfg.yaml

Example:

network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.50.4/29
      gateway4: 172.16.50.1
      nameservers:
        addresses:
          - 8.8.8.8

Apply:

sudo netplan apply
## Part 4 – Dedicated SSH Key on rw01

Lab specifically says 

Copy of Lab 06 __ Port Forwardi…

:

Must NOT use default key name

Must include comment

Must include passphrase

Correct Key Creation
ssh-keygen -t rsa -b 4096 -f ~/.ssh/jump_access_key -C "Key for SSH access to jump"

You must enter a passphrase.

This creates:

jump_access_key

jump_access_key.pub

## Part 5 – Creating Passwordless User on jump

Lab wants 

Copy of Lab 06 __ Port Forwardi…

:

User: yourname-jump

NO password login

Login via SSH key only

On jump

Create user:

sudo useradd -m -s /bin/bash yourname-jump

Create SSH directory:

sudo mkdir /home/yourname-jump/.ssh
sudo chmod 700 /home/yourname-jump/.ssh
Copy Public Key From rw01

Best method:

ssh-copy-id -i ~/.ssh/jump_access_key.pub yourname-jump@jump

OR manual:

scp ~/.ssh/jump_access_key.pub yourname-jump@jump:/tmp/

Then on jump:

sudo mv /tmp/jump_access_key.pub /home/yourname-jump/.ssh/authorized_keys
sudo chmod 600 /home/yourname-jump/.ssh/authorized_keys
sudo chown -R yourname-jump:yourname-jump /home/yourname-jump/.ssh
## Part 6 – Port Forward TCP/22 → Jump

Lab Requirement 

Copy of Lab 06 __ Port Forwardi…

:

Forward SSH from WAN to jump.

VyOS NAT Rule
set nat destination rule 20 description "RW01—---->Jumper"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp 
set nat destination rule 20 translation port 22
Firewall Rule
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22
## Part 7 – SSH From rw01

Important:

ssh -i ~/.ssh/jump_access_key yourname-jump@<fw01-eth0-ip>

It should:

Prompt for key passphrase

NOT prompt for password

Log you in

This satisfies Deliverable 4 

Copy of Lab 06 __ Port Forwardi…

## Part 8 – LAN to DMZ SSH Rule

Lab Requirement 

Copy of Lab 06 __ Port Forwardi…

:

mgmt01 must SSH into any DMZ host.

You added:

set firewall ipv4 name LAN-to-DMZ rule 40 description "LAN—--ssh-->DMZ"
set firewall ipv4 name LAN-to-DMZ rule 40 action accept
set firewall ipv4 name LAN-to-DMZ rule 40 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 40 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 40 destination port 22

This is correct.

🔎 Where Your GitHub Guide Needs Improvement

From your GitHub version 

GITHUB SEC350 Lab 06 __ Port Fo…

:

Problems:

Commands are dumped without explanation.

No clear separation between:

NAT

Firewall

SSH

User creation

Missing explanation of WHY.

Missing SSH key creation section.

No clear flow for Deliverables.

🔥 What You Did Correctly

NAT syntax is correct.

Firewall rules mostly correct.

SSH permissions mostly correct.

Structure is salvageable.

🚨 Biggest Risk in Your Guide

This line:

sudo cp /home/jumper/SEC-350-02-/RW01-jumper/debian /home/sys265/.ssh/authorized_keys

This is dangerous because:

It overwrites authorized_keys.

It assumes file path.

It is not explained.

It is not dynamic.

Your professor likely wants you to understand public key flow — not copy random repo files.