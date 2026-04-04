<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Lab 9.1 – Ad Hoc VPN with SSH</h1>
<h2>Overview</h2>
<p>This lab demonstrates how to use <strong>SSH local port forwarding</strong> to create an ad hoc VPN tunnel — allowing a Windows workstation to reach an internal RDP server that would otherwise be inaccessible, by tunneling traffic through a jump host.</p>
<h3>Network Context</h3>

Host | Role | Address
-- | -- | --
Windows workstation | Client (your machine) | Local
JUMP01-Hamed | Linux jump host | 10.0.17.119
172.16.200.11 | Internal RDP target (MGMT02) | 172.16.200.11:3389


<p>When prompted, enter the passphrase for the key:</p>
<p><img src="https://claude.ai/chat/lab91_image1.png" alt="SSH tunnel command in PowerShell prompting for key passphrase"></p>
<blockquote>
<p><strong>Leave this PowerShell window open.</strong> Closing it will tear down the tunnel.</p>
</blockquote>
<hr>
<h2>Step 2 – Verify Traffic is Flowing (on JUMP01)</h2>
<p>On the jump host, use <code>tcpdump</code> to confirm that RDP traffic (<code>port 3389</code>) is being forwarded through the tunnel to the target machine:</p>
<pre><code class="language-bash">sudo tcpdump -i any host 172.16.200.11 and port 3389
</code></pre>
<p><img src="https://claude.ai/chat/lab91_image2.png" alt="tcpdump output on JUMP01 showing RDP traffic between JUMP01 and 172.16.200.11"></p>
<p>The output confirms active TCP traffic between <code>JUMP01-Hamed</code> and <code>172.16.200.11</code> on the <code>ms-wbt-server</code> (RDP) port — the tunnel is working correctly.</p>
<hr>
<h2>Step 3 – Connect via RDP Through the Tunnel</h2>
<p>With the tunnel active, open <strong>Remote Desktop Connection</strong> on your local machine and connect to:</p>
<pre><code>127.0.0.1:3390
</code></pre>
<p>This sends the RDP session to your local port <code>3390</code>, which is forwarded through the SSH tunnel to <code>172.16.200.11:3389</code>.</p>
<p><img src="https://claude.ai/chat/lab91_image3.png" alt="RDP session connected to 127.0.0.1:3390 showing PowerShell on MGMT02-Hamed"></p>
<p>Running <code>hostname</code> in the RDP session confirms you are connected to <strong>MGMT02-Hamed</strong> — the internal machine that was previously unreachable directly.</p>
<hr>
<h2>Summary</h2>
<p>SSH local port forwarding provides a quick, lightweight way to tunnel traffic to internal resources without needing a full VPN setup. The key steps are:</p>
<ol>
<li><strong>Open the tunnel</strong> with <code>ssh -N -L &lt;local_port&gt;:&lt;target_host&gt;:&lt;target_port&gt; &lt;user&gt;@&lt;jump_host&gt;</code></li>
<li><strong>Verify</strong> traffic is flowing using <code>tcpdump</code> on the jump host</li>
<li><strong>Connect</strong> your RDP client to <code>127.0.0.1:&lt;local_port&gt;</code></li>
</ol>
<p>This technique works for any TCP-based service (RDP, HTTP, databases, etc.) — not just RDP.</p></body></html><!--EndFragment-->
</body>
</html>