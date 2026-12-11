<div align="center">

# kkdslou

[![Website](https://img.shields.io/badge/Website-kkdslou-7772be?style=for-the-badge)](https://kkdslou.github.io/kkdslou/)
[![Deploy portfolio](https://github.com/kkdslou/kkdslou/actions/workflows/pages.yml/badge.svg)](https://github.com/kkdslou/kkdslou/actions/workflows/pages.yml)

[GitHub](https://github.com/kkdslou) · [Telegram Channel](https://t.me/kkdslouu) · [Telegram Chat](https://t.me/kkdslouchat) · [YouTube](https://www.youtube.com/@kkdslou)

</div>

---

## Projects

| Project | Category | Description |
| :--- | :--- | :--- |
| [Tworivo](https://github.com/kkdslou/Tworivo) | Applications | Cross-platform idea & project manager |
| **Linvo** | Websites | English & Polish learning |
| [ELOgrind](https://kkdslou.github.io/ELOgrind/) | Platforms | Independent competitive Fortnite platform |

## Portfolio

A minimal glass-style personal website with social links and an interactive project catalog.

- Glass interface · dark and light themes
- English · Polski
- Responsive desktop and mobile layout
- Project details and development status
- Chronological news feed
- Automatic deployment with GitHub Actions

## Development

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`

The site has no build dependencies. Open [`site/index.html`](site/index.html) locally to preview it. The [Pages workflow](.github/workflows/pages.yml) deploys the `site/` directory when changes are pushed to `main`.

## Project categories

Projects use the `type` field in `site/index.html`. Supported categories:

| Type | Category |
| :--- | :--- |
| `apps` | Apps |
| `platforms` | Platforms |
| `web` | Websites |
| `games` | Games |
| `mobile` | Mobile apps |
| `tools` | Developer tools |
| `libraries` | Libraries & SDKs |
| `apis` | APIs & services |
| `extensions` | Browser extensions |
| `plugins` | Plugins & add-ons |
| `bots` | Bots & automation |
| `other` | Other projects |

Empty categories are hidden automatically. Projects are sorted alphabetically within their category. Unrecognized types appear under Other projects.

## News publishing

Edit [`site/news.json`](site/news.json) to publish a news post. Add an object to the JSON array with a date, title and body. The feed sorts posts newest first. Example structure (not published):

```json
[
  {
    "date": "2026-12-11",
    "title": {"en": "Update title", "pl": "Tytuł aktualizacji"},
    "body": {"en": "Update text.", "pl": "Treść aktualizacji."}
  }
]
```

A single string is also supported for either text field. Optional fields: `url` (HTTPS link), `image` (a local file in `site/`), and `imageAlt` (description). Commit to `main` to deploy.

## Support

<div align="center">

[![Support on monobank](https://img.shields.io/badge/Support-monobank-242424?style=for-the-badge)](https://send.monobank.ua/jar/9bu5kLr3mu)

Fundraising goal: buying a house.

</div>
