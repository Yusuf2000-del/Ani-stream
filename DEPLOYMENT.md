# Deploy MOVIE-BOX V3 to Vercel

This is a static site. No framework, build command, environment variables, Firebase project, or database is required.

## 1. Put the project on GitHub
1. Extract the project ZIP.
2. Create a new, empty GitHub repository named `movie-box-v3`.
3. Upload the **contents** of this folder to the repository root. `index.html`, `app.js`, `styles.css`, `catalog.json`, and `vercel.json` should be visible at the top level (not buried in another folder).
4. Commit the files to the `main` branch.

## 2. Import it into Vercel
1. Sign in to Vercel and choose **Add New → Project**.
2. Import the `movie-box-v3` GitHub repository and authorize access if asked.
3. Framework Preset: **Other**.
4. Root Directory: `./` (repository root).
5. Build Command: leave empty / override disabled.
6. Output Directory: `.` (or leave the default for a static project if Vercel detects it).
7. Install Command: leave empty / override disabled.
8. Select **Deploy**.

## 3. Updates
Push future changes to the connected GitHub branch. Vercel will automatically create a new deployment.

## Notes
- The site uses browser LocalStorage for favourites, history, and local catalogue edits. Those values are not shared between visitors or devices.
- To publish catalogue edits for everyone, export `catalog.json` from Manage, replace the repository's `catalog.json`, and commit/push it to GitHub.
- The Manage panel is a local editor, not a secure admin login.
- Only add video URLs you own or are authorized to distribute. This project is a catalogue/player interface and does not host video files.
