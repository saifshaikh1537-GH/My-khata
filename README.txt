MY KHATA OFFLINE DEMO

Features:
- Profile name + password (no mobile number field)
- Customer-wise accounts, opening balance, receivables, payments, due calculation
- Date input with Set Today button
- Daily totals and transaction history
- Local offline storage in browser
- Export / restore JSON backup
- PWA service worker for offline app shell when hosted over HTTPS

IMPORTANT:
This prototype does NOT yet have cloud sync or secure server-side authentication.
The profile/password is only a local demo gate on this device/browser. Same profile on
another phone will not share records. To enable real multi-device cloud syncing,
configure a backend (e.g. Firebase) and proper authentication/database security.

To test:
- Open index.html in a browser (local storage works in supported browsers).
- For installable PWA/offline app shell, host the folder on an HTTPS static host,
  then open it in Chrome and use Add to Home Screen.
