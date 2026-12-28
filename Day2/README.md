# Day 2 — Virtual Machines & Networking Basics

Hands-on creation of public/private VMs, VNETs, NSGs, Windows VM with RDP and Bastion access.

## 📄 Contents

| File | Description |
|------|-------------|
| `Day2.txt` | Full lab walkthrough — Resource Group, VNET, Public VM, Windows VM, Bastion |
| `4.png` | VNET / Subnet / VMSS / Load Balancer / Bastion architecture diagram and AWS↔Azure terminology notes |
| `5.png` | VM sizes, disk types, networking components, availability (Zones, Sets, VMSS) |
| `6.png` | Availability Set (Fault/Update Domains), ARM, Azure Monitor, Backup & Site Recovery, pricing options |

## 🧠 Topics Covered

- **VM fundamentals** — VM series/sizes (General Purpose, Compute/Memory/Storage Optimized), OS disk vs Data disk vs Temporary disk
- **VM images** — marketplace images, custom images, Azure Compute Gallery
- **Availability**
  - Availability Zones — physically separate datacenters inside a region
  - Availability Sets — Fault Domains (physical racks) + Update Domains (reboot batches)
  - Virtual Machine Scale Sets (VMSS) — auto-scaling identical VMs
- **Networking** — VNET, Subnet, NIC, Public IP, NSG (firewall with inbound/outbound rules)
- **Pricing** — Pay-As-You-Go, Reserved Instances, Spot VMs, Savings Plan

## 🧪 Labs

1. **Create a Resource Group** (`Mumbai-RG`, Central India)
2. **Create a VNET** (`mumbai-vnet`, 192.168.0.0/16) with subnet `Mumbai-Subnet` (192.168.1.0/24) and NSG `Mumbai-NSG`
3. **Create a Public VM** (`VM-Public`, Ubuntu 24.04, Standard_B1s, SSH key auth) → add inbound SSH rule on NSG → connect with **MobaXterm**
4. **Private VM extra task** — subnet with *Enable private subnet* on, VM without public IP → hop through the public VM to SSH into it; observe no internet without NAT
5. **Windows VM task** — Windows Server 2025, RDP access, add a 4 GB managed data disk, online-resize via Disk Management
6. **Private VM via Bastion** — connect to a VM without public IP using Azure Bastion
