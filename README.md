# Guidance Management System — Firebase Ready

This version is prepared for **Firebase Hosting** and **Firebase Realtime Database**.

## What it does
- Runs as a static website on Firebase Hosting
- Syncs the app data to Firebase Realtime Database when you add your Firebase config
- Falls back to browser storage if Firebase is not configured yet

## Setup

1. Install Firebase CLI:
```bash
npm install -g firebase-tools
```

2. Log in:
```bash
firebase login
```

3. Initialize Firebase in this folder:
```bash
firebase init
```
Choose:
- Hosting
- Realtime Database

For Hosting:
- Public directory: `.`
- Configure as a single-page app: **Yes**
- Set up automatic builds and deploys: **No**

4. Open `index.html` and replace the `FIREBASE_CONFIG` placeholders with your project values from Firebase Console.

5. Deploy:
```bash
firebase deploy
```

## Important
- The Realtime Database rules in `database.rules.json` are open for demo/testing so the prototype works immediately.
- For production, switch to authenticated rules before real use.
- Keep the file name as `index.html` in the root folder for Firebase Hosting.

## Data path
The app stores data under:
- `gms_state/v1`

## Deploy-ready files
- `index.html`
- `firebase.json`
- `database.rules.json`
