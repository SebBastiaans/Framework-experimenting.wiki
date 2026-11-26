Hier vergelijk ik 4 frameworks: SvelteKit, Eleventy, React/Next.js en Astro.
Ik heb gebruik gemaakt van tools als: [Playwright](https://github.com/SebBastiaans/Framework-experimenting/tree/main/eleventy-from-scratch-starter-files/tests) en [Speedlify](https://github.com/SebBastiaans/speedlify2).

## Inhoudsopgave

- [Vergelijking scores](#vergelijking-scores)
  - [Conclusie](#conclusie)
    - [Argumentatieschema](#argumentatieschema)

- [Individuele scores](#individuele-scores)
  - [SvelteKit](#sveltekit)
    - [Playwright](#playwright)
    - [Speedlify](#speedlify)
  - [Eleventy](#eleventy)
    - [Playwright](#playwright-1)
    - [Speedlify](#speedlify-1)
  - [React/Next.js](#reactnextjs)
    - [Playwright](#playwright-2)
    - [Speedlify](#speedlify-2)
  - [Astro](#astro)
    - [Playwright](#playwright-3)
    - [Speedlify](#speedlify-3)

# Vergelijking scores

Alle vier de versies zijn getest op de homepage. Speedlify meet de live versie met Lighthouse (mobiel). Playwright meet lokaal met mijn eigen scripts, 5 runs per meting (mediaan), in Chromium, Firefox en WebKit. De volledige Playwright-vergelijking staat in [Vergelijking frameworks (homepage)](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/vergelijking/Vergelijking-frameworks.md).

**Speedlify (Lighthouse, mobiel)**

| Framework | Performance | Accessibility | Best Practices | SEO | Opvallende metric of bevinding |
|---|---|---|---|---|---|
| SvelteKit | 100 | 91 | 92 | 58 | 40 requests, 453 DOM-elementen, main thread 533 ms |
| Eleventy | 98 | 100 | 92 | 91 | 0 KB JavaScript, 20 requests |
| React/Next.js | 98 | 100 | 92 | 91 | 137 KB JavaScript, waarvan 50 KB ongebruikt |
| Astro | 98 | 100 | 92 | 91 | 0 KB JavaScript, minste main-thread-tijd (209 ms) |

**Playwright (lokaal)**

| | SvelteKit | Eleventy | React/Next.js | Astro |
|---|---|---|---|---|
| LCP mobiel (Slow 4G) | 1060 ms | 616 ms | 860 ms | **608 ms** |
| TTFB desktop | 405 ms | **2 ms** | 3 ms | **2 ms** |
| JavaScript (gzip) | 63 KB | **0 KB** | 143 KB | **0 KB** |
| Requests | 40 | **16** | 26 | **16** |
| axe-overtredingen | 5 | **0** | **0** | **0** |
| Skip link | werkt niet | werkt | werkt | werkt |
| Werkt zonder JavaScript | deels | ja | ja | ja |

**Belangrijkste bevindingen**

- **Eleventy en Astro zijn het lichtst en vrijwel gelijk.** Ze sturen geen JavaScript mee en hebben de minste requests en DOM-elementen. Het verschil tussen de twee valt binnen de meetruis.
- **Next.js zit qua snelheid dichtbij, maar stuurt het meeste JavaScript mee** (137–143 KB, voor 90% React en de router). Op deze pagina voegt dat weinig toe: zonder JavaScript werkt de pagina hetzelfde.
- **SvelteKit is lokaal het traagst**, vooral doordat de pagina bij elke request opnieuw wordt gerenderd met twee calls naar Directus. De toegankelijkheidsfouten en de kapotte skip link komen uit mijn eigen code, niet uit SvelteKit.
- **Fonts zijn het grootste knelpunt.** In Speedlify hebben Eleventy, Next.js en Astro exact dezelfde LCP (2,29 s), omdat 97% van het paginagewicht uit fonts bestaat. Overstappen op `.woff2` of minder font-varianten maakt alle vier sneller.
- **Alle vier werken in Chromium, Firefox en WebKit**, zonder verschillen in menu, skip link en werking zonder JavaScript.

## Conclusie

Astro is het beste framework voor ons project. **Ten eerste** is Astro even snel en licht als Eleventy: het stuurt geen JavaScript mee, scoort 98 op performance en heeft de beste LCP op mobiel. **Daarnaast** is Astro net zo toegankelijk: 0 axe-overtredingen in Playwright, 100 op accessibility in Lighthouse, en de pagina werkt ook zonder JavaScript. **Bovendien** kan Astro meegroeien met het project. Met een adapter draait het op een server, zodat inloggen mogelijk is, en JavaScript voeg je alleen toe aan onderdelen die interactief moeten zijn.

**Weliswaar** heeft de SvelteKit-versie de login en dialogen al, **maar** die Svelte-componenten kan Astro grotendeels hergebruiken als "island". **Ook** is Eleventy net zo snel en eenvoudiger, **maar** Eleventy heeft geen server voor inloggen en het bewerken van audits.

**Kortom:** Astro geeft ons de snelheid van Eleventy, met ruimte voor wat de SvelteKit-versie nu kan.

### Argumentatieschema

**Standpunt:** Astro is het beste framework voor ons project.

**Argumenten voor**

- **A.** Astro is even snel en licht als Eleventy.
  - **A1.** Astro stuurt 0 KB JavaScript mee en doet 16 requests (Playwright).
  - **A2.** Astro heeft de beste LCP op mobiel (608 ms, Playwright) en scoort 98 op performance (Speedlify).
- **B.** Astro is toegankelijk en robuust.
  - **B1.** 0 axe-overtredingen en een werkende skip link (Playwright), 100 op accessibility (Speedlify).
  - **B2.** Content en menu werken zonder JavaScript, in Chromium, Firefox en WebKit.
- **C.** Astro groeit mee met wat ons project nodig heeft.
  - **C1.** Met een adapter draait Astro op een server (SSR), wat nodig is voor inloggen.
  - **C2.** JavaScript komt alleen mee op interactieve onderdelen (`client:`), dus de rest van de pagina blijft licht.

**Argumenten tegen, met weerlegging**

- **D.** De SvelteKit-versie heeft de login, dialogen en filters al.
  - **Weerlegging D1.** Astro kan Svelte-componenten grotendeels hergebruiken als island, dus dat werk gaat niet verloren.
- **E.** Eleventy is net zo snel en eenvoudiger.
  - **Weerlegging E1.** Eleventy maakt alleen statische HTML en heeft geen server voor inloggen en het bewerken van audits.
- **F.** Astro is alleen op de homepage getest.
  - **Weerlegging F1.** Dit is een terecht punt. Login en SSR in Astro moeten nog getest worden voordat de keuze definitief is.

**Aanvaardbaarheid**

- **Is de argumentatie inhoudelijk correct?** Ja: argument A en B zijn gemeten met twee tools (Playwright en Speedlify), die hetzelfde beeld geven.
- **Is de argumentatie voldoende uitgewerkt?** Ja: er zijn drie tegenargumenten meegenomen. D en E zijn weerlegd; F blijft een open punt.
- **Ondersteunt de argumentatie het standpunt?** Ja, met als voorwaarde dat login en SSR in Astro nog werkend worden getest (F).

# Individuele scores

## SvelteKit

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/sveltekit/Playwright-test-SvelteKit.md) het uitgebreid uitgelegd.

| Meting | Resultaat |
|---|---|
| TTFB desktop / mobiel | 405 ms / 347 ms |
| LCP desktop / mobiel | 512 ms / 1060 ms |
| JavaScript | 63,4 KB gzip (21 bestanden) |
| Requests / DOM-elementen | 40 / 485 |
| axe-overtredingen | 5 regels, 6 elementen |
| Skip link | werkt niet |
| Zonder JavaScript | content, menu en filteren werken; audit starten, bewerken en verwijderen niet |

- De pagina wordt bij elke request opnieuw gerenderd, met twee calls naar Directus en een sessiecontrole. Daardoor is de TTFB ongeveer 400 ms.
- Het JavaScript van SvelteKit zelf is klein: de helft van Next.js.
- De axe-overtredingen komen uit mijn code: een lege `<h1>`, een overschreven `aria-label`, een te kleine select-knop, de sub-header buiten een landmark en het contrast van de placeholder.

### Speedlify

| Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|
| 100 | 91 | 92 | 58 |

- LCP 1,55 s, FCP 859 ms, TBT 11 ms, CLS 0,002, TTFB 630 ms.
- 786 kB in 40 requests, waarvan 57,6 kB JavaScript. Main thread 533 ms en 453 DOM-elementen: het meeste van de vier.
- axe vindt 5 elementen over 4 regels (`region`, `empty-heading`, `label-content-name-mismatch`, `link-name`).
- De SEO-score van 58 komt door de dev-hosting: de pagina is geblokkeerd voor indexering en `robots.txt` is ongeldig.
- Gemeten op `toolgankelijk.dev.fdnd.nl` (18 november 2026), dus op een andere hosting dan de andere drie.

<a href="https://github.com/user-attachments/assets/4a3252e2-87ea-4e95-b29e-57ced11c7080"><img width="300" alt="Speedlify-resultaten SvelteKit (klik om te vergroten)" src="https://github.com/user-attachments/assets/4a3252e2-87ea-4e95-b29e-57ced11c7080" /></a>


## Eleventy

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/eleventy/Playwright-test-Eleventy.md) het uitgebreid uitgelegd.

| Meting | Resultaat |
|---|---|
| TTFB desktop / mobiel | 2 ms / 153 ms |
| LCP desktop / mobiel | 96 ms / 616 ms |
| JavaScript | 0 KB |
| Requests / DOM-elementen | 16 / 200 |
| axe-overtredingen | 0 |
| Skip link | werkt |
| Zonder JavaScript | alles werkt |

- Statische HTML, gemaakt tijdens de build. Er is geen JavaScript dat kan wegvallen.
- In de cross-browser-test vraagt de CSS eerst drie `.woff2`-bestanden op die niet bestaan (404). Dat kost wat laadtijd, maar komt door de code, niet door Eleventy.

### Speedlify

| Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|
| 98 | 100 | 92 | 91 |

- LCP 2,29 s, FCP 807 ms, TBT 0 ms, CLS 0,012, TTFB 618 ms.
- 726 kB in 20 requests, geen JavaScript. 97% van het gewicht is fonts.
- Main thread 229 ms en 192 DOM-elementen.
- axe vindt 1 element (`label-content-name-mismatch`). SEO mist een meta description.
- Let op: de meting van 18 november is niet bruikbaar. De site stond toen privé, dus Speedlify heeft de inlogpagina van Netlify gemeten (score 40). De meting van 23 november klopt wel.

<a href="https://github.com/user-attachments/assets/a4d42686-1b09-4f62-8d96-8e502a7dccc1"><img width="300" alt="Speedlify-resultaten Eleventy (klik om te vergroten)" src="https://github.com/user-attachments/assets/a4d42686-1b09-4f62-8d96-8e502a7dccc1" /></a>


## React/Next.js

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/nextjs/Playwright-test-NextJS-home.md) het uitgebreid uitgelegd.

| Meting | Resultaat |
|---|---|
| TTFB desktop / mobiel | 3 ms / 151 ms |
| LCP desktop / mobiel | 108 ms / 860 ms |
| JavaScript | 142,6 KB gzip / 461,5 KB ongecomprimeerd (8 bestanden) |
| Requests / DOM-elementen | 26 / 215 |
| axe-overtredingen | 0 |
| Skip link | werkt |
| Zonder JavaScript | alles werkt; alleen prefetch en client-side navigatie vallen weg |

- De homepage wordt tijdens de build gerenderd (SSG), daarom is de TTFB laag.
- 90% van het JavaScript is React DOM en de Next.js-router. Op mobiel zie je dat terug in een latere LCP dan bij Eleventy en Astro.
- De content wordt twee keer meegestuurd (HTML plus RSC payload), waardoor de HTML ongecomprimeerd 69 KB is.
- Er zijn 5 mislukte prefetch-requests, omdat `/info` en de partnerpagina’s nog niet bestaan.

### Speedlify

| Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|
| 98 | 100 | 92 | 91 |

- LCP 2,29 s, FCP 800 ms, TBT 14 ms, CLS 0,003, TTFB 620 ms.
- 857 kB in 30 requests: het zwaarst van de vier. Daarvan is 137 kB JavaScript, waarvan 50,4 kB ongebruikt.
- Main thread 344 ms, waarvan 138 ms aan het uitvoeren van scripts.
- axe vindt 1 element (`label-content-name-mismatch`). SEO mist een meta description.

<a href="https://github.com/user-attachments/assets/f598b539-25aa-448e-97ee-96a58280c7c5"><img width="300" alt="Speedlify-resultaten React/Next.js (klik om te vergroten)" src="https://github.com/user-attachments/assets/f598b539-25aa-448e-97ee-96a58280c7c5" /></a>


## Astro

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/astro/Playwright-test-Astro-home.md) het uitgebreid uitgelegd.

| Meting | Resultaat |
|---|---|
| TTFB desktop / mobiel | 2 ms / 151 ms |
| LCP desktop / mobiel | 88 ms / 608 ms |
| JavaScript | 0 KB |
| Requests / DOM-elementen | 16 / 200 |
| axe-overtredingen | 0 |
| Skip link | werkt |
| Zonder JavaScript | alles werkt |

- Statische HTML zonder hydration: er staan geen `client:`-componenten op de pagina.
- De HTML is iets kleiner dan bij Eleventy (24,7 tegenover 25,8 KB), omdat Astro witruimte tussen tags weghaalt. Dat effect is verwaarloosbaar.
- Astro is vier tot vijf dagen later getest dan de andere frameworks, met dezelfde scripts en browserversies.

### Speedlify

| Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|
| 98 | 100 | 92 | 91 |

- LCP 2,29 s, FCP 795 ms, TBT 0 ms, CLS 0,003, TTFB 617 ms.
- 725 kB in 20 requests, geen JavaScript: het lichtst van de vier.
- Main thread 209 ms en 192 DOM-elementen: het minst van de vier.
- axe vindt 1 element (`label-content-name-mismatch`). SEO mist een meta description.

<a href="https://github.com/user-attachments/assets/cd2c5cc9-ca7f-4dba-b3bd-d01e9e2b9117"><img width="300" alt="Speedlify-resultaten Astro (klik om te vergroten)" src="https://github.com/user-attachments/assets/cd2c5cc9-ca7f-4dba-b3bd-d01e9e2b9117" /></a>
