# Implementation Writeup — WordPress Secure Deployment on AWS

> **Step-by-step walkthrough with evidence screenshots.**  
> All screenshots are in the `screenshots/` folder.

---

## Table of Contents

1. [Phase 1 — AWS Setup & EC2 Launch](#phase-1--aws-setup--ec2-launch)
2. [Phase 2 — SSH Connection & LAMP Stack](#phase-2--ssh-connection--lamp-stack)
3. [Phase 3 — WordPress Deployment](#phase-3--wordpress-deployment)
4. [Phase 4 — Infrastructure & Host Hardening](#phase-4--infrastructure--host-hardening)
5. [Phase 5 — Application Hardening (WordPress)](#phase-5--application-hardening-wordpress)
6. [Phase 6 — Monitoring & HTTPS](#phase-6--monitoring--https)

---

## Phase 1 — AWS Setup & EC2 Launch

### 1.1 Log Into AWS Academy

Navigate to [awsacademy.instructure.com](https://awsacademy.instructure.com), open your course, go to **Modules → Learner Lab**, and click **Start Lab**. Wait for the AWS indicator to turn green, then open the console.

![AWS Academy Learner Lab — green AWS indicator active](screenshots/image1.png)

---

### 1.2 Launch an EC2 Instance

From the EC2 dashboard, click **Launch Instance** and configure the following:

**AMI & OS:** Select **Amazon Linux 2023** (free tier eligible).

![Selecting Amazon Linux 2023 as the AMI](screenshots/image3.png)

**Instance Type:** Choose `t2.micro` (1 vCPU, 1 GiB RAM — free tier).

![Setting instance type to t2.micro](screenshots/image4.png)

**Key Pair:** Create a new RSA key pair and download the `.pem` file. This is the only way to SSH into the instance — keep it safe.

![Creating a new RSA key pair](screenshots/image5.png)

**Network / Security Group:** Allow inbound traffic on ports 22 (SSH), 80 (HTTP), and 443 (HTTPS) only. SSH should be restricted to your own IP address.

![Setting inbound Security Group rules — SSH, HTTP, HTTPS](screenshots/image8.png)

![Security Group rules confirmation](screenshots/image9.png)

**Storage:** Leave at default (8 GiB gp3).

![Storage configuration — default 8 GiB](screenshots/image10.png)

Launch the instance and wait for it to reach **running** state.

![EC2 dashboard showing instance running with public IPv4](screenshots/image13.png)

Verify the Security Group on the **Security** tab of the instance:

![Security tab confirming inbound rules SSH/HTTP/HTTPS](screenshots/image14.png)

---

### 1.3 Allocate and Associate an Elastic IP

A regular EC2 public IP changes on every stop/start. Allocate an **Elastic IP** to keep a stable address.

Go to **EC2 → Elastic IPs → Allocate**, then associate it with your instance.

![Elastic IP successfully associated with the instance](screenshots/image16.png)

---

## Phase 2 — SSH Connection & LAMP Stack

### 2.1 Connect via SSH

Use the downloaded `.pem` key to connect:

```bash
ssh -i /path/to/your-key.pem ec2-user@<your-elastic-ip>
```

> **Note:** If you re-associated the Elastic IP from a previous instance, you may hit a host key verification failure. Clear the old key from `~/.ssh/known_hosts` and reconnect.

![Terminal successfully connected to EC2 via SSH](screenshots/image18.png)

---

### 2.2 Update the System

```bash
sudo dnf update -y
```
---

### 2.3 Install Apache, PHP, and MariaDB (LAMP Stack)

```bash
sudo dnf install -y httpd php php-mysqlnd php-fpm php-gd mariadb105-server
```

Start and enable Apache and MariaDB:

```bash
sudo systemctl start httpd && sudo systemctl enable httpd
sudo systemctl start mariadb && sudo systemctl enable mariadb
```

![LAMP stack installation complete](screenshots/image21.png)

Verify Apache is running:

![Apache status — Active (running)](screenshots/image22.png)

Confirm it's reachable in a browser at your Elastic IP:

![Apache default test page in browser](screenshots/image23.png)

---

### 2.4 Set File Permissions

Add your user to the `apache` group and set correct ownership on the web root:

```bash
sudo usermod -a -G apache ec2-user
sudo chown -R ec2-user:apache /var/www
sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;
find /var/www -type f -exec sudo chmod 0644 {} \;
```

Log out and back in to pick up the group membership, then verify:

```bash
groups  # should include "apache"
```

![User added to apache group and permissions set](screenshots/image24.png)

Create and verify a `phpinfo.php` test page, then **delete it immediately** — it exposes server configuration to anyone who visits it.

```bash
echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php
# verify in browser, then:
rm /var/www/html/phpinfo.php
```

![phpinfo.php confirmed working in browser](screenshots/image27.png)

![phpinfo.php deleted from server](screenshots/image29.png)

---

### 2.5 Secure MariaDB

Run the hardening wizard:

```bash
sudo mysql_secure_installation
```

Set a strong root password, remove anonymous users, disallow remote root login, and remove the test database.

![mysql_secure_installation completed](screenshots/image31.png)

---

## Phase 3 — WordPress Deployment

### 3.1 Create the WordPress Database and User

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'StrongPassword!';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![WordPress database and user created](screenshots/image32.png)

---

### 3.2 Configure wp-config.php

Download WordPress, extract it, and copy the sample config:

```bash
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
sudo cp -r wordpress/* /var/www/html/
sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
```

Edit `wp-config.php` with your database credentials:

```bash
sudo nano /var/www/html/wp-config.php
```

![Editing wp-config.php — DB credentials](screenshots/image35.png)

Fetch fresh security salt keys from the WordPress API and paste them into `wp-config.php`:

```
https://api.wordpress.org/secret-key/1.1/salt/
```

![Generated salt keys from WordPress API](screenshots/image36.png)

![Salt keys pasted into wp-config.php](screenshots/image37.png)

---

### 3.3 Configure Apache for WordPress

Enable `mod_rewrite` for permalinks and update the Apache virtual host:

```bash
sudo nano /etc/httpd/conf/httpd.conf
# Set AllowOverride All for /var/www/html
```

![Apache config — AllowOverride All for permalinks](screenshots/image41.png)

Install the PHP GD graphics library (required by WordPress image handling):

```bash
sudo dnf install -y php-gd
sudo systemctl restart httpd
```

Fix final file permissions and restart services:

```bash
sudo chown -R apache:apache /var/www/html/
sudo find /var/www/html -type d -exec chmod 2775 {} \;
sudo find /var/www/html -type f -exec chmod 0644 {} \;
sudo systemctl restart httpd mariadb
```

![File permissions set, Apache and MariaDB restarted](screenshots/image48.png)

---

### 3.4 Complete WordPress Setup in Browser

Navigate to `http://<your-elastic-ip>` and walk through the WordPress installation wizard.

![WordPress installation wizard — language/site setup](screenshots/image49.png)

![WordPress installation wizard — site details](screenshots/image50.png)

After installation, log in to confirm the dashboard is accessible:

![WordPress admin dashboard after successful login](screenshots/image53.png)

---

## Phase 4 — Infrastructure & Host Hardening

### 4.1 AWS Security Groups

Verify that the Security Group permits only the three required ports, with SSH locked to your admin IP. This was configured at launch (see Phase 1) — confirm it's still correct.

![Security Group inbound rules — SSH restricted to admin IP only](screenshots/image54.png)

---

### 4.2 SSH Hardening

Edit `/etc/ssh/sshd_config` to eliminate common attack vectors:

```bash
sudo nano /etc/ssh/sshd_config
```

Key changes:

| Setting | Default | Hardened |
|---|---|---|
| `PermitRootLogin` | `prohibit-password` | `no` |
| `PasswordAuthentication` | `yes` | `no` |
| `MaxAuthTries` | `6` | `3` |

![sshd_config — PermitRootLogin set to no, MaxAuthTries set to 3](screenshots/image56.png)

![sshd_config — PasswordAuthentication set to no](screenshots/image57.png)

Restart SSH to apply:

```bash
sudo systemctl restart sshd
```

![SSH service restarted successfully](screenshots/image58.png)

---

### 4.3 Host-Level Firewall (firewalld)

AWS Security Groups operate at the hypervisor level. Adding a host-level firewall means that even a Security Group misconfiguration doesn't expose unintended services.

```bash
sudo dnf install -y firewalld
sudo systemctl start firewalld && sudo systemctl enable firewalld
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

![firewalld installed and configured](screenshots/image59.png)

![firewalld status showing http, https, ssh allowed](screenshots/image61.png)

---

### 4.4 Fail2Ban (Intrusion Prevention)

Fail2Ban monitors log files and automatically bans IPs that exceed configured failure thresholds.

```bash
sudo dnf install -y fail2ban
sudo systemctl start fail2ban && sudo systemctl enable fail2ban
```

![Fail2Ban installed and service started](screenshots/image64.png)

Create a local jail configuration at `/etc/fail2ban/jail.local`:

```ini
[sshd]
enabled = true
maxretry = 3
bantime = 3600
findtime = 600

[wordpress]
enabled = true
filter = wordpress
logpath = /var/log/httpd/access_log
maxretry = 5
bantime = 3600
findtime = 600
```

![Fail2Ban jail.local configuration file](screenshots/image66.png)

Create the WordPress filter at `/etc/fail2ban/filter.d/wordpress.conf`:

```ini
[Definition]
failregex = ^<HOST> .* "POST /wp-login.php
ignoreregex =
```

![WordPress Fail2Ban filter file](screenshots/image68.png)

Verify both jails are active:

```bash
sudo fail2ban-client status
```

![Fail2Ban status — sshd and wordpress jails active](screenshots/image69.png)

---

### 4.5 Apache Security Hardening

Edit `/etc/httpd/conf/httpd.conf` to suppress version disclosure:

```apache
ServerTokens Prod
ServerSignature Off
```

![httpd.conf — ServerTokens and ServerSignature set](screenshots/image71.png)

Create `/etc/httpd/conf.d/security-headers.conf` with HTTP security headers:

```apache
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-XSS-Protection "1; mode=block"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Content-Security-Policy "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline';"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
```

![Security headers configuration file](screenshots/image73.png)

Restart Apache:

```bash
sudo systemctl restart httpd
```

---

### 4.6 AWS CloudWatch Monitoring

In the AWS Console, navigate to **CloudWatch → Alarms → Create Alarm**. Select the EC2 `CPUUtilization` metric for your instance and set a threshold of **80%**.

This provides early warning of denial-of-service attempts, cryptomining, or runaway processes.

![CloudWatch alarm configured — CPU > 80% threshold](screenshots/image94.png)

---

## Phase 5 — Application Hardening (WordPress)

### 5.1 Wordfence Security (WAF + Malware Scanner)

From the WordPress admin panel, go to **Plugins → Add New** and install **Wordfence Security**.

![WordPress admin — navigating to plugin installation](screenshots/image96.png)

![Wordfence plugin installed and activated](screenshots/image98.png)

Activate the free license and confirm the firewall status shows **Enabled and Protecting**:

![Wordfence firewall — Enabled and Protecting](screenshots/image102.png)

Run a full malware scan to establish a clean baseline:

![Wordfence scan results — clean baseline confirmed](screenshots/image103.png)

---

### 5.2 WP 2FA — Multi-Factor Authentication

Install the **WP 2FA** plugin from **Plugins → Add New**.

![WP 2FA plugin — navigating to installation](screenshots/image104.png)

Configure it to enforce TOTP (Time-Based One-Time Password) for all users with no grace period. Set backup codes as the secondary method.

![WP 2FA configured — TOTP primary, backup codes secondary](screenshots/image106.png)

Verify the login flow now requires an OTP after entering credentials:

![Login page prompting for TOTP after password entry](screenshots/image107.png)

---

### 5.3 Additional WordPress Hardening

**Block xmlrpc.php** — this file is a common brute-force amplification vector. Add to `/var/www/html/.htaccess`:

```apache
<Files xmlrpc.php>
    Order Deny,Allow
    Deny from all
</Files>
```

**Disable file editing via admin panel** — add to `wp-config.php`:

```php
define('DISALLOW_FILE_EDIT', true);
```

**Enable automatic core updates** — add to `wp-config.php`:

```php
define('WP_AUTO_UPDATE_CORE', true);
```

**Remove unused themes and plugins** — reduces the attack surface from unpatched components (OWASP A06).

---

## Phase 6 — Monitoring & HTTPS

### 6.1 Datadog Agent (Extended Monitoring)

Install Datadog Agent v7 on the EC2 instance:

```bash
DD_API_KEY=<your-api-key> \
DD_SITE="datadoghq.eu" \
bash -c "$(curl -L https://install.datadoghq.com/scripts/install_script_agent7.sh)"
```

![Datadog agent installation in progress](screenshots/image129.png)

![Datadog agent installation complete](screenshots/image130.png)

After installation, the EC2 instance appears in the Datadog **Infrastructure → Hosts** view:

![Datadog Infrastructure — Hosts view showing EC2 instance](screenshots/image131.png)

Configure a **CPU alert monitor** in Datadog (threshold: 80%), complementing the CloudWatch alarm:

![Datadog CPU alert monitor configured](screenshots/image113.png)

Enable **Apache log integration** by editing `/etc/datadog-agent/conf.d/apache.d/conf.yaml` to point at `/var/log/httpd/access_log`. This surfaces access patterns in the Datadog Logs view:

![Datadog Logs — Apache access log entries visible](screenshots/image116.png)

---

### 6.2 HTTPS via Let's Encrypt (Certbot)

**Register a free DuckDNS domain** at [duckdns.org](https://www.duckdns.org) and point it at your Elastic IP.

**Install Certbot** and obtain a TLS certificate:

```bash
sudo dnf install -y certbot python3-certbot-apache
sudo certbot --apache -d <your-domain>.duckdns.org
```

![Certbot installation](screenshots/image120.png)

If Certbot complains about a missing default SSL certificate, generate a temporary self-signed one first:

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/pki/tls/private/localhost.key \
  -out /etc/pki/tls/certs/localhost.crt
```

![Generating temporary self-signed cert to unblock Certbot](screenshots/image123.png)

Create an Apache virtual host config for your domain at `/etc/httpd/conf.d/<your-domain>.conf`:

```apache
<VirtualHost *:80>
    ServerName <your-domain>.duckdns.org
    DocumentRoot /var/www/html
    RewriteEngine On
    RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
</VirtualHost>
```

![Virtual host config file created for DuckDNS domain](screenshots/image125.png)

Run Certbot again — it detects the virtual host, issues the certificate, and automatically adds the HTTPS redirect:

![Completed Apache virtual host config with SSL](screenshots/image126.png)

Update the WordPress site URL in **Settings → General** to `https://` and verify the padlock appears:

![WordPress site running over HTTPS with valid certificate](screenshots/image127.png)

---

## Security Validation Summary

| Control | Verification Method | Result |
|---|---|---|
| Attack surface (Nmap scan) | `nmap -p 22,80,443,3306 <ip>` | Only 22, 80, 443 open; 3306 filtered |
| SSH key-only auth | Attempt password login | Rejected |
| Fail2Ban SSH jail | Three failed login attempts | IP banned after 3rd attempt |
| MariaDB isolation | Direct external connection attempt | Refused — localhost only |
| Wordfence WAF | Firewall status page | Enabled and Protecting |
| WP 2FA | Login flow | OTP required after password |
| xmlrpc.php | Direct URL access | 403 Forbidden |
| HTTPS / TLS | Browser padlock + `curl -I` | Valid cert, HTTP 301 redirects |
| CloudWatch alarm | CPU spike during testing | Alert triggered at 80% |
| Datadog logs | Logs view in Datadog UI | Apache access logs visible |
