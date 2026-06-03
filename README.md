# Inkpad — Freehand Notes PWA

A lightweight, installable notes app optimised for S Pen / stylus use.

## Features
- Notebooks with multiple pages (OneNote-style)
- Pen, marker, eraser, and text tools
- Image insertion
- Dark theme
- Export notebooks as PDF
- Backup/restore all notes as a JSON file
- Works fully offline once installed
- Keyboard shortcuts: P (pen), M (marker), E (eraser), T (text), Ctrl+Z (undo)

---

## Deploy to GitHub Pages (free, ~5 minutes)

### Step 1 — Create a GitHub account
Go to https://github.com and sign up if you don't have one.

### Step 2 — Create a new repository
1. Click the **+** button → **New repository**
2. Name it `inkpad` (or anything you like)
3. Set it to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. Click **uploading an existing file** on the empty repo page
2. Drag and drop ALL the files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icons/` folder (with both PNGs inside)
3. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** → **Pages** (left sidebar)
2. Under **Source**, select **Deploy from a branch**
3. Choose branch: `main`, folder: `/ (root)`
4. Click **Save**

Your app will be live at:
`https://YOUR-USERNAME.github.io/inkpad/`

(Takes about 1-2 minutes to go live the first time)

---

## Install on Samsung Tablet (Chrome)
1. Open the URL in Chrome
2. Tap the **three-dot menu** → **Add to Home screen**
3. Tap **Install**

It will appear as a full-screen app with no browser chrome. Works offline after first load.

## Install on iPhone/Mac (Safari)
1. Open the URL in Safari
2. Tap the **Share** button → **Add to Home Screen**

## Install on PC (Chrome/Edge)
- Look for the install icon in the address bar, or
- Chrome menu → **Save and share** → **Install page as app**

---

## Syncing between devices
The app stores notes in the browser's localStorage on each device.
To sync manually:
1. On device A: tap **backup all notes** → saves a `.json` file
2. On device B: tap the **upload icon** → select the `.json` file

For automatic cloud sync, a future update can integrate Google Drive.
