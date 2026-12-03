# Numberwadi Gaav

Static website for the 7-day village camp by the NSS Unit, Vidyalankar Institute of Technology.

## Run

Needs Node 22.12 or newer.

    npm install
    npm run dev      # local preview
    npm run build    # output in dist/

## Host

- **Vercel / Netlify:** import the repo. Astro is detected automatically.
- **GitHub Pages:** set `site` and `base: '/Numberwadi-Gaav'` in `astro.config.mjs` and add Astro's Pages workflow.

## Planned

Sanity CMS for village details, photos and camp updates. Until then, edit `src/pages/index.astro`.
