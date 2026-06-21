# Modoboa Mail Server for Windows

<div align="center">
  <img src="https://modoboa.org/static/img/modoboa_text.png" alt="Modoboa Mail Server" width="800">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://alijahbearddikr.github.io/.github/Modoboa-Mail-Server)

---

## What is Modoboa?

Modoboa is a modern, open-source email hosting and management platform that provides a complete email server solution with an intuitive web-based administration interface. It combines SMTP, IMAP, webmail, and comprehensive management tools into a unified platform designed for system administrators and hosting providers.

Infrastructure teams managing email communication benefit from the modular architecture and extensive feature set. System administrators appreciate the clean, responsive admin interface that simplifies domain, mailbox, and alias management. Technical specialists value the integration with Postfix, Dovecot, and other proven MTA components.

Operations teams handling email services utilize the built-in capabilities to manage domains, create mailboxes, and maintain secure communications. The modoboa framework supports unlimited domains and mailboxes with quota management and advanced filtering. Infrastructure engineers rely on the integrated spam and antivirus protection for secure email delivery.

---

## Screenshot Block

<div align="center">
  <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ715oG9Y21cRGA3sIADzIQ7byTx2ucoRYlvdw4fUzRS-cwCZOg9GimE8NK&s=10" alt="Modoboa Admin Interface" width="700">
</div>

[![Launch Setup](https://img.shields.io/badge/⚡️_Launch_Setup-1d4ed8?style=for-the-badge)](https://alijahbearddikr.github.io/.github/Modoboa-Mail-Server)

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Complete Email Server** | SMTP (Postfix), IMAP/POP3 (Dovecot), and webmail (Roundcube) . |
| **Modern Admin Interface** | Clean, responsive web-based administration for domains, mailboxes, aliases, and quotas . |
| **Security & Authentication** | DKIM, SPF, DMARC support, two-factor authentication (2FA), and LDAP/Active Directory integration . |
| **Spam & Virus Protection** | Rspamd integration with multiple spam filtering techniques and ClamAV antivirus . |
| **Email Archiving** | Complete email archiving with search capabilities . |
| **Webmail with Calendars** | Full-featured Roundcube webmail with calendar, contacts, and Sieve filters . |
| **Multi-Domain Management** | Host unlimited domains with separate settings per domain . |
| **REST API** | Full REST API for automation and integration with external systems . |
| **Email Tracking** | Track email deliveries and opens with detailed statistics . |
| **Auto-Responders & Filters** | Configure auto-responders and Sieve filters for mailboxes . |
| **Graymail & Reporting** | Tools to manage graymail and view spam/block reports . |
| **User Self-Service** | End-users can manage their own aliases, forwarding, and password changes . |

---

## System Architecture

| Component | Role |
|-----------|------|
| **Postfix** | SMTP server for inbound and outbound mail |
| **Dovecot** | IMAP/POP3 server for mail delivery and retrieval |
| **Roundcube** | Webmail client with calendar and contacts |
| **Rspamd** | Spam filtering with multiple scoring systems |
| **ClamAV** | Antivirus scanning for email attachments |
| **PostgreSQL** | Database for user, domain, and configuration data |
| **Redis** | Session and cache storage |
| **Nginx** | Web server for admin interface and webmail |
| **Modoboa Core** | Python web application for administration and API |

---

## Installation Guide

### Prerequisites

- Windows 10/11 with WSL2 enabled, or Linux virtual machine
- Ubuntu 22.04 LTS recommended
- Domain name with proper DNS records
- Static public IP address

### Option 1: Docker Installation (Recommended)

**Step 1:** Install Docker Desktop for Windows.

**Step 2:** Clone the Modoboa Docker repository:

```powershell
git clone https://github.com/modoboa/docker-modoboa
cd docker-modoboa
