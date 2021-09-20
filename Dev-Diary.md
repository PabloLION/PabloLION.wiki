# Daily routains of coding

## Congrats on MUI new version.
- 20210917
- I was navigating to `mui icon` page with my Chrome Terminal command and I see a new UI and a new URL. For one second I thought my Chrome Terminal was down. 
But acutally it is the `material-ui` is redirected. 
Will keep reporting bugs. Congrats to the team. I prefer the new website UI to the one before.
- Just see that they changed to `@mui` . . . I'm staying with v4 and do the migration later (procrastinate)
- Usually I don't move to the new version but this time MUI X and new `styled`, new `sx` props are giving me so many "illusions" of using it. I am actually considering migrating to v5.
- Last straw: [Strict Mode support](https://mui.com/blog/mui-core-v5/#strict-mode-support)
- To use the drop down menu correctly with strict mode, I think I should move. Problem was on [findDOMNode](https://stackoverflow.com/questions/61220424/material-ui-drawer-finddomnode-is-deprecated-in-strictmode)
- At creating User Pool: if "email" is required, "unconfirmed" user cannot log in(sign in).

## Two-days trip on AWS customizing
- 20210919
- AWS and amplify use different users 
- Amplify creates an assumed role, and it seems not possible to log out. So can't change users.
- Amplify assumed role is also in the role list. **Role list can have more than one page.**
- Not any Cognito User Pool can be used in Amplify (via `amplify import auth`). To use for "Pool and Identities", need to have a "Federated Identities" as well.
- `InvalidParameterException`, `Cannot perform specific action because there does not exist a valid use pool domain associated with the user pool`: action here is means verification email not sent or some more thing, but the account is already created.

## MUI(v5)
- v4, 20210919: get Checkbox value from useRef: `<REF>.current?.checked`
- Migrating(v4->v5): In [v4 migration](https://mui.com/blog/mui-core-v5/#v4-migration), [VIDEO: Effective Refactoring with Codemods by Edd Yerburgh](https://www.youtube.com/watch?v=H9qtLutnT_g): First expose to `codemod`, `JSCodeshift`, [`AST`](https://en.wikipedia.org/wiki/Abstract_syntax_tree), ([playground](https://astexplorer.net)). I liked the video a lot, please do check it.
