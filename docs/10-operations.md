# 10 – Kosten, deployment, onderhoud, rollback (voorstel)

## Kosten (extra)
| Post | Nu | Opmerking |
|---|---|---|
| Ontwikkeling, repo, skills, docs | R$ 0 | bestaande abonnementen |
| Hosting | R$ 0 (gratis plan van Vercel/Cloudflare Pages/GitHub Pages) | limieten controleren |
| Domein | **Mogelijk kosten** | vraagt toestemming; bestaand domein hergebruiken indien aanwezig |
| Betaalde API's/kaarten/boekingsmotor | Niet gebruikt | OpenStreetMap/Leaflet als gratis kaart |

## Deployment
Aparte branch → preview-deploy → review → goedkeuring eigenaar → pas dan productie. Main wordt niet automatisch gepubliceerd.

## Rollback
Vorige productie-deploy opnieuw promoveren (Vercel/Cloudflare) of `git revert` van de laatste merge; DNS niet aanraken. Oude versie blijft bewaard.

## Onderhoud
Content in één bestand per taal; maandelijks links, iCal-sync en Lighthouse controleren; jaarlijks feiten, prijzen en voorwaarden herzien.
