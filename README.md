# PixelWorld

A responsive front-end prototype for the PixelWorld game discovery and creator platform.

## Run locally
- Extract the ZIP.
- Open `index.html` in a browser for the basic demo.
- For PWA/service-worker testing, serve this folder over HTTPS or localhost (for example with VS Code Live Server).

## Included prototype features
- Responsive PixelWorld dark neon interface
- Home, discover, library, community, upload, profile and settings pages
- Featured games, categories, search, sorting and game detail modal
- Save games, rate games and community posts using browser localStorage
- HTML/ZIP upload interface with local demo submission feedback
- Login streak and achievement showcase mockups
- Reduced motion, high contrast and larger text settings
- PWA manifest, app icon and service worker shell cache

## Important: prototype vs production
This is a front-end demo, not a production game platform. It does not include real accounts, cloud database, multiplayer, payment/coin transactions, creator payouts, moderation, secure upload scanning, game hosting, real-time notifications, or server-side game execution.

Before public launch, add a backend (authentication, database, storage, moderation and server APIs). Treat uploaded HTML/ZIP files as untrusted: validate and scan them server-side, store them separately, and serve user games from an isolated origin/sandbox. Never execute uploaded files inside the main PixelWorld website origin.
