LIFE TRACKER — PWA

Files:
- index.html: the Life Tracker app
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell caching
- icons/: PWA icons

RUN / INSTALL:
1. Upload the contents of this folder to a hosting service that serves HTTPS
   (for example, GitHub Pages), or run a local development server.
2. Open the hosted site in Chrome.
3. Use the browser's Install app / Add to Home screen option.

IMPORTANT:
- A PWA must be served from HTTPS or localhost; opening index.html directly
  as a file will not enable service workers or installation.
- The login uses a client-side demo password gate, not secure authentication.
- Routine and progress data are stored in this browser's LocalStorage.
  Clearing browser data or using another device may remove or not sync it.
