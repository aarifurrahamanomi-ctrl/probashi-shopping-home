Probashi Shopping Home PWA package

Files:
- index.html: your supplied site with PWA manifest, install prompt, and service-worker registration added.
- manifest.json: install metadata.
- service-worker.js: app-shell cache and network-first navigation fallback.
- icons/: 192px and 512px app icons.

Deployment:
1. Replace the repository's index.html with this index.html.
2. Upload manifest.json, service-worker.js, and the icons folder to the same repository root.
3. Commit/push to GitHub Pages.
4. Open the HTTPS website in Chrome on Android; use the browser menu > Install app / Add to Home screen.

Important:
- Firebase order/tracking/admin logic is retained from the supplied HTML.
- Offline support is limited to opening the app shell. Firebase order submission, tracking, and admin operations still require internet.
- Test Firestore rules against the current HTML fields before using live orders.
- The app package is not an APK/AAB. For Play Store publishing later, wrap this PWA as an Android Trusted Web Activity and generate a signed AAB.
