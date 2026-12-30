# The Scent Edit — standalone PWA

## What is included
- Responsive mobile-first fragrance wardrobe
- My Wardrobe: add, edit, remove, search and filter products
- Layer Me: build and save combinations from verified inventory
- Scent of the Day: rotates through verified perfumes and avoids the most recently worn item where possible
- Wishlist: add/remove items and move purchased items into wardrobe
- Collection Insights and wear history
- JSON export/import backup
- PWA manifest, service worker, installable icons and offline app shell

## Important data and sync notes
This build uses browser `localStorage`. Data stays in the same browser profile on the same device and is not automatically synchronized across devices or ChatGPT. Clearing Safari website data can erase the local copy; export backups regularly. Cloud sync requires a backend, authentication, database schema, and deployment secrets, which are intentionally not fabricated here.

## Deploy with GitHub Pages
1. Create a GitHub repository (for example `the-scent-edit`).
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to publish. Open the HTTPS URL on your iPhone in Safari.
5. Tap Share → Add to Home Screen. If shown, enable Open as Web App, then tap Add.

For a custom domain or other host, upload these same static files to a static hosting provider. The site must be served over HTTPS for service workers and PWA installation.

## Local preview
A service worker/PWA needs an HTTP server; opening `index.html` directly as a file will not enable installation/offline caching. For a quick local preview, run `python3 -m http.server 8000` in this directory and open `http://localhost:8000` on your computer.

## Ownership seed
Only Musk Therapy (Initio) is preloaded as verified owned based on an explicit prior ownership confirmation. Other previously mentioned fragrances are in the wishlist, not owned inventory. Add your latest body oil, lotion, and mist inventory manually or import it after deployment.
