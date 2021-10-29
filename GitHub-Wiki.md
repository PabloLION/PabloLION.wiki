 <!-- GitHub-Wiki.md of [gh-wiki], at 211029 -->

## GitHub flavor markdown

- @2021-09-20
- Cannot embed video. [Best work-around so far I'v seen](https://stackoverflow.com/a/14945782/16223122) is to add a video screen shot with hyperlink refering to the video address.
- Had to use `<code/>`tag to quote <code>\`</code>(backtick character), `GH` Doesn't support <code>\`</code> nor <code>\<pre\></code> nor <code>\<code\></code> tag in internal link `[[]]`
- Cannot import an `MD` to another. Best work-around: link wiki page of same repo: <code>../../wiki</code> reason here: [`github/markup#346`](https://github.com/github/markup/issues/346) and [`github/markup#172`](https://github.com/github/markup/issues/172#issuecomment-33241601).

## GitHub flavor markdown Links

- @2021-10-03
- Internal link like `[[]]` support syntax title#chapter name with `-`(dash), ` `(space), and omit the space character.
- Examples:
  - [[GitHubWiki#GitHub flavor markdown Links]]
  - [[GitHubWiki#GitHub-flavor-markdown-Links]]
  - [[GitHubWiki#GitHubflavormarkdownLinks]]
  - [[GitHub Wiki#GitHub flavor markdown Links]]
  - [[GitHub Wiki#GitHub-flavor-markdown-Links]]
  - [[GitHub Wiki#GitHubflavormarkdownLinks]]
  - [[GitHub-Wiki#GitHub flavor markdown Links]]
  - [[GitHub-Wiki#GitHub-flavor-markdown-Links]]
  - [[GitHub-Wiki#GitHubflavormarkdownLinks]]
