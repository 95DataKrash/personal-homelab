# Ubuntu Server VM

## Purpose
Web server running Nginx where I practice web dev. It's also the target I attack from Kali, so I can learn how attacks work and then harden it.

## Specs

| Setting | Value |
|---------|-------|
| Hypervisor | Oracle VirtualBox 7.2.24 |
| Ubuntu Version | 26.04.1 LTS |
| Base Memory (RAM) | 4096 MB |
| Processors | 2 |
| Disk | 30 GB |
| Network Mode | Adapter 1 : NAT / Adapter 2 : Host-only Adapter |
| IP address (lab only) | 192.168.56.101 |

## Installation
1. Downloaded the Ubuntu Server ISO from the official site (ubuntu.com).
2. Created a new VM in VirtualBox with the specs above.
3. Booted the ISO and ran the installer.
4. Ran the first update: `sudo apt update && sudo apt upgrade -y`
5. Cloned the VM to keep a clean copy in case I break the working one. 
6. Installed Nginx: `sudo apt install nginx`

## Services running

| Service | Purpose | Notes |
|---------|---------|-------|
| SSH | Remote access from Kali and my host | [ssh.md](../services/ssh.md) |
| Nginx | Web Server for web dev practice | [web-server.md](../services/web-server.md) |

## Attack and Defense log

| Date dd/mm/yyyy | Attack from Kali | What I found | How I fixed it |
|------|------------------|--------------|----------------|
| 18/12/2026 | Nmap scan (`nmap -sC -sV`) | Ports 22 (OpenSSH) and 80 (Nginx) open, versions visible | Not yet. See [details](../security/scan-ubuntu-server.md) |

## Problems I hit
- none yet

## What I learned
- nothing yet

## Ideas/Next steps
- Create a web file tree (multiple pages).
- Re-scan all ports.
- Harden SSH (see ssh.md).

## References
- Ubuntu Server docs: https://ubuntu.com/server/docs