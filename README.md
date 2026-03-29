# AWS WordPress Hardening — Defence-in-Depth Cloud Deployment

**Module:** Cloud Architecture and Security   
**Date:** March 2026  
**Platform:** AWS Academy (EC2, IaaS)  
**Status:** Fully deployed and hardened ✅

---

## Overview

End-to-end deployment and hardening of a WordPress CMS on AWS EC2 using a defence-in-depth security model. Starting from a default, insecure LAMP stack installation, the system was progressively hardened across five security layers — infrastructure, transport, host, application, and monitoring — mapped against the OWASP Top 10 framework.

## Architecture

```
Internet → AWS Security Groups → EC2 Instance (Linux)
                                      │
                          ┌───────────┴───────────┐
                          │    firewalld (host)    │
                          │    Apache (web server) │
                          │    PHP                 │
                          │    WordPress (CMS)     │
                          │    MariaDB (database)  │
                          └───────────┬───────────┘
                                      │
                          ┌───────────┴───────────┐
                          │  AWS CloudWatch        │
                          │  Datadog Agent v7      │
                          └───────────────────────┘
```

## Security Layers

| Layer | Controls | OWASP Coverage |
|-------|---------|----------------|
| Infrastructure | AWS Security Groups, firewalld | A01, A05, A10 |
| Transport | TLS via Let's Encrypt/Certbot, HTTP→HTTPS 301 redirect | A02 |
| Host | SSH hardening (RSA-4096, no root, MaxAuthTries=3), Fail2Ban, Apache hardening, MariaDB hardening | A01, A02, A05, A07 |
| Application | Wordfence WAF, WP 2FA (TOTP), xmlrpc.php blocked, file editing disabled, strict file permissions, auto-updates | A01, A03, A05, A06, A07, A08 |
| Monitoring | AWS CloudWatch (CPU >80% alarm), Datadog Agent v7 (Apache logs, NPM, custom alerts) | A09 |

## Deployment Phases

1. **Phase 1** — EC2 launch, key pair, security groups, Elastic IP
2. **Phase 2** — SSH connection, LAMP stack installation (Apache, PHP, MariaDB), file permissions
3. **Phase 3** — WordPress deployment, database setup, wp-config.php hardening, salt keys
4. **Phase 4** — Infrastructure hardening: SSH config, firewalld, Fail2Ban, Apache headers, CloudWatch
5. **Phase 5** — Application hardening: Wordfence, WP 2FA, xmlrpc block, file permission lockdown
6. **Phase 6** — Datadog monitoring, DuckDNS domain, Let's Encrypt TLS, HTTPS enforcement

## Key Security Configurations

### SSH Hardening (`/etc/ssh/sshd_config`)
```bash
PermitRootLogin no
PasswordAuthentication no
MaxAuthTries 3
```

### Fail2Ban — WordPress Jail (`/etc/fail2ban/jail.local`)
```ini
[wordpress]
enabled = true
filter = wordpress
logpath = /var/log/httpd/access_log
maxretry = 5
bantime = 3600
```

### Apache Security Headers
```apache
ServerTokens Prod
ServerSignature Off
Header always set X-Frame-Options "SAMEORIGIN"
Header always set X-Content-Type-Options "nosniff"
Header always set X-XSS-Protection "1; mode=block"
```

### xmlrpc.php Block (`.htaccess`)
```apache
<Files xmlrpc.php>
  Order Deny,Allow
  Deny from all
</Files>
```

### wp-config.php Hardening
```php
define('DISALLOW_FILE_EDIT', true);
// Unique salt keys generated via https://api.wordpress.org/secret-key/1.1/salt/
```

## Security Testing Results

| Test | Method | Result |
|------|--------|--------|
| Port scan | Nmap | Only ports 22, 80, 443 exposed. Port 3306 filtered. |
| SSH brute-force | Fail2Ban monitoring | IP banned after 3 failed attempts |
| xmlrpc.php access | Browser | 403 Forbidden |
| HTTP access | Browser | 301 redirect to HTTPS |
| WordPress login | WP 2FA | TOTP required after password |
| WAF status | Wordfence | Enabled and Protecting |
| CPU alert | Datadog | Alert fires at >80% CPU |

## Risk Assessment Summary

| Finding | Risk | Mitigation Status |
|---------|------|------------------|
| Port 22 public exposure | Medium | Partially mitigated — Security Groups + Fail2Ban |
| SSH credential management | Low | Mitigated — RSA-4096 key only |
| Database lateral movement | Low | Mitigated — bound to localhost, dedicated WP user |
| WordPress plugin supply chain | Medium | Mitigated — Wordfence WAF, auto-updates |
| Monitoring visibility gap | Medium | Partially mitigated — Datadog + CloudWatch alerts |
| Single-AZ architecture | High | Partially mitigated — future: Multi-AZ + ALB |

## Screenshots

See `screenshots/` folder for evidence of each phase.

---

*All testing conducted within the authorised AWS Academy environment.*
