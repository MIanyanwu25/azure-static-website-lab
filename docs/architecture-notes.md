# Architecture Notes — Lab 01

## Why Azure Blob Storage for a Website?

Traditional web hosting requires a **web server** (like IIS or Apache) running on a **virtual machine (VM)**. That server:
- Needs to be provisioned and maintained
- Runs 24/7, incurring compute costs even with no visitors
- Requires OS patches and security updates

For a **static website** (HTML, CSS, JavaScript — no server-side code), this is overkill.

**Azure Blob Storage Static Website Hosting** solves this by:
- Storing your files as objects in the cloud
- Serving them directly over HTTP/HTTPS from a CDN-backed endpoint
- Charging only for storage used and bytes transferred (pennies for a small site)

---

## Service Classifications

| Concept | This Lab |
|---|---|
| **IaaS (Infrastructure as a Service)** | ❌ Not used — no VMs |
| **PaaS (Platform as a Service)** | ✅ Azure Storage is managed by Microsoft |
| **Serverless** | ✅ No servers for you to configure or maintain |

---

## Key Azure Resources

### Resource Group (`rg-lab01-[yourname]`)
A **logical container** in Azure. Everything inside a Resource Group can be managed, billed, and deleted together. Best practice: one Resource Group per project or lab.

### Storage Account (`stlab01[yourname]`)
The top-level Azure Storage resource. A single storage account can hold:
- **Blobs** (files) — used in this lab
- **Tables** (NoSQL key-value store)
- **Queues** (message queuing)
- **File Shares** (SMB-based cloud file system)

### `$web` Container
When Static Website Hosting is enabled, Azure automatically creates a special container called `$web`. Files placed here are served publicly at the **Primary endpoint** URL. Files in *other* containers are **not** publicly accessible by default.

---

## Redundancy Options (Why We Chose LRS)

| Option | Full Name | Copies | Use Case |
|---|---|---|---|
| **LRS** | Locally Redundant Storage | 3 (same datacenter) | Dev/Test — cheapest |
| **ZRS** | Zone Redundant Storage | 3 (different availability zones) | Higher availability |
| **GRS** | Geo-Redundant Storage | 6 (two regions) | Disaster recovery |
| **GZRS** | Geo-Zone Redundant Storage | 6 (zones + regions) | Maximum durability |

For lab work, **LRS** is always sufficient and lowest cost.

---

## Primary Endpoint URL Structure

```
https://<storage-account-name>.z13.web.core.windows.net/
         └─────────────────┘  └──┘
              your account     zone (varies by region)
```

The zone number (e.g., `z13`) is assigned automatically based on the Azure region you deployed to. You don't control it.

---

## What Happens When You Hit the URL?

1. Browser sends HTTP GET to `https://stlab01jhante.z13.web.core.windows.net/`
2. Azure resolves the hostname to the storage account's static website endpoint
3. Azure looks for the **Index document** you configured (`index.html`) in the `$web` container
4. Azure returns `index.html` as the HTTP response
5. Browser renders the page — no server-side code runs anywhere
