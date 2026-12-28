# ☁️ Azure with Multicloud — Hands-on Notes (Day 1 – Day 9)

A structured collection of Microsoft Azure learning notes and hands-on lab walkthroughs.
Each `DayX` folder contains the theory notes (`.txt`) and the step-by-step portal/CLI labs completed during that session, along with screenshots and example project zips.

> 💡 **New here?** Start with [Day 1](Day1/README.md) — it covers Azure accounts, regions, the management hierarchy (Tenant → Management Group → Subscription → Resource Group → Resources) and Entra ID / RBAC basics.

---

## 📚 Table of Contents

| Day | Topic | Highlights |
|-----|-------|------------|
| [Day 1](Day1/README.md) | Azure Fundamentals | Free account, regions & AZs, ARM, Entra ID, RBAC & custom roles |
| [Day 2](Day2/README.md) | Virtual Machines | VNET, NSG, public/private VMs, Windows VM + RDP, Bastion |
| [Day 3](Day3/README.md) | VM Images & Scaling | Generalized vs Specialized images, snapshots, Load Balancer, VMSS |
| [Day 4](Day4/README.md) | Networking Deep Dive | Subnets, Route Tables, NAT Gateway, VNet Peering, LB types, Backup |
| [Day 5](Day5/README.md) | App Service & Storage | GitHub CI/CD deployment, Blob storage, SAS, versioning, Function App |
| [Day 6](Day6/README.md) | Front Door & File Sync | App Service + Front Door, Azure File Sync, Static Website + CDN, Queues |
| [Day 7](Day7/README.md) | Containers & Databases | ACI, ACR, Container Apps, GitHub CI/CD, MySQL & PostgreSQL |
| [Day 8](Day8/README.md) | Kubernetes & Monitoring | AKS, kubectl, GitHub Actions → AKS, Azure Monitor, Runbooks |
| [Day 9](Day9/README.md) | DevOps & IaC | Azure DevOps pipelines, self-hosted runners, Terraform |

---

## 📁 Repository Structure

```
.
├── README.md                  # This file
├── .gitignore
├── Day1/                      # Azure fundamentals, Entra ID, RBAC
│   ├── day1.txt
│   ├── 1.png                  # Azure vs AWS comparison
│   ├── 3.png                  # Management hierarchy
│   └── README.md
├── Day2/                      # Virtual Machines & networking basics
│   ├── Day2.txt
│   ├── 4.png                  # VNET / Subnet / LB / Bastion diagram
│   ├── 5.png                  # VM sizes, disks, networking, availability
│   ├── 6.png                  # Availability sets, ARM, backup, pricing
│   └── README.md
├── Day3/                      # VM images, snapshots, load balancing, VMSS
├── Day4/                      # Subnets, routing, NAT, peering, backup
├── Day5/                      # App Service, Storage, Function App (zip)
├── Day6/                      # Front Door, File Sync, CDN, Queues (zip)
├── Day7/                      # ACI, ACR, Container Apps, MySQL/PostgreSQL
├── Day8/                      # AKS, Azure Monitor, CI/CD to AKS
└── Day9/                      # Azure DevOps pipelines, Terraform
```


## 🧾 Notes

- Files are plain `.txt` learning notes / lab walkthroughs written during the session.
- Images (`.png`) are comparison sheets and architecture diagrams used in the labs.
- The `.zip` files are example lab projects (Azure Function App, Azure Queues) with notes and sample HTML/scripts inside.
