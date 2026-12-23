# 05 – Onderzoeksresultaten (deel 1, 2026-12-23)

## Reikwijdte, eerlijk
Alleen **HTML-bronnen van de homepage** zijn gelezen (titel, beschrijving, structuur, structured data, techniek). Er zijn **geen** visuele beoordelingen, screenshots, laadtijdmetingen of reserveringsflows geanalyseerd. Het gaat om **5 van de minimaal 15** sites; de rest was niet bereikbaar of nog niet beoordeeld.

| Site | Toegang |
|---|---|
| Aman, Belmond, Soneva, Mr & Mrs Smith, Airbnb | Gelezen (alleen HTML) |
| Mobbin, Webflow, CSS Design Awards | Bereikbaar, nog niet geanalyseerd |
| Six Senses, COMO, Design Hotels, Land-book, Behance | Geblokkeerd (403) |
| Awwwards, One&Only, Plum Guide, Godly | Niet bereikbaar / doorverwijzing; plumguide.com niet toegestaan |
| SiteInspire | Beperkt (429) |

## Gemeten uit de HTML
| Site | Titel/positionering | Techniek | Structured data | Talen (hreflang-regels) |
|---|---|---|---|---|
| Aman | "36 luxury resorts… in 21 countries"; feitelijke aantallen | Drupal, 24 scripts | Organization | 20 |
| Belmond | Hotels, treinen, cruises, safari; "Welcome to Belmond" | Nuxt, 14 scripts | Organization, WebSite | 7 |
| Soneva | Concreet: "Luxury Resorts in the Maldives"; privé villa's, wellness | WordPress + Astro, 65 scripts | WebSite, BreadcrumbList | 2 |
| Mr & Mrs Smith | "Find and book the world's best…"; zoekfocus | Geen framework herkend, 22 scripts | Organization, SearchAction | 0 |
| Airbnb | Cijfers (8 mln, 2 mln Guest Favorites) | Next.js, 58 scripts | WebSite, SearchAction | 0 |

## Lessen (voorlopig, uit tekst en structuur)
1. Sterke merken noemen **concrete aantallen en plekken** in titel en beschrijving (Aman, Soneva). Casa Amar: noem plaats, type en echte feiten, geen superlatieven.
2. Meertaligheid wordt serieus ingericht via hreflang (Aman 20 regels). Casa Amar: pt-BR + EN, met wederkerige hreflang.
3. Structured data is vaak beperkt (Organization/WebSite). Voor Casa Amar is een **VacationRental/LodgingBusiness-markup** een kans, alleen met feitelijk juiste en zichtbare gegevens.
4. Veel scripts (14–65) bij de grote spelers. Een licht gebouwde site is een **prestatievoordeel**.
5. Zoek- en boekingsbalk bovenaan (Smith, Airbnb): Casa Amar heeft één huis, dus de primaire actie is *beschikbaarheid/aanvraag*, niet zoeken.

## Nog te doen
Visuele analyse met Playwright-screenshots (desktop + mobiel) van bereikbare sites; Mobbin, Webflow en CSS Design Awards; concurrenten in Cumbuco (Booking.com en lokale sites vereisen extra hosts); de geblokkeerde sites of schermafbeeldingen van jou.

## Update: concurrentieplatforms
Toegestaan gemaakt: Booking.com, Tripadvisor (BR), Vrbo. Resultaat: Booking.com geeft een kort antwoord (202, ~9 kB, geen zoekresultaten), Tripadvisor weigert (403), Vrbo beperkt (429). De platforms blokkeren automatische toegang; dit is niet omzeild. Er zijn daarom **geen** concurrentiegegevens verzameld. Alternatief: jij levert 5–10 links of screenshots van concurrenten in Cumbuco, of we gebruiken lokale pousada-sites zodra de domeinen bekend zijn.

## Deel 2: gemeten in de browser (Playwright, 1440×900 en 390×844)
**Beperking:** de beeld- en videodomeinen (CDN's) van deze sites staan niet in de toegestane hosts. Hero-fotografie ontbreekt dus in de screenshots en bytes/laadtijden zijn **niet representatief**. Alleen navigatie, typografie, opbouw en labels zijn betrouwbaar. Screenshots: `docs/research/screens/` (Aman, Soneva, Belmond; Belmond-mobiel toont een foutmelding door de geblokkeerde video).

| Site | Typografie (gemeten) | Navigatie | Primaire actie |
|---|---|---|---|
| Aman | Lyon Display (serif) | Hamburger-menu + zoeken, logo midden | "Reserve", vaste donkere knop rechtsboven |
| Belmond | Gotham (sans) + Sebenta (serif) koppen | Brede menu's: Destinations, Hotels, Trains, Lodges… | "Find Booking" |
| Soneva | Scto Grotesk (sans) + Moulin (serif) koppen | Alleen "Menu" links, logo midden | "Book" + zoekbalk (bestemming, data, gasten) in de hero |
| CSS Design Awards | Open Sans | Eenvoudig: Home, Nominees, Winners, About | n.v.t. (galerij) |

## Aanvullende lessen
6. Vrijwel allemaal combineren een **serif voor koppen met een rustige sans** voor tekst. Wij kiezen dit als uitgangspunt, maar met een eigen, warmere serif (open-source, bv. uit Fontsource) om niet generiek te ogen.
7. **Minimale navigatie**: Aman en Soneva verbergen alles achter één "Menu"; de boekactie blijft zichtbaar. Voor één huis volstaat een korte, altijd zichtbare navigatie.
8. Een groot **lege/donkere ruimte rond één zin** (Soneva) werkt rustig, maar de hero zonder beeld laat zien dat tekst alleen niet draagt: Casa Amar heeft echte foto's nodig.
9. Belmond toont een kapotte hero bij falende video: **altijd een foto-fallback** (poster) voor video's.

## Nog niet gedaan
Mobbin, Webflow Showcase, de geblokkeerde sites, volledige reserveringsflows, concurrenten in Cumbuco. Zie open vraag aan de eigenaar.
