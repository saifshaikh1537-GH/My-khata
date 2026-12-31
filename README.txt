MY KHATA UPDATE — Daily Entries + Customer Drag Order

Files:
- index.html
- manifest.json
- service-worker.js
- firestore.rules
- README.txt

Update features:
1. Adds a separate Daily Entries tab showing transactions by selected date or all history, with date, customer, payment, and new credit.
2. Keeps the dashboard at the top: Today's Credit, Today's Payments, and Total Due. The existing customer ledger and running balance remain.
3. Customers can be manually reordered by dragging their handle (☰). The order is saved in each customer's Firestore document as sortOrder.
4. Existing customer and transaction records use the same Firebase path as the previous app:
   /users/{uid}/customers/{customerId}
   /users/{uid}/customers/{customerId}/transactions/{transactionId}

IMPORTANT:
- Use the same Firebase project, login, and Firestore rules as your current app.
- Do not create a new Firebase account.
- Before replacing files, keep a copy of your current files if you want a fallback.
- Upload all five files to your existing GitHub My-khata repository, replacing the old files, and commit changes.
- Open the published GitHub Pages app online once so the new app shell can update.
- Firebase rules are included for reference; if your current rules already match, no need to change them.
- Use a test customer first. Verify Daily Entries history and drag ordering before entering real records.
- Drag-and-drop is most reliable on desktop/mouse; touch behavior can vary by mobile browser.
