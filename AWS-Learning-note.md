# What does this page say

- All AWS related, mainly Amplify (till 2021-09-26)
- Chapters are chronologically ordered, assumably, also from easy to difficult.

## Two-days trip on AWS customizing

- @2021-09-19
- AWS and amplify use different users
- Amplify creates an assumed role, and it seems not possible to log out. So can't change users.
- Amplify assumed role is also in the role list. **Role list can have more than one page.**
- Not any Cognito User Pool can be used in Amplify (via `amplify import auth`). To use for "Pool and Identities", need to have a "Federated Identities" as well.
- `InvalidParameterException`, `Cannot perform specific action because there does not exist a valid use pool domain associated with the user pool`: action here is means verification email not sent or some more thing, but the account is already created.

## Amplify automatically login after sign-up

- @2021-09-20
- verify & confirm are different things.
- Use a Pre-Sign Up Lambda trigger to set `event.response.autoConfirmUser = true`
- Following [this `GH` answer](https://github.com/aws-amplify/amplify-js/issues/2588#issuecomment-735034792), [values are here](https://github.com/aws-amplify/amplify-console/issues/1271#issuecomment-922628954)

## Amplify use `@aws-amplify/cli@latest`

- @2021-09-20
- After upgrading Amplify CLI from v4 to v6.0.0, need to mannually set Env. Var. like [this `GH` answer](https://github.com/aws-amplify/amplify-console/issues/1271#issuecomment-766311681)
- Additional: For error `Cannot find file './aws-exports' in './src'`, check [this `SO` answer](https://stackoverflow.com/a/64234884/16223122), see [AWS Doc](https://docs.aws.amazon.com/amplify/latest/userguide/amplify-config-autogeneration.html)

## Amplify Accessing [Environment variables](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html)

- @2021-09-26
- Solution: On Amplify-backend: See `Q3`,`Q4` below. Locally, please commend [this answer on "How to add environment variables to AWS amplify?"](https://stackoverflow.com/a/68581407/16223122), and also [this one on "Adding an .env file to React Project"](https://stackoverflow.com/a/49579700/16223122) which refers to [Adding Custom EV](https://create-react-app.dev/docs/adding-custom-environment-variables/)
- Amplify remote EV not tested @2021-09-26
- _Environment variables_, short as **EV** in this chapter.
- It is said in the [Environment variables](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html) page:
  > As a best practice, you can use environment variables to expose these configurations. All environment variables that you add are encrypted to prevent rogue access, so you can use them to store secret information.
- Also, it is shown how to access EV after publish(seems broken?), but did'nt tell us how we can read them from a local test build.
  - seems broken for these questions on `SO`
  - [Q1:How to add environment variables to AWS amplify?](https://stackoverflow.com/questions/64072288/how-to-add-environment-variables-to-aws-amplify)
  - [Q2:Amplify save environment variables to backend](https://stackoverflow.com/questions/66176973/amplify-save-environment-variables-to-backend/69331262#69331262)
- Many questions on `SO` but few are answered.
  - [Q3:How to use AWS Amplify environment variables in React app?](https://stackoverflow.com/questions/66138372/how-to-use-aws-amplify-environment-variables-in-react-app)
  - [Q4:How to add environment variables to AWS amplify?](https://stackoverflow.com/questions/64072288/how-to-add-environment-variables-to-aws-amplify/67318125#67318125), by the way, we don't have to use "[secrets manager](https://aws.amazon.com/secrets-manager/)" when hosting on Amplify. The [AWS Systems Manager console](https://console.aws.amazon.com/systems-manager/) on [EV Page](https://docs.aws.amazon.com/amplify/latest/userguide/environment-variables.html#environment-secrets) actually does the same job, with free pricing plan.
  - @2021-09-26
  - Tested Amplify remote EV, in build settings, both way(with/without `{}` works).
  - Made [a PR](https://github.com/awsdocs/aws-amplify-console-user-guide/pull/54) on official doc
