# Eleons Tier List

A static multi-page fan guide for Roblox Eleons. Built with plain HTML, CSS, SVG/PNG assets and XML files. No build step, package manager, backend, login or database is required.

## Pages and files

- `index.html` — independent PvE tier list with 37 provisional, source-linked placements, starter advice and FAQ.
- `starters/index.html` — factual comparison of all three starter lines.
- `best-starter/index.html` — decision-first recommendation for the best starter by player priority.
- `privacy/index.html` — privacy notice for the current static site setup.
- `catching/index.html` — capture workflow and a player-entered live-rate probability calculator.
- `lush-longtrail/index.html` — target-to-patch planner, hidden Freever route and route resources.
- `evolutions/index.html` — selected evolution paths, level/item triggers and uncertainty labels; `/evolution/` permanently redirects here.
- `type-chart/index.html` — high-agreement type matchup examples and clearly marked unresolved cells.
- `locations/index.html` — early route and hidden-area index without copied patch-level spawn tables.
- `skills/index.html` — a searchable, curated sample of skills with practical effect notes, not a complete move export.
- `codes/index.html` — weekly reviewed active/expired code status and conditional redemption guidance.
- `all-eleons/index.html` — searchable index of the 37 Eleons currently featured in the homepage rankings, with type, evolution and reported location.
- `morfur/index.html` — focused profile of six featured Morfur evolution branches.
- `eleons-roblox/index.html` — beginner gameplay guide and official Roblox links.
- `vercel.json` — permanent redirect from the former singular evolution URL.
- `stats/index.html` — six stats, Star Point grades, natures, Training Point decisions and a player-entered stat comparison tool.
- `about/index.html` — full tier rubric, source confidence, 18-entry remaining research queue, ranking sources, correction process and IP/asset policy.
- `robots.txt` and `sitemap.xml` — crawler rules and canonical URL list.
- `og-image.png` — 1200×630 social sharing image; `og-image.svg` is the editable vector source.
- `favicon.svg` — site icon.

## Live player guide

