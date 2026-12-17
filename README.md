# LAST OF US — Installable Web App (PWA)

This folder contains the complete, ready-to-host Progressive Web App version of **LAST OF US** with a web app manifest, app icons, and an offline service worker.

## Files Included
- `index.html` — The main application
- `manifest.json` — Mobile/desktop install metadata
- `sw.js` — Offline caching service worker
- `icon-192.png`, `icon-512.png`, `icon.svg` — Home screen & launcher icons

## Quick Hosting (Free)
Because service workers and install prompts require **HTTPS**, upload the contents of this folder to any free static host:

1. **Netlify Drop**: Unzip this folder, go to [app.netlify.com/drop](https://app.netlify.com/drop), and drag the `stepdown_pwa` folder onto the page.
2. **GitHub Pages**: Create a public repository, upload these files to the root, and enable **Settings → Pages → Deploy from branch (`main`)**.
3. **Vercel / Cloudflare Pages**: Connect your repo or drag-and-drop the folder.

## Installing on Your Device
- **Android (Chrome)**: Open your hosted URL, then tap **Install** (either the in-app button in the header or the browser menu → **Install app / Add to Home screen**).
- **iPhone / iPad (Safari)**: Open your hosted URL, tap the **Share** button, and choose **Add to Home Screen**.
- **Desktop (Chrome / Edge)**: Click the install icon in the address bar or the in-app **Install** button.

## Notes on Offline & Reminders
- After loading once online, the app shell and assets are cached for offline use, and your taper plan and daily logs stay saved in browser `localStorage`.
- Countdown chimes and browser notifications run while the app is open in your browser or installed window.
