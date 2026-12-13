# MyBio

MyBio is a profile and link-in-bio app for mybio.cc.cd.

## Features
- Google and email/password authentication
- Profile photo upload
- Unique usernames and public profiles at `/@username`
- Profile descriptions and external links
- Live profile preview

## Firebase setup
Add `mybio.cc.cd` to Firebase Authentication authorised domains, then deploy rules:

```bash
firebase deploy --only firestore:rules,storage --project convexllc-sitee
```
