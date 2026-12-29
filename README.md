# RealMan CRM

A commercial real estate CRM that runs entirely in your browser. All of your data stays in a
single `crm-data.json` file that you keep in OneDrive (or anywhere else). This repository only
holds the app itself, so no CRM data is ever uploaded here.

**App address (after setup):** https://bmannlein.github.io/RealMan/

## Set up GitHub Pages (one time, about 5 minutes)

1. Open https://github.com/bmannlein/RealMan
2. Click **Add file → Upload files**, drag in all six files from this folder, then click **Commit changes**:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`
3. Go to **Settings → Pages**. Under **Build and deployment** choose
   **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, then **Save**.
4. Wait a minute or two, then open https://bmannlein.github.io/RealMan/

Note: on a free GitHub account, GitHub Pages only works for a **public** repository. The app is
then visible to anyone who has the address, but it contains no data. Your records are only in your
own `crm-data.json`.

## Use it

1. Open the address in **Chrome or Edge**.
2. Click **Open database…** and choose `crm-data.json` from your synced OneDrive folder.
3. When the browser asks, choose **Allow on every visit**.
4. Install it so the permission is remembered: in Chrome use the install icon in the address bar
   (or ⋮ → Cast, save and share → **Install page as app**); in Edge use ⋯ → Apps →
   **Install this site as an app**.

From then on, open RealMan CRM from the app icon. It reopens the last database by itself.

## Updating the app later

Upload the new `index.html` to the repository (Add file → Upload files, same name) and commit.
Installed copies update the next time they are opened with an internet connection.
