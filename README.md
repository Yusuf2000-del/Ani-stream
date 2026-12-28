# MOVIE-BOX V3
A responsive movie + anime discovery frontend backed by Firebase Authentication and Cloud Firestore.

## Included
- Email/password registration and sign-in
- Firestore-backed title catalogue for movies and anime
- Per-user watchlist saved in Firestore
- Admin-only title publishing
- Search, category filters, sorting, title details
- Optional HTTPS playback URL field for content you are licensed to stream
- Responsive dark interface and preview catalogue when Firebase is not configured

## 1. Create Firebase project
1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web app and copy its Firebase configuration.
3. In **Authentication → Sign-in method**, enable **Email/Password**.
4. Create a **Cloud Firestore** database.
5. The supplied Firebase web config is already set in `app.js`. If you use a different Firebase project later, replace those values.
6. Do not paste service-account private keys into this frontend. Firebase web config is intended for client apps; security comes from Authentication and Firestore Rules.

## 2. Deploy Firestore rules
Install Firebase CLI, then from this project directory run:
```bash
npm install -g firebase-tools
firebase login
The included `.firebaserc` already targets `movie-box-v3-2c753`. From this folder run:
```bash
firebase login
firebase deploy --only firestore:rules
```
```

## 3. Create the first administrator safely
1. Register your account in the app.
2. In Firebase Console → Firestore Database → `users` → your account UID document, change the `role` field from `user` to `admin` (string).
3. Sign out and sign in again. Click your account button and enter `ADMIN` to open the title manager.

Never let users choose their own role. The supplied rules prevent self-promotion. For a production system, assign admin roles through a trusted server/Admin SDK or Firebase custom claims, not public client code.

## 4. Run locally
Because the app uses JavaScript modules, serve it over HTTP (not by opening the file directly):
```bash
python -m http.server 8080
```
Then visit http://localhost:8080.

## 5. Deploy Firebase Hosting
```bash
firebase deploy --only hosting
```
The included `firebase.json` publishes this folder. For a separate Vercel deployment, import the GitHub repository and use the project root as the output directory; configure Firebase separately as above.

## Playback and content rights
MOVIE-BOX does not scrape or provide copyrighted movie streams. The player only loads a playback URL explicitly supplied by an administrator. Add only streams, trailers, or embeds that you own or are authorized to distribute, and ensure the provider permits iframe embedding. Many providers block embedding; use their official player SDK or link-out flow when required.

## Current scope / next steps
This is a working frontend + Firebase starter. It does not yet include subscriptions/payments, DRM, transcoding, video storage, server-side moderation, or a production admin audit log. Those require trusted backend services and provider agreements.


## Connected Firebase project
- Project ID: `movie-box-v3-2c753`
- Web app config is inserted in `app.js`.
- Enable Email/Password in Authentication and deploy `firestore.rules` before public use.
- Register your first user in the website, then assign that user the `admin` role in Firestore using the account UID as the document ID. Do not allow public users to change roles.
