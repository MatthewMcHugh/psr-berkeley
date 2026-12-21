# PSR @ Berkeley site

Chapter site for Public School Records at Berkeley, served at https://berkeley.publicschoolrecords.com.

## How it ships
- Pushing to `main` deploys to production on Vercel (PSR HQ's account) in about a minute. Other branches get preview URLs.
- Right now it's a static site with no build step: `index.html`, `styles.css`, `images/`.
- A framework (Next.js, Astro, Vite, etc.) is fine too. Vercel auto-detects it. Check `npm run build` passes locally before pushing to `main`.

## Brand
- Colors: black `#000` background, white text, Berkeley gold `#F1C232` as the one accent.
- Fonts: Special Elite (display), Archivo (headings), Courier Prime (body/mono).
- Keep the PSR bus logo (`images/bus-logo.png`) and the footer link to https://www.publicschoolrecords.com.

## Rules
- This repo is **public**. Never commit secrets, API keys, `.env` files or private contact info.
- No server-side secrets or paid services without asking PSR HQ first. Hosting is on Vercel's free Hobby plan (non-commercial use).
- Don't change the domain, Vercel settings or repo settings. Those belong to PSR HQ.
- Keep commits small with clear messages, so HQ can review or revert them.
