# Kali Linux VM

## Purpose
My main attack machine. I use it to work through HTB Academy machines for my CPTS modules, and I'll use it to attack my own Ubuntu Server so I can learn how attacks work and how to defend against them.

## Specs

| Setting | Value |
|---------|-------|
| Hypervisor | Oracle VirtualBox 7.2.24 |
| Kali version | 2026.3 |
| Base Memory (RAM) | 6144 MB |
| Processors | 3 |
| Video Memory (VRAM) | 128 MB |
| Disk | 80 GB |
| Network Mode | Adapter 1 : NAT / Adapter 2 : Host-only Adapter |

## Installation
1. Downloaded the Kali ISO from the official site (kali.org).
2. Created a new VM in VirtualBox and allocated the specs above.
3. Booted the ISO and ran the installer.
4. Ran the first update: `sudo apt update && sudo apt full-upgrade -y`
5. Cloned the finished VM to keep a clean copy in case I break the working one.

## How to use it
- Connect to HTB Academy targets for CPTS modules.
- Attack my own Ubuntu Server (see [ubuntu.md](ubuntu.md)) to practice and then fix what I find.

## Problems I hit
- none yet

## What I learned
- NAT = internet and updates, Host-only = private link to the Ubuntu VM.
- Putting both VMs on a Host-only network keeps my Ubuntu Server reachable only from my host and Kali, not from my home network. This reduces exposure, but it doesn't remove all risk.
- Base Memory refers to the VM's RAM, Video Memory refers to its VRAM.
-Keeping a clean install (or cloning a VM) helps save time when I break something.
- Kali comes with preinstalled tools such as Nmap, Burp Suite, Metasploit, John the Ripper...

## Ideas/Next steps
- Learn how malware works by studying it in a separate, isolated VM (no internet, no shared folders), not only on my Kali VM.

## References
- Kali docs: https://kali.org/docs/