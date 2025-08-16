# Turnkey GitHub Pages Repo

This repo contains:
- `index.html` — your homepage
- `.nojekyll` — prevents Jekyll processing
- GitHub Actions workflow to deploy to **GitHub Pages**

## One-time setup
1. Create an **empty repo** on GitHub (public recommended).
2. Upload all files from this zip to the repo root and **Commit**.
3. Go to **Settings → Pages** and set **Source = GitHub Actions**.
4. Go to **Actions** tab → approve the workflow (if asked) → wait for the run to finish.
5. Return to **Settings → Pages** and click the site **URL**.

## Edit your site
- Change `index.html` and commit — Actions will redeploy automatically.
