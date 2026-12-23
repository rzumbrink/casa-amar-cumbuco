# Merkrichting en design tokens (VOORSTEL, ter goedkeuring)

Bestaand logo en huisstijl zijn onbekend. Niets hieronder vervangt die; het is een voorstel voor wat ontbreekt. Kleurwaarden zijn richtingen, nog niet getest op echte foto's.

## Gevoel
Rust, warmte, vrijheid, privacy, tropische natuur, eenvoud. Premium maar toegankelijk; geen luxeclaims.

## Kleurrichting (tokens)
| Token | Waarde | Doel |
|---|---|---|
| --zand-50 | #F7F1E8 | achtergrond |
| --zand-200 | #E6D8C3 | vlakken |
| --klei-600 | #A4573A | accent, knoppen (contrast met wit ≥4,5:1 te controleren) |
| --oceaan-700 | #1F4E5A | koppen, links |
| --palm-600 | #3E6B4F | secundair accent |
| --inkt-900 | #1D1A17 | tekst |

## Typografie
Kop: warme open-source serif (kandidaten: Fraunces, Cormorant Garamond). Tekst: rustige sans (kandidaten: Inter, Manrope). Zelf hosten, gesubset, `font-display: swap`. Fluid scale met `clamp()`.

## Beeld, iconen, beweging
- Beeld: echte foto's, natuurlijk licht, geen stock; hero 3:2 desktop, 4:5 mobiel.
- Iconen: Lucide, dunne lijn, spaarzaam.
- Beweging: 300–500 ms, alleen opacity/transform, `prefers-reduced-motion` respecteren.
- Ruimte: 8px-schaal; royale witruimte.

## Tone of voice
Warm, concreet, kort. Do: "Wakker worden twee minuten van het strand" (alleen indien waar). Don't: "paradijs", "ultieme luxe", schaarstetaal.
