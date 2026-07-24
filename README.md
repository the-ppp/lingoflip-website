# LingoFlip website

Marketing site for [LingoFlip](https://applingoflip.com) — plain static HTML/CSS, no build step, no framework.

## Structure

```
index.html      Home
support.html    FAQ + contact  →  /support
privacy.html    Privacy policy →  /privacy
terms.html      Terms of service → /terms
styles.css      Shared design system
vercel.json     cleanUrls: true — strips .html from URLs
assets/         logo.png, favicon.png
```

## Local preview

```
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploying (Vercel + GitHub)

1. Push this repo to GitHub (already done if you're reading this from the repo).
2. In the [Vercel dashboard](https://vercel.com/new), click **Add New → Project**, import this GitHub repo.
3. Framework preset: **Other** (no build command, no output directory needed — it's a static root).
4. Deploy. Then in **Project Settings → Domains**, add `applingoflip.com` and `www.applingoflip.com` and follow Vercel's DNS instructions.

## Before going live

- Swap the placeholder App Store link in `index.html` (`<!-- TODO: replace with live App Store URL -->`) for the real one once LingoFlip is published.
- Update `sitemap.xml` / `robots.txt` if the domain or page set changes.
- If the privacy policy or terms change in the main app repo (`legal/privacy-policy.md`, `legal/terms-of-service.md`), mirror the changes into `privacy.html` / `terms.html` here and bump the "Last updated" date in both places.
