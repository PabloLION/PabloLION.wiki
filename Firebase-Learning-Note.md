# Switch to Firebase

## Hosting `.firebaseapp.com` works but `.web.app` fails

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

## No Firebase App Error with React + Webpack.

- @2021-09-29
- Error is rendered on yarn start page: `Error: Firebase: No Firebase App '[DEFAULT]' has been created.`
- Caused by Webpack chunking(bootstrap). I did import the file with `initializeApp()`. What should be done is like [this answer on `SO`](https://stackoverflow.com/a/56640144/16223122). But its only needed:
  1. Modularize the `initializeApp` in one file(`initFire` for me) and export anything(doesn't have to be `app`)
  2. Import & Export before first usage of `getApp()`(methods like `getAuth()` will call it),
  3. In this way, after Webpack it will still run first. (ES6 `export {app} from "./initFire"`)

## Test realtime DB with jest

- @2021-10-03
- Use **RD** for `realtime DB` in this chapter
- Don't forget to add `return` for async test
- The `set(Ref)` will reject on permission deny (not meeting the validation/authorization rules)
- Use `goOffline(Database)` to disconnect, in afterAll to avoid the error `A worker process has failed to exit gracefully and has been force exited. This is likely caused by tests leaking due to improper teardown. Try running with --detectOpenHandles to find leaks`
- Import from bundle `firebase`, not `@firebase`, it's for supporting `firebase` for now (found on npm)
- No need to explicitly create instance in `.test.ts`, it seems will run all written code(unused var/import) without chunking/bundling

## Realtime Database Rules

- @2021-10-04
- [Quick guide](https://firebase.google.com/docs/database/security/rules-conditions)
- [Full API](https://firebase.google.com/docs/reference/security/database)
- PATH:In `ref()`, for the string parameter `path`, value `\PATH\`, `\PATH`, `PATH\`, `PATH` are the same.

## Error Handling

- @2021-10-05
- [FirebaseError](https://firebase.google.com/docs/reference/js/v8/firebase.FirebaseError)
- [Auth Error codes](https://firebase.google.com/docs/reference/js/auth.md#autherrorcodes)

## Issue on `AuthError` interface

- @2021-10-10
- "firebase": "^9.1.2" with TypeScript
- The `AuthError` with error code `AuthErrorCodes.NEED_CONFIRMATION === "auth/account-exists-with-different-credential"` has doesn't has `AuthError` props(`appName, email, _tokenResponse`) on [Official Doc](https://firebase.google.com/docs/reference/js/auth.autherror)
- Two files in `node_modules\@firebase\`: `auth\dist\auth-public.d.ts` and `util\dist\src\errors.d.ts` indicate that either the `AuthError` is not correctly extended, or the `AuthError` get from `signInWithPopup()` method is incorrectly structured. I think it is the first one.
- Created [an issue](https://github.com/firebase/firebase-js-sdk/issues/5599) and [a PR](https://github.com/firebase/firebase-js-sdk/pull/5600) on [Firebase JS Official Repo](https://github.com/firebase/firebase-js-sdk)
