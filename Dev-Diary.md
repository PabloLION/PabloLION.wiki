# Note of daily coding

- This page contains short dev stories and hyperlinks to larger part of notes.
- Ordered counter-chronologically.

## 20210926

- [[AWS: Amplify Accessing Environment variables|AWS-Learning-note#amplify-accessing-environment-variables]]

## 20210925

- `GH` OAuth following [Official Guide](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)
  - CORS problem on First step. [Solved by `YT`](https://www.youtube.com/watch?v=wcUdBgktd4s): The `GET` method is just redirect.

## 20210924

- ES6
  - [Classes are not just syntactic sugar for the prototypal pattern](https://stackoverflow.com/questions/36419713/are-es6-classes-just-syntactic-sugar-for-the-prototypal-pattern-in-javascript/47671709)
  - [JavaScript has no user-defined operator overloading](https://stackoverflow.com/questions/43369984/change-behavior-of-operators)
  - But the value get by `valueOf()` can be overloaded [like this](https://stackoverflow.com/questions/19620667/javascript-operator-overloading)

## 20210923

- React Hook use local storage: ([inspired by this page](https://usehooks.com/))
  - used: [usehooks-ts](https://www.npmjs.com/package/usehooks-ts), [website](https://usehooks-typescript.com/react-hook/use-local-storage)
  - didn't use: [react-storage-hooks](https://www.npmjs.com/package/react-storage-hooks) with advanced usage, for [not-syncing problem](https://github.com/soyguijarro/react-storage-hooks/issues/49).
  - didn't use: [react-use-storage-state](https://www.npmjs.com/package/react-use-storage-state), low popularity.
  - didn't use: [@rehooks/local-storage](https://www.npmjs.com/package/@rehooks/local-storage), I don't like the API names.
- [[MUI: Change input box autofill style|MUI-(aka-Material-UI)-learning-note#change-input-box-autofill-style--webkit-autofill]]

## 20210922

- [[MUI: Trying to add animation/transition on dark mode toggle|MUI-(aka-Material-UI)-learning-note#trying-to-add-animationtransition-on-dark-mode-toggle]]

## 20210921

- Redux:
  - Tried to have `createStore` for dev mode and prod mode with dynamic export and import. Failed. Used [this](https://stackoverflow.com/questions/18118222/dynamically-import-module-in-typescript) on `SO`.
  - Typing redux store `ReturnType<typeof store.getState>` in [official document](https://redux.js.org/tutorials/typescript-quick-start) can also be `ReturnType<typeof reducers>`
  - Add default value to `state` argument of reduecer can avoid `EmptyObject | never` in the return value, while declaring reducer return value can not.

## 20210920

- [[AWS: Amplify automatically login after sign-up|AWS-Learning-note#amplify-automatically-login-after-sign-up]]
- [[AWS: Amplify use \`@aws-amplify/cli@latest\`|AWS-Learning-note#amplify-use-aws-amplifyclilatest]]
- [[MUI: migrate to V5|MUI-(aka-Material-UI)-learning-note#migration-from-v4-to-v5]]
- GitHub Wiki
  - Cannot embed video. [Best work-around so far I'v seen](https://stackoverflow.com/a/14945782/16223122) is to add a video screen shot with hyperlink refering to the video address.
  - Had to use <code>\`</code>, `GH` Doesn't support <code>\`</code> nor <code>\<pre\></code> nor <code>\<code\></code> tag in internal link `[[]]`
  - Cannot import an `MD` to another. Best work-around: link wiki page of same repo: <code>../../wiki</code> reason here: [`github/markup#346`](https://github.com/github/markup/issues/346) and [`github/markup#172`](https://github.com/github/markup/issues/172#issuecomment-33241601).
- [[MUI: Fix Clicking Ripple Effect only half width|MUI-(aka-Material-UI)-learning-note#fix-clicking-ripple-effect-only-half-width]]

## 20210919

- [[AWS: Two-days trip on AWS customizing|AWS Learning note#two-days-trip-on-aws-customizing]]

## 20210917

- [[MUI: Congrats on MUI new version|MUI-(aka-Material-UI)-learning-note#congrats-on-mui-new-version]]
