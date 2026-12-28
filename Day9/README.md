# Day 9 — Azure DevOps Pipelines & Terraform with Azure

End-to-end Azure DevOps project (service connections, self-hosted agent, pipeline to AKS) and Azure infrastructure as code with Terraform.

## 📄 Contents

| File | Description |
|------|-------------|
| `Azure DevOps Project.txt` | Azure DevOps org/project setup, CLI-created ACR/AKS, service connections, self-hosted runner, pipeline YAML |
| `Terraform with Azure.txt` | Install Azure CLI + Terraform on Ubuntu VM, clone repo, init/plan/apply/destroy |

## 🧠 Topics Covered

### Azure DevOps
- Organization → Projects → Repos / Pipelines / Boards
- **Service connections**: Azure Resource Manager (workload identity federation), Kubernetes (AKS), Docker Registry (ACR with workload identity)
- **Self-hosted agent** — downloaded and configured on an Ubuntu VM (needed when hosted parallelism is unavailable)
- Pipeline stages: `Docker@2` buildAndPush → `KubernetesManifest@1` deploy

### Terraform
- Install: apt + HashiCorp repo; verify `terraform version`
- Typical repo layout: `provider.tf`, `versions.tf`, `variables.tf`, `terraform.tfvars`, `network.tf`, `security.tf`, `compute.tf`, `outputs.tf`, `README.md`
- Workflow: `terraform init` → `plan` → `apply --auto-approve` → `destroy --auto-approve`

## 🧪 Labs

1. Sign up to **Azure DevOps**, create organization + project `reyadevops`
2. Create resources from **Cloud Shell**:
   ```bash
   az group create -l centralindia -n reya-devops-rg
   az acr create -g reya-devops-rg -n reyadevopsacr --sku Basic
   az aks create -g reya-devops-rg -n reyaaks -c 2 --attach-acr reyadevopsacr --generate-ssh-keys
   az aks get-credentials -g reya-devops-rg -n reyaaks --overwrite-existing
   ```
3. Create **service connections**: `reyaz-azuredevops-connection` (ARM), `reyaaks-default` (Kubernetes), `reyadevopsacr` (Docker Registry)
4. Create pipeline from GitHub repo → run build & deploy stages
5. **Self-hosted agent** — create PAT, install agent (`./config.sh`, `./svc.sh install/start`), install Docker on VM
6. Terraform on Ubuntu VM:
   ```bash
   git clone https://github.com/ReyazShaik/azure-terraform-new.git
   terraform init && terraform plan && terraform apply --auto-approve
   ```
