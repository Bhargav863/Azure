# Day 5 — Azure App Service, Azure Storage & Azure Function App

PaaS web app deployment with GitHub Actions, deep dive into Storage (blobs, tiers, RBAC-free access via SAS) and serverless Function App notes.

## 📄 Contents

| File | Description |
|------|-------------|
| `Azure App Service.txt` | App Service theory + lab: deploy Python app from GitHub, deployment slots, WordPress |
| `Azure Storage.txt` | Complete Azure Storage notes + lab: storage account, containers, tiers, redundancy, versioning, SAS |
| `4.Azure Function App.zip` | Azure Function App notes and sample HTML/JS (attendance app) — extract to view |

### Inside `4.Azure Function App.zip`

- `Azure Function App.txt` — Function App walkthrough
- `getAttendance.txt`, `getAttendanceSummary.txt`, `markAttendance.txt` — function code/notes
- `index.html`, `index - working.html`, `index - Copy.html` — sample front-end

## 🧠 Topics Covered

### Azure App Service
- Fully managed platform for web apps / APIs (AWS Elastic Beanstalk equivalent)
- Deploy from GitHub via **Deployment Center** (builds a GitHub Actions workflow)
- Deployment slots (prod/dev/test swap)
- Fix for auth errors: enable *SCM Basic Auth Publishing Credentials*

### Azure Storage
- **Storage account types** — General Purpose v2, Block Blob, FileStorage, Premium
- **Storage services** — Blobs, Tables, Queues, Files, Disks
- **Blob types** — Block blobs (files), Append blobs (logs), Page blobs (VHDs)
- **Access tiers** — Hot / Cool / Cold
- **Redundancy** — LRS, ZRS, GRS, RA-GRS, GZRS / RA-GZRS
- **Static website hosting** — `$web` container, one site per storage account
- **Blob versioning & snapshots** — account-level versioning vs blob-level snapshots
- **Soft delete** — delete & undelete containers/blobs
- **SAS tokens** — account / service / user-delegation SAS (pre-signed URL equivalent)

## 🧪 Labs

1. Create App Service (Python 3.14, Linux, Premium V4) and wire **GitHub Deployment Center** → auto-generated GitHub Actions
2. Create a **Storage Account** (`storagelabreya…`, Standard, LRS) + container + upload block blobs
3. Make container public (Blob vs Container access levels) and test URLs
4. Enable **Static Website Hosting** and serve `index.html` from `$web`
5. Enable **blob versioning**, overwrite & delete a blob, restore a previous version
6. Generate a **SAS URL** for a blob and access it
7. Delete and undelete a container (soft delete)
8. Open the storage account in **Storage Explorer**
