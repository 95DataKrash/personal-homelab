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
| IP address (lab only) | 192.168.56.102 (Host-only, assigned by DHCP) |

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

### Kali couldn't reach the Ubuntu server (Host-only adapter down)
- **Symptom:** `ip -br a` showed `eth0` UP (NAT, 10.0.2.15) but `eth1` DOWN with no IP, so I couldn't reach 192.168.56.101.
- **Diagnosis:** checked `ip -br a`, `nmcli device status` and `ip link show eth1`. Bringing up a new profile failed with "No suitable device found", because the profile was tied to `eth1`, which had no link.
- **Cause:** the "Virtual Cable Connected" was unchecked.
- **Fix:** ticked the cable option under Adapter 2 in VirtualBox.
- **Result:** `eth1` got 192.168.56.102 and `ping -c 3 192.168.56.101` works.
- **What I learned:** NAT (`eth0`) gives internet access and the same address on every VM. Host-only (`eth1`) is the private link between Kali and the server. When an interface is down, check the link first, then the connection profile, then the VirtualBox settings.

### Nmap crashed with a DNS resolver error
- **Symptom:** `nmap 192.168.56.101` (with or without `-sC -sV`) stopped at once with `massdns.cc:763: bool DNS::ResolverImpl::resolve_nsock(): Assertion 'new_reqs.empty()' failed.` and `zsh: abort`.
- **Diagnosis:** the target was reachable (ping worked), and the crash happened even without extra options. The error is inside Nmap's DNS resolver code, so it isn't about my scan options.
- **Cause:** unknown. The same command worked on 18/12.
- **Fix:** ran Nmap with `-n`, which turns off DNS lookups.
- **Result:** the scan ran normally.
- **What I learned:** by default Nmap tries to look up a name for each IP (reverse DNS). `-n` skips that step, which also makes scans faster.

## What I learned
- NAT = internet and updates, Host-only = private link to the Ubuntu VM.
- Putting both VMs on a Host-only network keeps my Ubuntu Server reachable only from my host and Kali, not from my home network. This reduces exposure, but it doesn't remove all risk.
- Base Memory refers to the VM's RAM, Video Memory refers to its VRAM.
- Keeping a clean install (or cloning a VM) helps save time when I break something.
- Kali comes with preinstalled tools such as Nmap, Burp Suite, Metasploit, John the Ripper...

## Ideas/Next steps
- Learn how malware works by studying it in a separate, isolated VM (no internet, no shared folders), not only on my Kali VM.
- Study DNS basics, and find out why Nmap's DNS lookup crashed.

## References
- Kali docs: https://kali.org/docs/