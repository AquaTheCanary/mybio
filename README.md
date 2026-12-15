# MyBio

MyBio is an independent profile and link-in-bio application for **https://mybio.cc.cd**. It is maintained in this repository and does not depend on the Sitee application or Sitee Firebase project.

## Application files

- `index.html` — public homepage and application entry point
- `app.js` — routing, Firebase authentication, profile editor, public profiles and legal pages
- `styles.css` — responsive interface and profile styling
- `logo.png` — MyBio brand asset
- `privacy/index.html` — privacy policy
- `terms/index.html` — terms of service
- `firestore.rules` — MyBio-only database access rules
- `storage.rules` — profile photo storage rules
- `firebase.json` / `.firebaserc` — Firebase deployment configuration
- `vercel.json` — clean routes for the static app

## Firebase

MyBio uses its own Firebase project: **`convexllc-mybio`**.

The Firebase web configuration in `app.js` targets this project. Deploy the database and storage rules from this repository:

```bash
firebase deploy --only firestore:rules,storage --project convexllc-mybio
```

Enable Email/Password, Google, GitHub and Microsoft providers in Firebase Authentication. Add `mybio.cc.cd` to Authentication → Settings → Authorized domains.

## Hosting

The custom domain currently serves from GitHub Pages (the live response is served by GitHub Pages, not Vercel). Publish the `main` branch from the repository root in Settings → Pages. The `CNAME` file points to `mybio.cc.cd`, `.nojekyll` keeps static assets available, and `404.html` restores client-side routes such as `/login`, `/dashboard` and `/@username`. The repository also includes `vercel.json` if the project is intentionally moved to Vercel later.

## Routes

- `/` — homepage
- `/login` — sign in
- `/signup` — create an account
- `/dashboard` — profile editor
- `/@username` — public profile
- `/privacy` — privacy policy
- `/terms` — terms of service
