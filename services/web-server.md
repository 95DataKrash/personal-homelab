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
- Not built yet, see Ideas/Next steps.

## Security notes
- none yet.

## Problems I hit
- none yet.

## What I learned
- nothing yet.

## Ideas/Next steps
- Try hiding the Nginx version number, checking whether a firewall is enabled (`sudo ufw status`), keeping the system updated.
- Attack the server from Kali, then read the access log to see what my own scan looked like from the defender's side.

## References
- Nginx docs: https://nginx.org/en/docs/