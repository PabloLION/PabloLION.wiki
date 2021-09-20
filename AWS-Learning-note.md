## Two-days trip on AWS customizing
- 20210919
- AWS and amplify use different users 
- Amplify creates an assumed role, and it seems not possible to log out. So can't change users.
- Amplify assumed role is also in the role list. **Role list can have more than one page.**
- Not any Cognito User Pool can be used in Amplify (via `amplify import auth`). To use for "Pool and Identities", need to have a "Federated Identities" as well.
- `InvalidParameterException`, `Cannot perform specific action because there does not exist a valid use pool domain associated with the user pool`: action here is means verification email not sent or some more thing, but the account is already created.

## Amplify automatically login after sign-up.
- 20210920
- verify & confirm are different things.
- Use a Pre-Sign Up Lambda trigger to set `event.response.autoConfirmUser = true`
- Following [this `GH` answer](https://github.com/aws-amplify/amplify-js/issues/2588#issuecomment-735034792), [values are here](https://github.com/aws-amplify/amplify-console/issues/1271#issuecomment-922628954)


## Amplify use `@aws-amplify/cli@latest`
- 20210920
- After upgrading Amplify CLI from v4 to v6.0.0, need to mannually set Env. Var. like [this `GH` answer](https://github.com/aws-amplify/amplify-console/issues/1271#issuecomment-766311681)
- Additional: For error `Cannot find file './aws-exports' in './src'`, check [this `SO` answer](https://stackoverflow.com/a/64234884/16223122), see [AWS Doc](https://docs.aws.amazon.com/amplify/latest/userguide/amplify-config-autogeneration.html)