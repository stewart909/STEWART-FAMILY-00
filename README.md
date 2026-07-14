# Stewart Family e-Portal — Firebase Hosting Starter Kit

This folder is a starting point for putting the e-Portal on Firebase so every
family member sees the same live data (members, deposits, chat) from any
device — the single-file version you also received stores data only on the
device it's opened on.

## What's in here
- `firebase.json` — hosting + rules config
- `.firebaserc` — project alias (edit the project id)
- `firestore.rules` / `storage.rules` — security rules for the database and file storage
- `js/firebaseConfig.js` — template to fill in with your project's keys
- `manifest.json` / `service-worker.js` — makes the site installable as an app on Android/iPhone/iPad

## Setup steps
1. Go to https://console.firebase.google.com → **Add project** → name it (e.g. `stewart-family-eportal`).
2. In the project: enable **Authentication** (Email/Password provider), **Firestore Database**, and **Storage**.
3. Project settings → **Your apps** → add a **Web app** → copy the config values into `js/firebaseConfig.js`.
4. Update `.firebaserc` with your real project id.
5. Install the CLI and deploy:
   ```
   npm install -g firebase-tools
   firebase login
   firebase deploy
   ```
6. Put your actual site pages (copies of the single-file app split into pages, or the single `index.html` as-is) in this same folder before deploying — `firebase.json` serves whatever is in this directory.

## About the admin password
The single-file version gates the Admin Dashboard with the password **94788**
purely in the browser — good enough to keep casual visitors out, but anyone
who reads the page's JavaScript can see it. For real protection once this is
on Firebase:
1. Create an Authentication user for the administrator.
2. Grant it an admin custom claim (one-time, from a trusted machine):
   ```js
   // Node.js, with firebase-admin installed and a service account key
   const admin = require("firebase-admin");
   admin.initializeApp();
   admin.auth().setCustomUserClaims("ADMIN_USER_UID", { admin: true });
   ```
3. `firestore.rules` in this kit already checks `request.auth.token.admin == true`
   for approvals, deposits, expenses, announcements, and documents — so only
   that account can approve members or deposits, no matter what password is
   typed into the page.

## Fixed portal details carried over
- Admin group name: **STEWART FAMILIES**
- Deposit account: **0889269454**, account name **STEWART FAMILIES**
- WhatsApp group: https://chat.whatsapp.com/DbOu5QPl5UkEt0Ux16HDG3
- Facebook group: https://m.me/j/AbZ7GqiTizOcN2O7/?send_source=gc%3Acopy_invite_link_c
- Admin WhatsApp (approvals): https://www.whatsapp.com/business/
