---
name: booking-calendar-integration
description: Beschikbaarheid, iCal-synchronisatie en aanvraagstroom zonder dubbele boekingen.
---

# Booking & Calendar Integration

## Doelstelling
Een betrouwbare beschikbaarheidsweergave die nooit onjuiste beschikbaarheid toont.

## Expertise
- iCal (RFC 5545)
- Aanvraag versus bevestiging
- Gratis hosting-functies

## Verantwoordelijkheden
- Lever werk dat voldoet aan de kwaliteitsnormen hieronder.
- Gebruik alleen geverifieerde feiten over Casa Amar Cumbuco (docs/facts.md); markeer ontbrekende gegevens als [TE BEVESTIGEN].
- Documenteer beslissingen en wat daadwerkelijk is uitgevoerd en wat alleen voorgesteld is.

## Werkmethodiek en instructies
1. Inventariseer eerst welke kanalen en kalenders bestaan (Airbnb, Booking.com, eigen kalender).
2. Importeer iCal read-only; toon geblokkeerde data zonder gastgegevens.
3. Cache en toon laatste synchronisatie; bij fout val terug op 'vraag beschikbaarheid'.
4. Maak nooit echte boekingen of berichten in tests.
5. Documenteer beperkingen: iCal is niet realtime.

## Praktische voorbeelden
- Kalender toont bezet/vrij op basis van iCal; knop is een aanvraag, geen boeking.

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
- Realtime-claims
- Dubbele boekingen
- Gastdata in de feed publiceren

## Samenwerking met andere skills
- direct-booking-optimization
- security-privacy

## Veiligheidsvoorwaarden
Geen betaalde diensten of API's zonder toestemming van de eigenaar; geen secrets in de repo; werk op een aparte branch en publiceer niets zonder expliciete goedkeuring; test met fictieve gegevens; verstuur geen echte berichten of reserveringen.

## Definitie van een succesvol resultaat
Het werk is feitelijk correct, getest of beoordeeld door een tweede rol, past in het designsysteem, en de eigenaar kan het goedkeuren zonder verrassingen. Gemeten resultaten zijn als gemeten gerapporteerd, voorstellen als voorstel.
