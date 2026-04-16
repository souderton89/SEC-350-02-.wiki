---

## Step 4: Copy Signed Certificate Back to NGINX01

```bash
# Transfer nginx.crt from AD01 to NGINX01
scp user@AD01-HAMED:C:/nginx.crt ~/nginx.crt

# Copy key and cert to ssl directory
sudo cp nginx.crt /etc/nginx/ssl/nginx.crt
sudo cp nginx.key /etc/nginx/ssl/private/nginx.key

# Set secure permissions
sudo chmod 600 /etc/nginx/ssl/private/nginx.key
sudo chmod 644 /etc/nginx/ssl/nginx.crt

# Verify
ls -la /etc/nginx/ssl/
```

---

## Step 5: Export & Trust the AD CA Certificate on Linux

On AD01 (CMD):
```cmd
certutil -ca.cert C:\hamed-CA.cer
certutil -encode C:\hamed-CA.cer C:\hamed-CA.pem
```

Copy to NGINX01 and trust it:
```bash
scp user@AD01-HAMED:C:/hamed-CA.pem ~/hamed-CA.crt
sudo cp hamed-CA.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

---

## Step 6: Configure Nginx

```bash
sudo nano /etc/nginx/sites-available/hamed.local
```

```nginx
server {
    listen 443 ssl;
    server_name nginx01-hamed.hamed.local;

    ssl_certificate     /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/private/nginx.key;

    root /var/www/html;
    index index.html;
}

server {
    listen 80;
    server_name nginx01-hamed.hamed.local;
    return 301 https://$host$request_uri;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/hamed.local /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

---

## Step 7: Fix DNS Resolution

```bash
cat /etc/resolv.conf
# Should contain: nameserver 172.16.150.2
```

```bash
nslookup nginx01-hamed.hamed.local
curl -k https://nginx01-hamed.hamed.local
```

---

## Step 8: Verify

```bash
sudo ss -tlnp | grep nginx
curl -k https://localhost
openssl s_client -connect nginx01-hamed.hamed.local:443
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `apt install` 404 errors | `sed -i 's|security.ubuntu.com|us.archive.ubuntu.com|g' /etc/apt/sources.list` |
| `systemtlc: command not found` | Typo — correct command is `systemctl` |
| `nginx.key: No such file` | `sudo mkdir -p /etc/nginx/ssl` then copy files |
| `Could not resolve host` | Fix `/etc/resolv.conf` → `nameserver 172.16.150.2` |
| nginx config test fails | `sudo nginx -t` to see exact error |