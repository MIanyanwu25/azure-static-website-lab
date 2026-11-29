# Lab 01: Hosting Your First Static Website in Azure

**Author:** Jhante Charles  
**Estimated Time:** 30 Minutes  
**Difficulty:** 🟢 Beginner

---

## 📋 Objective

In this lab, you will deploy your first public-facing resource in Azure. Instead of building a complex server to host a simple website, you will use **Azure Blob Storage**. This introduces you to the concept of **PaaS (Platform as a Service)** and **Serverless hosting** — where you focus on the content, and Azure handles the infrastructure.

---

## 🏗️ Architecture

```
User (Internet) ──► Public URL ──► Azure Storage Account ($web container) ──► index.html
```

---

## ✅ Prerequisites

- [ ] Active Azure Subscription (Free Tier is fine)
- [ ] Completed Week 1 Video Modules
- [ ] A basic text editor (Notepad, TextEdit, or VS Code)

---

## 🏷️ Lab Variables (Naming Convention)

Use these names to ensure consistency throughout the lab.

| Variable | Value |
|---|---|
| **Resource Group** | `rg-lab01-[yourname]` |
| **Location** | East US |
| **Storage Account Name** | `stlab01[yourname]` |
| **Primary Service** | Azure Blob Storage / Azure Data Lake Storage |

> **Note:** Storage account names must be **globally unique**, all **lowercase**, and contain **no special characters**.

---

## 🚀 Step-by-Step Instructions

### Phase 1: Create the Resource Group

1. Log in to the [Azure Portal](https://portal.azure.com).
2. Search for **Resource Groups** in the top search bar.
3. Click **+ Create**.
4. Fill in the **Basics** tab:
   - **Subscription:** Select your subscription
   - **Resource Group:** `rg-lab01-[yourname]`
   - **Region:** (US) East US
5. Click **Review + create** → **Create**.

---

### Phase 2: Create the Storage Account

1. Search for **Storage accounts** in the search bar.
2. Click **+ Create**.
3. Fill in the **Basics** tab:
   - **Resource Group:** `rg-lab01-[yourname]`
   - **Storage account name:** `stlab01[yourname]` *(e.g., `stlab01jhante`)*
   - **Region:** (US) East US
   - **Performance:** Standard
   - **Redundancy:** Locally-redundant storage (LRS) *(cheapest option for labs)*
4. Click **Review + create**.
5. Wait for validation to pass, then click **Create**.
6. When deployment finishes (~30 seconds), click **Go to resource**.

---

### Phase 3: Enable Static Website Hosting

1. On the left-hand menu of your Storage Account, find the **Data management** section.
2. Click **Static website**.
3. Switch from "Disabled" to **Enabled**.
4. Set the following:
   - **Index document name:** `index.html`
   - **Error document path:** `404.html` *(optional, but good practice)*
5. Click **Save**.

> **⚠️ CRITICAL:** Once saved, a **Primary endpoint** URL will appear (e.g., `https://stlab01jhante.z13.web.core.windows.net/`). **Copy this URL — it is your website's public address.**

---

### Phase 4: Create Your Website File

1. Open your text editor.
2. Copy the HTML from [`website-template/index.html`](./website-template/index.html) in this repository.
3. Replace `[Your Name]` with your actual name.
4. Save the file as `index.html` on your desktop.

---

### Phase 5: Upload Content

1. Return to the Azure Portal on the **Static website** blade.
2. On the left menu, click **Containers** (under Data storage).
3. Open the **`$web`** container *(created automatically when you enabled static hosting)*.
4. Click **Upload** at the top.
5. Browse for your `index.html` file and click **Upload**.

---

### Phase 6: Validate

1. Open a new browser tab.
2. Paste the **Primary endpoint** URL you copied in Phase 3.
3. Press Enter.
4. You should see your **"Hello from the Cloud!"** page. 🎉

---

## 🔧 Troubleshooting

| Issue | Fix |
|---|---|
| **404 - The requested content does not exist** | Ensure the file is named exactly `index.html` (Azure is case-sensitive). `Index.html` or `index.txt` will not work. |
| **404 - The requested content does not exist** | Confirm the file was uploaded to the **`$web`** container, not a different one. |
| **Storage account name is already taken** | Storage names must be unique across *all* of Azure. Add random numbers to the end (e.g., `stlab01jhante99`). |

---

## 🧹 Clean Up Resources

> **Important:** Always clean up to avoid unnecessary charges and keep your environment tidy.

1. Go to **Resource Groups**.
2. Click `rg-lab01-[yourname]`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.

---

## 📁 Repository Structure

```
azure-static-website-lab/
├── README.md                   # This file — full lab instructions
├── website-template/
│   ├── index.html              # Starter HTML file to upload
│   └── 404.html                # Optional error page
└── docs/
    └── architecture-notes.md   # Additional context and learning notes
```

---

## 📚 Key Concepts Covered

- **PaaS (Platform as a Service)** — Azure manages the underlying infrastructure
- **Serverless Hosting** — No VMs or web servers to configure
- **Azure Blob Storage** — Object storage used to serve static files
- **Static Website Hosting** — Feature that exposes a `$web` container as a public website
- **Resource Groups** — Logical containers for organizing Azure resources
