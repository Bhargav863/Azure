# Day 7 — Containers (ACI, ACR, Container Apps) & Azure Databases

Running containers on Azure without Kubernetes, CI/CD with GitHub Actions, and managed MySQL/PostgreSQL.

## 📄 Contents

| File | Description |
|------|-------------|
| `Azure ACI - Azure Container Instance.txt` | ACI concepts + lab: run a container with public DNS |
| `Azure Container Registry.txt` | ACR creation + Docker/Azure CLI install scripts, build & push image from a VM |
| `Container apps.txt` | Container Apps concepts + first lab (public image, scaling, health probes) |
| `Azure Container app with GitHub CICD- Working.txt` | End-to-end: GitHub Actions → ACR → Container App (service principal, workflow YAML) |
| `Azure Database for MySQL.txt` | Azure Database for MySQL Flexible Server + PostgreSQL Flexible Server labs (Workbench / pgAdmin) |

## 🧠 Topics Covered

- **ACI** — serverless single containers, no orchestration, public IP/VNET, pay per second
- **ACR** — private Docker registry, admin user, `az acr login`, push/pull
- **Container Apps** — serverless container platform with auto-scale (to zero), revisions, ingress
- **CI/CD pipeline** — GitHub push → Actions → build image → push to ACR → `az containerapp update`
- **Managed databases** — MySQL Flexible Server (Burstable B1ms, public access, firewall rules, SSL)

## 🧪 Labs

1. **ACI** — deploy `trainerreyaz/ib-image` with public DNS label, port 80
2. **ACR** — create registry → on a Ubuntu VM install Azure CLI + Docker → `docker build` → `docker push reyaz.azurecr.io/ib-image:v1`
3. **Container App** — create environment, deploy image, scale rules (min 2 / max 10), system-assigned managed identity
4. **GitHub Actions CI/CD**
   - Managed identity + **AcrPull** role on ACR
   - Service principal: `az ad sp create-for-rbac --sdk-auth`
   - Repo secrets: `AZURE_CREDENTIALS`, `ACR_LOGIN_SERVER`
   - Workflow: login → build/push → `az containerapp update`
   - Fix: `az containerapp registry set --identity system`
5. **MySQL Flexible Server** (`mysqlreya`, MySQL 8.0, Burstable B1ms, public access + current IP rule) → connect with MySQL Workbench using SSL CA cert
6. **PostgreSQL Flexible Server** (v17) → connect with pgAdmin 4
7. Backups & restore, read replica (notes)
