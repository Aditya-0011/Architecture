# Architecture

The articles behind my personal platform: a gateway, four services, one slightly paranoid database, and a portfolio website that needed exactly none of it.

They are best read on [adityapunmiya.com/blog](https://adityapunmiya.com/blog), where they come with a table of contents and links between them. The site reads the files straight from this repository, so this is the original and the website is the copy with better lighting.

## Articles

| Article | What it covers |
| :-- | :-- |
| [Over-Engineering My Personal Platform (Because Why Not?)](articles/architecture/page.md) | The whole platform in one place. Start here. |

Looking for the code instead? Every repository is listed in [The Source Code](articles/architecture/page.md#the-source-code).

## How This Repository Is Arranged

```text
articles/
├── index.json          the list of published articles, in order
└── architecture/       one folder per article, named after its address
    ├── page.md         the text
    └── diagram.svg     the main diagram, also the picture on its card
```

## Adding an Article

1. Create `articles/<slug>/` with a `page.md` and a `diagram.svg`. The slug is the address: `articles/database/` becomes `/blog/database`. Lowercase letters, numbers and hyphens only.
2. Start `page.md` with a `#` title. Images can use plain file names, such as `![What it shows](diagram.svg)`, and extra images can live in the same folder.
3. Add the article to `articles/index.json`, and to the table above.

An entry in `index.json` looks like this:

```json
{
  "slug": "database",
  "title": "Card and page title",
  "summary": "One or two sentences for the card, search results and AI agents.",
  "section": "Paranoid Database Security",
  "published": "2027-01-15",
  "updated": "2027-02-01"
}
```

| Field | Meaning |
| :-- | :-- |
| `slug` | The folder name and the address. |
| `title`, `summary` | Shown on the card and used by search engines. |
| `section` | Optional. The exact text of a heading in the architecture article. That section then ends with a link to this article. |
| `pageTitle` | Optional. A shorter title for the browser tab and search results. |
| `published`, `updated` | Dates as `YYYY-MM-DD`. `updated` is optional. |

The list must always contain `architecture`, because every other article hangs off it. Order in the list is the order on the website. New articles show up there within about an hour, and edits to existing ones within about a day.
