BYy PERSONAL CHAT — PWA PACKAGE

Files:
- index.html: website/chat
- manifest.webmanifest: install metadata
- sw.js: offline app shell
- icon.svg: app icon

To install as an Android app:
1. Upload all files in this folder to a static website host that provides HTTPS.
2. Open the hosted website in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to Home screen".
4. Confirm. It will launch in its own app-like window.

Important:
- Opening index.html directly as a file supports chat/profile saving in that browser, but PWA installation and offline service worker need HTTPS or localhost.
- Chat and profile data are stored locally in the browser on that device. They do not sync across devices.
- This is a front-end prototype with sample replies, not connected to a live AI API.
- For a signed APK, wrap this PWA/site with an Android WebView or a PWA-to-APK tool; this package itself is not an APK.
