# Market and IPO Desk

A static GitHub Pages dashboard with market, gold, silver and IPO information.

## Publish

1. Create a GitHub repository and push this folder.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** or deploy from the repository's `main` branch with the `/` root folder.
4. Open the Pages URL. `index.html` redirects to `market-ipo-desk.html`.

## Live data

The GitHub Actions workflow in `.github/workflows/live-data.yml` runs `market-live.mjs` every 30 minutes and commits `data.json` to the repository. The HTML automatically fetches that file.

You can also run **Actions → Update live market data → Run workflow** once to fetch the first update immediately.

For local testing:

```powershell
node market-live.mjs
```

Then serve the folder locally:

```powershell
python -m http.server 8000
```

Open `http://localhost:8000/market-ipo-desk.html`.
