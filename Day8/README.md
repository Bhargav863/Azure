# Day 8 — AKS, Azure Monitoring & CI/CD to AKS

Kubernetes on Azure, monitoring/alerting with automation, and a GitHub Actions pipeline deploying to AKS.

## 📄 Contents

| File | Description |
|------|-------------|
| `AKS.txt` | AKS cluster creation walkthrough, kubectl setup, nginx deployment + LoadBalancer service |
| `Azure Monitoring.txt` | Azure Monitor, alerts, Grafana dashboards, Workbooks, Automation Account + Runbook lab |
| `CICD GitHub Actions → AKS-new.txt` | GitHub Actions → ACR → AKS pipeline, service principal, cleanup commands |

## 🧠 Topics Covered

- **AKS** — cluster presets, node pools (autoscale, node size), networking (Azure CNI Overlay, Calico), integration with ACR, Prometheus/Grafana monitoring, OIDC + Workload Identity
- **kubectl** — get credentials, `kubectl get nodes/namespaces/pods`, Deployment + Service YAML
- **Azure Monitor** — VM Insights, metric alerts (Percentage CPU threshold), action groups, Grafana dashboards, Workbooks
- **Automation** — Runbook (PowerShell `Stop-AzVM` with managed identity) triggered from an alert action group
- **CI/CD to AKS** — GitHub Actions workflow with `azure/aks-set-context` and `kubectl apply`

## 🧪 Labs

1. **Create AKS cluster** (`reyak8s`, Free tier, 1.33.5, D2ps_v6 node, autoscale 1–1, ACR attached `reyaacr`, Grafana + Prometheus enabled)
2. Ubuntu VM → install Azure CLI + kubectl → `az aks get-credentials` → deploy `nginx` Deployment (2 replicas) + LoadBalancer Service → note AKS-created public LB
3. **Azure Monitor lab**
   - Alert rule on Percentage CPU < 10 (or custom threshold)
   - Automation Account `MyAutomationAccount` + PowerShell runbook `STOPmyVM` (System-assigned identity, Owner on VM)
   - Action group `StopVM_Notifications`: email/SMS + Automation Runbook action
   - Low-CPU alert triggers runbook → VM stops and you get notified
4. **CI/CD GitHub Actions → AKS**
   - Service principal for GitHub: `az ad sp create-for-rbac --name github-actions-aks`
   - Repo secrets: `AZURE_CREDENTIALS`, `RESOURCE_GROUP`, `AKS_CLUSTER_NAME`, `ACR_NAME`
   - Workflow builds with `--platform linux/amd64`, pushes to ACR, sets AKS context, `kubectl apply`
5. Cleanup commands for AKS / ACR / resource group (`az aks delete`, `az acr delete`, `az group delete`)
