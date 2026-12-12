# MacRemote website

The landing page for [MacRemote](https://github.com/yugkhandelwal/macremote): see and use your Mac from your iPhone, anywhere.

A static site with no build step and no dependencies: `index.html`, `styles.css`, `main.js` and `assets/` (self-hosted Overpass fonts and product screenshots).

## Run locally

```bash
python3 -m http.server 4174
```

Then open http://localhost:4174.

## Deploy to Vercel

1. Import this repository at https://vercel.com/new.
2. Leave **Framework Preset** as *Other*. There is no build command, and the output directory is the repository root. `vercel.json` already sets this, plus cache and security headers.
3. Deploy. Every push to `main` deploys to production, and other branches get preview URLs.

Or from the command line:

```bash
npx vercel --prod
```

After the first deploy, set `og:image` in `index.html` to the full URL (for example `https://your-domain/assets/img/hero.webp`) so link previews show the image.

## Files

- `PLAN.md` holds the design plan: structure, type, colour and motion.
- `assets/img/*.webp.json` record where each image came from. They are left out of deploys by `.vercelignore`.
