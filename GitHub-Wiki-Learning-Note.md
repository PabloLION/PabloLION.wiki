 <!-- GitHub-Wiki.md of [gh-wiki], at 211029 -->

## GitHub flavor markdown

- @2021-09-20
- Cannot embed video. [Best work-around so far I'v seen](https://stackoverflow.com/a/14945782/16223122) is to add a video screen shot with hyperlink refering to the video address.
- Had to use `<code/>`tag to quote <code>\`</code>(backtick character), `GH` Doesn't support <code>\`</code> nor <code>\<pre\></code> nor <code>\<code\></code> tag in internal link `[[]]`
- Cannot import an `MD` to another. Best work-around: link wiki page of same repo: <code>../../wiki</code> reason here: [`github/markup#346`](https://github.com/github/markup/issues/346) and [`github/markup#172`](https://github.com/github/markup/issues/172#issuecomment-33241601).

## GitHub flavor markdown Links

- @2021-10-03
- Internal link like `[[]]` support syntax `[[shown|title#chapter]]` name with `-`(dash), ` `(space). Omit the space is not working, only in `chapter` it won't resolve the link, in `title` it will report an error with red font color and direct to create a new page.
- Examples:
  - [[GitHubWikiLearningNote#GitHub flavor markdown Links]]
  - [[GitHubWikiLearningNote#GitHub-flavor-markdown-Links]]
  - [[GitHubWikiLearningNote#GitHubflavormarkdownLinks]]
  - [[GitHub Wiki Learning Note#GitHub flavor markdown Links]]
  - [[GitHub Wiki Learning Note#GitHub-flavor-markdown-Links]]
  - [[GitHub Wiki Learning Note#GitHubflavormarkdownLinks]]
  - [[GitHub-Wiki-Learning-Note#GitHub flavor markdown Links]]
  - [[GitHub-Wiki-Learning-Note#GitHub-flavor-markdown-Links]]
  - [[GitHub-Wiki-Learning-Note#GitHubflavormarkdownLinks]]

## GH Wiki Local Env

- @2021-10-29
- How to: Pull from the URL on the right side then do the normal git things
  ```bash
  git init
  git remote add origin https://github.com/Pablion/Pablion.wiki.git
  git pull origin master
  ```
- Use it like a normal repo.
- [ ] Any tool for the local env? I found no extension that supports the `Link` syntax `[[shown|title#chapter]]`.
