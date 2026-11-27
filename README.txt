JL'S ONLINE SHOP — Firebase-connected starter

Included:
- Customer product listing and order form
- Admin email/password login (UID restricted)
- Admin product add/edit/delete, image selection from phone gallery
- Admin order list and status updates

IMPORTANT:
1. Welcome to JL'S ONLINE SHOP! Your online shopping destination.
2. It uses the Firebase web config supplied by the owner.
3. Firebase Authentication email/password must be enabled and the admin user UID must match the one in index.html and firestore.rules.
4. Publish firestore.rules in Firebase Console > Firestore Database > Rules.
5. Deploy index.html to an HTTPS static host before customers can use it.
6. Add your products from the Admin tab after deployment.
7. Image files are compressed and stored as base64 in Firestore documents. Use small product photos; Firestore has a 1 MiB document limit. For larger image storage, configure Firebase Storage and check current billing requirements.
8. Customer order creation is currently open to the public. Add App Check, validation/rate limiting, and stricter production controls before wide public launch.
9. GCash is instructions only; this app does not process payments.
10. Do not share admin password or OTP.
