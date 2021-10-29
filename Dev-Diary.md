# Note of daily coding

- This page contains short dev stories and hyperlinks to larger part of notes.
- Only "hard to find on google" things are noted.
- Ordered counter-chronologically.
- Not modularized:
  - GitHub Wiki 0920 1003 1006
  - GitHub Pages 1007
  - GitHub Action 1010
  - Redux 0921
  - React Hook 0923 1013 1018
  - ES6 0924 1004 1021
  - Jest 0930 1004
  - Yarn 0930
  - TypeScript 1004 20211012
  - Online Sandbox 1008
  - Web 20211012
  - CSS 1016
  - HTML 1021

## 2021-10-29

test

## 2021-10-24

- [ ] VSCode: why VS code cannot format `main.*.chunk.js` while chrome can (with pretty print)?
- [[Firebase Local Emulator Suite|Firebase-Learning-Note#firebase-local-emulator-suite]]
- [[Firebase API key security|Firebase-Learning-Note#firebase-api-key-security]]

## 2021-10-21

- HTML: For `img` tag `src` attr, it's not needed to fetch an SVG then encode it with `base64`. Just put the URI in `src`.
- JS: `Object.assign()` will change first var.
- MUI
  - [[MUI: Custom attributes with Typescript|MUI-(aka-Material-UI)-learning-note#Custom attributes with Typescript]]
  - [[MUI: Custom hook with class component|MUI-(aka-Material-UI)-learning-note#Custom hook with class component]]
  - [[MUI: Set attribute of a MUI component|MUI-(aka-Material-UI)-learning-note#Set attribute of a MUI component]]
- Adding a lot of pages since 2021-10-14. Nothing special to note since they are all in `commits`.

## 2021-10-18

- React Hook: Using setState for a JSX.Element might cause a long execution time, hence cause a memory leak.

## 2021-10-16

- CSS: Shortest way to set a circle button is to set `border-radius` to a large non-percentage value (from https://stackoverflow.com/questions/29966499/border-radius-in-percentage-and-pixels-px-or-em/69492375#69492375)

## 2021-10-13

- React Hook
  - Calling useSelector, even for unused var, will cause a render.
  - Customized hook cannot pass status, unless other status hooks like `useLocalStorage()`, `useContext()` are called.

## 2021-10-12

- [[MUI: <IconButton> does not extend <Button>|MUI-(aka-Material-UI)-learning-note#iconbutton-does-not-extend-button]]

- TS: PR#5600 on firebase-js-sdk
  - @2021-10-12
  - [URL of PR#5600](https://github.com/firebase/firebase-js-sdk/pull/5600)
  - In the context of a type for property of an interface, `extends` cannot be used. The `&`(intersection) operator has same effect.
  - There is not requirement in typescript for an exact match between the implementing class field and the interface field.([origin](https://stackoverflow.com/questions/55137866/why-is-this-extra-property-allowed-on-my-typescript-object/55138263#55138263))
  - [ ] Read [Type theory](https://en.wikipedia.org/wiki/Type_theory)
- Web: Good article about [URI URL URN IRI URC](https://renenyffenegger.ch/notes/development/web/URI-URL-URN-IRI-URC/)

## 2021-10-11

- [[MUI: Import svg from DiceBear Jdenticon API|MUI-(aka-Material-UI)-learning-note#import-svg-from-dicebear-jdenticon-api]]

## 2021-10-10

- [[Firebase: Issue on AuthError interface|Firebase-Learning-Note#issue-on-autherror-interface]]
- GitHub Action: Can't solve error /bin/sh: 1: react-scripts: not found

## 2021-10-08

- Online Sandbox: Testing Stackblitz and CodeSandbox.
  - Stackblitz is much faster but the package can only be imported from its own NPManager.
  - CodeSandbox can add [preview packages](https://github.com/mui-org/material-ui/pull/28645#issuecomment-935444237)

## 2021-10-07

- GitHub Pages:
  - Hosted a [MWE with GitHub Pages](https://github.com/Pablion/pablion-questions/)
  - CRA has [Advanced Configuration](https://create-react-app.dev/docs/advanced-configuration/), like changing `PORT` and `GENERATE_SOURCEMAP`
  - CRA needs extra settings to [Build GitHub Pages for Relative Paths](https://create-react-app.dev/docs/deployment/) like "https://pablion.github.io/pablion-questions/". In the same page, there are also chapters about hosting on GitHub and Firebase.
  - For SPA redirect, [repo rafgraph/spa-github-pages](https://github.com/rafgraph/spa-github-pages) is very useful

## 2021-10-06

- [[MUI: 5.0.2 Question bundle on ButtonGroup and IconButton|MUI-(aka-Material-UI)-learning-note#question-howwhy-does-the-props-affects-the-style-on-buttongroup-and-iconbutton]]

## 2021-10-05

- [[Firebase: Error Handling|Firebase-Learning-Note#error-handling]]

## 2021-10-04

- Jest: `toThrow()` metohd accept `regex|string|Error|<error class>`. When passing a `string`, it will only check if "error message includes the substring". To make it a exact match, use `Error(<string>)`. [More detailed on Offical Doc](https://jestjs.io/docs/expect#tothrowerror)
- Jest: suppresing `console.warn` `jest.spyOn(console, 'warn').mockImplementation(() => {});` (from [answer on `SO`](https://stackoverflow.com/a/58717352/16223122)), [offical doc](https://jestjs.io/docs/jest-object#jestspyonobject-methodname)
- Jest: My jest didnt throw error because in `catch(error){}` I threw `Error`, not `error`. To avoid this "invisible" typo error, always prefer using `err`. (90min)
- TypeScript: With `Exclude<keyof typeof CUSTOMIZED_CLASS, "prototype">` can get all `static` propeties. `Exclude<>` here is new for me.
- ES6: class inheritence `class B extends A` needs to call `super()` and the return value of `A.constructor()` is in `B.this`.

## 2021-10-03

- [[Test realtime DB with jest|Firebase Learning Note#testrealtime db with jest]]
- GitHub Wiki: Internal link like `[[]]` can use on both title and chapter name with/without `-`(dash). E.g. last line.

## 2021-09-30

- Yarn: upgrade `npm upgrade --global yarn`
- Jest
  - Jest was for React and Mocha for Node.js
  - [This video](https://www.youtube.com/watch?v=7r4xVDI2vho&ab_channel=TraversyMedia) is not clipped, worse than the official doc.
  - All `console.log` will be shown at the end of file, together. `console.log` will increase ~60ms execution time.
  - [Mock Functions](https://jestjs.io/docs/mock-functions) called in `beforeEach()` in [Setup and Teardown](https://jestjs.io/docs/setup-teardown) will add `FUN.mock.calls.length` of each `test()`, not accumulative(the accumulative one is `FUN.mock.invocationCallOrder`. but by `beforeAll()` will not(no effect). The `jest.fn()` called outside `test()` will have `undefined` as `mock.result[0].value`.

## 2021-09-29

- [[Fire: Hosting .firebaseapp.com works but .web.app fails|Firebase-Learning-Note#hosting-firebaseappcom-works-but-webapp-fails]]
- [[Fire: Aboout Offical documentation|Firebase-Learning-Note#firebase-documentation]]
- [[Fire: No Firebase App Error with React + Webpack|Firebase-Learning-Note#no-firebase-app-error-with-react--webpack]]

## 2021-09-28

- [[GH OAuth: Get user's access token|GitHub-Learning-Note#get-users-access-token]]

## 2021-09-27

- [[GH OAuth: Redirect users back by GitHub|GitHub-Learning-Note#redirect-users-back-by-github]]

## 2021-09-26

- [[AWS: Amplify Accessing Environment variables|AWS-Learning-note#amplify-accessing-environment-variables]]

## 2021-09-25

- [[GH OAuth: Request users' GitHub identity by redirect|GitHub-Learning-Note#request-users-github-identity-by-redirect]]

## 2021-09-24

- ES6
  - [Classes are not just syntactic sugar for the prototypal pattern](https://stackoverflow.com/questions/36419713/are-es6-classes-just-syntactic-sugar-for-the-prototypal-pattern-in-javascript/47671709)
  - [JavaScript has no user-defined operator overloading](https://stackoverflow.com/questions/43369984/change-behavior-of-operators)
  - But the value get by `valueOf()` can be overloaded [like this](https://stackoverflow.com/questions/19620667/javascript-operator-overloading)

## 2021-09-23

- React Hook use local storage: ([inspired by this page](https://usehooks.com/))
  - used: [usehooks-ts](https://www.npmjs.com/package/usehooks-ts), [website](https://usehooks-typescript.com/react-hook/use-local-storage)
  - didn't use: [react-storage-hooks](https://www.npmjs.com/package/react-storage-hooks) with advanced usage, for [not-syncing problem](https://github.com/soyguijarro/react-storage-hooks/issues/49).
  - didn't use: [react-use-storage-state](https://www.npmjs.com/package/react-use-storage-state), low popularity.
  - didn't use: [@rehooks/local-storage](https://www.npmjs.com/package/@rehooks/local-storage), I don't like the API names.
- [[MUI: Change input box autofill style|MUI-(aka-Material-UI)-learning-note#change-input-box-autofill-style--webkit-autofill]]

## 2021-09-22

- [[MUI: Trying to add animation/transition on dark mode toggle|MUI-(aka-Material-UI)-learning-note#trying-to-add-animationtransition-on-dark-mode-toggle]]

## 2021-09-21

- Redux:
  - Tried to have `createStore` for dev mode and prod mode with dynamic export and import. Failed. Used [this](https://stackoverflow.com/questions/18118222/dynamically-import-module-in-typescript) on `SO`.
  - Typing redux store `ReturnType<typeof store.getState>` in [official document](https://redux.js.org/tutorials/typescript-quick-start) can also be `ReturnType<typeof reducers>`
  - Add default value to `state` argument of reduecer can avoid `EmptyObject | never` in the return value, while declaring reducer return value can not.

## 2021-09-20

- [[AWS: Amplify automatically login after sign-up|AWS-Learning-note#amplify-automatically-login-after-sign-up]]
- [[AWS: Amplify use \`@aws-amplify/cli@latest\`|AWS-Learning-note#amplify-use-aws-amplifyclilatest]]
- [[MUI: migrate to V5|MUI-(aka-Material-UI)-learning-note#migration-from-v4-to-v5]]
- [[GitHub flavor markdown|GitHub Wiki#GitHub flavor markdown]]
  - Cannot embed video. [Best work-around so far I'v seen](https://stackoverflow.com/a/14945782/16223122) is to add a video screen shot with hyperlink refering to the video address.
  - Had to use `<code/>`tag to quote <code>\`</code>(backtick character), `GH` Doesn't support <code>\`</code> nor <code>\<pre\></code> nor <code>\<code\></code> tag in internal link `[[]]`
  - Cannot import an `MD` to another. Best work-around: link wiki page of same repo: <code>../../wiki</code> reason here: [`github/markup#346`](https://github.com/github/markup/issues/346) and [`github/markup#172`](https://github.com/github/markup/issues/172#issuecomment-33241601).
- [[MUI: Fix Clicking Ripple Effect only half width|MUI-(aka-Material-UI)-learning-note#fix-clicking-ripple-effect-only-half-width]]

## 2021-09-19

- [[AWS: Two-days trip on AWS customizing|AWS Learning note#two-days-trip-on-aws-customizing]]

## 2021-09-17

- [[MUI: Congrats on MUI new version|MUI-(aka-Material-UI)-learning-note#congrats-on-mui-new-version]]
