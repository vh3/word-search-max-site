# Word Search Max — public site

Public static pages for **Word Search Max** App Store / TestFlight fields:

| Page | Path | Purpose |
|---|---|---|
| Home | [`index.html`](index.html) | Short product blurb |
| Support | [`support.html`](support.html) | Support contact |
| Privacy | [`privacy.html`](privacy.html) | Privacy Policy |

**Support email:** bfgames.support@gmail.com

V1 listing language is English (Canada). The iPhone UI is English. Extra
locale pages can be added when App Store localizations are added.

## Published URLs (GitHub Pages)

After Pages is enabled from the `main` branch root:

- Home: https://vh3.github.io/word-search-max-site/
- Support: https://vh3.github.io/word-search-max-site/support.html
- Privacy: https://vh3.github.io/word-search-max-site/privacy.html
- App Review recording (not linked from the product pages):
  https://vh3.github.io/word-search-max-site/review/

These URLs are the App Store Connect Support URL and Privacy Policy URL
sources. The private iOS source repository must not be used for those fields.
Do not put puzzle JSON on this host.

## Enable GitHub Pages

1. Repo Settings → Pages
2. Source: Deploy from a branch
3. Branch: `main` / `/ (root)`
4. Save, wait for the site to become live

Or via CLI (owner):

```bash
gh api -X POST repos/vh3/word-search-max-site/pages \
  -f build_type=legacy \
  -f source[branch]=main \
  -f source[path]=/
```

## Local preview

Open `index.html` in a browser, or:

```bash
python3 -m http.server 8080
```
