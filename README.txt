Probashi Shopping Home - corrected root layout

Files are arranged for the current GitHub repository where index.html is at the root:
- index.html: customer order page
- firebase.json: Hosting public directory is the repository root
- firestore.rules: restricted customer order creation and admin-only order access

Important:
This is not deployed. Firebase Firestore currently uses deny-all rules until the rules in this file are safely published. Do not publish the website or expect orders to work until Firebase rules are deployed and tested. The admin panel is not implemented yet.

Deployment using Firebase CLI normally requires a computer or a cloud development environment.
