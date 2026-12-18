# Lab Architecture

## Overview
Three VMs on one host machine, running in VirtualBox. Kali attacks the Ubuntu Server over a private network, and Mint is kept separate for study.

## Network diagram

```mermaid
flowchart TB
    Internet((Internet))
    Mint["Linux Mint<br/>(study)"]
    Kali["Kali Linux<br/>192.168.56.102"]
    Ubuntu["Ubuntu Server<br/>192.168.56.101"]
    HO{{"Host-only network<br/>192.168.56.0/24"}}

    Internet ---|"NAT (only adapter)"| Mint
    Internet ---|"Adapter 1: NAT"| Kali
    Internet ---|"Adapter 1: NAT"| Ubuntu
    Kali ---|"Adapter 2"| HO
    Ubuntu ---|"Adapter 2"| HO
```

## Network summary

| VM | Adapter 1 | Adapter 2 | Lab IP |
|----|-----------|-----------|--------|
| Kali Linux | NAT | Host-only | 192.168.56.102 |
| Ubuntu Server | NAT | Host-only | 192.168.56.101 |
| Linux Mint | NAT | none | none |

## Design decisions
- **Host-only network:** keeps traffic between Kali and the Ubuntu server on a private network, so my attacks on it stay off my home network.
- **NAT on every VM:** gives internet access for updates and for HTB Academy.
- **Mint has no Host-only adapter:** it's a study machine, so it can't reach the lab.

## Details per machine
- [Kali Linux](../virtual-machines/kali-linux.md)
- [Ubuntu Server](../virtual-machines/ubuntu.md)
- [Linux Mint](../virtual-machines/linux-mint.md)