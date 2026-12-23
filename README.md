# FRUT — Auto EOD Sales & Audit Portal

Static, zero-build web application designed to replace daily Excel / Google Sheets reconciliation with a fast browser dashboard hosted on **GitHub Pages**.

## What's Inside
- `index.html` — Complete interactive portal (Summary, Daily Trend, Invoice Register, Products & Pricing, 10 live Audit Flags, Upload & Google Sheet Sync Hub). Pre-loaded with your **22-Dec-2026** baseline (58 rows, ₹2,17,326.14 GT).
- `data/sales-data.json` — Normalized JSON dataset automatically loaded by `index.html` on GitHub Pages so every teammate sees the latest committed evening dump.
- `data/Report_2026-12-22.csv` — Original ERP CSV export baseline for format reference.
- `SAMPLE_EVENING_UPLOAD_TEMPLATE.csv` — Empty 42-column header template matching `Report.csv`.
- `.github/workflows/deploy.yml` — Automated GitHub Pages deployment workflow.

## Deploy to GitHub Pages (3 Minutes)
1. Go to **https://github.com/new**, create a repo (e.g., `frut-eod-dashboard`).
   - *Tip:* Free GitHub Pages requires a **Public** repo. If your sales data must stay private, keep the GitHub repo **Private** and connect it free to **Cloudflare Pages** (with Cloudflare Access login) or **Vercel/Netlify**.
2. Upload all files/folders from this zip (`index.html`, `data/`, `.github/`, `README.md`) to the `main` branch.
3. Go to **Settings → Pages → Build and deployment**:
   - Source: **GitHub Actions** (uses `.github/workflows/deploy.yml`) OR **Deploy from a branch** (`main` / `/(root)`).
4. Open `https://<your-username>.github.io/<repo-name>/` — your dashboard is live!

## Daily Evening Upload Workflows (Choose Any One)
1. **Direct File Upload (`.csv` / `.xlsx` / `.xls`):** Open the **Upload & G-Sheet Sync** tab, drag your evening `Report.csv`, choose *Append & Deduplicate*, review the preview totals, and click **Confirm & Update Dashboard**.
2. **Google Sheet Live Sync:** Keep dropping evening exports into a Google Sheet, click **File → Share → Publish to web → CSV**, and paste the URL once into *Option 2*. Anyone opening the dashboard can click **Re-Sync** to pull live numbers.
3. **Copy & Paste:** Copy rows from Google Sheets or Excel and paste directly into *Option 3*.
4. **Team-Wide Sync via GitHub:** After uploading in your browser, either:
   - Click **Export sales-data.json** and replace `data/sales-data.json` in your GitHub repo via GitHub's web uploader, **OR**
   - Configure a fine-grained Personal Access Token (scoped strictly to `Contents: Read & write` on this single repo) in *Option 4* and click **Commit & Push to GitHub** right from the browser.

## Baseline Totals Verified (`22-Dec-2026`)
- **Rows / Invoices / Customers / SKUs:** 58 / 21 / 15 / 37
- **Basic Value:** ₹2,07,262.81
- **GST:** ₹10,063.33 (SGST ₹2,804.45 + CGST ₹2,804.45 + IGST ₹4,454.43)
- **Grand Total:** ₹2,17,326.14
- **Qty:** 524 kg + 24 nos
- **Key Open Flags:** `INV/85` sequence gap, PH4 `I012` rate gap (₹1,435 vs ₹575/kg), `HSN 19059090` 0% GST (₹6,000 Basic), blank GSTIN on `INV/84` (Tamil Nadu), shared WhatsApp PO `WA-22122026-05`, dual HSN on `I121`.
