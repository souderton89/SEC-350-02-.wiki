Lab 03 – Segmentation (Simple Guide)
Goal

https://app.diagrams.net/#G1OggBadDAhAg22VLc18fqspQhbc3P3gkq#%7B%22pageId%22%3A%22HGdGVCfENq-A5st4Z69z%22%7D 

<img width="1133" height="795" alt="image" src="https://github.com/user-attachments/assets/dfd25442-be13-4c78-a8f8-437c74ddcd06" />


Add MGMT network

Add FW02 (MGMT firewall)

Use RIP (no double NAT)

Bring Wazuh (Ubuntu) online on MGMT

## 1 FW01 – Enable RIP (LAN ↔ DMZ)

On FW01:

set protocols rip interface eth2
# Advertise DMZ network
set protocols rip network 172.16.50.0/29
commit
save

## 2 FW02 – MGMT Firewall Setup
Set hostname
set system host-name FW02-MGMT-XXXXX

LAN Interface (toward FW01)
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth0 description SEC350-LAN

MGMT Interface
set interfaces ethernet eth1 address 172.16.200.2/28
set interfaces ethernet eth1 description SEC350-MGMT

Default Route (to FW01)
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

NAT (MGMT → WAN via FW01)
set nat source rule 30 description 'NAT FROM MGMT TO WAN'
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade

DNS Forwarding (MGMT clients)
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.150.3'
set service dns forwarding system

RIP on FW02 (Advertise MGMT)
set protocols rip interface eth0
# Advertise MGMT network
set protocols rip network '172.16.200.0/28'

Enable SSH
set service ssh port 22

Commit FW02
commit
save

## 3 Ubuntu (Wazuh) – Static Network Config

Edit:

sudo nano /etc/netplan/50-cloud-init.yaml


Paste:

network:
  version: 2
  renderer: networkd
  ethernets:
    ens18:
      dhcp4: false
      addresses:
        - 172.16.200.10/28
      routes:
        - to: default
          via: 172.16.200.2
      nameservers:
        addresses:
          - 172.16.200.2


Apply:

sudo netplan apply

## 4 Validate

From Wazuh (Ubuntu):

ping google.com
curl http://<your-web-server>


From MGMT / LAN clients:

SSH to Wazuh

Traceroute to champlain.edu

Ping between LAN ↔ MGMT ↔ DMZ

## 5 Final Cleanup

Shut down log01

Remove old syslog forwarding:

FW01: delete syslog host 172.16.50.5

web01: remove rsyslog drop-in from /etc/rsyslog.d

## 6 Deliverables

Screenshots of connectivity

Ping web01 → wazuh

Export firewall configs:

show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack"

<img width="1340" height="53" alt="image" src="https://github.com/user-attachments/assets/7892f74c-1007-4770-a3aa-faa2fc90e36c" />


<img width="759" height="84" alt="image" src="https://github.com/user-attachments/assets/16d08615-5beb-401e-a603-3e8c58a3530f" />




Upload configs + updated network diagram to GitHub

If you want next:

Ultra-short checklist

Command-only version

Diagram explanation (hop-by-hop traceroute)