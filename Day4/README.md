# Day 4 — Networking Deep Dive: Subnets, NAT, Peering, Load Balancing & Backup

End-to-end network architecture lab plus comparison notes on Azure load balancing options and VM backup.

## 📄 Contents

| File | Description |
|------|-------------|
| `day4.txt` | Full lab walkthrough + comparison tables for Day 4 |

## 🧠 Topics Covered

- **Public vs Private subnets** — *Enable private subnet (no default outbound access)* setting explained
- **Route Tables** — custom routes (0.0.0.0/0 → Internet) and subnet association
- **Default Outbound Access (Azure SNAT)** vs **Azure NAT Gateway**
  - SNAT: automatic, shared/limited ports, unpredictable outbound IPs, free
  - NAT Gateway: explicit, static public IP(s), 65,000 ports per IP, recommended for production
- **NSG outbound rules** — blocks internet with a DENY rule on service tag `Internet`
- **Load balancer types comparison**

| Service | Layer | Scope | WAF | Use Case |
|---------|-------|-------|-----|----------|
| Load Balancer | L4 | Regional | No | VM pools, non-HTTP |
| Application Gateway | L7 | Regional | Yes | Web apps, API routing |
| Front Door | L7 | Global | Yes | Global web apps, CDN-like |
| Traffic Manager | DNS | Global | No | DNS failover/routing |

- **AWS↔Azure equivalents** — Global Accelerator → Traffic Manager + LB; CloudFront → Azure CDN; CloudFront + WAF → Front Door
- **Availability Sets** — Fault Domains & Update Domains (VMs must be created in the set; cannot add existing VMs)

## 🧪 Labs

1. VNET `Mumbai-vnet` (192.168.0.0/16) with **Public Subnet** (192.168.1.0/24) and **Private Subnet** (192.168.2.0/24, no default outbound)
2. Route tables: `Public-RT` (0.0.0.0/0 → Internet) and `Private-RT`, associated to subnets
3. NSG `Mumbai-NSG` with SSH + HTTP rules; public VM & private VM
4. Demonstrate **SNAT internet** on private VM, block it with NSG outbound DENY, then enable internet via **NAT Gateway** (`MumbaiNAT` + `nat-pip`)
5. **Application Gateway** in front of 2 private VMs (lb-subnet + ports 65200–65535 rule)
6. **VNET Peering** — `Mumbai-vnet` ↔ `Ireland-vnet` (192.169.0.0/16), connect from Mumbai private VM to Ireland private VM
7. **Standard Load Balancer lab** — 2 Windows VMs in an Availability Set with IIS, backend pool, health probe, LB rule, DNS label
8. **VM Backup & Restore** — Recovery Services Vault `myvault`, backup policy, backup now, delete VM → restore
