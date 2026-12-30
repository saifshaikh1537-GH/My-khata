My Khata Firebase starter — updated balance display
The customer list separately shows Old Outstanding, Today's Net Entry, and Total Due. Today's transactions are stored in a separate transaction collection and do not overwrite the Old Outstanding field.
Upload index.html and manifest.json to GitHub Pages, replacing the prior app files. Use firestore.rules and publish rules in Firebase Console > Firestore > Rules:
rules_version = '2';
service cloud.firestore {
 match /databases/{database}/documents {
  match /users/{userId}/{document=**} {
   allow read, write: if request.auth != null && request.auth.uid == userId;
  }
 }
}
Firebase Email/Password provider must be enabled. App uses a profile-name-to-synthetic-email mapping, so users see Name + Password only. Use a unique profile name; name collisions are possible.
Important limitations: This is a starter test build, not production-ready accounting software. Total Due is old outstanding plus today's net entries only; historical transactions are not automatically rolled into old outstanding on future dates. Offline cache may work after initial online login/data load, but adding new records while offline is not guaranteed to sync reliably. Keep backups and test with dummy data. Existing local browser data is not automatically migrated.
