# 04 – Implementatievoorstel verkoopsite (wacht op goedkeuring)

**Aanpak:** lichte statische site (zoals Belivê: één contentbestand per taal, build-script, geen zware framework-afhankelijkheden). Next.js/React alleen als echt nodig.

## Pagina's
Eén lange pagina per taal (pt-BR, EN), plus Privacy. Eventueel aparte pagina met foto's/plattegrond en een brochure-PDF.

## Techniek (selectief, nog niets geïnstalleerd)
Playwright + axe-core + Lighthouse voor tests, sharp voor beeldvarianten (AVIF/WebP), Intl voor valuta/datum, optioneel Leaflet/OpenStreetMap voor locatiekaart (alleen globale ligging als adres privé blijft).

## Hosting
Gratis plan (Vercel/Cloudflare Pages/GitHub Pages); domein kan kosten: vraag toestemming.

## Planning
1. Feiten + foto's van eigenaar. 2. Keuze concept. 3. Mock-ups. 4. Bouw op aparte branch. 5. QA. 6. Goedkeuring en livegang.

## Goedkeuring nodig voor
Tools installeren, broncode, site-branches, integraties (formulier), domein/hosting, livegang.
