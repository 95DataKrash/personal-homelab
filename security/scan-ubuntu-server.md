# Scan 1: Ubuntu Server

- Date: 18/12/2026 (dd/mm/yyyy)
- Target: 192.168.56.101 (from Kali, 192.168.56.102)

## Goal
Find out which ports and services my Ubuntu Server exposes.

## Prediction (written before scanning)

| Port | Expected service | Why I think so |
|------|------------------|----------------|
| 80 | http | Default port for a website/web server |
| 22 | ssh | Default port for ssh |

Other guesses: none yet.

## Command
`nmap -sC -sV 192.168.56.101`

- `nmap`: the port-scanning program.
- `-sC`: runs Nmap's default scripts (NSE), which collect extra details such as the web page title.
- `-sV`: detects the service and version behind each open port.
- `192.168.56.101`: the target's IP address.

## Result

```
22/tcp open ssh     OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (Ubuntu Linux; protocol 2.0)
80/tcp open http    nginx/1.28.3 (Ubuntu)
http-title: my-homelab
http-server-header: nginx/1.28.3 (Ubuntu)
```

## Comparison
- **What matched my prediction:** both ports I predicted (22 and 80) were open, and nothing else was open among the 1000 most common ports.
- **What surprised me:** `-sV` revealed exact versions (OpenSSH 10.2p1, nginx/1.28.3). Versions let an attacker look up known vulnerabilities (CVEs), and let a defender know what to update.

## What I learned
- `-sV` is very useful and I should use it more often.
- A scan leaves traces. The server doesn't alert me, but its logs record everything:
  - Nginx's access log (`/var/log/nginx/access.log`) recorded each HTTP request from Kali (192.168.56.102), with the User-Agent "Nmap Scripting Engine", which identifies the tool.
  - Nmap tried several HTTP methods (OPTIONS, GET, POST, HEAD, PROPFIND), an unusual one (UUZF), and odd paths such as `/HNAP1`. Nginx mostly answered 404 or 405 errors.
  - SSH's log (`sudo journalctl -u ssh`) recorded connections from 192.168.56.102 with errors like "Protocol major versions differ" and "no matching key exchange method found". Nmap's probes aren't normal SSH clients, so SSH rejected them.
- A default scan checks only the 1000 most common ports, so a service on an unusual port would be missed.

## Defense ideas
- Keep the services (OpenSSH, Nginx) and the system updated.
- Hide the Nginx version: the scan showed `nginx/1.28.3 (Ubuntu)` in the server header.
- Limit what's exposed with a firewall (`ufw`) and close services I don't need.
- Monitor the logs (`access.log`, `journalctl -u ssh`) to notice scans. I can't stop someone from scanning, but I can detect it.

## Next steps
- Re-scan all 65535 ports to look for services on unusual ports.