For players looking up practical capture steps, the [Eleons catching guide](https://eleontierlist.com/catching/) explains the capture workflow, Plate choices, HP considerations, and a calculator that models repeated throws from a catch chance entered by the player.

## Hosting

Connect this GitHub repository to Vercel and use the `main` branch. No framework preset or build command is required; publish the repository root.

The current canonical base URL is `https://eleontierlist.com`. After a custom domain is purchased and assigned as the Vercel primary domain, update canonical URLs, social URLs, `robots.txt` and `sitemap.xml` to that hostname. Configure the www hostname as a redirect to the canonical hostname.

## Editorial method

The visible FAQ is written for readers. FAQPage JSON-LD is intentionally not used because Google stopped showing FAQ rich results in Search in May 2026. Do not re-add structured data solely to chase a result feature that is no longer available.


S/A/B/C/D labels are independent editorial judgments, not copied tier placements from another publisher. The current PvE rubric compares:

1. Confirmed type matchups, resistances and immunities.
2. Documented skill power, accuracy, uses and status/healing effects.
3. Passive abilities and whether they require a specific battlefield.
4. Catch availability, evolution level/item and progression practicality.
5. Team role: coverage, safe switching, setup and specialist utility.

This is a source-based synthesis, not controlled in-house damage testing or PvP win-rate testing. Base-stat values derived by community wikis are labelled as estimates where relevant. Eleons without enough comparable kit data remain unranked; uncertain typings are not inferred from names or appearance.

## Search intent and content ownership

Each public guide answers a different player task: `/` is the independent PvE tier list; `/starters/` is the factual starter comparison; `/best-starter/` answers the low-friction starter-choice question; `/catching/` explains capture decisions; `/lush-longtrail/` is a target-first route planner; `/evolutions/` covers selected level and item requirements (the former `/evolution/` URL permanently redirects); `/type-chart/` explains battle multipliers and only the cross-source matchup examples that currently agree; `/locations/` maps early routes, towns and hidden areas without copying full spawn distributions; `/skills/` is a searchable curated sample rather than a full third-party move export; `/codes/` is a weekly reviewed code-status page; `/all-eleons/` indexes the 37 creatures currently featured on the homepage; `/morfur/` is a focused branching-form profile; `/eleons-roblox/` explains the game and beginner loop; `/stats/` explains individual stat rolls and investment; `/about/` documents methods and source limits; `/privacy/` describes site data handling. Avoid producing near-identical pages for slight keyword variants. Expand a page only when there is additional verified utility.

Do not copy paragraphs, screenshots, distinctive table layouts, artwork, bulk database selections or phrasing from other sites. The catching calculator accepts the live percentage entered by the player; the stat comparison tool accepts values entered by the player from the game. Both tools use original code and do not ship a preloaded third-party species dataset. Individual game facts are linked to public references and are labelled as community-referenced or estimated when not independently confirmed. Calculations are our own explanations, not developer-published game formulas unless explicitly stated otherwise.

## Update process

Review game changes and well-sourced community testing every 2–3 days during the launch period. Only change tiers when new evidence supports it. For each material update:

1. Verify the current type, moves, passive, evolution and catch method from in-game or reputable documented sources.
2. Explain which evidence changed the evaluation; do not merely follow another site's S/A/B/C/D labels.
3. Update the visible last-reviewed date and JSON-LD `dateModified` on changed pages.
4. Update `lastmod` in `sitemap.xml`.
5. Commit to `main`; Vercel's Git integration deploys from the branch.

Core guide content was reviewed December 25, 2026. The homepage currently contains 37 provisional ranked entries; the separate research queue contains 2 unranked entries. Placements may change with patches and better evidence.

## Content rights and affiliation

The site uses game and character names in plain text to identify the subject matter. The current favicon and social-sharing graphic are original typography/shape designs; the pages do not embed Roblox logos, game screenshots, character artwork, avatars, game UI, audio, video or extracted game files. Do not add third-party game or wiki assets unless the relevant rights holder or licence expressly permits the exact use. Do not scrape, mirror, bulk export or republish another publisher's curated database or distinctive selection and arrangement. Giving credit or linking to a source is not, by itself, permission to reproduce its images, text or database compilation. Do not imply official affiliation or endorsement. See `about/index.html` for the full editorial and asset-use policy.

## Privacy and affiliation

The site currently has no login, forms, Google Analytics 4, advertising pixels or affiliate tracking. The Vercel Web Analytics HTML snippet is present on all nine pages; page-view collection starts only after Web Analytics is enabled in the Vercel project dashboard and the deployed script is active. Vercel describes the aggregate analytics data and session handling in its [Web Analytics privacy documentation](https://vercel.com/docs/analytics/privacy-policy). Vercel may also process technical request information as described in [its Privacy Notice](https://vercel.com/legal/privacy-notice). The site is an independent fan-made guide and is not affiliated with or endorsed by Eleon Co. or Roblox Corporation. Roblox is a trademark of Roblox Corporation. No advertising, affiliate links, paid placements or sponsorships are currently configured.

## References

- [BloxInformer Eleons catching, evolution, stats, item and route references](https://bloxinformer.com/wikis/eleons/)
- [Eleons.wiki catching reference](https://eleons.wiki/catching/)

- [BloxInformer Eleons roster and entries](https://bloxinformer.com/wikis/eleons/eleons/)
- [BloxInformer Brawlcicle entry](https://bloxinformer.com/wikis/eleons/brawlcicle/)
- [BloxInformer Magnatlas entry](https://bloxinformer.com/wikis/eleons/magnatlas/)
- [Eleons.wiki type chart](https://eleons.wiki/type-chart/)
- [Eleons.wiki battle guide](https://eleons.wiki/battles/)
- [Roblox Name and Logo Guidelines](https://en.help.roblox.com/en-us/articles/115001708126-Roblox-Name-and-Logo-Guidelines)
- [Eleons on Roblox](https://www.roblox.com/games/135338626509366/Eleons)

## Local preview

Open `index.html` in a browser. To preview nested pages with root-relative URLs, use a static web server from the repository root.
