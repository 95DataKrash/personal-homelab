# SSH

## What it is
SSH (Secure Shell) lets me log in to a machine remotely and run commands over an encrypted connection.

## Where it runs
- Server: Ubuntu Server VM (see [ubuntu.md](../virtual-machines/ubuntu.md)).
- Clients: Kali VM and my host machine.
- Reached over the Host-only network 192.168.56.101.

## Installation
1. Installed SSH: `sudo apt install openssh-server`.
2. Checked that it's running: `sudo systemctl status ssh`.

## Connecting
From Kali or my host: `ssh <user>@192.168.56.101`.

## Configuration
- Main config file: `/etc/ssh/sshd_config`.
- After changing it, restart the service: `sudo systemctl restart ssh`.

## Security notes
- `sudo journalctl -u ssh` shows connection attempts. My Nmap scan left errors there (see [the scan note](../security/scan-ubuntu-server.md)).

## Problems I hit
- none yet.

## What I learned
- nothing yet.

## Ideas/Next steps
- Try key-based login, disabling root login, disabling password login (only after confirming key login works, or I can lock myself out).
- Attacks to practice from Kali against this service: port scan, password guessing...

## References
- OpenSSH manual: https://www.openssh.com/manual.html