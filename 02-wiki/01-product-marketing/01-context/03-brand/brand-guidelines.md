---
status: emergent
scope: company
description: "How the company looks and sounds, and the pre-publish checks"
last-reviewed: 2026-12-01
tags: [brand, voice]
related: []
---

# Brand guidelines

<!-- ground-default: observed: 2026-12-01 | status: active | trust: trusted | weight: 0.9 | source: https://www.fiscozen.it/wp-content/uploads/elementor/css/post-59469.css · 05-projects/complete-your-brain/history.md -->

**Fiscozen writes in near-black ink on white, cream and pale blue grounds, with one periwinkle blue for every action, Sharp Grotesk for headings and Inter for text, under a dark wordmark.** It sounds like a friend who knows the tax rules: second person, short sentences, the benefit first and a full stop after it.

## Logo

<!-- source: https://www.fiscozen.it/cdn/images/logo-nero-fiscozen.svg -->
A wordmark, served as SVG from the site in dark #2C282F, `logo-nero-fiscozen.svg`, with a white version for dark bands, `logo-bianco-fiscozen.svg`.

## Colours

| Name | Hex | Used for |
|---|---|---|
| Ink | #00001E | Body text and headings, the kit's primary and text tokens, 49 references |
| Logo ink | #2C282F | The wordmark and secondary text, 27 references |
| Fiscozen blue | #5A6EFF | Buttons, links and every call to action, 33 token references |
| Blue, pressed | #4352BF | The focus state of the buttons, 9 rules |
| Coral | #FF785A | The kit's accent, highlights, 11 references |
| Cream | #FFFAF5 | Warm section grounds, the kit's secondary token |
| Pale blue | #ECF2FC | Cool section grounds and cards |
| Line grey | #E9EDF0 | Borders and dividers, the most used token, 49 references |
| Muted grey | #9DA9B2 | Input borders and secondary buttons |
| Red | #F04242 | Errors and alerts, a kit token |

## Typefaces

Headings in Sharp Grotesk Medium, weight 500, on h1 to h3, with Sharp Grotesk Bold 700 also loaded; body and interface in Inter at 400, 500 and 600, from Google Fonts.

## Do and do not

| Do | Do not |
|---|---|
| Put every action in Fiscozen blue #5A6EFF, white text, 8 px radius | Give a second colour to buttons or links |
| Set text in Ink #00001E on white, cream or pale blue | Set long text in the blue or the coral |
| Use Sharp Grotesk Medium for headings and Inter for everything else | Bring in a third typeface or set headings in Inter |
| Use the dark wordmark on light grounds and the white one on dark bands | Recolour the wordmark in the blue |

## Voice principles

1. **Affidabilità.** Write what Fiscozen does and when, so a reader can hold the company to it: "Compiliamo, verifichiamo e inviamo noi la tua dichiarazione."
2. **Essenzialità.** One benefit per line and a full stop after it, as in "Zero sorprese." and "Zen totale.": cut whatever the reader does not need to act.
3. **Trasparenza.** Say the rule and the number as they are, "senza giri di parole": the price, the deadline, what is not included.
4. **Empatia.** Talk to one person in the second person, "tu", from someone who has lived with a partita IVA, and name the worry before the fix.
5. **Libertà.** Close on what the reader gets back, time and freedom to work, never on the tax rule itself; humour is welcome on social, never on a deadline.

## Checklist before publishing

1. **Conversation.** Would the author say this to a customer in a working session? If it reads too polished, rewrite it.
2. **Specificity.** Could this line appear unchanged in a competitor's post? If yes, it is not ours.
3. **Experience.** Does it require having built, sold or failed at something? If it could be written from reading alone, the voice is missing.
4. **Value.** Does it teach something new, raise trust, or make the reader want to send it to a peer?
5. **Numbers.** Are all the numbers real, and does the piece say where each one comes from?
6. **Cold read.** Read it as a stranger would: ask a third party, or an LLM told to read it cold, then read it aloud.
7. **AI patterns.** Does it sound like AI? Readers spot the patterns, such as "X isn't just Y, it's Z" or "The hard truth".
8. **Terminology.** Are the terms the ones of the messaging and the positioning, or has the piece drifted into generic language?

**This page is read from the public site.** Put the brand book, the press kit or the logo files in `09-sources/raw/` and ask the brain to process them: `ingest` rewrites this page from them.

## Related documents

- [[01-foundations/04-narrative/messaging.md]], what the company says; this page decides how it looks and sounds
- [[01-foundations/04-narrative/positioning.md]], the position every piece holds
- [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]], what each author writes about in their own name
- [[.claude/rules/banned-formulas.md]], the phrases no page and no post uses
