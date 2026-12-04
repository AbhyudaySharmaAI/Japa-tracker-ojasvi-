# Japa Tracker — Ojasvi Birthday Edition

Responsive Japa counter with Google sign-in, increment buttons, manual Japa addition and a live scoreboard.

## Firebase setup
1. Create a project at https://console.firebase.google.com/
2. Add a Web App and copy its config into `firebaseConfig` in `index.html`, replacing all `YOUR_...` values.
3. Authentication → Get started → Sign-in method → enable **Google**.
4. Firestore Database → Create database.
5. Firestore → Rules → publish:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /participants/{userId} {
      allow read: if request.auth != null;
      allow create: if request.auth != null
        && request.auth.uid == userId
        && request.resource.data.totalJapa == 0;
      allow update: if request.auth != null
        && request.auth.uid == userId
        && request.resource.data.diff(resource.data).affectedKeys()
          .hasOnly(['totalJapa', 'displayName', 'photoURL', 'updatedAt'])
        && request.resource.data.totalJapa is int
        && request.resource.data.totalJapa >= resource.data.totalJapa;
    }
  }
}
```

6. Authentication → Settings → Authorized domains: add your GitHub Pages domain (`USERNAME.github.io`).

## Test locally
Run `python -m http.server 8000` in this folder and open http://localhost:8000. Firebase config must be filled first.

## Publish on GitHub Pages
Create a repository, upload `index.html`, then Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Note
These starter rules allow signed-in users to read the scoreboard and only update their own total. Since totals are changed from the browser, a participant could technically manipulate their own total. For a public competition, use stricter server-side validation (Cloud Functions) before relying on rankings.
