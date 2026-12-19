# Web Server (Nginx)

## What it is
Nginx is a web server: it receives HTTP requests and sends back web pages.

## Where it runs
- Ubuntu Server VM (see [ubuntu.md](../virtual-machines/ubuntu.md)).
- Reachable from Kali at http://192.168.56.101

## Installation
1. Installed with: `sudo apt install nginx`.
2. Checked that it's running: `sudo systemctl status nginx`.
3. Opened the IP in a browser (or `curl http://192.168.56.101`) to see the default page.

## Important files and commands

| What | Path or command |
|------|-----------------|
| Website files | `/var/www/html` |
| Configuration | `/etc/nginx/` |
| Access log | `/var/log/nginx/access.log` |
| Error log | `/var/log/nginx/error.log` |
| Test the config | `sudo nginx -t` |
| Apply changes | `sudo systemctl reload nginx` |

## My website
- A single front page titled "my-homelab".

## Security notes
- My scan showed the server header `nginx/1.28.3 (Ubuntu)`, which reveals the version and the OS. Every request, including Nmap's, is logged in `access.log` (see [the scan note](../security/scan-ubuntu-server.md)).

## Problems I hit
- none yet.

## What I learned
- I can edit the front page with `sudo nano /var/www/html/index.html`.

## Ideas/Next steps
- Try hiding the Nginx version number, checking whether a firewall is enabled (`sudo ufw status`), keeping the system updated.
- Look up the Nginx directive `server_tokens`.

## References
- Nginx docs: https://nginx.org/en/docs/