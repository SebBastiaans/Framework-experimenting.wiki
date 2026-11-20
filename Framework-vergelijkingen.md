Hier vergelijk ik 4 frameworks.
Ik heb gebruik gemaakt van tools als: [Playwright](https://github.com/SebBastiaans/Framework-experimenting/tree/main/eleventy-from-scratch-starter-files/tests) en [Speedlify](https://github.com/SebBastiaans/speedlify2).

## Inhoudsopgave

- [Vergelijking frameworks](#vergelijking-scores)
  - [Conclusie](#conclusie)
    - [Standpunten](#standpunten)
    - [Argumentatieschema](#argumentatieschema)
    - [Beoordeling aanvaardbaarheid](#beoordeling-aanvaardbaarheid)
    - [Uitwerking](#uitwerking)

- [Indivuele scores](#indivuele-scores)
  - [SvelteKit](#sveltekit)
    - [Playwright](#playwright)
    - [Speedlify](#speedlify)
  - [Eleventy](#eleventy)
    - [Playwright](#playwright-1)
    - [Speedlify](#speedlify-1)
  - [React](#react)
    - [Playwright](#playwright-2)
    - [Speedlify](#speedlify-2)
  - [Astro](#astro)
    - [Playwright](#playwright-3)
    - [Speedlify](#speedlify-3)

# Vergelijking scores
## Conclusie

### Standpunten
**UX**
1. Eleventy laadt sneller pagina's dan SvelteKit.

Gemeten op de /info-pagina van Toolgankelijk, in beide frameworks gebouwd en getest met dezelfde scripts (5 runs, mediaan). Bron: [Vergelijking Eleventy vs SvelteKit](https://github.com/SebBastiaans/Framework-experimenting/blob/main/tests/results/vergelijking/Vergelijking-Eleventy-vs-SvelteKit.md).

**Argumenten voor**
- **A** — Eleventy levert een kant-en-klaar HTML-bestand. De TTFB op desktop is 2 ms, bij SvelteKit 221 ms.
  - **A1** — SvelteKit bouwt de pagina bij elke request op de server en haalt in de root-layout data uit Directus, ook als de pagina die niet nodig heeft.
- **B** — Eleventy stuurt 0 KB JavaScript mee. SvelteKit stuurt 62,7 KB (gzip) in 21 bestanden voor hydration.
  - **B1** — Daardoor heeft Eleventy 12 requests tegen 37, en een DOMContentLoaded van 11 ms tegen 262 ms.
- **C** — De First Contentful Paint is op desktop 76 ms tegen 300 ms.
- **D** — Eleventy is in alle drie de browsers sneller: FCP 24 tegen 272 ms (Chromium), 41 tegen 260 ms (Firefox) en 30 tegen 228 ms (WebKit).
- **E** — De pagina is volledig geladen (Load) in 42 ms tegen 1241 ms op desktop, en in 4085 ms tegen 4839 ms op mobiel.

**Argumenten tegen**
- **F** — Op mobiel (Slow 4G) is SvelteKit 28 ms sneller in FCP en LCP (476 tegen 504 ms).
- **G** — Een deel van het verschil komt door de opzet en niet door het framework: server-side rendering per request, de Directus-request in de root-layout en ontbrekende fonts die doorsturen naar de loginpagina.
- **H** — Beide versies zijn lokaal gemeten. Echte hosting met CDN, compressie en caching geeft andere getallen.
- **I** — Alleen de /info-pagina is getest. Op pagina's met veel interactie kan het JavaScript van SvelteKit juist voordeel geven.

**DX**

### Argumentatieschema
**UX**

De argumentatie is **meervoudig**: A, C, D en E ondersteunen het standpunt elk los van elkaar. A en B zijn **onderschikkend** uitgewerkt: A1 onderbouwt A en B1 onderbouwt B. B ondersteunt E, omdat minder JavaScript en minder requests de laadtijd verklaren. De tegenargumenten F, G, H en I hebben elk een weerlegging.

```mermaid
flowchart TD
  S["Standpunt: Eleventy laadt pagina's sneller dan SvelteKit"]

  A["A: kant-en-klare HTML, TTFB 2 vs 221 ms"] --> S
  A1["A1: SvelteKit rendert elke request op de server + Directus-request"] --> A
  B["B: 0 KB JS vs 62,7 KB in 21 bestanden"] --> E
  B1["B1: 12 vs 37 requests, DOMContentLoaded 11 vs 262 ms"] --> B
  C["C: FCP desktop 76 vs 300 ms"] --> S
  D["D: sneller in Chromium, Firefox en WebKit"] --> S
  E["E: Load 42 vs 1241 ms desktop, 4085 vs 4839 ms mobiel"] --> S

  F["F: mobiel FCP SvelteKit 28 ms sneller"] -.->|tegen| S
  F1["F1: komt door gzip van vite preview; Load mobiel blijft Eleventy sneller"] --x F
  G["G: verschil komt deels door de opzet"] -.->|tegen| S
  G1["G1: statische HTML is standaard in Eleventy; hydration-JS blijft ook bij prerender"] --x G
  H["H: lokaal gemeten"] -.->|tegen| S
  H1["H1: beide onder dezelfde omstandigheden; het verschil telt"] --x H
  I["I: alleen /info getest"] -.->|tegen| S
  I1["I1: standpunt gaat over laden; deels weerlegd"] --x I
```

### Beoordeling aanvaardbaarheid
1. **Is de argumentatie inhoudelijk correct?** Ja. Er zijn vijf argumenten voor (A t/m E), allemaal gebaseerd op metingen met dezelfde scripts, dezelfde data en 5 runs per meting.
2. **Is de argumentatie inhoudelijk voldoende uitgewerkt?** Ja. Er zijn vier tegenargumenten (F t/m I), waaronder de beperkingen die in de tests zelf staan.
3. **Ondersteunt de argumentatie het standpunt?** Grotendeels. F en H zijn weerlegd. G is deels weerlegd: met `prerender = true` komt SvelteKit dichter bij Eleventy, maar het JavaScript voor hydration blijft. I is niet helemaal weerlegd: het standpunt geldt voor het laden van pagina's met weinig interactie, zoals /info. Voor pagina's met veel interactie is meer onderzoek nodig.

### Uitwerking
Eleventy laadt pagina's sneller dan SvelteKit. Dat blijkt uit de tests die ik op de /info-pagina van Toolgankelijk heb gedaan, die in beide frameworks is gebouwd.

Ten eerste levert Eleventy een kant-en-klaar HTML-bestand. De server hoeft niets meer te doen, waardoor de eerste byte op desktop binnen 2 ms binnen is. SvelteKit bouwt de pagina daarentegen bij elke request opnieuw op de server, en haalt daarbij ook data uit Directus. Daardoor duurt het 221 ms voordat de eerste byte binnen is. Dat verschil zie je direct terug in de First Contentful Paint: 76 ms bij Eleventy tegen 300 ms bij SvelteKit.

Daarnaast stuurt Eleventy geen JavaScript mee, terwijl SvelteKit 21 JavaScript-bestanden laadt om de pagina te hydrateren. Dat zorgt voor 37 requests tegen 12. Hierdoor is de pagina in Eleventy op desktop na 42 ms volledig geladen, en in SvelteKit pas na 1241 ms. Ook op mobiel is Eleventy eerder klaar (4085 tegen 4839 ms). Bovendien geldt dit niet alleen in Chrome: in Firefox en Safari (WebKit) is Eleventy ook steeds sneller.

Er zijn ook argumenten tegen. Zo is SvelteKit op mobiel 28 ms sneller in First Contentful Paint. Dat komt echter door gzip: de SvelteKit-server comprimeert de bestanden, de Eleventy-server niet. Met compressie op de Eleventy-server verdwijnt dat verschil, en de volledige laadtijd op mobiel blijft bij Eleventy korter.

Verder zou je kunnen zeggen dat een deel van het verschil door de opzet komt, en niet door het framework. Dat klopt gedeeltelijk: als je de pagina in SvelteKit prerendert, komt die dichter bij Eleventy. Toch blijft het JavaScript voor hydration nodig. Bovendien is statische HTML in Eleventy de standaard, terwijl je het in SvelteKit zelf moet instellen. Dat beide versies lokaal zijn gemeten, maakt ook niet uit, want ze zijn onder precies dezelfde omstandigheden getest. Het gaat dus om het verschil en niet om de absolute getallen.

Wel moet ik het standpunt beperken: ik heb alleen /info getest, een pagina met weinig interactie. Op pagina's met veel interactie kan het JavaScript van SvelteKit juist voordeel geven, bijvoorbeeld bij navigeren zonder herladen. Dat moet ik nog testen.

Kortom: voor pagina's met vooral inhoud en weinig interactie laadt Eleventy sneller dan SvelteKit, omdat het kant-en-klare HTML levert en geen JavaScript nodig heeft.

**DX**

# Indivuele scores
## SvelteKit

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/sveltekit/Playwright-test-SvelteKit.md) het uitgebreid uitgelegd.

### Speedlify
<img width="1000" height="5000" alt="localhost_2830_site_toolgankelijk-dev-fdnd-nl_" src="https://github.com/user-attachments/assets/4a3252e2-87ea-4e95-b29e-57ced11c7080" />


## Eleventy

### Playwright
Met AI en de playwright tool heb ik in de [docs](https://github.com/SebBastiaans/Framework-experimenting/blob/main/eleventy-from-scratch-starter-files/tests/results/eleventy/Playwright-test-Eleventy.md) het uitgebreid uitgelegd.

### Speedlify
<img width="1000" height="4600" alt="localhost_2830_site_eleventy----charming--kataifi--571cee-netlify-app_" src="https://github.com/user-attachments/assets/4f30cef6-110e-4671-b502-e62c5b0ec7b5" />


## React

### Playwright

### Speedlify


## Astro

### Playwright

### Speedlify




