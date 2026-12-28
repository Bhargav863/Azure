# Day 6 — Azure Front Door, File Sync, Static Website + CDN & Queues

Global content delivery, hybrid file synchronization and queue messaging.

## 📄 Contents

| File | Description |
|------|-------------|
| `Appservice-AFD.txt` | WordPress on App Service + Azure Front Door (quick create) |
| `Azure File Sync.txt` | File Sync concepts (cloud tiering, sync groups) + full lab |
| `Static Website with CDN.txt` | Blob static website + Azure Front Door/CDN walkthrough |
| `FileSync.png` | Azure File Sync architecture diagram (Azure File Share ↔ local servers, cloud tiering) |
| `6.Azure Queues.zip` | Azure Queue Storage notes + sample HTML/functions — extract to view |

### Inside `6.Azure Queues.zip`

- `Azure Queues.txt` — Queue Storage walkthrough
- `index.html` — sample order page
- `getOrders.txt`, `paceOrders.txt`, `processOrder.txt` — queue function code/notes

## 🧠 Topics Covered

### Azure Front Door (AFD)
- Global entry point: CDN + global load balancing + WAF + caching at edge
- Quick-create profile pointing at an App Service origin, caching + compression enabled

### Azure File Sync
- Syncs Windows file servers ↔ Azure Files, with **local caching** for low latency
- Components: Storage Sync Service, Sync Group, Cloud Endpoint (Azure File Share), Server Endpoint (local folder)
- **Cloud Tiering** — hot data cached locally, cold data stubbed to cloud
- Agent installed on Windows Server to register it

### Static Website + CDN
- Blob static website (`$web` container) + Front Door standard for global acceleration

## 🧪 Labs

1. **WordPress on App Service** (Basic plan) → **Azure Front Door** quick create (`wpafd`, Standard tier, origin = App Service, caching on)
2. **Azure File Sync lab**
   - Windows VM (B2s) + 4 GB data disk, share a folder
   - Storage account with File Share (`Myfileshare`, 50 GB quota)
   - Storage Sync Service → Sync Group → install **File Sync agent** on VM → register server → add Server Endpoint
   - From a second VM access `\\<vm1-ip>` share → file appears in the Azure File Share
3. **Static Website + CDN** — enable static website on storage, upload `index.html`, create Front Door endpoint with caching
