# MOVIE-BOX V3 — No-backend edition

A responsive movie + anime catalogue built with HTML, CSS, and vanilla JavaScript. It does not use Firebase, a database server, user accounts, or paid backend services.

## Features
- Movie and anime catalogue loaded from `catalog.json`
- Search, type filters, sorting, title details
- Local watchlist and watch history using browser LocalStorage
- Local content manager to add/delete titles
- Import/export catalogue as JSON
- Optional HTTPS playback embed for content you own or are authorized to stream
- Responsive dark interface

## Run locally
Because this project uses JavaScript modules and fetches `catalog.json`, serve it over HTTP rather than opening `index.html` directly.

```bash
python -m http.server 8080
```

Open `http://localhost:8080/movie-box-v3/` (or the root URL if this folder is your project root).

## Deploy with GitHub + Vercel
1. Create a GitHub repository and upload the contents of this folder (`index.html`, `app.js`, `styles.css`, `catalog.json`, `README.md`).
2. In Vercel, choose **Add New → Project** and import the GitHub repository.
3. Use the project root as the Root Directory. No build command is required. Set the output directory to `.` if prompted.
4. Deploy. Every push to the connected branch triggers a new deployment.

## Add or update catalogue titles
1. Open the deployed site and select **Manage**.
2. Add or delete titles. These edits are saved only in the current browser.
3. Select **Export catalog.json**.
4. Replace the repository's `catalog.json` with the exported file and push to GitHub. Vercel will redeploy and everyone will see the updated catalogue.

You can also edit `catalog.json` directly. Each entry should look like:

```json
{
  "id": "unique-title-id",
  "title": "Example title",
  "type": "movie",
  "year": 2026,
  "rating": 8.2,
  "overview": "Short description.",
  "poster": "https://example.com/poster.jpg",
  "backdrop": "https://example.com/backdrop.jpg",
  "playbackUrl": "https://authorized-provider.example/embed/title"
}
```

`type` must be `movie` or `anime`. Use valid HTTPS image and playback URLs. The player only embeds URLs explicitly provided in the catalogue; many providers block embedding. Add only streams, trailers, or embeds that you own or are authorized to distribute.

## Important limitations
- Favorites and watch history are stored in the visitor's browser. They do not sync between devices and can be cleared with browser data.
- The Manage panel is a local catalogue editor, not a secure admin system. Changes made there are not public until the exported JSON is committed to GitHub.
- Since there is no backend, there are no accounts, password recovery, cross-device sync, or private server-side admin roles.
- This app does not scrape or provide copyrighted movie streams, host video files, or bypass provider restrictions.
