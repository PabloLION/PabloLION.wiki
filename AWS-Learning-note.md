## Two-days trip on AWS customizing
- 20210919
- AWS and amplify use different users 
- Amplify creates an assumed role, and it seems not possible to log out. So can't change users.
- Amplify assumed role is also in the role list. **Role list can have more than one page.**
- Not any Cognito User Pool can be used in Amplify (via `amplify import auth`). To use for "Pool and Identities", need to have a "Federated Identities" as well.
- `InvalidParameterException`, `Cannot perform specific action because there does not exist a valid use pool domain associated with the user pool`: action here is means verification email not sent or some more thing, but the account is already created.
