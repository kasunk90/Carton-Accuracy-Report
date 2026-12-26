# PVH Carton Accuracy Inspection Report (GitHub Pages)

Ready-to-host HTTPS web app for live camera barcode/QR scanning on mobile.

## Upload to GitHub Pages
1. Create a new **Public** repository on GitHub (e.g., `pvh-carton-audit`).
2. Extract this ZIP first, then click **Add file → Upload files**.
3. Upload these 6 files into the root of the repository (do not upload the `.zip` itself):
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `README.md`
4. Click **Commit changes**.
5. Go to **Settings → Pages → Build and deployment**.
   - Source: **Deploy from a branch**
   - Branch: **main**, Folder: **/ (root)**
   - Click **Save**.
6. Wait 1–2 minutes and open `https://<your-username>.github.io/<repo-name>/` directly in **Google Chrome** (Android) or **Safari** (iOS).
7. Tap **Start Live Camera** and allow camera permission when prompted.

## Notes
- Android Chrome supports native `BarcodeDetector` (QR, Code 128, Code 39, EAN-13, ITF-14, DataMatrix, PDF417, etc.) 100% offline.
- Other browsers (including iOS Safari without `BarcodeDetector`) fall back to the built-in offline JS 1D decoder (Code 128, Code 39, EAN-13, ITF-14).
- You can use **Add to Home screen** in Chrome/Safari to install it as an offline-ready app.
