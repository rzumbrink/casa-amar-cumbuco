---
name: interactive-3d-virtual-tours
description: Beoordeel en bouw 360°-foto's, virtuele rondleidingen, plattegronden en lichte 3D, uitsluitend waar ze waarde toevoegen.
---

# Interactive 3D & Virtual Tours

## Doelstelling
Echte interactieve inzichten in het huis zonder prestatieverlies of misleiding.

## Expertise
- 360°-foto's
- Interactieve plattegrond (SVG)
- Three.js/R3F voor lichte scènes

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Controleer eerst of er echt 360°-materiaal is; zo niet, stel een SVG-plattegrond met foto's per ruimte voor.
2. Laad 3D pas na interactie (lazy), nooit in de LCP-route.
3. Bied altijd een statisch alternatief.
4. Houd het realistisch: geen gerenderde elementen die er niet zijn.

## Praktische voorbeelden
- Plattegrond waarop klikken op een kamer de foto's van die kamer opent.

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
- 3D als effect
- Zware bundels op mobiel
- Fictieve rondleiding

## Samenwerking met andere skills
- photography-image-optimization
- performance-engineering

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
