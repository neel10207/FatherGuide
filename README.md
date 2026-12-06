# Father Guide – APK project

Your app is in `www/index.html` (all features unchanged). This folder builds an installable
Android APK for free using GitHub's cloud servers.

## Get the APK (GitHub, no Android Studio needed)
1. Create a free account at github.com and make a new repository (any name).
2. Upload everything in this folder, keeping the structure.
   The hidden folder `.github/workflows/build-apk.yml` must be included. If your upload
   skips it: Add file -> Create new file, type `.github/workflows/build-apk.yml` as the
   name, and paste the contents of that file.
3. Open the **Actions** tab -> **Build APK** -> **Run workflow**.
4. After 5-8 minutes, open the finished run and download **FatherGuide-APK** (a zip containing `app-debug.apk`).
5. Copy the APK to the phone, tap it, and allow "Install unknown apps" when asked.

## Notes
- The first launch needs internet (it loads Tailwind, Font Awesome and fonts from CDNs).
  After that, the app caches them and works offline.
- Data (logs, diet edits, memories, photos) is stored on the phone inside the app.
  Uninstalling the app erases it, so use the app's Backup button first.
- This is a debug-signed APK for personal use. Play Store publishing needs a release-signed AAB.
- The app name is set in `capacitor.config.json` (`appName`) and in `www/manifest.json`.

## Alternative: PWABuilder
Upload only the `www/` folder to Netlify Drop or GitHub Pages, then paste its https link at
pwabuilder.com and choose Android. `manifest.json` and `sw.js` are already in place.
