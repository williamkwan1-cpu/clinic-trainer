# Prescriber Clinic Trainer (private source)

Offline clinical trainer, version 1.9.5 (content checked 10 Dec 2026).

- index.html: the app (single file)
- sw.js, manifest.webmanifest, icons/, fonts/: installable offline web app

Host the public update file separately (Netlify). This repository is private.

## Update check
The app fetches `content-version.json` from the public site when online. It shows a notice only when `contentVersion` is newer than the app's own. `_headers` allows that read. Publish updates by bumping `contentVersion` and listing `changes`, then redeploy the Netlify folder.
