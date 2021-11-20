# Note of daily coding

- This page contains short dev stories and hyperlinks to larger part of notes.
- Only "hard to find on google" things are noted.
- Ordered counter-chronologically.
- Not modularized:
  - GitHub Pages 1007
  - GitHub Action 1010
  - Redux 0921
  - Jest 0930 1004
  - Yarn 0930
  - TypeScript 1004 20211012
  - Online Sandbox 1008
  - Web 20211012
  - CSS 1016
  - HTML 1021
  - NAS 1109
  - Mac 1109
  - Node 1110 1111
  - UNTRACKED since 1112

## 2021-11-18

- DEV-10

| Real World          | ARTcoin            |
| ------------------- | ------------------ |
| ARTcoin             | gold               |
| aUSD                | USD                |
| deposit             | Stake              |
| interest of deposit | mint aUSD with ART |

- Learn Coursera[[link needed]]

- ZKP terms: #GATHER_POINT

  | Field   | Term   | Definition                   |
  | ------- | ------ | ---------------------------- |
  | zkSNARK | QAP    | Quadratic Arithmetic Program |
  | zkSNARK | Circom | language for SNAKR functions |

- completeness/soundness: necessity and sufficiency in knowledge $\Leftrightarrow$ proof.

## 2021-11-17

- ZKP#idea: In an (interactive) ZKP system, the prover can fool the verifier plagiarizing the same answer from a real ZKP prover. Like I request a 3-color map from M$, and M$ doesn't have the answer, but he asks google with same question and google's prover was real. Idea from reading [Origin3](https://blog.cryptographyengineering.com/2014/11/27/zero-knowledge-proofs-illustrated-primer-part-2/)
- Schnorr protocol=[Schnorr signature](https://en.wikipedia.org/wiki/Schnorr_signature): an algorithm for signing messages based on [Schnorr group](https://en.wikipedia.org/wiki/Schnorr_group).
- ZKP:NIZK: [NIZK](https://en.wikipedia.org/wiki/Non-interactive_zero-knowledge) is a type of zero-knowledge proof. Core: a decent hash function lying around

## 2021-11-16

- [ ] More on NPComplete Problems: Reading list [Origin1](https://www.geeksforgeeks.org/proof-that-independent-set-in-graph-theory-is-np-complete/)
- NPComplete Problem: Independent set $\leq_P$ Clique Problem. [Origin1](https://www.geeksforgeeks.org/proof-that-independent-set-in-graph-theory-is-np-complete/)
- 3-SAT $\leq_P$ 3-Coloring. [Origin1](https://www.geeksforgeeks.org/proof-that-independent-set-in-graph-theory-is-np-complete/)
- NPComplete Problem: 3-SAT $\leq_P$ Independent Set. [Origin2](https://www.cs.cmu.edu/~ckingsf/bioinfo-lectures/sat.pdf)

## 2021-11-15

- ZKP, simulator: Verifier's move cannot be predictable, this includes that time is not reversible.
- ZKP#idea with probabilistic model: Prover: I will score 60% of total points.
- ZKP is based on cryptographic algorithm: https://en.wikipedia.org/wiki/Commitment_scheme We can change the key so that the "authenticator" sees different result when opening the box with different keys? Just like the "time machine experiment" in https://blog.cryptographyengineering.com/2014/11/27/zero-knowledge-proofs-illustrated-primer/ The cost is to break the hash-key system, so maybe its practically safe.

- ZKP#idea: Any NP-complete problem can be designed into a cryptographic algorithm.
- ZKP#idea: We can also use ZKP to verify messages like password without passing it. (e.g. require&compare Hash(msg+'a'), Hash(msg+'b'), Hash(msg+'c'), although practically this is worse than just using an asymmetric cryptography.)
- UX: If a setting needs to confirm/save. Use a floating button or put the button at the beginning.
- Crypto Currency: mint:
  > Minting is the process of validating information, creating a new block, and recording that information into the blockchain. Thus, Proof-of-Stake is the minting process for how blocks are created and how data is added to a block.
  > [Origin](https://phemex.com/blogs/crypto-minting-vs-crypto-mining)
  > Creating new crypto coins using a proof-of-stake (PoS) consensus algorithm. In contrast, proof-of-work (PoW) cryptos come into existence by being "mined." The mining and minting terms were created from real-world coin making. Gold and silver are "mined" out of the ground and then "minted" into coins for circulation.
  > [Origin](https://www.pcmag.com/encyclopedia/term/crypto-minting)

## 2021-11-12

- Discord server `𝔸𝕀𝕄`: Readme (discarded) @2021-11-15

## 2021-11-11

- [Node.js](https://www.youtube.com/watch?v=TlB_eWDSMt)
- [Node with `TS`](https://www.youtube.com/watch?v=1UcLoOD1lRM)
- [yargs for CLI](https://www.youtube.com/watch?v=7rU6Iu6Oq6E)
- [Permission denied yarn/npm link](https://github.com/yarnpkg/yarn/issues/3587)

## 2021-11-10

- Mac: M1+VSCode: There is a version for arm64, which runs terminal with `arch>arm64`, different from `arch>i386` from universal Mac version. Found [here](https://github.com/microsoft/vscode/issues/116763)
- [Node CLI(JS)](https://www.youtube.com/watch?v=s2h28p4s-Xs&ab_channel=Twilio)

## 2021-11-09

- Mac: CapsLock in Chinese version `中/英` can switch to English with half-width punctuation.
- NAS(synology): Excessive disk activity
  - Tried: `swapoff -a` from https://www.geeksforgeeks.org/how-to-permanently-disable-swap-in-linux/
  - Tried: disable time machine automatically back up.
  - [ ] Still watching (observation @2021-11-15: much less noise)

## 2021-11-05

- Concept [`pub/sub`](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)
- [[Firebase: Test cloud function locally|Firebase-Learning-Note#Test cloud function locally]]

## 2021-11-05

- Concept [`pub/sub`](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)
- [[Firebase: Test cloud function locally|Firebase-Learning-Note#Test cloud function locally]]
- [Algorand: get started](https://developer.algorand.org/docs/get-started/dapps/pyteal/)

## 2021-11-03

- [[Firebase: Extension for Storage rules|Firebase-Learning-Note#Extension for Storage rules]]
- [[Firebase: Fetch storage resource without login|Firebase-Learning-Note#Fetch storage resource without login]]

## 2021-10-29

- [ ] [[GitHub Wiki:local env for GitHub Wiki|GitHub Wiki Learning Note#Local Env]]

## 2021-10-28

- [ ] [[VSCE: Use non-relative path in VSCE|VSCE-Learning-Note#Use non-relative path]]

## 2021-10-27

- [ ] [[VSCE: Running option|VSCE-Learning-Note#Running option]]

## 2021-10-24

- [ ] VSCode: why VS code cannot format `main.*.chunk.js` while chrome can (with pretty print)?
- [[Firebase Local Emulator Suite|Firebase-Learning-Note#firebase-local-emulator-suite]]
- [[Firebase API key security|Firebase-Learning-Note#firebase-api-key-security]]

## 2021-10-21

- HTML: For `img` tag `src` attr, it's not needed to fetch an SVG then encode it with `base64`. Just put the URI in `src`.
- [[ES6: Object.assign()|ES6-Learning-Note#ObjectAssign]]
- MUI
  - [[MUI: Custom attributes with Typescript|MUI-(aka-Material-UI)-learning-note#Custom attributes with Typescript]]
  - [[MUI: Custom hook with class component|MUI-(aka-Material-UI)-learning-note#Custom hook with class component]]
  - [[MUI: Set attribute of a MUI component|MUI-(aka-Material-UI)-learning-note#Set attribute of a MUI component]]
- Adding a lot of pages since 2021-10-14. Nothing special to note since they are all in `commits`.

## 2021-10-18

- [[React: Using Hooks|React Learning Note#Using Hooks]]

## 2021-10-16

- CSS: Shortest way to set a circle button is to set `border-radius` to a large non-percentage value (from https://stackoverflow.com/questions/29966499/border-radius-in-percentage-and-pixels-px-or-em/69492375#69492375)

## 2021-10-13

- [[React: Using Hooks|React Learning Note#Using Hooks]]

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
- [[ES6: Class inheritance|ES6-Learning-Note#Class inheritance]]

## 2021-10-03

- [[Test realtime DB with jest|Firebase Learning Note#test realtime db with jest]]
- [[GitHub Wiki Links|GitHub Wiki Learning Note#GitHub flavor markdown Links]]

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

- [[ES6: Overloading a built-in Class|ES6 Learning Note#Overloading a built-in Class]]

## 2021-09-23

- [[React: use local storage with hook|React Learning Note#Use local storage]]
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
- [[GitHub flavor markdown|GitHub Wiki Learning Note#GitHub flavor markdown]]
- [[MUI: Fix Clicking Ripple Effect only half width|MUI-(aka-Material-UI)-learning-note#fix-clicking-ripple-effect-only-half-width]]

## 2021-09-19

- [[AWS: Two-days trip on AWS customizing|AWS Learning note#two-days-trip-on-aws-customizing]]

## 2021-09-17

- [[MUI: Congrats on MUI new version|MUI-(aka-Material-UI)-learning-note#congrats-on-mui-new-version]]
