<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SSH Certificate Authority (CA) Authentication Setup Guide</h1>
<p>A step-by-step guide to setting up SSH certificate-based authentication using a CA-signed certificate from a Windows client to a Linux server.</p>
<hr>
<h2>Prerequisites</h2>
<ul>
<li>Windows client with OpenSSH installed (Git Bash recommended)</li>
<li>Linux server with OpenSSH server (<code>sshd</code>) installed</li>
<li>Access to the CA private key (<code>ssh_ca</code>) and its public key (<code>ssh_ca.pub</code>)</li>
<li>Admin/sudo access on both machines</li>
</ul>
<hr>
<h2>Overview</h2>
<pre><code>CA (ssh_ca private key)
    └── signs user's public key
            └── produces a certificate (user-cert.pub)
                    └── server trusts anything signed by ssh_ca.pub
</code></pre>
<hr>
<h2>Step 1 — Configure the Linux Server</h2>
<p>On the Linux server, ensure the following lines exist in <code>/etc/ssh/sshd_config</code>:</p>
<pre><code class="language-bash">sudo nano /etc/ssh/sshd_config
</code></pre>
<p>Add or verify:</p>
<pre><code>TrustedUserCAKeys /etc/ssh/ssh_ca.pub
PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com
</code></pre>
<p>Copy the CA public key to the server:</p>
<pre><code class="language-bash">sudo cp ssh_ca.pub /etc/ssh/ssh_ca.pub
sudo chmod 644 /etc/ssh/ssh_ca.pub
</code></pre>
<p>Restart SSH:</p>
<pre><code class="language-bash">sudo systemctl restart sshd
</code></pre>
<p>Verify the CA key fingerprint:</p>
<pre><code class="language-bash">ssh-keygen -l -f /etc/ssh/ssh_ca.pub
</code></pre>
<blockquote>
<p>Save this fingerprint — you will verify it against your signed certificate later.</p>
</blockquote>
<hr>
<h2>Step 2 — Generate a User Key Pair on Windows</h2>
<p>Open <strong>Git Bash</strong> and run:</p>
<pre><code class="language-bash">ssh-keygen -t rsa -f /c/Users/&lt;your-username&gt;/Desktop/windows_user
</code></pre>
<ul>
<li>Press <strong>Enter</strong> twice for no passphrase (or set one if desired)</li>
<li>This creates:
<ul>
<li><code>windows_user</code> — private key</li>
<li><code>windows_user.pub</code> — public key</li>
</ul>
</li>
</ul>
<hr>
<h2>Step 3 — Sign the User Public Key with the CA</h2>
<p>In <strong>Git Bash</strong>, run:</p>
<pre><code class="language-bash">ssh-keygen -s /c/Users/&lt;your-username&gt;/Desktop/ssh_ca \
  -I "&lt;key-id-label&gt;" \
  -n &lt;linux-username&gt; \
  -V -5m:+52w \
  /c/Users/&lt;your-username&gt;/Desktop/windows_user.pub
</code></pre>

Parameter | Description
-- | --
-s | Path to the CA private key
-I | A label/identifier for the certificate
-n | The principal (Linux username this cert is valid for)
-V -5m:+52w | Valid from 5 minutes ago to 52 weeks from now


<blockquote>
<p><strong>Important:</strong> The <code>-V -5m</code> backdate accounts for minor clock differences between machines. If your Windows clock is in a different timezone than the server's UTC clock, use <code>-V -12h:+52w</code> to be safe.</p>
</blockquote>
<p>This produces:</p>
<pre><code>windows_user-cert.pub  ← signed certificate
</code></pre>
<hr>
<h2>Step 4 — Verify the Certificate</h2>
<pre><code class="language-bash">ssh-keygen -L -f /c/Users/&lt;your-username&gt;/Desktop/windows_user-cert.pub
</code></pre>
<p>Check the output:</p>
<ul>
<li><strong>Type</strong> should be <code>ssh-rsa-cert-v01@openssh.com user certificate</code></li>
<li><strong>Principals</strong> should match your Linux username</li>
<li><strong>Signing CA</strong> fingerprint should match the server's <code>/etc/ssh/ssh_ca.pub</code> fingerprint</li>
<li><strong>Valid</strong> date range should cover the current time</li>
</ul>
<hr>
<h2>Step 5 — Install Keys into <code>.ssh\</code></h2>
<p>In <strong>Git Bash</strong>:</p>
<pre><code class="language-bash">cp /c/Users/&lt;your-username&gt;/Desktop/windows_user /c/Users/&lt;your-username&gt;/.ssh/id_rsa
cp /c/Users/&lt;your-username&gt;/Desktop/windows_user-cert.pub /c/Users/&lt;your-username&gt;/.ssh/id_rsa-cert.pub
</code></pre>
<p>Verify they are in place:</p>
<pre><code class="language-bash">ls /c/Users/&lt;your-username&gt;/.ssh/
</code></pre>
<p>You should see both <code>id_rsa</code> and <code>id_rsa-cert.pub</code>.</p>
<hr>
<h2>Step 6 — Connect</h2>
<p>In <strong>PowerShell</strong>:</p>
<pre><code class="language-powershell">ssh -v -i C:\Users\&lt;your-username&gt;\.ssh\id_rsa &lt;linux-username&gt;@&lt;server-ip&gt;
</code></pre>
<p>A successful connection will show:</p>
<pre><code>debug1: Offering public key: RSA-CERT SHA256:...
debug1: Server accepts key: pkalg ssh-rsa-cert-v01@openssh.com
Authentication succeeded (publickey).
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>❌ <code>Certificate invalid: not yet valid</code></h3>
<p>The signing machine's clock is ahead of the server's clock.</p>
<p><strong>Fix:</strong> Re-sign the certificate with a larger backdate:</p>
<pre><code class="language-bash">ssh-keygen -s /c/Users/&lt;your-username&gt;/Desktop/ssh_ca \
  -I "&lt;key-id-label&gt;" \
  -n &lt;linux-username&gt; \
  -V -12h:+52w \
  /c/Users/&lt;your-username&gt;/Desktop/windows_user.pub

