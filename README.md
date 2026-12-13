# Market and IPO Desk

A static GitHub Pages dashboard with market, gold, silver and IPO information.

## Publish

1. Push this repository to GitHub.
2. Open **Repository → Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Open **Actions → Update and publish market desk** and run the workflow.
5. Open the Pages URL shown under **Settings → Pages**.

## Live data

The GitHub Actions workflow in `.github/workflows/live-data.yml` runs `market-live.mjs` every 30 minutes, commits `data.json`, and deploys the website to GitHub Pages.

For local testing:

```powershell
node market-live.mjs
python -m http.server 8000
```

Open `http://localhost:8000/market-ipo-desk.html`.
