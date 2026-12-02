---
status: emergent
scope: company
description: "Fiscozen voice evidence from 30 public sources"
last-reviewed: 2026-12-01
tags: [research, onboarding]
related: []
---

# Fiscozen, voice from public sources

Fetched 2026-12-01, 30 sources. Site pages and the WordPress stylesheets read with curl (27 fetches); scraper used for the branding cross-check (2 calls) and one YouTube page (failed render); LinkedIn and Instagram read through search excerpts and the guest view of the company page. The press page ships no media kit, so no press-kit file was downloaded. The narrative evidence file [[05-projects/complete-your-brain/01-research/2026-12-01-fiscozen-narrative.md]] did not exist when this file was written, so the ad copy of the Meta and LinkedIn libraries is not in it and the ad libraries were not read here.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

Logo
- Wordmark logo in three SVG files, served from the site's own `/cdn/images/`: `logo-nero-fiscozen.svg` (fill #2C282F, 139 x 20), `fiscozen-logo-black.svg` (fill #00001E) and `logo-bianco-fiscozen.svg` (white version, used on dark bands) · observed · https://www.fiscozen.it/cdn/images/logo-nero-fiscozen.svg · 2026-12-01
- Header logo, per the scraper: "https://www.fiscozen.it/cdn/images/logo-nero-fiscozen.svg" · observed · scraper branding of https://www.fiscozen.it/
- PNG logo as the link-preview image of inner pages: https://www.fiscozen.it/wp-content/uploads/2025/11/logo-fiscozen-nero.png (1390 x 1388) · observed · https://www.fiscozen.it/prezzi/
- Schema.org logo: a 1200 x 173 JPG "logo_nero.jpg", caption "Fiscozen Spa" (path https://www.fiscozen.it/wp-content/uploads/2021/10/logo_nero.jpg as read from the structured data) · observed · https://www.fiscozen.it/press/
- Favicon: https://www.fiscozen.it/wp-content/uploads/2020/11/fz-favicon-black-300x300.png (file name "fz-favicon-black") · observed · https://www.fiscozen.it/
- Home link-preview image: https://www.fiscozen.it/wp-content/uploads/2025/03/OpenGraph.jpg (1200 x 630) · observed · scraper metadata of https://www.fiscozen.it/
- Press kit, brand site or brand book: none found. The press page lists 23 releases and no download; no `brand` or `media-kit` route in the page sitemap · observed · https://www.fiscozen.it/press/ and https://www.fiscozen.it/page-sitemap.xml

Colours, read from the stylesheets (the Elementor kit tokens of `post-59469.css` and the six linked Elementor post stylesheets, 239,604 characters, plus the theme CSS; count = references to each token, then hard-coded hex values counted apart)
- Kit tokens defined: primary #00001E, text #00001E, secondary #FFFAF5, accent #FF785A, plus custom ones #5A6EFF, #2C282F, #4254ab6=#596167, #E9EDF0, #ECF2FC, #FFFFFF, #9DA9B2, #6E777E, #F7F6F3, #0FA88C, #B491FF, #FFD791, #4E9FFF, #F2E6FF, #F8ECE7, #FFAE4F, #F04242, #251D33, #3C4858 · observed · https://www.fiscozen.it/wp-content/uploads/elementor/css/post-59469.css
- Token references by frequency across the stylesheets and the page's inline styles: #E9EDF0 49, #FFFFFF 45, #00001E 34 as `primary` and 15 as `text` (49 in all), **#5A6EFF 33**, #2C282F 27, #596167 23, #ECF2FC 13, #FF785A 11, #FFFAF5 11, #9DA9B2 7, #6E777E 4, #0FA88C 3, #B491FF 1, #F7F6F3 1 · observed · same stylesheets
- Hard-coded hex values outside the tokens: #FFFFFF 12, **#4352BF 9** (always the `background-color` of `.elementor-button:focus`, the darker state of the blue), #FFFAF5 5, #F7F6F3 4, #ECF2FC 4, #9DA9B2 3, #5A6EFF 2, #2C282F 2 · observed · same stylesheets
- Reading: the one saturated colour that repeats is the periwinkle blue #5A6EFF (33 token references and 2 hard-coded), its darker button state is #4352BF (9, once per button rule); the ink is #00001E (49 references) and #2C282F (27, also the logo's fill); the cream #FFFAF5 and the pale blue #ECF2FC are the grounds · observed (counted from the files)
- Coral #FF785A is the kit's `accent` token (11 references); the scraper's derived read of both pages never returns it · observed · https://www.fiscozen.it/wp-content/uploads/elementor/css/post-59469.css
- Scraper branding, kept as returned: home page `primary #5A6EFF`, `secondary #ECF2FC`, `accent #5A6EFF`, `background #FFFFFF`, `textPrimary #00001E`, `link #5A6EFF`; primary button background #5A6EFF with white text, radius 8px; secondary button white with #2C282F text and a #9DA9B2 border; input border #9DA9B2, radius 7px; h1 48px, h2 40px, body 16px; base unit 4; confidence 0.865 · observed · scraper, https://www.fiscozen.it/
- Scraper branding on /prezzi/: same primary #5A6EFF, `textPrimary #2C282F` (home gave #00001E), h2 48px (home 40px), confidence 0.885 · observed · scraper, https://www.fiscozen.it/prezzi/

Typefaces, read from the font loader and the theme stylesheet
- Body and UI: "Inter" from Google Fonts, the loader requests weights 100 to 900 with italics, `display=fallback` (`https://fonts.googleapis.com/css?family=Inter:100,100italic,...,900,900italic`). Declarations in the stylesheets: `font-family:"Inter"` 50 times (41 with the sans-serif fallback, 9 bare); weights used with it: 400 (39 declarations), 500 (30), 600 (13); kit tokens set Inter at 400 (primary, secondary, text, accent), 500 (one token) and 600 (three tokens) · observed · https://www.fiscozen.it/ and the Elementor stylesheets
- Headings: "Sharp Grotesk", self-hosted by the theme `wbs-fiscozen`: `@font-face "Sharp Grotesk Bold"` weight 700 (`/cdn/fonts/SharpGrotesk-Bold20.woff2`) and `"Sharp Grotesk Medium"` weight 500 (`/cdn/fonts/SharpGrotesk-Medium20.woff2`); the theme rule is `h1,h2,h3{font-family:"Sharp Grotesk Medium",sans-serif!important}`; three kit typography tokens set "Sharp Grotesk" at weight 500 · observed · https://www.fiscozen.it/wp-content/cache/asset-cleanup/one/css/item/wbs-fiscozen__style-css-vcc5bb0044fef3f4cd433e856ac3ec1a097797633.css
- Scraper: fonts Inter (body) and Sharp Grotesk (heading), sizes h1 48px, body 16px; agrees with the files · observed · scraper, https://www.fiscozen.it/
- Design system: a custom theme `wbs-fiscozen` over Hello Elementor and Elementor Pro 4.x with an Elementor kit of global colours and typography; not a public UI kit's defaults. The brand colour lives in the kit token `3762c77` (#5A6EFF), so it is a named token a designer can take · observed · https://www.fiscozen.it/wp-content/uploads/elementor/css/post-59469.css

Voice principles, in the company's own words
- Five values on the About page, each with its explanation: "Affidabilità: Gestiamo una parte importante della tua attività. Di noi, ti puoi fidare." / "Essenzialità: Il tuo tempo è prezioso. Ti forniamo solo ciò che ti serve per lavorare." / "Trasparenza: Ti diciamo sempre le cose così come stanno, senza giri di parole." / "Empatia: Siamo i primi a sapere cosa significa lavorare con la Partita IVA. Ti ascoltiamo, sempre." / "Libertà: Imparare, sbagliare, migliorare. Vivi il tuo lavoro con tutta la libertà di cui hai bisogno." · said · https://www.fiscozen.it/chisiamo/ · 2026-12-01
- Section title: "Quello in cui crediamo, ci rende Zen" · said · https://www.fiscozen.it/chisiamo/
- Second person singular throughout ("tuo", "ti"), short sentences with a full stop after the benefit, informal register: "Dubbi o domande. Rispondono persone vere", "Zero sorprese.", "Zen totale.", "Stop a dubbi e domande." · observed · https://www.fiscozen.it/ and https://www.fiscozen.it/app/
- Humour and self-irony on social: "Cose successe in Fiscozen prima di GTA VI", "Tutto il Content Team vi chiede scusa :')", "Spiegaci che lavoro fai ma senza usare l'inglese" (a Reel), emoji used in LinkedIn and Instagram text · observed · https://www.linkedin.com/company/fiscozen (guest view, 2026-12-01), https://www.instagram.com/reel/DgUyx74IahP/
- The company's own testimonials block is titled "Da buone recensioni, derivano grandi responsabilità" (home) and "Da buone recensioni, grandi responsabilità" (About) · said · https://www.fiscozen.it/ and https://www.fiscozen.it/chisiamo/

Not found: a written brand book, a named palette with Pantone references, a stated tone-of-voice guide, a banned-words list.

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

Main tagline and public phrase
- Page title and tagline: "Fiscozen - La Partita IVA, semplice" · said · https://www.fiscozen.it/
- LinkedIn tagline: "La tua Partita IVA, semplice." · said · https://www.linkedin.com/company/fiscozen (read in the company evidence file, 2026-12-01)
- Link-preview title of the home: "Il futuro della Partita IVA" with the description "Gestiamo la tua Partita IVA, dall'apertura alla dichiarazione dei redditi. Commercialista dedicato, supporto via chat e fatturazione inclusa." · said · scraper metadata, https://www.fiscozen.it/
- YouTube channel description: "Aiutiamo chi ha la Partita IVA a superare gli ostacoli della burocrazia e realizzare le proprie ambizioni professionali." and in search: "Il mondo della Partita IVA spiegato in maniera semplice, per comprenderlo facilmente e iniziare da subito il lavoro dei propri sogni." · said · https://www.youtube.com/c/Fiscozen
- Instagram bio: "Partita IVA? Ci pensiamo noi. +80 commercialisti partner. Meno burocrazia, più libertà. Consulenza gratuita." · said · https://www.instagram.com/fiscozen/reels/ (search excerpt)
- LinkedIn mission line: "Vogliamo cambiare il modo in cui 3 milioni di persone vivono la Partita IVA. Per questo diciamo basta allo stress da tasse, scadenze e burocrazia" · said · https://www.linkedin.com/company/fiscozen
- The TV campaign line "Partita IVAAAAAAAA!" is the title of a home-page block, subtitle "Sì, anche in TV", with the logos of Amazon Prime Video, Netflix and YouTube beside it (the files are dated 2025/03 in the upload path); the spot itself was not found by search · observed · https://www.fiscozen.it/

Website headlines, as published
| Page | Headline | Under the headline |
|---|---|---|
| Home | "Mai stato così semplice gestire la Partita IVA" | buttons "Parla con noi" and "Come funziona"; next block "Lavorare con la Partita IVA, ma senza burocrazia" |
| Home, four blocks | "Apertura della tua Partita IVA in meno di 72 ore con Fiscozen"; "Il tuo commercialista dedicato, ogni volta che ti serve" ("Un network di +80 professionisti"); "Tutto in una sola app. Anche le fatture elettroniche"; "Dubbi o domande. Rispondono persone vere"; "Compilata e inviata. Anche la dichiarazione è inclusa" ("Verifichiamo tutto noi", "Creiamo gli F24", "Ricevi reminder delle scadenze") | tags above each: "Apertura P.IVA", "Un partner fiscale", "Fatture e previsione tasse", "Risposte in chat", "Dichiarazione dei redditi" |
| App | "Il pannello di controllo per la tua Partita IVA" | "Fatture elettroniche e previsione tasse. Zero imprevisti" |
| App, four features | "Veloce e senza limiti. Solo 4 click per emettere le tue fatture"; "Zero sorprese. Vedi subito quanto e quando pagare tasse e contributi"; "Zen totale. Compiliamo, verifichiamo e inviamo noi la tua dichiarazione"; "Stop a dubbi e domande. Rispondono in tempo reale i nostri esperti fiscali" | |
| Commercialisti | "Pensa al tuo lavoro. Al fisco ci pensa il tuo commercialista" | "Oltre 80 Commercialisti Partner"; "Ognuno specializzato in una professione. Anche la tua"; "Commercialisti partner. Una garanzia per i nostri clienti" |
| Commercialisti, recruiting | "A.A.A. Cercasi commercialisti partner" / "Unisciti al nostro network di commercialisti" | "Cerchiamo professionisti in grado di: Collaborare, Aggiornarsi, Comunicare" |
| Prezzi | "I nostri piani" | "Tutti i nostri piani comprendono: Commercialista dedicato, App per gestione e fatture, Dichiarazione dei redditi e F24"; "Regime Forfettario: Per iniziare, da 49,9 €"; "Regime Semplificato: Se fatturi più di 85.000€, 119,9 €" |
| Chi siamo | "Stiamo cambiando il modo in cui 3 milioni di persone vivono la Partita IVA" | "Stessa missione, dal 2018"; "Noi ci siamo. E ci mettiamo la faccia" |
| Press | "Press" | list of 23 releases |

All · said · fetched 2026-12-01 from https://www.fiscozen.it/ , /app/ , /commercialisti-partner/ , /prezzi/ , /chisiamo/ , /press/

Not found: a careers page headline (the About page links "Posizioni aperte" and "Lavora con noi" only), a separate headline per partner landing page (not read, six promo pages named in the page sitemap).

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

What the company page publishes (LinkedIn, guest view of 9 posts of the page, dates from the post metadata)
- 2026-12-01: "Spiegaci che lavoro fai ma senza usare l'inglese" (a Reel, 31 reactions, 1 comment) · observed · https://www.linkedin.com/company/fiscozen
- 2026-11-26: "Avremo due nuovi CEO. Da gennaio. Anche se, a dirla tutta, non nuovissimi." followed by the succession and "E a noi questa cosa piace parecchio, perché racconta il nostro modo di intendere la crescita: credere nelle persone, dandogli fiducia e responsabilità." (576 reactions, 41 comments) · said · https://it.linkedin.com/posts/fiscozen_avremo-due-nuovi-ceo-da-gennaio-anche-activity-7531654680377028608-jXJ-
- 2026-11-20: "Cose successe in Fiscozen prima di GTA VI" (50 reactions) · observed
- 2026-11-09: a recruiting post for a Platform Engineer, "Non avremmo saputo spiegarlo meglio di" the Tech Team Leader, "candidati come Platform Engineer al link nel primo commento" (39 reactions) · observed
- 2026-11-07: a staged prank on the partner commercialisti for a "video fiscale importantissimo", "Beh il risultato è questo" (68 reactions) · observed
- 2026-11-03: "Dichiarazione dei redditi? Un gioco da ragazzi ormai." thanking Commercialisti, Tax Expert, Customer Success, Product and Tech for the tax-return season (64 reactions) · observed
- 2026-10-27: "Tutto il Content Team vi chiede scusa :')" (84 reactions) · observed
- 2026-10-15: a sales-team post "Biologi e nutrizionisti? Livello sbloccato", "consulenza gratuita al link nel primo commento" (63 reactions) · observed
- 2026-10-10: "Quanti soldi vorresti per rinunciare alla tua libertà?" (29 reactions) · observed
- A co-branded post by the partner Cosmico, not by Fiscozen (about 2026-10-27): a free three-lesson mini-course "Guida ai soldi per freelance", 4, 11 and 18 November, 13:00, taught by a partner commercialista, registration on Luma · reported · same URL
- Reading of the nine: none teaches a tax rule; they are team, culture, recruiting and one sales-function post, with a call to action only on recruiting and on the sales post · observed (counted)

Subject groups, counted from the 3,348 URLs of the four post sitemaps (the sitemaps carry no titles, so the groups come from the URL slugs by keyword; counts are approximate)
- Group 1, the problem and the rules of the job, 1,696 guide pages: taxes, IVA, invoicing (369 slugs on fattura, nota di credito, XML, corrispettivi), contributions (263 on contributi, INPS, INAIL), deadlines; "Come funziona l'IVA", "quanto si può vendere online senza partita IVA", "tipi di fattura" · observed · https://www.fiscozen.it/post-sitemap.xml to post-sitemap4.xml
- Group 2, opening and running the partita IVA for a specific job, 1,264 guide pages: "partita-iva-igienista-dentale", "regime-forfettario-make-up-artist", "codice-ateco-serigrafia", "contributi-osteopata", "tasse-tatuatore", "albo-ingegneri", "estetista-freelance" · observed · same sitemaps
- Group 3, what changed in the law and what the company researched, 316 `/news/` pages (slugs with dates in 2024 and 2025, e.g. "criptovalute-il-1-gennaio-2025-le-tasse-passano-dal-26-al-42"), 47 `/glossario/` pages, 7 `/press/` pages and 16 uncategorised, 370 in all · observed · same sitemaps
- One hub page `/guide/`; 2,961 under `/guide/`, 316 `/news/`, 47 `/glossario/`, 16 `senza-categoria`, 7 `/press/`, 1 other · observed
- The press page carries 23 research releases: salary and gender gap (2), AI use by partite IVA (2), holidays and work (3), mothers in partita IVA (2), Gen Z and students (2), influencers and creators (2), professions (3), tax rules (4), a pet-economy study, the forfettario threshold petition · observed · https://www.fiscozen.it/press/ (page 1 to 4)
- Press subjects named in the titles: "Lavoro, boom della 'pet economy'" (2026-11-23); "Partite Iva: 'forfettario strumento di crescita, aumentate la soglia a 100mila euro'" (2026-10-30); "Partite Iva e la contraddizione dei lavoratori in movimento" (2026-09-23); "Vacanze, 8 liberi professionisti su 10 non staccano mai dal lavoro" (2026-09-18); "AI e Partite Iva: 8 su 10 la utilizzano per essere più competitivi"; "Gender pay gap Partita Iva: donne -18,3% rispetto agli uomini"; "Tassa etica: 45.000 creator potrebbero dover pagare il 25% in più" · observed · https://www.fiscozen.it/press/

Founder viewpoints (what each person publishes, observed)
- Enrico Mattiazzi, CEO and co-founder: no post of his own found by search; his LinkedIn profile is "Fiscozen.it, Politecnico di Milano, Milano", "3326 follower" (excerpt, undated). Others write about him: a series of posts by Vento Ventures on 2026-05-21, 2026-05-22 and 2026-05-25 ("Enrico Mattiazzi has a partita IVA himself. He uses Fiscozen. And he's clear on what that taught him: customers don't buy features, they buy the disappearance of a problem."; "Before founding Fiscozen, Enrico Mattiazzi spent five years at United Ventures"), and a Visma founder story of 2026-04-27 ("if you want to hire an engineer, give them a complicated problem to solve") · reported · https://www.linkedin.com/posts/vento-ventures_enrico-mattiazzi-has-a-partita-iva-himself-activity-7463529093213642752-R3PR , https://www.linkedin.com/posts/visma_founder-story-fiscozen-activity-7454435350006947840-Gc6l
- Vito Lomele, co-founder: speaks as himself, headline "Free Spirit", about company moments and the group: 2023-08-02 "Come fa festa un'azienda fiscale? Commercialisti, Software Engineer, Creativi e Sales provenienti da tutta Italia riuniti per celebrare il lavoro fatto fino ..." ; 2024-04-16 the Visma investment, "Fiscozen, Italy's leading SaaS platform for tax advisory!"; 2025-01-08 the "Voice of Visma, Ep 09" podcast; 2025-07-13 "Our company: Kebab at 2 am #fiscozen" over a shared post; 2026-11-27 the succession, "Avremo due nuovi CEO. Da gennaio." · said · https://www.linkedin.com/posts/vitolomele_fiscozen-partitaiva-activity-7092424387194163200-91SD , https://www.linkedin.com/posts/vitolomele_visma-enters-the-italian-software-market-activity-7185946460423618560-2xIP , https://www.linkedin.com/posts/vitolomele_voice-of-visma-ep-09-activity-7282788234693152769-y55g , https://www.linkedin.com/posts/vitolomele_fiscozen-activity-7350108906385256448-Xs-4 , https://www.linkedin.com/posts/vitolomele_smoothest-leadership-succession-in-my-entrepreneurial-activity-7532027257524002816-Livi
- Francesco Pasini, incoming co-CEO (Head of Product): 2026-11-26, in his own name, "Incredibilmente gasato di guidare con Giovanni il team di Fiscozen verso 3 milioni di partite IVA. Si continua a spingere!" · said · https://it.linkedin.com/posts/francesco-pasini_incredibilmente-gasato-di-guidare-con-giovanni-activity-7531664220069957632-1tH6
- Giovanni Notari, incoming co-CEO (Head of Operations): no own post found by search; he is tagged in the company's content-team post of 2026-10-27 · observed · https://www.linkedin.com/company/fiscozen
- Employees post as themselves about their function: a Senior Sales Consultant writes "Sold 2500+ contracts and €1.5M in revenue so far. I help people opening their Partita Iva"; a People and Culture Specialist posts about the Great Place to Work certification (2025-01-14) · said · https://it.linkedin.com/in/alessandro-lucchini-al , https://www.linkedin.com/posts/margherita-bruti-808a871a9_fiscozen-activity-7284935613504495618-_PVc
- Roles the company record names (for the proposal half): CEO and co-founders, Head of Operations, Head of Product, Tech Team Leader, Platform Engineers, Content Team, Customer Success, Tax Experts, partner Commercialisti, Sales consultants, People and Culture, Financial Analyst, Data Scientist · observed · LinkedIn search results and https://www.fiscozen.it/chisiamo/ ("DEV, designers, PM, sales, customer success, HR, content creators e tanti altri")
- Does the company page write or reshare: it writes its own short posts; the one third-party item on the page's feed is a partner's co-branded post · observed · https://www.linkedin.com/company/fiscozen

Not found: posts of Enrico Mattiazzi and Giovanni Notari written in their own names; the pillar names are not stated by the company.

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside each group (from slugs and titles, observed)
- Group 1 (rules): the forfettario regime and its 85,000 EUR limit ("quanto si può vendere online senza partita IVA", "regime-forfettario", "costo-commercialista-regime-forfettario"); invoices (nota di credito, tipi di fattura, codice IPA, marca da bollo); contributions per cassa (Inarcassa, Enpam, Enpap, EPAP, gestione separata); occasional work ("prestazione-occasionale", "quanto si può guadagnare") · observed · post-sitemap.xml to post-sitemap4.xml
- Group 2 (jobs): partita IVA and ATECO code per profession, from "igienista dentale" to "serigrafia", "tatuatore", "osteopata", "ingegnere", "estetista", "amministratore condominio"; the Albo and the cassa of each profession · observed · same sitemaps
- Group 3 (news and research): dated rule changes ("novità del 2 novembre", "dal 1 gennaio 2025") and press studies on freelancers' lives (holidays, AI, gender gap, mothers, Gen Z, creators) · observed · same sitemaps and https://www.fiscozen.it/press/
- Calculators and finders on the site: tax calculator for partita IVA, withholding tax (ritenuta d'acconto) calculator, IVA unbundling (scorporo) calculator, ENPALS calculator, ATECO code search and detail, an ATECO 2025 correction guide ("guida-alla-rettifica-ateco-2025") · observed · https://www.fiscozen.it/page-sitemap.xml
- A reel series of short rules on Instagram, each a single sentence claim: "Se hai la Partita IVA e fai un lavoro gratis per un amico, per il Fisco quel lavoro si considera pagato" (2026-06-05); "Ci sono 3 cose che sicuramente ti stanno facendo spendere molti soldi"; "I 5.000 € riguardano i contributi INPS, non il permesso di lavorare senza partita IVA" · said · https://www.instagram.com/reel/DZM5t8YMly_/ , https://www.instagram.com/reel/DZRywRZtet-/
- YouTube titles seen in search: "Regime Forfettario nel 2024: ne vale davvero la pena?", "YouTuber and VAT Number: How Does It Work? [2025 Guide]" ("Alessandro, commercialista partner, oggi ti spiega chi è lo Youtuber"), "Becoming a Content Creator in Italy? A Bureaucratic Nightmare!", "Opening a VAT Number for Engineers and Architects", "PARTITA IVA a Regime Forfettario: La Guida Completa 2026"; several are made by outside creators with a Fiscozen code · reported / said · https://www.youtube.com/c/Fiscozen and the watch URLs in Sources

Not found: a company-written list of themes; the channel's own video list and dates (the YouTube page returned an error page).

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

What each surface asks the reader to do at the end
- Site, header on every page: "Accedi" (login) and "Consulenza gratuita"; home hero: "Parla con noi" and "Come funziona"; blocks: "Scopri di più", "Iniziamo"; the same action, a free call with a tax consultant, is asked under three verbs and one label: "Consulenza gratuita", "Parla con noi", "Iniziamo", and the form title "Richiedi una consulenza fiscale gratuita" · said · https://www.fiscozen.it/ , /prezzi/ , /app/
- The form is a multistep: name, phone, newsletter opt-in ("Condividiamo via mail dritte e consigli per gestire al meglio la Partita IVA. Vuoi riceverle anche tu?"), coupon, "Quando vuoi aprire la Partita IVA?" (Subito, Nei prossimi 12 mesi, Non ho ancora deciso, Ho già la Partita IVA), turnover brackets (under 30,000, 30,000 to 50,000, 50,000 to 100,000, over 100,000), the cassa for contributions (19 options), age bands, "Dove hai sentito parlare di noi?" and "Parlaci della tua attività" · said · https://www.fiscozen.it/press/ (form block)
- Partner page: "Diventa Partner" for commercialisti · said · https://www.fiscozen.it/commercialisti-partner/
- About page: "Posizioni aperte" · said · https://www.fiscozen.it/chisiamo/
- LinkedIn company page: recruiting posts send to "il link nel primo commento"; sales posts "consulenza gratuita al link nel primo commento"; the culture and humour posts ask nothing · observed · https://www.linkedin.com/company/fiscozen
- Instagram: "link in bio"; "100€ di sconto se vuoi aprire Partita IVA con Fiscozen, link in bio"; a creator's reel "prenota una consulenza gratuita, usa il codice GUITAR50C" · said · https://www.instagram.com/reel/DgXkdj8g8Sy/ , https://www.instagram.com/reel/DgFEgt7sT-B/
- YouTube descriptions of creators' videos: "PARTITA IVA con Fiscozen: consulenza GRATIS e 50€ di sconto" · said · https://www.youtube.com/watch?v=wgzv2zu8tVE

What the company gives away
- The free consultation with a tax consultant (the main call to action on every page) · said · https://www.fiscozen.it/
- The discount codes: 50 EUR off the first year for a friend of an Ambassador (the Ambassador gets a 50 EUR Amazon voucher), 100 EUR off in an Instagram offer, creator codes of 50 EUR on YouTube · said · https://www.fiscozen.it/ambassador/ and the Instagram and YouTube URLs above
- Partner discounts on landing pages (Nexi, Credit Agricole, Carta Nazionale Giovani, TuoSitoFacile) · observed · https://www.fiscozen.it/promo/partner/
- The calculators, the ATECO finder and the guide pages (2,961 guides, 47 glossary entries), free to read without registration · observed · https://www.fiscozen.it/page-sitemap.xml and post sitemaps
- A free three-lesson webinar mini-course "Guida ai soldi per freelance" with the partner Cosmico, 4, 11 and 18 November, registration on Luma · reported · https://www.linkedin.com/company/fiscozen (partner post)
- Opening the partita IVA is included in the subscription ("Inclusa nell'abbonamento"); the contract lasts 12 months · said · https://www.fiscozen.it/prezzi/

Not found: a downloadable guide, template or e-book; a newsletter by name (the form only asks for an opt-in).

## Conflicts
- Text colour: #00001E (home, scraper `textPrimary`) against #2C282F (/prezzi/, scraper `textPrimary`); the stylesheet holds both, #00001E as `primary` and `text` tokens (49 references) and #2C282F as a custom token (27 references) · observed · scraper on https://www.fiscozen.it/ and /prezzi/
- Scraper `secondary` #ECF2FC (home) against the kit's `secondary` token #FFFAF5; the stylesheet uses both (13 and 11 references). The files win; the scraper's `accent #5A6EFF` is the kit's custom blue and not the kit's `accent` token #FF785A.
- Heading size: h2 40px (home) against 48px (/prezzi/) in the scraper's derived read; not checked in the stylesheet · observed
- Weights of the headings: the theme rule sets "Sharp Grotesk Medium" (500) on h1 to h3, while a "Sharp Grotesk Bold" 700 face is also loaded · observed · theme stylesheet
- Plan prices on the site (49,9 EUR a month forfettario for professionals) against the 399 EUR a year reported in 2023 are the company file's concern, not recorded here.
- The date "18/09/2026" on 16 of 23 press releases is the same day; it looks like a migration date and not the release date, since two of the same titles carry 2026-09-11 and 2026-09-16 elsewhere on the list. Cadence of the press page is therefore not readable · observed · https://www.fiscozen.it/press/
- The sitemaps' `lastmod` is also a bulk date (419 guides on 2026-08-11, 366 on 2026-08-10, 218 on 2026-06-25, 214 on 2026-11-23): the guide cadence cannot be read from it · observed · post-sitemap.xml to post-sitemap4.xml

## Rhythm
- LinkedIn company page: 9 own posts between 2026-10-10 and 2026-12-01, 52 days, about one post every 6 days; the longest gap 2026-10-15 to 2026-10-27 (12 days) and the densest week 2026-11-03 to 2026-11-09 (three posts) · observed · https://www.linkedin.com/company/fiscozen (guest view, post metadata)
- Instagram: reels only in the results, the earliest read 2026-06-05; a posting rate was not read · observed · https://www.instagram.com/fiscozen/reels/
- YouTube: the channel page failed to render; dates and counts were not read. Search shows videos from 2022 to 2026 · observed
- Press page: releases with real dates 2026-09-11, 2026-09-16, 2026-09-18 (migration date on 16), 2026-09-23, 2026-10-30, 2026-11-23: roughly one per month since September · observed · https://www.fiscozen.it/press/
- News pages: 316 `/news/` URLs, 162 with a July 2025 `lastmod` and 97 with October 2026; the slugs carry 2024 and 2025 event dates, so the series ran in 2024 and 2025 · observed · post sitemaps
- No numbered series found. Recurring formats: the humour post about the team (2026-10-27, 2026-11-07, 2026-11-20), and the Instagram rule-in-one-sentence reel · observed

## What repeats and what differs
- The same line appears on two surfaces: "Spiegaci che lavoro fai ma senza usare l'inglese" on Instagram (reel) and as the LinkedIn post of 2026-12-01 · observed
- "3 milioni di partite IVA" appears word for word on the About page headline, the LinkedIn description and the co-CEO's post · said · https://www.fiscozen.it/chisiamo/ , https://www.linkedin.com/company/fiscozen
- "+80 commercialisti partner" (Instagram bio, commercialisti page "Oltre 80 Commercialisti Partner", home "Un network di +80 professionisti") against "più di 40.000 clienti" (LinkedIn) and "+50.000 Partite IVA" (About) · said
- Two names for the same person: "Commercialista dedicato" (home, plans) and "Commercialisti Partner" (partner page), and "consulente fiscale" in the form title "Parla con un nostro consulente fiscale" · observed · https://www.fiscozen.it/

## Outside the checklist
- The home testimonials block quotes customers by first name and initial, each with a headline ("Scelta consapevole", "Fiscozen voto 10/10", "Senza pensieri") and names the partner commercialista in several · observed · https://www.fiscozen.it/ · audience
- Trustpilot widget script on the home (`widget.trustpilot.com`) · observed · https://www.fiscozen.it/ · narrative
- Language: the site is Italian only (`it-IT`), no switcher found; Italian is the voice · observed · scraper metadata · none
- Wikidata entry linked in the structured data (https://www.wikidata.org/wiki/Q139922540) and profiles on Facebook, X, Instagram, LinkedIn and YouTube · observed · https://www.fiscozen.it/press/ · company
- The plan-detail copy: "Il contratto ha la durata di 12 mesi", "IVA inclusa, per 12 mesi" (monthly) and "IVA esclusa" (annual), annual prices 499 / 1199 (professionals) and 599 / 1399 (artisans and shopkeepers); add-ons: variation or closing of a ditta individuale, "Ravvedimenti operosi" 8,20 EUR, PEC 15 EUR, "Firma elettronica qualificata" 40 EUR, ditta individuale opening 150 EUR · said · https://www.fiscozen.it/prezzi/ · offer or pricing
- Cosmico is a distribution partner that co-produces content with Fiscozen (webinar mini-course) · reported · https://www.linkedin.com/company/fiscozen · company or channel
- Great Place to Work certification post by People and Culture (2025-01-14) · said · https://www.linkedin.com/posts/margherita-bruti-808a871a9_fiscozen-activity-7284935613504495618-_PVc · company or culture
- Trade and investor voices about the company: Vento Ventures posts (2026-05-21 to 2026-05-25) and a Visma "Founder story: Fiscozen" (2026-04-27) · reported · LinkedIn URLs in Sources · narrative
- Platform Engineer recruiting, "Platform Engineer" role, via the page's first comment · observed · https://www.linkedin.com/company/fiscozen · company or people
- Sales proof by a named function: "Sold 2500+ contracts and €1.5M in revenue" (a Senior Sales Consultant's profile headline) · said · https://it.linkedin.com/in/alessandro-lucchini-al · audience or narrative
- The TV and streaming placement of 2025 (Amazon Prime Video, Netflix, YouTube logos in the home block) · observed · https://www.fiscozen.it/ · narrative
- Staff photos with names on the About page (38) and 36 partner-commercialisti names on the partner page; names are not copied here · observed · https://www.fiscozen.it/chisiamo/ and /commercialisti-partner/ · people

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.fiscozen.it/ | curl | 598,296 raw | yes |
| https://www.fiscozen.it/prezzi/ , /chisiamo/ , /app/ , /commercialisti-partner/ | curl | four pages | yes |
| https://www.fiscozen.it/press/ and /press/page/2/ to /page/4/ | curl | 319,199 for page 1 | yes |
| nine stylesheets: elementor post-557, 59469, 59472, 59474, 61082, 74546, base-desktop, theme wbs-fiscozen, hello-elementor theme | curl | 239,604 | yes |
| https://www.fiscozen.it/cdn/images/logo-nero-fiscozen.svg , fiscozen-logo-black.svg , logo-bianco-fiscozen.svg | curl | 6,755 / 6,606 / 6,742 | yes |
| https://www.fiscozen.it/post-sitemap.xml , -sitemap2.xml , -sitemap3.xml , -sitemap4.xml and page-sitemap.xml | curl | 660,115 / 916,003 / 806,539 / 310,118 | yes |
| https://www.linkedin.com/company/fiscozen | curl | 347,838 raw | yes (guest view, 9 posts) |
| https://www.fiscozen.it/ | scraper branding | JSON | yes |
| https://www.fiscozen.it/prezzi/ | scraper branding | JSON | yes |
| https://www.youtube.com/c/Fiscozen/videos | scraper | error page | failed render (a YouTube 401 page, no video list) |
| search: site:linkedin.com/posts fiscozen | search | excerpts | excerpts only |
| search: Enrico Mattiazzi linkedin | search | excerpts | excerpts only |
| search: Vito Lomele linkedin | search | excerpts | excerpts only |
| search: Giovanni Notari Francesco Pasini linkedin | search | excerpts | excerpts only |
| search: Partita IVAAAAAAAA TV | search | one result, the home | excerpt only |
| search: Instagram fiscozen | search | excerpts | excerpts only |
| search: LinkedIn company page tax posts | search | excerpts | excerpts only |
| search: YouTube Fiscozen | search | excerpts | excerpts only |

Calls: scraper 3 (2 branding, 1 YouTube failed), search 8, curl 27 raw fetches, press-kit downloads 0 (no kit published).
