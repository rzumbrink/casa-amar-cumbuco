---
name: visual-quality-assurance
description: Kritische visuele controle met screenshots op meerdere schermen en browsers.
---

# Visual Quality Assurance

## Doelstelling
Visuele fouten worden gevonden vóór de eigenaar ze ziet.

## Expertise
- Playwright-screenshots
- Visuele regressie
- Designkritiek

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Maak screenshots op 360, 390, 768, 1024, 1440; chromium, en waar mogelijk firefox/webkit.
2. Controleer uitlijning, afkapping, contrast, beeldcrop, lege staten.
3. Scoor volgens het jurysjabloon (zie docs/quality/scorecard.md) met bewijs per score.
4. Rapporteer wat is gemeten en wat niet.

## Praktische voorbeelden
- Screenshot-reeks per concept bewaard onder docs/quality/screens/.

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
- Scores zonder bewijs
- Alleen desktop
- Zelfgenoegzaamheid

## Samenwerking met andere skills
- responsive-design
- accessibility

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
