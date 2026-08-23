# Klondike Kabal

Klondike Kabal for mobil og nettleser — utviklet av Rune Johansen.

**Spill her:** https://runej42-stack.github.io/klondike/

Alt ligger i én selvstendig HTML-fil. `index.html` er versjonen som publiseres
(samme spill som `klondike.html`, men med kobling til `manifest.json` og `sw.js`
slik at den kan installeres som app og spilles offline).

## Installere på mobil
- **Android (Chrome):** åpne lenken → menyen ⋮ → *Installer app* / *Legg til på startskjerm*.
- **iPhone (Safari):** åpne lenken → Del-knappen → *Legg til på Hjem-skjerm*.

## Oppdatere spillet
1. Endre `klondike.html` som før.
2. Kopier endringene inn i `index.html` (behold `<link rel="manifest">`-linjene i `<head>` og `<script>`-blokken med service worker nederst).
3. Øk versjonsnummeret i `sw.js` (`klondike-v1` → `klondike-v2`), ellers får mobilen den gamle bufrede versjonen.
4. Last opp på nytt.
