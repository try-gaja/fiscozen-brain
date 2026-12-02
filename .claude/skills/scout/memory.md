---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-12-01 | company | WordPress site pages, FAQ accordions, the plan grid, press and interviews | curl -sL raw HTML, 22 reads, the FAQ answers complete in the HTML; Firecrawl for Visma, EconomyUp, EU-Startups and one LinkedIn post; Exa search 5 | LinkedIn posts refused by the scraper, read as search excerpts; unitedventures.com behind Cloudflare; the plan-detail accordion of /prezzi/ absent from the HTML |
| 2026-12-01 | competitors | rivals' sites, price pages, Trustpilot profiles, funding press | curl -sL raw HTML, 27 reads; Firecrawl for Trustpilot, the funding press and ForfettApp; Firecrawl search 9 for the alternatives | Aruba's page, DNS error; hf.com and startupitalia 403 to curl |
| 2026-12-01 | voice | WordPress theme CSS, self-hosted fonts, post sitemaps, press page | curl -sL, 27 reads, the colours counted in the theme's CSS; Firecrawl branding twice as the cross-check; Exa search 8 | the YouTube channel page returned a 401 shell |
| 2026-12-01 | audience | Fiscozen's press releases, the MEF PDF, INPS releases, Trustpilot | curl 30 with pdftotext for the MEF and INPS PDFs; Firecrawl 4 for Trustpilot and INPS; Exa and Firecrawl search 8 | Reddit thread pages, not supported by Firecrawl |
| 2026-12-01 | audience-deep | Reddit, Trustpilot 1 to 3 stars of four companies, rule pages | Firecrawl search with includeDomains reddit.com for excerpts, Firecrawl scrape 12 for Trustpilot and rule pages, Exa 3 | Reddit thread bodies refuse Firecrawl and Exa fetch; Itinerari Previdenziali extracted empty |
| 2026-12-01 | narrative | site proof, calculators, ad libraries | curl about 40; playwright-core headless for the Meta and LinkedIn ad libraries after the Playwright MCP was held by another chat; Firecrawl for Trustpilot | the LinkedIn company posts refused by the scraper |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
