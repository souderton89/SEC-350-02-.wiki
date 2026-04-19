<html>
<body>
<!--StartFragment--><html><head></head><body><h1>VyOS – Block ICMP on WAN Interface (eth0)</h1>
<h2>Problem</h2>
<p>The WAN interface (<code>eth0</code>) responds to ICMP (ping) requests from the internet.<br>
Goal: silently drop all ICMP traffic arriving on <code>eth0</code> without modifying the existing zone-based firewall.</p>
<hr>
<h2>Solution – Input Filter Rule</h2>
<p>Since no LOCAL zone is defined, the cleanest fix is a single <strong>input filter rule</strong> applied directly to the router's input chain, scoped to <code>eth0</code>.</p>
<pre><code class="language-bash">conf

set firewall ipv4 input filter rule 10 action 'drop'
set firewall ipv4 input filter rule 10 protocol 'icmp'
set firewall ipv4 input filter rule 10 inbound-interface name 'eth0'
set firewall ipv4 input filter rule 10 description 'Block ICMP on WAN'

commit
save
</code></pre>
<hr>
<h2>Why This Works</h2>

Method | Requires LOCAL zone? | Touches existing rules?
-- | -- | --
firewall ipv4 input filter | ❌ No | ❌ No
Zone-based LOCAL zone | ✅ Yes | ✅ Yes
Interface-level firewall | ❌ No | ⚠️ Partial


<p>The <code>input filter</code> chain processes traffic <strong>destined to the router itself</strong> before zone rules are evaluated. Scoping it to <code>inbound-interface eth0</code> means only WAN-sourced ICMP is dropped — LAN/DMZ ICMP to the router is unaffected.</p>
<hr>
<h2>Verify</h2>
<p>Check the rule was applied:</p>
<pre><code class="language-bash">show firewall ipv4 input filter
</code></pre>
<p>Test from an outside host:</p>
<pre><code class="language-bash">ping &lt;your-WAN-IP&gt;
# Expected: Request timeout (no response)
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li>This does <strong>not</strong> affect ICMP between LAN/DMZ zones — only traffic hitting the router on <code>eth0</code>.</li>
<li>If you later add a LOCAL zone, you can migrate this rule into a <code>WAN-to-LOCAL</code> ruleset and delete the input filter rule.</li>
<li>To also block IPv6 ICMP (ICMPv6), add a matching rule under <code>firewall ipv6 input filter</code>.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>