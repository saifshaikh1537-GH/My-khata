My Khata Firebase-connected starter
1. Upload index.html, manifest.json, service-worker.js to GitHub Pages.
2. Firestore Rules: publish firestore.rules in Firebase Console > Firestore Database > Rules.
3. Firebase Authentication must have Email/Password enabled.
4. Test using dummy data first.

Login internally converts profile name to a synthetic email. Profile names are case-insensitive and spaces become dots; similar names may collide. Password must be 6+ characters.
This starter uses Firebase cloud storage and browser Firestore persistence/cache, but offline writes and cross-device sync should be tested carefully. It is not a full accounting-grade app. Keep exports/backups and do not rely on it for critical records without testing.
