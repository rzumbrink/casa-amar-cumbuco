---
name: accessibility
description: Ontwerp en controleer toegankelijkheid volgens WCAG 2.2 AA.
---

# Accessibility (WCAG 2.2 AA)

## Doelstelling
Een site die bruikbaar is met toetsenbord, schermlezer, zoom en reduced motion.

## Expertise
- WCAG 2.2 AA
- ARIA-patronen
- axe-core

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Semantische HTML eerst; ARIA alleen als aanvulling.
2. Contrast 4,5:1 tekst, 3:1 grote tekst en UI.
3. Zichtbare focus; doel minimaal 24px (streef naar 44px).
4. Run axe-core met Playwright en doe een handmatige toetsenbord- en schermlezerrun.
5. Lightbox, menu en datumkiezer krijgen focusbeheer en Escape.

## Praktische voorbeelden
- Lightbox sluit met Escape en geeft focus terug aan de trigger.

## Kwaliteitsnormen
- Premium maar authentiek; elke sectie of functie heeft een duidelijke reden.
- Mobile-first, WCAG 2.2 AA, Core Web Vitals binnen de doelen.
- Geen onware, misleidende of niet-geverifieerde claims.

## Controleprocedure
- Controleer het resultaat op 360px en 1440px.
- Controleer links, alt-teksten, contrast en toetsenbord.
- Vraag een tweede rol (Creative Director of QA) om kritische review.
- Automatische tests bewijzen geen conformiteit; doe handmatige controles.

## Best practices
- Hergebruik bestaande componenten en tokens vóór nieuwe te maken.
- Houd het eenvoudig; voeg technologie alleen toe met aantoonbaar voordeel.

## Veelvoorkomende fouten
- Alleen op Lighthouse vertrouwen
- Tekst op beeld zonder overlay
- Autoplay zonder pauze

## Samenwerking met andere skills
- advanced-ui-ux
- visual-quality-assurance

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
