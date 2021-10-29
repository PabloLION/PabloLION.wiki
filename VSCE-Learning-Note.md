<!--  VSCE-Learning-Note.md of [gh-wiki], at 211030 -->

## Running option

- @2021-10-27
- To run the VScode without user data, use `code . --user-data-dir <some_folder>`
- maybe edit `configurations.args` in `launch.json` will work
- From [vscode-docs#4906@gregvanl](https://github.com/microsoft/vscode-docs/issues/4906#issuecomment-953216918)
- Doc is on [CLI page](https://code.visualstudio.com/docs/editor/command-line), very irrelevant.

## Use non-relative path

- @2021-10-28
- [ ] Unsolved
- These didn't work

  - Reinstall npm & node(with nvm) from [Error: Cannot find module '../lib/utils/unsupported.js' while using Ionic](https://stackoverflow.com/questions/44363066/error-cannot-find-module-lib-utils-unsupported-js-while-using-ionic) and [vscode activating extension failed: Cannot find module with non-relative import](https://stackoverflow.com/questions/43197245/vscode-activating-extension-failed-cannot-find-module-with-non-relative-import)
  - [Search on `SO`](https://stackoverflow.com/search?q=%5Bvisual-studio-code-extension%5Dnon-relative), only 2 answers
  - Setting [`tsconfig.json`](https://www.typescriptlang.org/tsconfig#Modules_6244)
    - Setting `baseUrl` and `paths`, from [Relative vs. non-relative module import for custom modules](https://stackoverflow.com/questions/46164231/relative-vs-non-relative-module-import-for-custom-modules)
    - Setting [`module`](https://www.typescriptlang.org/docs/handbook/modules.html) and [`moduleResolution`](https://www.typescriptlang.org/docs/handbook/module-resolution.html) from [tsc throws `TS2307: Cannot find module` for a local file](https://stackoverflow.com/questions/37548734/tsc-throws-ts2307-cannot-find-module-for-a-local-file)

- Similar problems
  - In the TS files before transpile/compile is was fine. [Missing module in Javascript but not in Typescript](https://stackoverflow.com/questions/66403948/missing-module-in-javascript-but-not-in-typescript)
- Current situation: waiting for https://github.com/microsoft/vscode-docs/issues/4906#issuecomment-955028871
