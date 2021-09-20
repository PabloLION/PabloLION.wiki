## Congrats on MUI new version

- 20210917
- I was navigating to `mui icon` page with my Chrome Terminal command and I see a new UI and a new URL. For one second I thought my Chrome Terminal was down.
  But acutally it is the `material-ui` is redirected.
  Will keep reporting bugs. Congrats to the team. I prefer the new website UI to the one before.
- Just see that they changed to `@mui` . . . I'm staying with v4 and do the migration later (procrastinate)
- Usually I don't move to the new version but this time MUI X and new `styled`, new `sx` props are giving me so many "illusions" of using it. I am actually considering migrating to v5.
- Last straw: [Strict Mode support](https://mui.com/blog/mui-core-v5/#strict-mode-support)
- To use the drop down menu correctly with strict mode, I think I should move. Problem was on [findDOMNode](https://stackoverflow.com/questions/61220424/material-ui-drawer-finddomnode-is-deprecated-in-strictmode)
- At creating User Pool: if "email" is required, "unconfirmed" user cannot log in(sign in).

## Migration from v4 to v5

- 20210919
- `v4` (only this line) :get Checkbox value from useRef: `<REF>.current?.checked`
- Migrating(v4->v5): In [v4 migration](https://mui.com/blog/mui-core-v5/#v4-migration), [VIDEO: Effective Refactoring with Codemods by Edd Yerburgh](https://www.youtube.com/watch?v=H9qtLutnT_g): First expose to `codemod`, `JSCodeshift`, [`AST`](https://en.wikipedia.org/wiki/Abstract_syntax_tree), ([playground](https://astexplorer.net)). I liked the video a lot, please do check it.
- [[Anecdote|Coding-anecdotes#arrayprototypeflat-is-not-called-flatten-for-mootools]]

## Fix Clicking Ripple Effect only half width.
- 20210920
- Problem: Clicking Ripple only starts on the left half, not circle shape (ellipse).
- Solotion: In my `index.css` file, it was set `* {max-width:100%}`. Changed it to `100vw`(if no wide button) or remove this rule.
