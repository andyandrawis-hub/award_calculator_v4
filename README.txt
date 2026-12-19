AWARD VALUE PRO V3 — AIRPLANE ICON REBUILD

Files:
- index.html: application
- icon-180.png: iOS Apple touch icon
- icon-192.png and icon-512.png: PWA icons
- manifest.webmanifest: app metadata and icon declarations
- sw.js: cache version bumped to force the updated app shell
- favicon.png: browser icon

DEPLOYMENT
1. Upload the entire contents of this folder to the root of an HTTPS static site (GitHub Pages, Netlify, etc.).
2. Open the deployed URL in Safari on iPhone.
3. Remove the old Award Value Pro Home Screen shortcut first.
4. In Safari, use Share > Add to Home Screen. Confirm the airplane icon appears in the preview.
5. If an old icon remains, close Safari, remove any remaining shortcut, clear that site's website data/cache, reopen the HTTPS URL and add it again.

IMPORTANT
The iOS icon is explicitly linked with:
<link rel="apple-touch-icon" sizes="180x180" href="./icon-180.png">
The manifest also declares 192px and 512px icons. Keep these files at the same relative paths as index.html.

All calculations are planning estimates. Confirm current airline earning and bank transfer rules before relying on them.
