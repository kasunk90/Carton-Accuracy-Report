# PVH Carton Accuracy Inspection Report (GitHub Pages — v2)

Ready-to-host HTTPS web app (PWA) for mobile live camera barcode/QR scanning, Oct 2026 Level S-3 Modified (AQL 1.0) sampling, digital signatures, offline Excel (`.xlsx`) / CSV export, and optional Google Sheets sync.

## Upload / Update on GitHub Pages
1. **Extract this ZIP first** (do **not** upload the `.zip` file itself).
2. Open your GitHub repository (e.g., `Carton-Accuracy-Report`).
3. Click **Add file → Upload files**.
4. Drag & drop or select all **6 files** directly into the repository root (if updating an existing repo, GitHub replaces the old files):
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md`
5. Click **Commit changes**.
6. For a new repo: go to **Settings → Pages → Build and deployment**, select **Source: Deploy from a branch**, **Branch: `main`**, **Folder: `/ (root)`**, and click **Save**.
7. Wait 1–2 minutes until GitHub Pages deployment completes, then open `https://<your-username>.github.io/<repo-name>/` in **Google Chrome** (Android) or **Safari** (iOS).
   - If you already opened v1 on your phone, close all tabs for the site and reopen (or clear site cache once) so Service Worker `v2` activates cleanly.

## What's Updated in v2
- **Live camera guide-box crop:** Scans strictly inside the green frame (`object-fit: cover` aware + quiet-zone margin) so adjacent labels are ignored.
- **Format filtering by mode:** `Barcode (Wide)` accepts 1D barcodes only; `QR (Square)` accepts 2D codes (QR, DataMatrix, PDF417, Aztec) only.
- **Auto-pause on scan / edit:** Live camera pauses while the OK / NOT OK evaluation card is open and resumes when saved or canceled.
- **Excel (`.xlsx`) fixes:** Truly blank cells so `COUNTA` returns `0` with zero cartons scanned, blank `A16` on empty reports, XML 1.0 control-character stripping for GS1-128 scans, and `<calcPr fullCalcOnLoad="1"/>` so formulas recalculate on open.
- **Service Worker `v2`:** Cache bumped to `pvh-carton-audit-v2` to auto-evict old v1 caches.
- **Safe-zone padded icons:** `icon-192.png` and `icon-512.png` padded inside the W3C 80% maskable circle on `#0f172a` so Android adaptive icons do not clip the gold border.
