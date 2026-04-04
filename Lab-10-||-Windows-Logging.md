<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 10 – Windows Logging</h1>
<h2>Overview</h2>
<p>This lab covers the steps required to:</p>
<ol>
<li>Configure the firewall and DHCP server to allow <code>WKS01</code> to join the <code>hamed.local</code> domain</li>
<li>Install and register the Wazuh agent on a Windows workstation</li>
<li>Create a Wazuh agent group for Windows machines</li>
</ol>
<hr>
<h2>1. Firewall Changes – VyOS (FW02-MGMT)</h2>
<p>To allow <code>WKS01</code> to join the Active Directory domain, a large number of TCP and UDP ports must be opened between the LAN and MGMT zones on the MGMT firewall.</p>
<p>Instead of writing individual rules for each port, VyOS <strong>port-groups</strong> were used to keep the configuration clean and manageable.</p>
<h3>Create Port-Groups</h3>
<p><strong>TCP Port-Group (AD-TCP):</strong></p>
<pre><code class="language-bash">set firewall group port-group AD-TCP port '53'
set firewall group port-group AD-TCP port '88'
set firewall group port-group AD-TCP port '135'
set firewall group port-group AD-TCP port '139'
set firewall group port-group AD-TCP port '389'
set firewall group port-group AD-TCP port '445'
set firewall group port-group AD-TCP port '464'
set firewall group port-group AD-TCP port '636'
set firewall group port-group AD-TCP port '3268'
set firewall group port-group AD-TCP port '49152-65535'
</code></pre>
<p><strong>UDP Port-Group (AD-UDP):</strong></p>
<pre><code class="language-bash">set firewall group port-group AD-UDP port '53'
set firewall group port-group AD-UDP port '88'
set firewall group port-group AD-UDP port '123'
set firewall group port-group AD-UDP port '137'
set firewall group port-group AD-UDP port '389'
</code></pre>
<h3>Apply Firewall Rules</h3>
<blockquote>
<p><strong>Note:</strong> This VyOS instance uses version 1.4+ syntax. The legacy <code>firewall name</code> command was replaced with <code>firewall ipv4 name</code>.</p>
</blockquote>
<pre><code class="language-bash">set firewall ipv4 name LAN-to-MGMT rule 2 action accept
set firewall ipv4 name LAN-to-MGMT rule 2 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 2 destination group port-group AD-TCP

set firewall ipv4 name LAN-to-MGMT rule 3 action accept
set firewall ipv4 name LAN-to-MGMT rule 3 protocol udp
set firewall ipv4 name LAN-to-MGMT rule 3 destination group port-group AD-UDP
</code></pre>
<p>Then commit and save:</p>
<pre><code class="language-bash">commit
save
</code></pre>
<hr>
<h2>2. DHCP Server Changes – DNS Update</h2>
<p>The DHCP server config at <code>/etc/dhcp/dhcpd.conf</code> was updated to point DNS to the domain controller at <code>172.16.200.11</code>.</p>
<h3><code>/etc/dhcp/dhcpd.conf</code></h3>
<p><img src="https://claude.ai/chat/image1.png" alt="DHCP config showing DNS set to 172.16.200.11"></p>
<p>Key settings in the config:</p>
<ul>
<li><strong>Subnet:</strong> <code>172.16.150.0/24</code> on interface <code>ens18</code></li>
<li><strong>DHCP Range:</strong> <code>172.16.150.100 – 172.16.150.150</code></li>
<li><strong>Default Gateway:</strong> <code>172.16.150.2</code></li>
<li><strong>DNS Server:</strong> <code>172.16.200.11</code> ← Updated to point to the AD domain controller</li>
</ul>
<p>After editing, the DHCP service was restarted:</p>
<pre><code class="language-bash">sudo systemctl restart isc-dhcp-server
</code></pre>
<h3>Verification on WKS01 (Windows)</h3>
<p>Running <code>ipconfig /all</code> on <code>WKS01</code> confirmed it received the correct DNS server via DHCP:</p>
<p><img src="https://claude.ai/chat/image2.png" alt="ipconfig output showing DNS server 172.16.200.11"></p>
<p>Key confirmed values:</p>
<ul>
<li><strong>IP Address:</strong> <code>172.16.150.100</code> (from DHCP)</li>
<li><strong>Default Gateway:</strong> <code>172.16.150.2</code></li>
<li><strong>DNS Server:</strong> <code>172.16.200.11</code> ✅</li>
</ul>
<hr>
<h2>3. Wazuh – Create Windows Agent Group</h2>
<p>On the Wazuh manager (<code>WAZUH01-Hamed</code>), a new agent group called <strong>Windows</strong> was created to group Windows workstation agents together.</p>
<h3>Issue Encountered</h3>
<p>The binary <code>agent_group</code> (singular) does not exist. The correct binary is <code>agent_groups</code> (plural):</p>
<pre><code class="language-bash"># Wrong - does not exist
/var/ossec/bin/agent_group -a -g Windows

# Correct
/var/ossec/bin/agent_groups -a -g Windows
</code></pre>
<h3>Creating the Group</h3>
<p><img src="https://claude.ai/chat/image3.png" alt="Terminal showing Wazuh agent group creation"></p>
<pre><code class="language-bash">/var/ossec/bin/agent_groups -a -g Windows
# Prompted: Do you want to create the group 'Windows'? [y/N]: y
# Group 'Windows' created.
</code></pre>
<hr>
<h2>4. Wazuh Agent – Windows Installation</h2>
<p>The Wazuh agent was installed on <code>WKS01</code> using PowerShell. The installer was downloaded directly from the Wazuh package repository and installed silently with the manager and group pre-configured:</p>
<pre><code class="language-powershell">Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi `
  -OutFile $env:tmp\wazuh-agent-4.3.11.msi

msiexec.exe /i $env:tmp\wazuh-agent-4.3.11.msi /q `
  WAZUH_MANAGER='172.16.200.10' `
  WAZUH_REGISTRATION_SERVER='172.16.200.10' `
  WAZUH_AGENT_GROUP='Windows'
</code></pre>
<p>After installation, start the Wazuh service:</p>
<pre><code class="language-powershell">NET START WazuhSvc
</code></pre>
<hr>
<h2>Summary of Changes</h2>

Component | Change Made
-- | --
VyOS Firewall (FW02-MGMT) | Created AD-TCP and AD-UDP port-groups; added rules to LAN-to-MGMT
DHCP Server | Updated dhcpd.conf to set DNS to 172.16.200.11 (AD DC)
Wazuh Manager | Created Windows agent group using agent_groups binary
WKS01 (Windows) | Installed Wazuh agent 4.3.11, registered to manager 172.16.200.10

</body></html><!--EndFragment-->
</body>
</html>