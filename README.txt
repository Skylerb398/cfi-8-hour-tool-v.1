CFI PLANNER - PHONE APP SETUP

What's in this folder: index.html, manifest.webmanifest, sw.js, and an icons folder. Keep them together.

1. PUT IT ONLINE (free, one-time, about 5 minutes) - GitHub Pages
   a. Sign in at github.com (a free account works).
   b. Click New repository, name it cfi-planner, set it to Public, and click Create repository.
   c. On the new repo page, click "uploading an existing file". Drag in everything inside this folder:
      index.html, manifest.webmanifest, sw.js, and the icons folder. Click Commit changes.
   d. Go to Settings > Pages. Under "Build and deployment", set Source to "Deploy from a branch",
      Branch to "main", folder "/ (root)". Click Save.
   e. Wait a minute or two and refresh. The page will show your address, like:
      https://YOUR-USERNAME.github.io/cfi-planner/
   Any other static host works too (Netlify, Cloudflare Pages). It just has to be https for offline mode to work.

2. INSTALL IT ON YOUR PHONE
   iPhone: open the address in Safari, tap Share, then Add to Home Screen, then Add.
   Android: open the address in Chrome, tap the three-dot menu, then Install app (or Add to Home screen).
   It opens full screen from its own icon and works with no signal after the first launch.

3. MOVE YOUR FLIGHTS OVER (optional)
   Wherever you've been using the planner: Data & Settings > Export CSV (or Copy CSV).
   In the installed app: Data & Settings > Import CSV.
   On iPhone, do the import from inside the home-screen app. It keeps its own storage, separate from Safari.

NOTES
   - Your flight data stays on your phone. The website only holds the app itself, not your schedule.
   - Deleting the app from your home screen deletes its data. Export a CSV now and then as a backup.
     On a phone, Export opens the share sheet so you can save to Files, Drive, or email it to yourself.
   - To update the app later, upload a new index.html to the repo. The phone picks it up the next time
     the app opens with a connection.
   - Planning aid only, based on the times you enter. See the disclaimer at the bottom of the app.
