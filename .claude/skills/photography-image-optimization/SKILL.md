---
name: photography-image-optimization
description: Selecteer, beoordeel en optimaliseer foto's en video's voor web: formaten, responsive varianten, alt-teksten, galerijen en lightbox.
---

# Photography & Image Optimization

## Doelstelling
Snelle, scherpe, eerlijke beelden die het huis realistisch tonen.

## Expertise
- AVIF/WebP
- srcset en sizes
- Kleur en crop
- Alt-teksten
- Galerijontwerp

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Inventariseer originelen en rechten; gebruik geen beeld zonder toestemming van de eigenaar.
2. Genereer varianten (bv. 480/800/1200/1600) in AVIF en WebP met een fallback; werk met sharp of het bestaande fotos.py-patroon.
3. Reserveer ruimte met width/height of aspect-ratio tegen layoutverschuiving.
4. Laad alleen de hero eager; de rest lazy; hero met fetchpriority=high.
5. Schrijf alt-teksten die beschrijven wat er te zien is, in elke taal.

## Praktische voorbeelden
- Hero 1600px AVIF onder ca. 200 kB, mobiele variant 800px.

## Kwaliteitsnormen
- Premium maar authentiek; elke sectie of functie heeft een duidelijke reden.
- Mobile-first, WCAG 2.2 AA, Core Web Vitals binnen de doelen.
- Geen onware, misleidende of niet-geverifieerde claims.

## Controleprocedure
- Controleer het resultaat op 360px en 1440px.
- Controleer links, alt-teksten, contrast en toetsenbord.
- Vraag een tweede rol (Creative Director of QA) om kritische review.
- Elke afbeelding heeft alt, afmetingen en een responsive bron.

## Best practices
- Hergebruik bestaande componenten en tokens vóór nieuwe te maken.
- Houd het eenvoudig; voeg technologie alleen toe met aantoonbaar voordeel.

## Veelvoorkomende fouten
- AI-gegenereerde beelden die misleiden
- Zware originelen publiceren
- Alt-tekst vol zoekwoorden

## Samenwerking met andere skills
- hospitality-seo
- performance-engineering
- accessibility

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
