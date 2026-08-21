# Setup — Auth & Database Security Fix

This picks up from the AI Studio build. Three things had to happen to make login real and lock
down the database:

## What was already done (from a previous AI Studio pass)
- Real Firebase Auth wiring in `src/lib/authService.ts` and `src/context/AppContext.tsx`
  (sign in/out, session persistence, no plaintext passwords, no default admin session, no
  "impersonate any account" bypass).
- An `access/{uid}` Firestore collection concept, keyed by real Firebase Auth UID, that holds
  each account's role.

## What was missing / broken, and what this pass fixed
1. **`firestore.rules` was still `allow read, write: if true` — the entire database was open to
   anyone on the internet, no login required.** Replaced with real role-based rules that check
   the `access/{uid}` record for every collection (see the rules file for the full breakdown of
   who can read/write what).
2. **No real Admin or Staff account existed yet.** The client-signup flow creates real accounts
   for clients, but nothing created the first Admin/Staff Firebase Auth accounts — so even with
   correct app code, there was no real admin/staff login to test. Added
   `scripts/bootstrap-admin.mjs` to create these using the Firebase Admin SDK.
3. Fixed an unrelated build-breaking bug (a missing icon import in `AdminNavbar.tsx`).

## Steps to get this running with real logins

### 1. Install dependencies
```
npm install
```

### 2. Deploy the new Firestore rules
Using the Firebase CLI (`npm install -g firebase-tools` if you don't have it):
```
firebase login
firebase deploy --only firestore:rules --project imagined-figure-j3bk6
```
(Your project ID is in `firebase-applet-config.json` — confirm it matches before deploying.)

### 3. Create your real Admin/Staff accounts
1. In the [Firebase Console](https://console.firebase.google.com/) → your project → **Project
   Settings → Service Accounts → Generate new private key**. This downloads a JSON file.
   **Keep this file private — never commit it to git or share it.** It grants full admin access
   to your Firebase project.
2. Run:
   ```
   GOOGLE_APPLICATION_CREDENTIALS=/path/to/your-downloaded-key.json node scripts/bootstrap-admin.mjs
   ```
3. Follow the prompts — you'll set (or auto-generate) real passwords for one Admin and one Staff
   account. Write down what it prints.

A Client account doesn't need this script — the app's own sign-up flow creates those for real.

### 4. Run it
```
npm run dev
```
Log in with the email/password you just set in step 3.

### 5. Redeploy
Once you've confirmed it works locally, redeploy `dist/` (from `npm run build`) wherever you're
hosting — Firebase Hosting, Vercel, Netlify, etc.

## One thing still worth knowing about

`commissionRecord`, `fundingStrategy`, and `underwriting` are currently stored as fields inside
the *same* Firestore document as a client's own application data (`applications/{appId}`). The
new rules stop a client from ever **writing** to those fields, and stop anyone else's browser
from reading a document that isn't theirs — but because a client is allowed to read their *own*
application document (they need to, to see their status), those internal fields technically
travel to their browser in the background even though the UI never displays them. A technically
savvy client inspecting network traffic could see them.

This wasn't part of the original ask, but it's worth fixing properly at some point: move
`commissionRecord`, `fundingStrategy`, and `underwriting` into a separate Firestore subcollection
(e.g. `applications/{appId}/internal/...`) that only has `isAdminOrStaff()` read access. Happy to
do that as a focused follow-up whenever you're ready — it's a bigger, more surgical change than
this pass, so I split it out rather than risk breaking what's working right now.
