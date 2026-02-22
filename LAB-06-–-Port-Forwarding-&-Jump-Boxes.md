## Lab 06 – Port Forwarding & Jump Boxes

This guide walks through:

Removing static routes

Configuring NAT port forwarding

Deploying a Jump Box in the DMZ

Creating SSH key-based authentication

Forwarding SSH from WAN to Jump

Adjusting firewall rules properly

## Removing the Static Route on rw01

rw01 should NOT directly know how to reach the DMZ network.
Instead, access should happen through NAT on the firewall.

Check existing routes
ip route

If you see a route to 172.16.50.0/29, remove it.

Remove the static route
sudo ip route del 172.16.50.0/29
Verify removal
ip route

The DMZ network should no longer appear.

## Port Forwarding HTTP (WAN → web01)

We will forward traffic hitting fw01’s WAN interface (eth0) on port 80 to web01 (172.16.50.3).

Enter configuration mode on fw01:

configure
Create NAT Destination Rule
set nat destination rule 10 description "HTTP -> web01"
set nat destination rule 10 inbound-interface name eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 destination port 80
set nat destination rule 10 translation address 172.16.50.3
set nat destination rule 10 translation port 80
Commit and Save
commit
save
exit
What This Does

Traffic arrives on eth0

If TCP and port 80

It gets rewritten to 172.16.50.3

Port remains 80

Web server responds normally

You can test from rw01:

curl http://<fw01-eth0-ip>
## Creating the Jump Box

The jump server lives in the DMZ and will be the only externally exposed SSH host.

Set Static IP with Netplan

Edit:

sudo nano /etc/netplan/01-netcfg.yaml

Example configuration:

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
Set Hostname
sudo hostnamectl set-hostname jump-yourname

Verify:

hostname
## Create Administrative User on Jump

Create your named sudo user:

sudo adduser yourname
sudo usermod -aG sudo yourname
## Generate Dedicated SSH Key on rw01

The key must:

Not use default name

Include comment

Include passphrase

Run on rw01:

ssh-keygen -t rsa -b 4096 -f ~/.ssh/jump_access_key -C "Key for SSH access to jump"

When prompted, enter a passphrase.

This creates:

jump_access_key (private)

jump_access_key.pub (public)

## Create Passwordless User on Jump

On jump:

sudo useradd -m -s /bin/bash yourname-jump

Create SSH directory:

sudo mkdir /home/yourname-jump/.ssh
sudo chmod 700 /home/yourname-jump/.ssh
## Copy Public Key to Jump

From rw01:

scp ~/.ssh/jump_access_key.pub yourname-jump@jump:/tmp/

On jump:

sudo mv /tmp/jump_access_key.pub /home/yourname-jump/.ssh/authorized_keys
sudo chmod 600 /home/yourname-jump/.ssh/authorized_keys
sudo chown -R yourname-jump:yourname-jump /home/yourname-jump/.ssh
## Port Forward SSH (TCP/22 → Jump)

On fw01:

configure
set nat destination rule 20 description "SSH -> Jump"
set nat destination rule 20 inbound-interface name eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 destination port 22
set nat destination rule 20 translation address 172.16.50.4
set nat destination rule 20 translation port 22
## Allow WAN to DMZ SSH
set firewall ipv4 name WAN-to-DMZ rule 20 action accept
set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22

Commit:

commit
save
exit
## Adjust LAN-to-DMZ SSH Access

Allow mgmt01 to SSH into any DMZ host:

configure
set firewall ipv4 name LAN-to-DMZ rule 40 description "LAN ssh to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 40 action accept
set firewall ipv4 name LAN-to-DMZ rule 40 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 40 destination address 172.16.50.0/29
set firewall ipv4 name LAN-to-DMZ rule 40 destination port 22

Commit:

commit
save
exit
## Test SSH Through Firewall

From rw01:

ssh -i ~/.ssh/jump_access_key yourname-jump@<fw01-eth0-ip>

You should:

Be prompted for key passphrase

Not be prompted for password

Successfully log in

If you get:

“REMOTE HOST IDENTIFICATION HAS CHANGED”

Fix it:

rm ~/.ssh/known_hosts
## Restrict fw01 SSH to LAN Interface Only

On fw01:

set service ssh listen-address 172.16.150.2

This prevents SSH from listening on WAN.

Commit:

commit
save
## Wazuh Agent Installation on Jump

Download on mgmt01:

wget <wazuh-agent-package>

Copy to jump:

scp wazuh-agent.deb yourname@jump:/tmp/

On jump:

sudo dpkg -i /tmp/wazuh-agent.deb
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent


<img width="1144" height="700" alt="image" src="https://github.com/user-attachments/assets/cd7594c2-347b-4676-a498-d07c6f8fdba1" />
