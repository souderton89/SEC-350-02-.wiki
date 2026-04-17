<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Wazuh Installation &amp; Firewall Configuration Guide</h1>
<h2>Wazuh Installation</h2>
<h3>Single Node Install</h3>
<p>Run the following command on your Wazuh server:</p>
<pre><code class="language-bash">curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh &amp;&amp; sudo bash ./wazuh-install.sh -a -i
</code></pre>
<blockquote>
<p><strong>Note:</strong> The <code>-i</code> flag ignores minimum requirements of 2 CPU and 4 GB RAM.</p>
</blockquote>
<blockquote>
<p>⚠️ <strong>Important:</strong> Take note of your admin password at the end of installation and store it in a password manager. It is read only and will require modifications to the configuration later to change it.</p>
</blockquote>
<p>At the end of installation you should see:</p>
<pre><code>You can access the web interface https://&lt;wazuh-dashboard-ip&gt;
User: admin
</code></pre>
<hr>
<h3>Creating Agent Groups</h3>
<p>Create a Linux agent group:</p>
<pre><code class="language-bash">sudo /var/ossec/bin/agent_groups -a -g Linux
</code></pre>
<p>When prompted <code>Do you want to create the group 'Linux'? [y/N]</code> enter <code>y</code>.</p>
<hr>
<h2>Firewall Configuration (VyOS)</h2>
<h3>DMZ-to-LAN Firewall Rules</h3>

Rule | Action | Protocol | Conditions
-- | -- | -- | --
1 | accept | all | ct state established accept
10 | accept | tcp | daddr 172.16.200.10 dport 1415-1515 saddr 172.16.50.3
20 | accept | tcp | daddr 172.16.200.10 dport 1415-1515 saddr 172.16.50.4
default | drop | all |  


<hr>
<h2>Locking Down Firewall Rule to Specific Subnet</h2>
<p>To restrict Rule 20 in LAN-to-MGMT to only allow traffic from <code>172.16.50.0/29</code>:</p>
<pre><code class="language-bash">configure
set firewall name LAN-to-MGMT rule 20 source address '172.16.50.0/29'
commit
save
exit
</code></pre>
<hr>
<h2>Troubleshooting: Wazuh Agent Connectivity</h2>
<h3>Symptoms</h3>
<ul>
<li>Agents at 172.16.50.3 / 172.16.50.4 sending SYN packets to 172.16.200.10:1515</li>
<li>No SYN-ACK returned</li>
<li>tcpdump on MGMT showing no incoming traffic</li>
</ul>
<h3>Root Cause</h3>
<p>LAN-to-MGMT Rule 10 only allowed source <code>172.16.150.100</code>. Agents in <code>172.16.50.0/29</code> were being dropped by the default rule.</p>
<h3>Fix</h3>
<p>Added Rule 20 to allow <code>172.16.50.0/29</code> to reach Wazuh manager on ports 1415-1515, locked down to the specific subnet.</p>
<hr>
<h2>RIP Configuration</h2>
<h3>EDGE01</h3>
<pre><code>set protocols rip network '172.16.50.0/29'
</code></pre>
<h3>MGMT</h3>
<pre><code>set protocols rip network '172.16.200.0/28'
</code></pre>
<blockquote>
<p>EDGE01 routing table shows <code>172.16.200.0/28</code> via <code>172.16.150.3</code> (eth2) confirming RIP routes are being exchanged correctly.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>