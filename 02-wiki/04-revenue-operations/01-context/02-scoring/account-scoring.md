---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-12-01
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-12-01 | status: active | trust: trusted | weight: 0.75 | source: https://www.fiscozen.it/ · 05-projects/complete-your-brain/history.md -->

**A person scores 0 to 100 on how well they fit Fiscozen, read from what they state in the lead form and from outside.** [HYPOTHESIS] The weights are our reading from the public sources of 2026-12-01, the lead form's questions first, and are re-derived after 30 closed sales, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, tax-resident, **10** | Italy, with most clients abroad, **5** | Not resident in Italy, **0** |
| 2 | Industry or business model | A libero professionista on an Albo or in the gestione separata, **10** | A ditta individuale, artisan or e-commerce, **5** | A company, **0** |
| 3 | Size | Revenue of 30,000 to 85,000 EUR a year, **25** | Under 30,000 EUR, or 85,000 to 100,000 EUR, **13** | Occasional fees only, **0** |
| 4 | Their customers | Several clients invoiced each month, **10** | One main client, **5** | No clients yet, **0** |
| 5 | The technographic tell | A forfettario with a studio or an invoicing app paid apart, **20** | Filing alone on the Agenzia's portal, **10** | Contabilità ordinaria, **0** |
| 6 | Funding or momentum | Opening now, or in the first five years at the 5% rate, **15** | Opening in the next twelve months, **8** | Undecided, **0** |
| 7 | Where they came from | A friend who is an ambassador, or a partner such as Nexi or Crédit Agricole, **10** | Search or social, **5** | / , **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The lead form and the codice fiscale at the call |
| Industry or business model | "Dove paghi i contributi?" in the lead form: a cassa, the gestione separata, or artigiani e commercianti |
| Size | "Quanto hai fatturato l'anno scorso?" in the lead form, four bands |
| Their customers | The free call |
| The technographic tell | "Ho già la Partita IVA" in the lead form, then who keeps the accounts today |
| Funding or momentum | "Quando vuoi aprire la Partita IVA?" in the lead form |
| Where they came from | "Dove hai sentito parlare di noi?" in the lead form, and the partner page or the ambassador code used |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
