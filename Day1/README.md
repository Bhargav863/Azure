# Day 1 — Azure Fundamentals

Azure account types, global infrastructure, the management hierarchy and identity basics (Entra ID + RBAC).

## 📄 Contents

| File | Description |
|------|-------------|
| `day1.txt` | Full theory + lab notes for Day 1 |
| `1.png` | Azure vs AWS comparison — market share, launch year, regions, AZs, regional pairing, account types |
| `3.png` | Management hierarchy — Tenant → Management Group → Subscription → Resource Group → Resource, and ARM / Resource Providers |

## 🧠 Topics Covered

- **Azure free account** vs pay-as-you-go: $200 credit (30 days), 20+ free services (12 months), 65+ always-free services
- **Azure Regions & Availability Zones** — Central India (Pune, 3 AZs), South India (Chennai, no AZ), West India (Mumbai, no AZ), regional pairing (Central India ↔ South India)
- **Management hierarchy**
  - `Tenant` (Microsoft Entra ID) → `Management Group` → `Subscription` → `Resource Group` → `Resources`
- **Azure Resource Manager (ARM)** — the management layer; requests flow: Portal / CLI / PowerShell / SDK → ARM → Resource Providers → Resources
- **Resource Groups** — logical containers, lifecycle management (delete RG = delete everything inside), RBAC scope, tagging & billing
- **Microsoft Entra ID** (formerly Azure AD) — identity boundary, users & groups, default `onmicrosoft.com` domain
- **Identity vs Access** — Authentication (Users & Groups) vs Authorization (RBAC roles)
- **Two kinds of roles**
  - Entra ID roles: Global Administrator, User Administrator, Groups Administrator, Application Administrator, Billing Administrator, Security Administrator
  - Azure RBAC roles: Owner, Contributor, Reader, User Access Administrator + service-specific roles (VM Contributor, Storage Account Contributor, Network Contributor…)
- **Custom roles** — JSON definition with `Actions`, `NotActions`, `DataActions`, `AssignableScopes` (example: *VM Start Stop Operator*)

## 🧪 Lab

- Tour of the Azure Portal
- Create a user (`testuser@<tenant>.onmicrosoft.com`) in Entra ID
- Create a group; observe default (no-role) user permissions
- Assign **User Administrator** role → login as the user
- Delete a user and restore it
- Bulk user creation via Excel template
- Per-user MFA enablement

## ✅ Key Takeaways

- Tenant → Management Group → Subscription → Resource Group → Resources
- ARM = the "brain" — all requests go through it before reaching Resource Providers
- Entra ID roles manage *identities*; Azure RBAC roles manage *resources*
