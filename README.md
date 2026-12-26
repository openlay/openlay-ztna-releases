# OpenLay ZTNA server

This repository holds the install files for the OpenLay ZTNA server: the Controller, which serves the admin page, and a gateway on the same machine. The source code is not here.

## What you need

- A server with Rocky Linux 9 or AlmaLinux 9, or Ubuntu 24.04 or newer, on x86_64 or ARM64.
- A fixed public IP address, and a DNS A record that leads to it, such as `vpn.company.com`. If the domain is on Cloudflare, set this record to **DNS only**: devices can't connect through Cloudflare's proxy.
- Three ports open to everyone, and not used by anything else on the server: TCP 80, where Let's Encrypt checks the domain; TCP 443 for the Controller; and UDP 443 for the gateway.

## Install

Run this on the server, with your own domain at the end:

```bash
curl -fsSL https://github.com/openlay/openlay-ztna-releases/releases/latest/download/install-release.sh | sudo sh -s -- vpn.company.com
```

It downloads the programs for the server's processor, checks them against `SHA256SUMS`, sets up PostgreSQL and a certificate from Let's Encrypt, and starts OpenLay.

At the end it prints an admin code. Open `https://vpn.company.com`, enter the code, choose a name and password, then add a security key such as a YubiKey. Keep the code safe: whoever has it can do anything.

## Update

Run the same command again. The database, the certificates and the settings stay. The database is saved in `/root` first.

## Choose a version

The command above takes the latest version. To take another one, name it twice:

```bash
curl -fsSL https://github.com/openlay/openlay-ztna-releases/releases/download/v0.1.0/install-release.sh | sudo env ZTNA_RELEASE=v0.1.0 sh -s -- vpn.company.com
```
