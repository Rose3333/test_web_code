# Eleons Index

A static multi-page fan guide for Roblox Eleons. Built with plain HTML, CSS, SVG/PNG assets and XML files. No build step, package manager, backend, login or database is required.

## Pages and files

- `index.html` — independent PvE tier list, transparent editorial rubric, evidence links and FAQ.
- `starters/index.html` — factual comparison of all three starter lines.
- `best-starter/index.html` — decision-first recommendation for the best starter by player priority.
- `privacy/index.html` — privacy notice for the current static site setup.
- `robots.txt` and `sitemap.xml` — crawler rules and canonical URL list.
- `og-image.png` — 1200×630 social sharing image; `og-image.svg` is the editable vector source.
- `favicon.svg` — site icon.

## Hosting

Connect this GitHub repository to Vercel and use the `main` branch. No framework preset or build command is required; publish the repository root.

The current canonical base URL is `https://testwebcode.vercel.app`. After a custom domain is purchased and assigned as the Vercel primary domain, update canonical URLs, social URLs, `robots.txt` and `sitemap.xml` to that hostname. Configure the www hostname as a redirect to the canonical hostname.

## Editorial method

S/A/B/C/D labels are independent editorial judgments, not copied tier placements from another publisher. The current PvE rubric compares:

1. Confirmed type matchups, resistances and immunities.
2. Documented skill power, accuracy, uses and status/healing effects.
3. Passive abilities and whether they require a specific battlefield.
4. Catch availability, evolution level/item and progression practicality.
5. Team role: coverage, safe switching, setup and specialist utility.

This is a source-based synthesis, not controlled in-house damage testing or PvP win-rate testing. Base-stat values derived by community wikis are labelled as estimates where relevant. Eleons without enough comparable kit data remain unranked; uncertain typings are not inferred from names or appearance.

## Update process

Review game changes and well-sourced community testing every 2–3 days during the launch period. Only change tiers when new evidence supports it. For each material update:

1. Verify the current type, moves, passive, evolution and catch method from in-game or reputable documented sources.
2. Explain which evidence changed the evaluation; do not merely follow another site's S/A/B/C/D labels.
3. Update the visible last-reviewed date and JSON-LD `dateModified` on changed pages.
4. Update `lastmod` in `sitemap.xml`.
5. Commit to `main`; Vercel's Git integration deploys from the branch.

Current content was last reviewed December 23, 2026. All rankings are provisional and may change with patches and better evidence.

## Privacy and affiliation

The site currently has no login, forms, site-configured analytics or advertising pixels. Vercel may process technical request information as described in [its Privacy Notice](https://vercel.com/legal/privacy-notice). The site is an independent fan-made guide and is not affiliated with or endorsed by Eleon Co. or Roblox Corporation. Roblox is a trademark of Roblox Corporation.

## References

- [BloxInformer Eleons roster and entries](https://bloxinformer.com/wikis/eleons/eleons/)
- [BloxInformer Brawlcicle entry](https://bloxinformer.com/wikis/eleons/brawlcicle/)
- [BloxInformer Magnatlas entry](https://bloxinformer.com/wikis/eleons/magnatlas/)
- [Eleons.wiki type chart](https://eleons.wiki/type-chart/)
- [Eleons.wiki battle guide](https://eleons.wiki/battles/)
- [Roblox Name and Logo Guidelines](https://en.help.roblox.com/en-us/articles/115001708126-Roblox-Name-and-Logo-Guidelines)
- [Eleons on Roblox](https://www.roblox.com/games/135338626509366/Eleons)

## Local preview

Open `index.html` in a browser. To preview nested pages with root-relative URLs, use a static web server from the repository root.
