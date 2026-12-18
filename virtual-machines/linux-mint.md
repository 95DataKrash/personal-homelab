# Linux Mint VM

## Purpose
My study and Linux practice machine. I use it to read the HTB Academy courses and to get comfortable with the Linux environment (desktop, terminal, file system, package management). Hands-on attacks are done from Kali, not from this VM.

## Specs

| Setting | Value |
|---------|-------|
| Hypervisor | Oracle VirtualBox 7.2.24 |
| Linux Mint Version | 22.3 |
| Desktop environment | Cinnamon |
| Base Memory (RAM) | 8192 MB |
| Processors | 4 |
| Video Memory (VRAM) | 128 MB |
| Disk | 25 GB |
| Network Mode | NAT |

## Installation
1. Downloaded the Linux Mint (Cinnamon) ISO from the official site (linuxmint.com).
2. Created a new VM in VirtualBox with the specs above.
3. Booted the ISO and ran the installer.
4. Ran the first update: `sudo apt update && sudo apt upgrade -y`
5. I decided to clone the finished VM to keep a clean copy.

## How I use it
- Read HTB Academy course material.
- Practice everyday Linux tasks and terminal commands.

## Problems I hit
- none yet

## What I learned
- Common everyday Linux commands such as `ls`, `cd`, `sudo`, `rm`, `curl`, `nano`...
- Difference between the desktop (Cinnamon) and the terminal, and when I use each.
- There are different shells, such as bash and zsh.
- Mint is on NAT only, so it can't reach my Ubuntu server.

## Ideas/Next steps
- Look into what a kernel is.

## References
- Linux Mint docs: https://linuxmint.com/documentation.php