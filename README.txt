MY KHATA - FRESH VERSION

Files:
- index.html: app
- manifest.json: installable app settings
- service-worker.js: basic app-shell offline cache
- firestore.rules: Firebase database security rules

SETUP
1. Upload all files to the ROOT of your existing GitHub Pages repository, replacing files with the same names.
2. In Firebase Console, open Authentication > Sign-in method and enable Email/Password.
3. Open Firestore Database > Rules. Publish the rules in firestore.rules.
4. Open your GitHub Pages website and create a profile name + password.
5. Use the same profile name and password on later visits.

IMPORTANT
- This is a fresh data structure. It uses /users/{your-auth-uid}/customers/{customerId} and each customer's transactions subcollection.
- As you said you have no existing customer records, this starts with an empty ledger.
- Never publish Firebase Admin SDK keys or service-account files. The web config in index.html is the public Firebase web-app config.
- Test first with sample customers and amounts.
- Offline: the app shell is cached and Firestore local persistence is enabled where supported. First login and first data load require internet. Offline writes queue and should sync after reconnecting; test carefully before relying on it.
- Firebase/GitHub free quotas are limited and usage may incur charges if you exceed them.
- The profile name is converted to a synthetic email for Firebase Email/Password login. Do not use the same profile name for separate people.
- Deleting a customer permanently deletes its transactions.
