DOMINGO: GUARDIAN OF THE SEAS  (installable offline app)

Upload this whole folder, unchanged, to any HTTPS static host:
  - Netlify Drop (app.netlify.com/drop): drag the folder in. Easiest.
  - Cloudflare Pages or GitHub Pages: upload the folder contents.
Then open the web address on your phone or computer:
  - Android / Chrome / Edge: tap "Install Domingo" in Settings, or the browser's Install app.
  - iPhone / iPad (Safari): Share, then Add to Home Screen.
Open it once while online. After that it works fully offline.

Notes
  - Service workers need HTTPS (localhost also works). Opening index.html from a file will not install.
  - Tasks are stored on the device. The hosted app has its own storage, so tasks from the
    preview page do not carry over.
  - The two fonts load from Google Fonts on first visit and are then saved for offline use.
    Offline before that first visit, a similar serif and sans font are used.
  - To ship an update, upload new files. Bump VERSION in sw.js so devices refresh.
