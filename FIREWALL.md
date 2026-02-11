Pre-Requisites (VERY IMPORTANT)

Before touching firewall rules, verify connectivity:

rw01 can ping and browse web01

wks01 can browse web01

wks01 can browse wazuh

web01 can ping wazuh

Why this matters:

If connectivity is already broken before firewall configuration, troubleshooting becomes confusing. Always confirm baseline connectivity first.

## FW01 – Zone-Based Firewall Configuration
## Task 1 – Create Firewall Zones and Link Interfaces
Commands
``set firewall zone WAN``
``set firewall zone DMZ``
``set firewall zone LAN``

``set firewall zone WAN member interface eth0``
``set firewall zone DMZ member interface eth1``
``set firewall zone LAN member interface eth2``

``commit``
``save``

What This Does

Creates three security zones:

WAN

DMZ

LAN

Assigns interfaces:

eth0 → WAN

eth1 → DMZ

eth2 → LAN

commit → applies configuration

save → makes it persistent

## VyOS zones allow you to define policies between security areas instead of interface-to-interface rules.

## Task 2 – Default Drop + Logging (WAN ↔ DMZ)
Step 1 – Create Firewall Policies
``set firewall ipv4 name WAN-to-DMZ default-action drop``
``set firewall ipv4 name DMZ-to-WAN default-action drop``

``set firewall ipv4 name WAN-to-DMZ default-log``
``set firewall ipv4 name DMZ-to-WAN default-log``

What This Does

Drops ALL traffic by default

Logs dropped packets

This is a secure baseline.

Assign Firewalls to Zones
``set firewall zone WAN from DMZ firewall name DMZ-to-WAN``
``set firewall zone DMZ from WAN firewall name WAN-to-DMZ``

``commit``
``save``


Now:

Traffic from WAN → DMZ uses WAN-to-DMZ

Traffic from DMZ → WAN uses DMZ-to-WAN

Test

Attempt to browse web01 from rw01.

It should FAIL.

Check rule hits:

show firewall ipv4 name WAN-to-DMZ

## Allow HTTP from WAN to DMZ (Web Server)
``set firewall ipv4 name WAN-to-DMZ rule 10 action accept``
``set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3``
``set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp``
``set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80``

What This Does

Allows:

TCP

Destination 172.16.50.3 (web01)

Port 80 (HTTP)

Only HTTP is allowed — nothing else.

## Allow Return Traffic (DMZ → WAN)
``set firewall ipv4 name DMZ-to-WAN rule 1 action accept``
``set firewall ipv4 name DMZ-to-WAN rule 1 state established enable``

Why This Is Critical

Without this rule:

Clients could send HTTP request

But response traffic would be blocked

state established allows response packets.

This is stateful firewall behavior.

## LAN ↔ DMZ Rules
Default Drop + Logging
``set firewall ipv4 name LAN-to-DMZ default-action drop``
``set firewall ipv4 name DMZ-to-LAN default-action drop``

``set firewall ipv4 name LAN-to-DMZ default-log``
``set firewall ipv4 name DMZ-to-LAN default-log``

Assign to Zones
``set firewall zone LAN from DMZ firewall name DMZ-to-LAN``
``set firewall zone DMZ from LAN firewall name LAN-to-DMZ``

## Allow Wazuh Agent Communication
``set firewall ipv4 name DMZ-to-LAN rule 10 description "Wazuh Agent communication with wazuh server"``
``set firewall ipv4 name DMZ-to-LAN rule 10 action accept``
``set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10``
``set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp``
``set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515``


Allows:

Agents → Wazuh server

Ports 1514–1515

Allow Return Traffic
``set firewall ipv4 name LAN-to-DMZ rule 1 action accept``
``set firewall ipv4 name LAN-to-DMZ rule 1 state established``

🌎 LAN ↔ WAN Configuration
Assign Firewalls
``set firewall zone WAN from LAN firewall name LAN-to-WAN``
``set firewall zone LAN from WAN firewall name WAN-to-LAN``

Default Drop + Logging
``set firewall ipv4 name LAN-to-WAN default-action drop``
``set firewall ipv4 name WAN-to-LAN default-action drop``

``set firewall ipv4 name LAN-to-WAN default-log``
``set firewall ipv4 name WAN-to-LAN default-log``

Allow Outbound + Return
``set firewall ipv4 name LAN-to-WAN rule 1 action accept``
``set firewall ipv4 name WAN-to-LAN rule 1 action accept``
``set firewall ipv4 name WAN-to-LAN rule 1 state established``


LAN can initiate.
WAN can only respond.

## Additional LAN → DMZ Rules
Allow HTTP
``set firewall ipv4 name LAN-to-DMZ rule 20 description "LAN to access web"``
``set firewall ipv4 name LAN-to-DMZ rule 20 action accept``
``set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.3``
``set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp``
``set firewall ipv4 name LAN-to-DMZ rule 20 destination port 80``

Allow SSH
``set firewall ipv4 name LAN-to-DMZ rule 30 description "LAN to access ssh"``
``set firewall ipv4 name LAN-to-DMZ rule 30 action accept``
``set firewall ipv4 name LAN-to-DMZ rule 30 destination address 172.16.50.3``
``set firewall ipv4 name LAN-to-DMZ rule 30 protocol tcp``
``set firewall ipv4 name LAN-to-DMZ rule 30 destination port 22``

## Export Configuration to Local Machine
``ssh -t hamed@172.16.150.3 "show configuration commands" > vyos-output.txt``


This:

SSHs into VyOS

Runs show configuration commands

Saves output locally

Very useful for backups and GitHub documentation.

## FW02 – LAN ↔ MGMT Firewall
Create Zones
``set firewall zone LAN``
``set firewall zone MGMT``

``set firewall zone LAN member interface eth0``
``set firewall zone MGMT member interface eth1``

Default Drop + Logging
``set firewall ipv4 name LAN-to-MGMT default-action drop``
``set firewall ipv4 name MGMT-to-LAN default-action drop``

``set firewall ipv4 name LAN-to-MGMT default-log``
``set firewall ipv4 name MGMT-to-LAN default-log``

Allow LAN → Wazuh Ports
``set firewall ipv4 name LAN-to-MGMT rule 10 action accept``
``set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp``
``set firewall ipv4 name LAN-to-MGMT rule 10 source address 172.16.150.0/24``
``set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10``
``set firewall ipv4 name LAN-to-MGMT rule 10 destination port '1514,1515'``

Allow SSH
``set firewall ipv4 name LAN-to-MGMT rule 30 action accept``
``set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp``
``set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10``
``set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10``
``set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22``

Allow HTTPS
``set firewall ipv4 name LAN-to-MGMT rule 20 action accept``
``set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp``
``set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10``
``set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10``
``set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443``

Allow Return Traffic (MGMT → LAN)
``set firewall ipv4 name MGMT-to-LAN rule 1 action accept``
``set firewall ipv4 name MGMT-to-LAN rule 1 state established``
``set firewall ipv4 name MGMT-to-LAN rule 1 state related``


This allows replies only.

## Security Concepts Demonstrated

This lab demonstrates:

Zone-based firewall design

Default deny security model

Logging dropped traffic

Stateful inspection

Least privilege access

Segmentation between WAN, LAN, DMZ, MGMT

🏁 Final Result

You now have:

Proper network segmentation

Controlled access between zones

Logging for violations

Explicit allowed services only

Enterprise-style firewall structure