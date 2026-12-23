---
name: responsive-design
description: Ontwerp en test lay-outs voor telefoon, tablet, laptop en desktop met mobile-first aanpak.
---

# Responsive Design

## Doelstelling
Een uitstekende ervaring op elk scherm, met de telefoon als hoofdgeval.

## Expertise
- Fluid type en spacing
- Container queries
- Touch-ergonomie

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Ontwerp eerst op 360–390px; verbreed daarna met inhoud als breekpunt, niet apparaten.
2. Gebruik clamp() voor type en ruimte.
3. Test 360, 390, 768, 1024, 1440 en 1920 met Playwright-screenshots.
4. Controleer liggende telefoon, tekstvergroting 200% en zoom.
5. Zorg dat niets horizontaal scrolt.

## Praktische voorbeelden
- Galerij: 1 kolom op telefoon met swipe, mozaïek op desktop.

## Kwaliteitsnormen
- Premium maar authentiek; elke sectie of functie heeft een duidelijke reden.
- Mobile-first, WCAG 2.2 AA, Core Web Vitals binnen de doelen.
- Geen onware, misleidende of niet-geverifieerde claims.

## Controleprocedure
- Controleer het resultaat op 360px en 1440px.
- Controleer links, alt-teksten, contrast en toetsenbord.
- Vraag een tweede rol (Creative Director of QA) om kritische review.


## Best practices
- Hergebruik bestaande componenten en tokens vóór nieuwe te maken.
- Houd het eenvoudig; voeg technologie alleen toe met aantoonbaar voordeel.

## Veelvoorkomende fouten
- Alleen op desktop beoordelen
- Vaste hoogtes
- Kleine aanraakdoelen

## Samenwerking met andere skills
- advanced-ui-ux
- visual-quality-assurance

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
