For converting Markdown to HTML, the following packages are used:

- [markdown-it](https://www.npmjs.com/package/markdown-it)
- [markdown-it-replace-link](https://www.npmjs.com/package/markdown-it-replace-link) (`[Hello](test)`)
- [markdown-it-sup](https://www.npmjs.com/package/markdown-it-sup) (`29^th^`)
- [markdown-it-sub](https://www.npmjs.com/package/markdown-it-sub) (`H~2~0`)
- [markdown-it-deflist](https://www.npmjs.com/package/markdown-it-deflist) ([Pandoc syntax](https://pandoc.org/MANUAL.html#definition-lists))

It follows the [CommonMark spec](https://spec.commonmark.org/) and adds syntax extensions.

## Markdown syntax

- Headline: `## Level 2`, `### Level 3`, ... (avoid level 1 headlines)
- Italic: `*italic*`
- Bold: `**bold**`
- Bold and italic: `***bold & italic***`
- Inline code: \`code\`
- Internal link: `[Main Page](Main_Page.md)`
