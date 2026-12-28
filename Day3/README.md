# Day 3 — VM Images, Snapshots, Load Balancing & Scale Sets

Creating images from VMs (Generalized vs Specialized), cloning via snapshots, and scaling with Application Gateway + VMSS.

## 📄 Contents

| File | Description |
|------|-------------|
| `day3.txt` | Full lab walkthrough for Day 3 |

## 🧠 Topics Covered

- **Create an Image from a VM** — Capture → Image → share to **Azure Compute Gallery** (`reyagallery`, image definition `reyaimgdef`, version 1.0.0)
- **Generalized vs Specialized images**
  - **Generalized** → template-ready; machine-specific identity removed; original VM cannot be restarted; admin user/hostname can be set on new VMs
  - **Specialized** → exact copy; original VM keeps running; no re-config on new VMs
- **Alternative image path** — Disk → Snapshot → Create Disk → Create VM (clone method)
- **Replication options** — Standard HDD/SSD, Premium SSD storage SKUs; replica count and regions

## 🧪 Labs

1. Capture a **Generalized image** into Azure Compute Gallery and deploy a new VM from it
2. Capture a **Specialized image** and verify the source VM still starts
3. Clone a VM via **Snapshot → Managed Disk → VM**
4. **2 public VMs with custom-data (cloud-init) + Application Gateway Load Balancer**
   - Separate LB subnet, NSG inbound rule for ports `65200-65535` (`AllowGatewayManagerInbound`)
   - Backend pool with both VMs, HTTP:80 listener and routing rule
   - Public IP DNS label: `myapp.centralindia.cloudapp.azure.com`
5. **Virtual Machine Scale Set (VMSS)**
   - Uniform orchestration mode, autoscale, Ubuntu, B1s
   - Backend of the Application Gateway + application health monitoring

## ✅ Key Takeaways

- Generalized images are for golden templates (cannot start source VM again)
- Specialized images preserve exact state for backup/migration
- Application Gateway v2 requires NSG ports 65200–65535 open to reach backends
