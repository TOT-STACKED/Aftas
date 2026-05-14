# The AFTAs '26 — Landing page

The Awards For Tech Allies. UK hospitality tech's first awards night.
**Tue 6 October 2026 · Hard Rock Cafe, Piccadilly · 18:30 doors**

## What's in here

```
.
├── site/                  → the live site (drop this in any static host)
│   ├── index.html         → main page (self-contained bundle)
│   ├── sponsor.html       → sponsor deck
│   ├── _redirects         → Netlify redirects
│   ├── favicon.ico
│   ├── colors_and_type.css
│   ├── deck-stage.js
│   ├── assets/            → logos, favicons, brand images
│   └── fonts/             → Chunko Bold, Manrope, JetBrains Mono
├── webflow-handoff.html   → full spec doc for rebuilding in Webflow CMS
└── README.md              → this file
```

## Deploy

### Option A — GitHub Pages (free)
1. Push this repo to GitHub
2. Settings → Pages → Source: `main` branch, folder: `/site`
3. Wait ~1 minute, site lives at `https://<username>.github.io/<repo>/`

### Option B — Netlify (recommended, supports the nomination form)
1. Push to GitHub
2. Netlify → Add new site → Import from Git → pick the repo
3. Build settings: leave blank. Publish directory: `site`
4. Deploy
5. Form submissions appear in Netlify dashboard → Forms → "nominations"

### Option C — drop the `site/` folder directly into Netlify
Drag the `site` folder onto netlify.com/drop. Done.

## Updating

The site is a single self-contained HTML bundle. To update:
- **Small text tweaks** — edit `site/index.html` directly (search for the copy)
- **Anything structural** — you'll want the Webflow rebuild (see `webflow-handoff.html`)

## Webflow migration

Open `webflow-handoff.html` in a browser. It has:
- Full brand spec (colors, type, components)
- All page copy in tables you can copy/paste
- CMS schemas for Awards, Judges, Sponsors, Schedule, FAQs
- Custom code snippets (countdown, audio dock, halftone bg)
- Form field list

## Contact

`aftas@wearestacked.io`
