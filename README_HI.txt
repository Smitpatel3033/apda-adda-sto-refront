APDA ADDA — setup guide (Hindi)

FILES
- index.html: customer storefront + owner login/admin panel
- firestore.rules: secure Firestore rules

IMPORTANT
1. Firebase Console > Authentication > Get started > Sign-in method > Email/Password > Enable > Save.
2. Authentication > Users > Add user. Use the owner email configured in index.html and set a strong password yourself. Do not send the password or OTP to anyone.
3. Firestore Database > Rules. Replace the rules with the contents of firestore.rules and click Publish.
4. Host index.html on a static hosting provider to get a public website URL. This ZIP alone is not a live website.
5. Open the hosted site. Owner signs in with the email/password created in Firebase Authentication.
6. Customers can view products. Only the verified owner email can add/edit/delete products.

The Firebase web config in index.html is client-side configuration. Never put passwords or service-account private keys in the website.
