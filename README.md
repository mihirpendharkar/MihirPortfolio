# Mihir Pendharkar - Portfolio

A two-page portfolio website with a resume and selected projects. The static website is in `app/public` and is deployed to GitHub Pages by `.github/workflows/pages.yml`.

## Run locally

```powershell
cd app
npm install
npm start
```

Open `http://localhost:3000`. The Express server is for local preview; the GitHub Pages deployment serves the static files directly.

## Publish with GitHub Pages

1. Push this repository to GitHub with the default branch named `main`.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Push to `main` or run **Deploy portfolio to GitHub Pages** from the **Actions** tab.

The workflow publishes only `app/public`. Update the resume and project descriptions there before publishing.

## Azure visitor insights project

The visitor analytics entry on the Projects page is a work-in-progress description, not a live analytics dashboard. GitHub Pages serves static files and does not provide an API or persistent visitor storage. A separate Azure backend will be needed to collect and store events and provide aggregated statistics to a dashboard.

For privacy, treat visitor counts as sessions rather than verified individual people. Regional breakdowns are approximate, and time-on-site estimates require measuring the interval between a session start and its end. Avoid fingerprinting; disclose analytics and only retain aggregate data needed for the project.
