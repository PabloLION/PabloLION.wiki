# Welcome to my new knowledge base
Moved here 2021-09-14

## Yarn
- error `Couldn't publish package: "https://registry.yarnpkg.com/<PACKAGE_NAME>: Forbidden"`
  Resolution: Verify npm email address

## NPM
- eslint rules like [this](https://github.com/import-js/eslint-plugin-import/blob/7c382f02a6cafe676ee754a896092040dad8daf6/docs/rules/no-anonymous-default-export.md) should put in `package.json`, `eslintConfig` property, said [official document](https://eslint.org/docs/user-guide/configuring/configuration-files#configuration-files).