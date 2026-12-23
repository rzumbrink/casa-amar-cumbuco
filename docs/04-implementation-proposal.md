# 04 – Implementatievoorstel (wacht op goedkeuring)

**Aanbevolen aanpak:** statische, snelle site (zoals Belivê: build-script, content los van opmaak, geen zware framework-afhankelijkheid) of Astro; Next.js/React alleen als interactiviteit het rechtvaardigt. Reden: LCP en kosten. Te beslissen door de eigenaar.

## Structuur
Home, The Stay, Gallery, Amenities, Discover Cumbuco (+ lokale gids), Availability & Booking, FAQ, Contact, Privacy, Booking Terms. Reviews alleen met echte, toegestane beoordelingen.

## Techniek (selectief)
Playwright + axe-core + Lighthouse (aanwezig/gratis), sharp (beeldvarianten), iCal-import, Leaflet/OpenStreetMap voor kaart (gratis), Intl voor locale. Niet nu geïnstalleerd.

## Hosting
Vercel/GitHub Pages/Cloudflare Pages op gratis plan; domein is mogelijk een kostenpost → vraag toestemming.

## Planning
1. Feiten + beeldmateriaal van eigenaar. 2. Onderzoek (na netwerktoegang). 3. Mock-ups concepten. 4. Keuze. 5. Bouw op aparte branch. 6. QA en scorecard. 7. Goedkeuring livegang.

## Goedkeuring nodig voor
Installeren van tools, broncode, branches voor de site, integraties, hosting/domein, livegang.
