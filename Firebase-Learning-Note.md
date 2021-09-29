# Switch to Firebase

## Solve `.firebaseapp.com` works but `.web.app` fails

- @2021-09-29
- Firebase default hosting domains: only `.firebaseapp.com` works but `.web.app` fails
- [Same question on `SO`](https://stackoverflow.com/questions/67068481/firebase-default-hosting-domains-only-firebaseapp-com-works-but-web-app-fails)
- https://firebase.google.com/support/troubleshooter/contact
- My case: in <12h it gets repaired.

## Firebase documentation:

- @2021-09-29
- Was trying to set username in the sign up process, then I saw `user.updateProfile(profile)`, in V9 its actually `Auth.updateProfile(User,Profile)`.
- In the official doc, search result may be V8 (https://firebase.google.com/docs/reference/js/v8/) but I'm using V9. Check your `@firebase` package version in `package.json` and firebase CLI version with `firebase -V`.
- [ ] TODO: Make the extension to show disable.

## Issue with React + Webpack, Error: Firebase: No Firebase App '[DEFAULT]' has been created.

- @2021-09-29
- Error is rendered on yarn start page: `Firebase: No Firebase App '[DEFAULT]' has been created.`
- Caused by Webpack chunking(bootstrap). I did import the file with `initializeApp()`. What should be done is like [this answer on `SO`](https://stackoverflow.com/a/56640144/16223122). But its only needed:
  1. Modularize the `initializeApp` in one file(`initFire` for me) and export anything(doesn't have to be `app`)
  2. Import & Export before first usage of `getApp()`(methods like `getAuth()` will call it),
  3. In this way, after Webpack it will still run first. (ES6 `export {app} from "./initFire"`)
