# Prescriber Clinic Trainer (private source)

Offline clinical trainer, version 1.9.5 (content checked 10 Dec 2026).

- index.html: the app (single file)
- sw.js, manifest.webmanifest, icons/, fonts/: installable offline web app

Host the public update file separately (Netlify). This repository is private.

## Update check
The app fetches `content-version.json` from the public site when online. It shows a notice only when `contentVersion` is newer than the app's own. `_headers` allows that read. Publish updates by bumping `contentVersion` and listing `changes`, then redeploy the Netlify folder.

## Content updates (1.9.6)
- Web app: the notice's Update now button reloads the new version from the Netlify site.
- Android app: a new copy downloads in the background. It is used only after Update now. Use built-in version switches back.
- To publish: rebuild index.html, android-index.html and the APK loader; bump contentVersion and version in content-version.json, and make sure both pages contain the same CONTENT_VERSION.
