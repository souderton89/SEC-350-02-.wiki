# Nginx SSL Setup with Active Directory CA (HAMED.LOCAL)

## Environment
| Component | Value |
|-----------|-------|
| CA Server | AD01-HAMED.HAMED.LOCAL |
| CA Name | hamed-AD01-HAMED-CA |
| Web Server | NGINX01-Hamed |
| Domain | hamed.local |
| DNS Server | 172.16.150.2 / 172.16.50.2 |

---

## Step 1: Install Nginx

```bash
sudo apt-get update
sudo apt install nginx -y
```

> **Note:** If you get 404 errors from `security.ubuntu.com`, run:
> ```bash
> sudo sed -i 's|http://security.ubuntu.com|http://us.archive.ubuntu.com|g' /etc/apt/sources.list
> sudo apt-get update
> sudo apt install nginx -y
> ```

Enable and start nginx:
```bash
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

---

## Step 2: Generate Private Key & CSR on NGINX01

```bash
# Create ssl directory
sudo mkdir -p /etc/nginx/ssl

# Generate 4096-bit private key
openssl genrsa -out nginx.key 4096

# Generate CSR
openssl req -new -key nginx.key -out nginx.csr \
  -subj "/CN=nginx01-hamed.hamed.local/O=Hamed/C=US"

# Verify CSR was created
ls -la nginx.csr
cat nginx.csr
```

---

## Step 3: Sign the CSR with AD CA (on AD01)

Copy the CSR content from NGINX01 and save it on AD01 as `C:\nginx.csr`, then run as Administrator:

```cmd
certreq -submit -attrib "CertificateTemplate:WebServer" C:\nginx.csr C:\nginx.crt
```

> When prompted, select CA: **hamed-AD01-HAMED-CA**

Verify it was issued: