# Kephlex Website — GitHub Pages Deployment Notes

## How deployment works

Push to `main` → GitHub Actions runs `.github/workflows/deploy.yml` → site is live at your GitHub Pages URL.

You can also trigger a deploy manually via the Actions tab → "Deploy to GitHub Pages" → "Run workflow".

## Live data feed: api/signals.json

`index.html` fetches live signal data from a relative path:

```js
fetch('api/signals.json?t=' + Date.now())
```

This works correctly on GitHub Pages **as long as `api/signals.json` is committed to the repo**. The file is written by `kephlex-website-sync.py`. To keep it live:

1. Run `kephlex-website-sync.py` to regenerate `api/signals.json`
2. `git add api/signals.json && git commit -m "chore: refresh signals" && git push`
3. GitHub Actions redeploys automatically (~1 min)

Or automate by adding a cron job / scheduled GitHub Action to regenerate and commit the file on a cadence.

## GitHub repo setup checklist

- [ ] Push this directory to a GitHub repository
- [ ] Go to repo Settings → Pages → Source: **GitHub Actions**
- [ ] Confirm the first deploy succeeds in the Actions tab
- [ ] (Optional) Add a custom domain under Settings → Pages → Custom domain

## 404 behavior

`404.html` redirects all unknown paths back to `/index.html` for single-page app behavior. This handles deep-link refreshes gracefully.

## Files excluded from Pages build

`_config.yml` excludes `*.py`, `*.sh`, and `node_modules/` from the Jekyll processing pass. The site itself is static HTML/CSS/JS so Jekyll is effectively bypassed.
