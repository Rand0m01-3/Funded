# Funded – install guide

## Host on GitHub Pages (free)
1. Create a GitHub account and a new **public** repository named `funded`.
2. Click **Add file > Upload files**, drag in everything from inside the unzipped `funded` folder (index.html, manifest.json, sw.js, icons folder), then **Commit**.
3. Go to **Settings > Pages**. Under Source choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/funded/`.

## Install on Android
1. Open that address in **Chrome** on your phone.
2. Tap the **⋮ menu > Install app** (or Add to Home screen).
3. Open Funded from your home screen. It runs full screen and works offline after the first load.

## Notes
- Data lives only on your phone. Use **Backup > Export** regularly. Clearing Chrome's site data or uninstalling can erase it.
- To update the app later, upload new files and change `funded-v1` in sw.js to `funded-v2`.
