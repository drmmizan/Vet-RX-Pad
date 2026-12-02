VET RX PAD - install as a free Android app

FILES (keep all together in one folder):
index.html, manifest.json, sw.js, html2canvas.min.js, icon-192.png, icon-512.png, icon-maskable-512.png

STEP 1 - Put the folder online (free, needs HTTPS)
Option A: GitHub Pages
  1. Create a free account at github.com and a new public repository (e.g. vet-rx-pad).
  2. Upload all 7 files (not the zip) to the repository root.
  3. Settings > Pages > Deploy from branch > main > /(root) > Save.
  4. After a minute your site is at https://<username>.github.io/vet-rx-pad/
Option B: Netlify (drag and drop)
  1. Sign up free at netlify.com, then Add new site > Deploy manually.
  2. Drag the folder with the 7 files into the box.

STEP 2 - Quick install (no APK)
  Open your site link in Chrome on the phone > menu > Install app / Add to Home screen.
  It then opens full screen and works offline.

STEP 3 - Make an APK (optional)
  1. Go to pwabuilder.com, paste your site link, tap Start.
  2. Package for stores > Android > Generate / Download.
  3. Unzip, install the .apk on the phone (allow "install unknown apps").
  Keep the signing key file PWABuilder gives you; you need it for future updates.

BACKUP
  Data is saved on the phone only. Setup > Backup file > Export file regularly,
  and keep the file in Gmail or Drive. Use Import file on a new phone.
