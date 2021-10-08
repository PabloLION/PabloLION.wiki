## Congrats on MUI new version

- @2021-09-17
- I was navigating to `mui icon` page with my Chrome Terminal command and I see a new UI and a new URL. For one second I thought my Chrome Terminal was down.
  But acutally it is the `material-ui` is redirected.
  Will keep reporting bugs. Congrats to the team. I prefer the new website UI to the one before.
- Just see that they changed to `@mui` . . . I'm staying with v4 and do the migration later (procrastinate)
- Usually I don't move to the new version but this time MUI X and new `styled`, new `sx` props are giving me so many "illusions" of using it. I am actually considering migrating to v5.
- Last straw: [Strict Mode support](https://mui.com/blog/mui-core-v5/#strict-mode-support)
- To use the drop down menu correctly with strict mode, I think I should move. Problem was on [findDOMNode](https://stackoverflow.com/questions/61220424/material-ui-drawer-finddomnode-is-deprecated-in-strictmode)
- At creating User Pool: if "email" is required, "unconfirmed" user cannot log in(sign in).

## Migration from v4 to v5

- @2021-09-19
- `v4` (only this line) :get Checkbox value from useRef: `<REF>.current?.checked`
- Migrating(v4->v5): In [v4 migration](https://mui.com/blog/mui-core-v5/#v4-migration), [VIDEO: Effective Refactoring with Codemods by Edd Yerburgh](https://www.youtube.com/watch?v=H9qtLutnT_g): First expose to `codemod`, `JSCodeshift`, [`AST`](https://en.wikipedia.org/wiki/Abstract_syntax_tree), ([playground](https://astexplorer.net)). I liked the video a lot, please do check it.
- [[Anecdote|Coding-anecdotes#arrayprototypeflat-is-not-called-flatten-for-mootools]]

## Fix Clicking Ripple Effect only half width.

- @2021-09-20
- Problem: Clicking Ripple only starts on the left half, not circle shape (ellipse).
- Solotion: In my `index.css` file, it was set `* {max-width:100%}`. Changed it to `100vw`(if no wide button) or remove this rule.

## Trying to add animation/transition on dark mode toggle

- @2021-09-22
- Overriding with `index.css` doesn't work:
  My components has `Computed` Attr. like below, yet there's no transition.
  ```transition-delay 0s, 0s
  transition-duration 5s, 5s
  transition-property background-color, color
  transition-timing-function ease-in, ease-in
  ```
- Changing `.css` with `yarn start` re-render will not "recreate the entire component tree"([quote origin=MUI#6685](https://github.com/mui-org/material-ui/issues/6685)) while changing theme will, also input-boxes will be cleared.
- Current best work-around:
  - In short: Don't use MUI theme.
  - [joshwcomeau](https://www.joshwcomeau.com/css/css-variables-for-react-devs/#in-a-react-app)
  - [MUI#12827](https://github.com/mui-org/material-ui/issues/12827#issuecomment-667072854)
- **My solution**: wait for MUI upgrade, having a lot faith in the team.
- Further questions
  - SSR rendering - [MUI#27651](https://github.com/mui-org/material-ui/issues/27651)
  - Performant dataviz page - [MUI#25018](https://github.com/mui-org/material-ui/issues/25018)

## Change input box autofill style (`:-webkit-autofill`)

- @2021-09-23
- [override `MuiOutlinedInput` style](https://github.com/mui-org/material-ui/issues/283#issuecomment-848309052), in MUIv5 it is like [this answer from me](https://github.com/mui-org/material-ui/issues/283#issuecomment-925484837)

## How does `ButtonGroup` works, with `IconButton` and `Button`?

- @2021-10-06
- The [`React.cloneElement()` function](https://github.com/mui-org/material-ui/blob/ea22ca9c340f01c3510a60285a9564edcbd2fcc2/packages/mui-material/src/ButtonGroup/ButtonGroup.js#L227-L237) will pass `props` to children. The modularized `IconButton` needs to receive it properly. Three effects of this:

  1.  Modularizing `IconButton` changes color and hover background shape of element.
  2.  Passing empty props changes the `Button` color and border shape in `ButtonGroup`.
  3.  `IconButton` (both MUI original and customized) in `ButtonGroup` will cause two
  <details> <summary>Error/Warning </summary>

  Warning: React does not recognize the `disableElevation` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `fullwidth` instead. If you accidentally passed it from a parent component, remove it from the DOM element.

  Warning: React does not recognize the `disableElevation` prop on a DOM element. If you intentionally want it to appear in the DOM as a custom attribute, spell it as lowercase `disableelevation` instead. If you accidentally passed it from a parent component, remove it from the DOM element.

  </details>

  [Asked and answered on `SO`](https://stackoverflow.com/questions/69485887/passing-empty-props-changes-the-button-color-in-buttongroup)

- The styling for the border is using `:not(:last-of-type)`(guess: on `<button>`).

  - `IconButton` have root node of `<button>`.
  - In `Button`, if `href` is defined, an `<a>` element will be used as the root node (otherwise a `<button>`), said in [official doc](https://mui.com/api/button/#props).

  - This explains these two questions:
    1. Property `href` changes the right border of element, because it changes the `<button>` to a `<a>`[Asked and answered on `SO`](https://stackoverflow.com/questions/69488393/button-in-buttongroup-href-property-changes-right-border)
    2. When all `IconButton`-s are on one side, other `<Button>`-s have `href` property, the hover background shape of last `IconButton` will change, because this would change the result of `:not(:last-of-type)` CSS query on `<button>`-s. 

- [Deprecated][MWE page](https://pablion.github.io/pablion-questions/MUI_PCS) hosted with `GH` Pages.
- [Deprecated] Created an [issue](https://github.com/mui-org/material-ui/issues/28899) on [MUI official repo](https://github.com/mui-org/material-ui).
- This is fixed by the PR [MUI#28645](https://github.com/mui-org/material-ui/pull/28645)
- New [MWE for MUI#28645](https://codesandbox.io/s/mui-28645-k45s7?file=/src/MUI28645.tsx)
