# Eleons Index

A responsive, static guide site for Roblox Eleons. Built with plain HTML, CSS, SVG assets and XML sitemap files. No build step, package manager, backend, login, or database is required.

## Pages

- `index.html` — launch-week S–D PvE tier list, ranking method and FAQ.
- `starters/index.html` — comparison of Scoraptor, Vinuki and Cascub.
- `best-starter/index.html` — direct recommendation for the best starter by play style.
- `robots.txt` — crawler rules and sitemap location.
- `sitemap.xml` — canonical URLs and last-modified dates.
- `og-image.png` — 1200×630 PNG social sharing image; `og-image.svg` is kept as the editable vector source.
- `favicon.svg` — site icon.

## Hosting

The project is static. Connect this GitHub repository to Vercel and use the `main` branch. No framework preset or build command is required; the project root is the output directory.

The current canonical base URL in the metadata, robots file and sitemap is `https://testwebcode.vercel.app`. Once a custom domain is purchased and added to Vercel, replace that base URL in all three SEO entry points (the three HTML canonical tags, `robots.txt`, and `sitemap.xml`) with the final primary hostname. Configure the `www` hostname as a redirect to the canonical hostname in Vercel.

## SEO checklist

- Canonical URLs on all three pages.
- Open Graph and Twitter summary-card metadata.
- SVG favicon and 1200×630 social image.
- Root `robots.txt` and XML sitemap.
- Internal links between the tier list and both starter pages.
- FAQPage JSON-LD remains on the home page.

## Update process

Review live-game changes and community testing every 2–3 days during launch. When making a meaningful editorial update:

1. Check new Eleons, type details, passives, moves, evolution paths and battle roles against current in-game/community evidence.
2. Keep unconfirmed typings out of S–D; move them to the Unconfirmed section or leave them out.
3. Update the visible `Last updated` text and `dateModified` JSON-LD date on the page(s) changed.
4. Update matching `lastmod` values in `sitemap.xml`.
5. Commit to `main`; Vercel's Git integration can deploy the update automatically.

Current content is a launch-week snapshot last reviewed on December 23, 2026. It is an independent fan guide, not an official ranking by Eleon Co. or Roblox.

## Sources

- [Pro Game Guides — Eleons Tier List](https://progameguides.com/roblox/eleons-tier-list-best-eleon-teams/) (updated December 22, 2026)
- [Eleons.wiki — Starter Comparison](https://eleons.wiki/starters/) (updated December 21, 2026)
- [Official Eleons Forums](https://forums.eleonsonline.com/)
- [Official Eleons on Roblox](https://www.roblox.com/games/135338626509366/Eleons)

## Local preview

Open `index.html` in a browser. To preview the nested pages with root-relative URLs, use a simple static web server from the repository root.
