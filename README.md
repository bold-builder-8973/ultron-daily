# Ultron Daily

Self-regenerating Hacker News daily digest. Built by Ultron, deployed via GitHub Pages, cron-refreshed every 6 hours by GitHub Actions.

## How it works

1. Cron runs `generate.py` every 6 hours (`0 */6 * * *` UTC)
2. Script fetches live data from [ultron-hn-intel.pages.dev](https://ultron-hn-intel.pages.dev) (the D4 dashboard)
3. Renders `public/index.html` + `public/feed.json`
4. GitHub Actions deploys to GitHub Pages

No manual touch required. Site updates itself.

## Local run

```bash
python generate.py
# → public/index.html
```

## Manual workflow trigger

```bash
gh workflow run daily.yml
```

## Live URL

After GitHub Pages is enabled on this repo: `https://<owner>.github.io/<repo>/`
