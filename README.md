# Sailor Stock Transfer

Build one product requirement from your outlet's stock report and up to 30 source outlet stock reports.
Each barcode you have 0 of is requested from the one source outlet with the most stock.

Apps developed by Rangpur Team.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | Lets phones and PCs install it as an app |
| `sw.js` | Keeps it working offline after the first visit |
| `icon-*.png` | App icons |

## Put it online with GitHub Pages

1. Create a new repository on GitHub (for example `stock-transfer`).
2. Click **Add file → Upload files**, drag in all the files from this folder, and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After 1–2 minutes the app is live at `https://YOUR-USERNAME.github.io/stock-transfer/`.

## Install as an app

- **Android (Chrome):** open the link, tap the ⋮ menu → **Install app** / **Add to Home screen**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.
- **PC (Chrome/Edge):** click the install icon at the right of the address bar.

## Updating

Upload the changed `index.html` again. If the old version still shows, change `stock-transfer-v1` in `sw.js` to `stock-transfer-v2` and upload `sw.js` too.
