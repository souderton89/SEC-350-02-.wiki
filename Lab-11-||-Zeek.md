<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SEC-350 Lab 11 — Zeek Network Security Monitor</h1>
<h2>Overview</h2>
<p>In this lab, we installed and configured Zeek (formerly known as Bro), a powerful network security monitoring tool. Zeek passively watches network traffic and generates detailed logs that help you understand what's happening on your network — things like DNS lookups, HTTP requests, SSL connections, and more. By the end of this lab, we had Zeek installed on our management machine, captured real network traffic, and used Zeek to analyze it.</p>
<hr>
<h2>Part 1 — Configuring Network Interfaces</h2>
<p>Before installing anything, we had to make sure our Zeek machine had the right network interfaces set up. One interface needed to be on the <strong>DMZ</strong> network and the other on the <strong>MGMT</strong> network. This is important because Zeek needs to be able to see traffic from the right part of the network to monitor it effectively.</p>
<p>We copied and renamed the existing <code>node.cfg</code> file and edited it to reflect the correct interface configuration. The same was done for the network configuration file to match our environment's setup.</p>
<hr>
<h2>Part 2 — Installing Zeek</h2>
<p>The Zeek package isn't available in Ubuntu's default repositories, so we had to add the Zeek repository manually and install it from there. Here's the full installation process:</p>
<p><strong>Step 1 — Install curl (needed to download the Zeek GPG key):</strong></p>
<pre><code class="language-bash">sudo snap install curl
</code></pre>
<blockquote>
<p>Note: We used <code>snap</code> instead of <code>apt</code> because the <code>apt</code> mirror was returning 404 errors for the curl package. Snap worked as a reliable workaround.</p>
</blockquote>
<p><strong>Step 2 — Update your package lists:</strong></p>
<pre><code class="language-bash">sudo apt-get update
</code></pre>
<p><strong>Step 3 — Add the Zeek repository:</strong></p>
<pre><code class="language-bash">echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/zeek.list
</code></pre>
<p><strong>Step 4 — Download and add the Zeek GPG key:</strong></p>
<pre><code class="language-bash">curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg &gt; /dev/null
</code></pre>
<p><strong>Step 5 — Install Zeek:</strong></p>
<pre><code class="language-bash">sudo apt-get install zeek -y
</code></pre>
<blockquote>
<p>During installation, you may be prompted to configure <strong>Postfix</strong>. Make sure to select <strong>"Local only"</strong> when that screen appears. If you accidentally select the wrong option, you can reopen the configuration screen at any time by running <code>sudo dpkg-reconfigure postfix</code>.</p>
</blockquote>
<p>Once installed, Zeek will be located at <code>/opt/zeek</code>.</p>
<hr>
<h2>Part 3 — Adding Zeek to Your PATH</h2>
<p>When you install a program like Zeek, your system doesn't automatically know where to find it. We need to tell the system where Zeek's commands live so we can run them from anywhere without typing the full path every time.</p>
<p><strong>Switch to root and run the following:</strong></p>
<pre><code class="language-bash">sudo su
echo 'export PATH=$PATH:/opt/zeek/bin' &gt;&gt; /root/.profile
source /root/.profile
echo $PATH
</code></pre>
<p>Here's what each command does:</p>
<ul>
<li><code>echo 'export PATH=$PATH:/opt/zeek/bin' &gt;&gt; /root/.profile</code> — This permanently saves Zeek's location to your root profile so it's remembered every time you log in.</li>
<li><code>source /root/.profile</code> — This is like hitting a refresh button. Normally you'd have to log out and back in for changes to take effect, but this applies them immediately.</li>
<li><code>echo $PATH</code> — This prints out all the locations your system knows to look for programs. Seeing <code>/opt/zeek/bin</code> at the end confirms everything worked correctly and Zeek is ready to use.</li>
</ul>
<p>Your PATH output should look something like this:</p>
<pre><code>/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/opt/zeek/bin
</code></pre>
<blockquote>
<p><strong>Common mistake:</strong> Running these commands as your regular user instead of root will save the PATH to the wrong profile file. Always make sure you're running as root (<code>sudo su</code>) before running these commands.</p>
</blockquote>
<hr>
<h2>Part 4 — Generating Network Traffic (Logs)</h2>
<p>Since we couldn't do a live capture directly on the Zeek machine, we captured traffic on <strong>edge01</strong> and then transferred the file over.</p>
<p><strong>On edge01 — start a 60 second packet capture:</strong></p>
<pre><code class="language-bash">timeout 60 tcpdump -i eth2 -w /tmp/dns_capture.pcap port 53 or port 80
</code></pre>
<p>This command captures all DNS (port 53) and HTTP (port 80) traffic on the <code>eth2</code> interface for 60 seconds and saves it to a file called <code>dns_capture.pcap</code>.</p>
<blockquote>
<p><strong>Important:</strong> Let the capture time out naturally. If you interrupt it early (Ctrl+C before 60 seconds), the file may become corrupted and Zeek won't be able to read it.</p>
</blockquote>
<p><strong>While the capture is running — on wks1:</strong></p>
<ul>
<li>Open a browser and visit a website (we used <code>vermont.gov</code>)</li>
<li>Run some <code>nslookup</code> commands to generate DNS traffic:</li>
</ul>
<pre><code class="language-powershell">nslookup champlain.edu
nslookup google.com
</code></pre>
<p><strong>Transfer the capture file to the Zeek machine using scp:</strong></p>
<pre><code class="language-bash">scp /tmp/dns_capture.pcap &lt;username&gt;@172.16.50.6:/home/&lt;username&gt;/dns_capture.pcap
</code></pre>
<p>Replace <code>&lt;username&gt;</code> with your actual username.</p>
<hr>
<h2>Part 5 — Processing the Capture with Zeek</h2>
<p>Once the pcap file is on the Zeek machine, we use Zeek to analyze it and generate log files:</p>
<pre><code class="language-bash">/opt/zeek/bin/zeek -C -r /home/&lt;username&gt;/dns_capture.pcap policy/tuning/json-logs.zeek
</code></pre>
<ul>
<li><code>-C</code> — Ignores checksum errors (common in captured traffic)</li>
<li><code>-r</code> — Tells Zeek to read from a file instead of a live interface</li>
<li><code>policy/tuning/json-logs.zeek</code> — Formats the output logs as JSON</li>
</ul>
<p>After running this, Zeek will generate log files in your home directory.</p>
<hr>
<h2>Deliverable 3 — dns.log</h2>
<p>After processing the pcap, you should see a <code>dns.log</code> file in your home directory. This file contains a record of every DNS lookup that happened during the capture — meaning every time a machine asked "what's the IP address for this website?"</p>
<p>To view the DNS entries:</p>
<pre><code class="language-bash">cat dns.log | grep google.com
</code></pre>
<p>This shows you the DNS lookups going from WKS1 through the LAN and out to the internet. You can see details like the query type, the domain being looked up, and the response.</p>
<hr>
<h2>Deliverable 4 — http.log / ssl.log</h2>
<p>When finished, you should also be able to find the web host you visited in the <code>http.log</code> file (unless the site was cached or using HTTPS).</p>
<pre><code class="language-bash">cat http.log | grep 10.8.17.10
</code></pre>
<blockquote>
<p><strong>Note:</strong> If the website you visited uses HTTPS (which most modern sites do), you won't see an <code>http.log</code> — instead you'll see an <code>ssl.log</code> and <code>x509.log</code>. This is normal. HTTPS traffic is encrypted, so Zeek can see the connection but not the content. To guarantee an <code>http.log</code> is generated, visit a plain HTTP site like <code>http://neverssl.com</code> during your capture.</p>
</blockquote>
<hr>
<h2>Troubleshooting</h2>
<p><strong>Duplicate <code>/opt/zeek/bin</code> in PATH:</strong>
If you accidentally run the PATH export command more than once, it will appear twice in your PATH. Fix it by running:</p>
<pre><code class="language-bash">sed -i '/zeek/d' /root/.profile
echo 'export PATH=$PATH:/opt/zeek/bin' &gt;&gt; /root/.profile
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:/opt/zeek/bin
</code></pre>
<p><strong>GPG key error during apt update:</strong>
If you see <code>NO_PUBKEY 5DA57BDD6DD785CA</code>, it means the Zeek GPG key wasn't added properly. Re-run Step 4 of the installation after making sure curl is installed.</p>
<p><strong>No http.log generated:</strong>
This means your capture only caught HTTPS traffic. Recapture and make sure to visit an HTTP (not HTTPS) site during the capture window, or add port 443 to your capture and note that Zeek will produce <code>ssl.log</code> instead.</p>
<p><strong>Postfix wrong option selected:</strong>
Run <code>sudo dpkg-reconfigure postfix</code> and select <strong>"Local only"</strong> this time.</p>
<hr>
<h2>Summary</h2>

Task | Command
-- | --
Install Zeek | sudo apt-get install zeek -y
Add to PATH | echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
Capture traffic | timeout 60 tcpdump -i eth2 -w /tmp/capture.pcap port 53 or port 80
Transfer pcap | scp /tmp/capture.pcap user@172.16.50.6:/home/user/capture.pcap
Analyze with Zeek | /opt/zeek/bin/zeek -C -r /home/user/capture.pcap policy/tuning/json-logs.zeek
View DNS logs | cat dns.log
View HTTP logs | cat http.log

</body></html><!--EndFragment-->
</body>
</html>





<img width="1439" height="893" alt="image" src="https://github.com/user-attachments/assets/5da3e921-f5f6-4bdf-9ad0-7fc7260249c8" />
