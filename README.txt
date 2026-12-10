PRESCRIBER CLINIC TRAINER: HOW TO PUT IT ON YOUR PHONE
=====================================================

This folder is a complete offline web app. It needs to be hosted once at an
https address; after that you install it from the browser and it works offline.

1. HOST IT (free, about 2 minutes, no coding)
   a. Unzip this file so you have a folder called "prescriber-clinic-trainer".
   b. On a computer, go to https://app.netlify.com/drop and sign up (free).
   c. Drag the whole folder onto the page.
   d. Netlify gives you an address like https://something-random.netlify.app
      In Site settings you can rename it (e.g. william-clinic-trainer).
      The address is public but unlisted; it holds no personal data, because
      your portfolio entries and progress live only on your own devices.

2. INSTALL IT
   iPhone/iPad (Safari): open the address, tap Share, then "Add to Home Screen".
   Android (Chrome): open the address, tap "Install app" in the app panel at
   the bottom of the page, or use the Chrome menu, then "Install app".
   Laptop (Chrome or Edge): click the install icon in the address bar.
   Open it once while online so it can save itself for offline use.

3. YOUR DATA
   Portfolio entries, pathway sign-off status, viva ticks, notes and exam
   scores are stored on the device you use. Nothing is uploaded.
   - Back up progress: saves a .json file. Do this regularly.
   - Restore progress: loads that file on another device (e.g. phone to laptop).
   Restoring merges items, overwriting any with the same key.

4. PORTFOLIO EXPORTS
   - Export portfolio document: a formatted page with a scope table, RPS
     evidence summary and every entry with a supervisor signature line.
     Open it in a browser and print or save as PDF, or open it in Word.
   - Export CSV: for Excel.
   - Keep entries anonymised. The form warns if it spots something that looks
     like an NHS number, a postcode, a street address, a name with a title, or
     a date of birth, but it can't catch everything.

5. UPDATES
   To update the content, drag the new folder onto the same Netlify site
   (Deploys tab). The app shows "Update now" next time you open it.
   Your saved data is kept.

Files: index.html (the app), sw.js (offline cache), manifest.webmanifest,
icons/, fonts/ (self-hosted, SIL Open Font Licence; licences included).
