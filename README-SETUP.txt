XUANHUY.STORE - Firebase setup

1. Create a Firebase project and a Web App.
2. Enable Authentication > Email/Password.
3. Create Firestore Database.
4. Copy the Web App config into firebase-config.js.
5. Publish firestore.rules in Firebase Console > Firestore > Rules.
6. Open Shop, register a customer account.
7. In Firestore, open users/<that UID> and change role from customer to admin for the CHR account.
8. Upload index.html, xuanhuy-admin.html, firebase-config.js and firestore.rules to GitHub Pages.

Important: never put a service-account private key in the website. The Firebase Web config is intended for browser apps; Firestore Rules provide the access control.
