# NewzPass

Static New Zealand ETA portal — single-page site, no build step.

## Local preview

Open `index.html` in a browser, or run:

```bash
npx serve .
```

## Deploy to Vercel

1. Push this repo to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Leave **Framework Preset** as **Other** (no build command).
4. **Root Directory**: `.` (repo root)
5. Deploy. Your site will be served at `index.html` on the project URL.

## Deploy to GitHub Pages

1. Push to GitHub.
2. Repo **Settings** → **Pages** → **Source**: Deploy from branch.
3. Branch: `main` (or `master`), folder: **/ (root)**.
4. Save. The site will be at `https://<username>.github.io/<repo-name>/`.

If you use a custom domain on Vercel or Pages, point DNS to the provider’s instructions.

## Project layout

```
.
├── index.html    # entire app (HTML, CSS, JS inline)
├── vercel.json   # Vercel static site settings
└── README.md
```
