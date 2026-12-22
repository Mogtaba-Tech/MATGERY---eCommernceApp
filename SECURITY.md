# Security and Repository Publishing

This repository is intended to contain documentation and approved showcase assets only.

## Never Publish

- Application source code if the repository is intended to remain source-free.
- `.env` files or API secrets.
- Firebase service-account JSON files.
- Private keys, signing keys, keystores, or passwords.
- User personal data, real customer records, or private screenshots.
- Production database exports.

## Firebase

Firebase client configuration files are not equivalent to service-account private keys, but they should still be reviewed before publication. Proper Firebase Authentication, Firestore Security Rules, and authorized access checks are essential.

## Screenshots

Use sample or anonymized data. Remove phone numbers, email addresses, order details, tokens, and other private information before uploading screenshots.

## APK Distribution

If an APK is added, verify that it is a release build and does not expose secrets. Consider sharing it through a controlled release or trusted download location.
