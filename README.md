# 🔐 Deploy a Secure Web Server

In this project, I used an Nginx web server in a Debian 13 Linux operating system. I configured, protected, and set up the web server for hosting a static website using HTTPS by setting up a self-signed TLS certificate. In order to ensure that the server was secure, I used firewall hardening, SSH authentication keys, and disabled root login.

---

# 📖 Project Overview

The installation and configuration of a secure web server on a virtual machine were completed. The main goals were the following: 

- Configuration of Nginx
- Securing remote connections via SSH
- Enabling HTTPS
- Hardening the OS via firewall configuration.

The project was completed in multiple phases with snapshots taken throughout the deployment process to allow rollback if necessary.

---

# 🏗️ Architecture

```
                Internet
                    |
             Ports 80 / 443
                    |
             +----------------------+
             |    Debian 13 VM      |
             |                      |
             |       Nginx          |
             |                      |
             | Self-Signed TLS Cert |
             +----------------------+
                    |
             Custom Static Website
```

### SSH Configuration

* Port 22
* Public Key Authentication
* Root Login Disabled

### Firewall (UFW)

Only the following ports are allowed:

* TCP 22 (SSH)
* TCP 80 (HTTP)
* TCP 443 (HTTPS)

---

# 💻 Lab Environment

| Component        | Value                             |
| ---------------- | --------------------------------- |
| Operating System | Debian 13 (Trixie)                |
| Virtualization   | Oracle VirtualBox                 |
| Web Server       | Nginx                             |
| SSL              | OpenSSL (Self-Signed Certificate) |
| Firewall         | UFW                               |
| Text Editor      | Nano / Vim                        |

### Virtual Machine Specifications

* CPU: 2 vCPU
* Memory: 4 GB RAM
* Storage: 50 GB

---

# 📸 Project Snapshots

Snapshots were created throughout the deployment process for easy rollback.

| Snapshot             | Purpose                     |
| -------------------- | --------------------------- |
| Initial Installation | Base OS installation        |
| Utilities Installed  | Required packages installed |
| Phase 3              | Firewall configured         |
| Phase 5              | Nginx configuration         |
| Phase 9              | SSH hardening               |
| Final                | Completed secure web server |

---

# 🛠️ Software Installed

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install nginx openssl ufw curl vim -y
```

Verify installation:

```bash
nginx -v
```

---

# 🚀 Deployment Process

## Phase 1 — Prepare the VM

* Updated system packages
* Installed required software
* Verified Nginx installation

---

## Phase 2 — Enable Nginx

* Started the Nginx service
* Enabled automatic startup during boot
* Verified service status

---

## Phase 3 — Configure UFW Firewall

Allowed only the required ports:

* 22/tcp
* 80/tcp
* 443/tcp

Verified the firewall configuration using:

```bash
sudo ufw status verbose
```

---

## Phase 4 — Generate a Self-Signed TLS Certificate

Created a dedicated SSL directory and generated a 2048-bit RSA self-signed certificate using OpenSSL.

Generated files:

```
/etc/nginx/ssl/nginx.key
/etc/nginx/ssl/nginx.crt
```

---

## Phase 5 — Remove the Default Nginx Site

Instead of deleting the default configuration, it was renamed as a backup.

Example:

```
default.bak
```

This approach allows easy restoration if needed.

---

## Phase 6 — Deploy the Website

Created the web root:

```
/var/www/html
```

Added a simple HTML landing page confirming the server is running securely over HTTPS.

---

## Phase 7 — Configure Nginx

Configured Nginx to:

* Redirect HTTP to HTTPS
* Serve the website over TLS
* Hide the Nginx version
* Use the custom SSL certificate
* Serve the custom web root

Security improvement:

```
server_tokens off;
```

---

## Phase 8 — Validate the Configuration

Verified syntax:

```bash
sudo nginx -t
```

Reloaded Nginx:

```bash
sudo systemctl reload nginx
```

---

## Phase 9 — Harden SSH

Security changes:

* Disabled root login
* Enabled public key authentication
* Disabled password authentication
* Backed up the original SSH configuration before modification

SSH keys were generated on the client machine and copied to the server before disabling password authentication.

---

## Phase 10 — Final Validation

The server successfully passed the following checks:

* Nginx running
* Firewall active
* HTTP redirects to HTTPS
* HTTPS serving website
* Root login disabled
* Password authentication disabled
* Nginx version hidden
* Low response latency
* Configuration survives reboot

---

# 📁 Project Structure

```
SECURE_WEB_SERVER/
│
├── README.md
├── screenshots/
├── configs/
│   ├── nginx/
│   └── ssh/
└── website/
    └── index.html
```

---

# ✅ Validation Checklist

| Requirement                      | Status |
| -------------------------------- | ------ |
| Nginx Installed                  | ✅      |
| Nginx Running                    | ✅      |
| HTTPS Enabled                    | ✅      |
| HTTP Redirect                    | ✅      |
| Self-Signed Certificate          | ✅      |
| UFW Configured                   | ✅      |
| SSH Key Authentication           | ✅      |
| Root Login Disabled              | ✅      |
| Password Authentication Disabled | ✅      |
| Nginx Version Hidden             | ✅      |
| Reboot Persistence Verified      | ✅      |

---

# 🧪 Verification Commands

```bash
nginx -v

systemctl is-active nginx

sudo ufw status verbose

curl -I http://localhost

curl -k https://localhost

sshd -T | grep permitrootlogin

sshd -T | grep passwordauthentication

curl -I -k https://localhost

curl -k https://localhost -o /dev/null -w "%{time_total}\n"
```

---

# 🔒 Security Features

* HTTPS enabled using TLS
* HTTP to HTTPS redirection
* SSH public key authentication
* Root login disabled
* Password authentication disabled
* Firewall restricted to required ports only
* Hidden Nginx version information
* Verified secure configuration after reboot

---

# 📚 Lessons Learned

Throughout this project, I gained practical experience in:

* Linux server administration
* Nginx deployment
* Firewall configuration with UFW
* TLS certificate generation using OpenSSL
* SSH hardening
* Service management using systemd
* Web server troubleshooting
* Security best practices for production environments

---

# 🚀 Future Improvements

* Replace the self-signed certificate with Let's Encrypt.
* Implement Fail2Ban to protect SSH from brute-force attacks.
* Add HTTP security headers.
* Enable HSTS.
* Deploy a dynamic web application.
* Configure monitoring with Prometheus and Grafana.
* Automate deployment using Ansible.

---

# 👨‍💻 Author

**Mat**

Learning Linux, DevOps, Cloud Computing, and System Administration through hands-on homelab projects.