 <!-- React-Learning-Note of [gh-wiki], at 211029 -->

## Use local storage

- @2021-09-23
- Inspired by [usehooks](https://usehooks.com/)
- used: [usehooks-ts](https://www.npmjs.com/package/usehooks-ts), [website](https://usehooks-typescript.com/react-hook/use-local-storage)
- didn't use: [react-storage-hooks](https://www.npmjs.com/package/react-storage-hooks) with advanced usage, for [not-syncing problem](https://github.com/soyguijarro/react-storage-hooks/issues/49).
- didn't use: [react-use-storage-state](https://www.npmjs.com/package/react-use-storage-state), low popularity.
- didn't use: [@rehooks/local-storage](https://www.npmjs.com/package/@rehooks/local-storage), I don't like the API names.

## Using Hooks

- @2021-10-13
- Calling useSelector, even for unused var, will cause a render.
- Customized hook cannot pass status, unless other status hooks like `useLocalStorage()`, `useContext()` are called.
- @2021-10-18
- Using setState for a JSX.Element might cause a long execution time, hence cause a memory leak.