cp /c/Users/&lt;your-username&gt;/Desktop/windows_user-cert.pub \
   /c/Users/&lt;your-username&gt;/.ssh/id_rsa-cert.pub
</code></pre>
<p>Then ensure time is correct on both machines:</p>
<p><strong>Windows (Admin PowerShell):</strong></p>
<pre><code class="language-powershell">Set-Date -Date "MM/DD/YYYY HH:MM:SS"
w32tm /resync /force
</code></pre>
<p><strong>Linux:</strong></p>
<pre><code class="language-bash">sudo timedatectl set-ntp false
sudo timedatectl set-time "YYYY-MM-DD HH:MM:SS"
sudo timedatectl set-ntp true
timedatectl status
</code></pre>
<hr>
<h3>❌ <code>Load key: No such file or directory</code></h3>
<p>Path issue in Git Bash. Always use forward slashes:</p>
<pre><code>✅ /c/Users/username/.ssh/id_rsa
❌ C:\Users\username\.ssh\id_rsa
</code></pre>
<hr>
<h3>❌ <code>load pubkey: No such file or directory</code></h3>
<p>The public key file doesn't exist in the expected location. Verify:</p>
<pre><code class="language-bash">ls /c/Users/&lt;your-username&gt;/Desktop/
</code></pre>
<p>Make sure <code>windows_user.pub</code> exists before signing.</p>
<hr>
<h3>❌ Server rejects cert (no error about time)</h3>
<p>Verify the CA fingerprints match:</p>
<pre><code class="language-bash"># On server
ssh-keygen -l -f /etc/ssh/ssh_ca.pub

# Check cert's signing CA
ssh-keygen -L -f /c/Users/&lt;your-username&gt;/.ssh/id_rsa-cert.pub
</code></pre>
<p>The <code>Signing CA</code> fingerprint in the cert must match the server's CA fingerprint exactly.</p>
<hr>
<h3>❌ SSH ignores <code>-i</code> flag / tries default keys only</h3>
<p>Make sure you're running from <strong>PowerShell</strong>, not Git Bash, when using Windows-style paths:</p>
<pre><code class="language-powershell">ssh -v -i C:\Users\&lt;your-username&gt;\.ssh\id_rsa &lt;user&gt;@&lt;server&gt;
</code></pre>
<hr>
<h2>Quick Reference</h2>
<pre><code class="language-bash"># 1. Generate keypair
ssh-keygen -t rsa -f /c/Users/&lt;user&gt;/Desktop/windows_user

# 2. Sign with CA
ssh-keygen -s /c/Users/&lt;user&gt;/Desktop/ssh_ca \
  -I "my-cert" -n &lt;linux-user&gt; -V -5m:+52w \
  /c/Users/&lt;user&gt;/Desktop/windows_user.pub

# 3. Verify cert
ssh-keygen -L -f /c/Users/&lt;user&gt;/Desktop/windows_user-cert.pub

# 4. Install keys
cp /c/Users/&lt;user&gt;/Desktop/windows_user /c/Users/&lt;user&gt;/.ssh/id_rsa
cp /c/Users/&lt;user&gt;/Desktop/windows_user-cert.pub /c/Users/&lt;user&gt;/.ssh/id_rsa-cert.pub

# 5. Connect
ssh -i C:\Users\&lt;user&gt;\.ssh\id_rsa &lt;linux-user&gt;@&lt;server-ip&gt;
</code></pre>
<hr>
<h2>Notes</h2>
<ul>
<li>The CA private key (<code>ssh_ca</code>) should be kept <strong>secure</strong> — only the admin/CA machine should hold it</li>
<li>Users only need their own <strong>private key</strong> + the <strong>signed certificate</strong></li>
<li>Certificates expire — re-sign with a new validity period when needed (<code>-V -5m:+52w</code>)</li>
<li>Always verify clock sync between Windows client and Linux server before signing</li>
</ul></body></html><!--EndFragment-->
</body>
</html>