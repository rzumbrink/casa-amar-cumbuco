# 08 – Meting, privacy en beveiliging (voorstel)

## KPI's en events
whatsapp_click, availability_check, request_submit, language_switch, gallery_open, scroll_depth (gering). Geen persoonsgegevens in events.

## Tooling (gratis, te kiezen)
Voorkeur cookieloze, privacyvriendelijke analytics of Cloudflare/Vercel-basismetingen; GA4 alleen met toestemmingsbanner. Niets actief zonder toestemming en privacybeleid (LGPD). Limieten van gratis plannen vooraf controleren.

## LGPD
Rechtsgrondslag per verwerking, minimale gegevens, bewaartermijn, contact voor rechten, privacybeleid pt-BR/EN, door de eigenaar te controleren (geen juridisch advies).

## Beveiliging
Security headers (CSP, nosniff, referrer-policy, frame-ancestors, permissions-policy), geen secrets in de repo, formulier met honeypot en rate limit, afhankelijkheden minimaal en gepind, `npm audit` in QA.
