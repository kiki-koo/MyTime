MyTime: GitHub Pages package (version 9)
=========================================
All files must sit at the TOP LEVEL of the repository (not inside a folder):
  index.html, manifest.webmanifest, sw.js, .nojekyll,
  logo.png, favicon-32.png,
  icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png (180 px)

Host on GitHub Pages
  1. New public repository (for example "mytime"), then "uploading an existing file".
  2. Drag in all of the files above (turn on "show hidden files" so .nojekyll is included), then Commit.
  3. Settings > Pages > Deploy from a branch > main / (root) > Save.
  4. Open https://YOUR-USERNAME.github.io/mytime/ in Chrome. Wait for the install icon in the address bar.

Test list before you record
  - Visit once online, then use airplane mode and reload: the offline bar shows and the app opens.
  - Install from the address bar or Customize > Features & Graph > Install MyTime.
  - iPhone: Share > Add to Home Screen. Test on one Android and one iPhone if you can.
  - Lighthouse: Chrome DevTools > Lighthouse > Progressive Web App and Accessibility. Screenshot the result.
  - Incognito window: open the hosted address once to check it works for a new visitor.

Releasing a new version
  Change 'mytime-v9' to 'mytime-v10' in BOTH sw.js (CACHE) and index.html (CACHE_NAME), then upload the changed files.
