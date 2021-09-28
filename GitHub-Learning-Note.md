# `GH` OAuth

Thought it would be simple but it's a deep rabbit hole!
The three steps in [Official Guide](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps) are

1. Users are redirected to request their GitHub identity
2. Users are redirected back to your site by GitHub
3. Your app accesses the API with the user's access token

## Request users' GitHub identity by redirect

- @2021-09-25
- First step of [Official Guide](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps): 
- CORS problem on First step. [Solved by `YT`](https://www.youtube.com/watch?v=wcUdBgktd4s): The `GET` method is just redirect. CORS is not needed.

## Redirect users back by GitHub

- @2021-09-27
- Second step of [Official Guide](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)
- The parameters can be overwritten with `redirect_uri` param, but it has to be [a subdome ](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps#redirect-urls).
- "GitHub OAuth Apps cannot have multiple callback URLs, unlike GitHub Apps", origin: [Last line of Official Doc](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app) To solve this(for test), I redirect `snippethub.dev` back to `localhost` with `react-route-dom`.
- Learned [`URL API` on MDN](https://developer.mozilla.org/en-US/docs/Web/API/URL_API), [`URLSearchParams` on MDN](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams).
- When using [`react-route-dom` nested-routing/nesting](https://reactrouter.com/web/example/nesting), (**Using `nested-routing`** across my knowledge base) remove `exact` prop.
- Setup [[Amplify Environment variables|AWS-Learning-note#amplify-accessing-environment-variables]] after comparing [Data Protection in Amplify](https://docs.aws.amazon.com/amplify/latest/userguide/data-protection.html), following [this](https://create-react-app.dev/docs/adding-custom-environment-variables)

## Get user's access token

- @2021-09-28
- Third step of [Official Guide](https://docs.github.com/en/developers/apps/building-oauth-apps/authorizing-oauth-apps)
- When talking to GF, I remembered a video of firebase doesn't have this problem. I'll try AWS one more day, then switch to firebase.
- [`https://github.com/login/oauth/access_token` endpoint for creating an OAuth access token does not support CORS requests from Web applications.](https://stackoverflow.com/a/42150336/16223122) To solve this, I should setup an AWS API like [`TimoSolo`](https://stackoverflow.com/users/253096/timosolo) said.

  > Or use something like AWS API Gateway to create your own authorization call and keep your client_secret secret –

- When setting up the AWS API, after setting up a `Custom domain names - API mappings`(with Route53 `api.snippethub.dev`), the `API Gateway domain name` in `Endpoint configuration`(pattern "https://d-56789qwert.execute-api.eu-west-2.amazonaws.com/\${MAPPING_PATH}/\${API_METHOD}/") cannot fetch same data as the API URL(pattern "https://54321asdfg.execute-api.eu-west-2.amazonaws.com/staging/items"). The former one has `d-` at start.
- Response header has `"x-amzn-ErrorType" = "ForbiddenException"` but following [this answer](https://stackoverflow.com/a/67134407/16223122)(I commented), and [AWS troubleshoot HTTP 403 Forbidden errors from API Gateway](https://aws.amazon.com/premiumsupport/knowledge-center/api-gateway-troubleshoot-403-forbidden/)
  1. I don't have API Authorization(it's NONE);
  2. I don't have WAF;
  3. I have `x-apigw-api-id` in the response header;
  4. The default endpoint is not disabled.
- No question on `SO`, I formatted this H2 chapter and created one [question on `SO`](https://stackoverflow.com/questions/69360815/getting-forbidden-in-api-gateway-domain-name).