# My Notes — iPhone Home Screen App

A small, installable notes app. Notes and subjects are stored in the browser's local storage on the device; nothing is sent to a notes server.

## Put it online for free (GitHub Pages)
1. Sign in to GitHub and create a new repository. A public repository is fine; the app source is public, but your notes are not uploaded to GitHub.
2. Upload **all files in this folder** to the repository's main branch (put `index.html` at the repository root).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then Save.
5. Wait for GitHub Pages to publish the site. Open the published URL in **Safari on your iPhone**.
6. Tap Safari's **Share** button → **Add to Home Screen** → **Add**.

## Using it
- Create notes and organize them by subject.
- Tap a star to favorite a note.
- Search titles and note contents.
- Tap **Backup** and type `EXPORT` to download a JSON backup.
- Tap **Backup** and type `IMPORT` to restore a previous backup.

## Important
- The first visit needs internet so the app can load and cache its files. After that, it can open offline.
- Notes stay in the browser storage for this installed website on this iPhone. They do not sync to other devices.
- Clearing Safari website data or deleting the installed web app can erase local notes. Export backups regularly.
- This is a web app added to the Home Screen, not an App Store app.
