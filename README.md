# Klondike Solitaire

Klondike solitaire for phone and browser — made by [Rune Johansen](https://r-j.no).

*På norsk: [LES MEG.md](LES%20MEG.md).*

**Play on the website:** [r-j.no/spill.php](https://r-j.no/spill.php)  
**GitHub Pages:** [runej42-stack.github.io/klondike](https://runej42-stack.github.io/klondike/)

The whole game is a single HTML file. `index.html` is the published
version (same game as `klondike.html`, plus `manifest.json` and `sw.js`
so it can be installed as an app and played offline).

## Install on a phone
- **Android (Chrome):** open the link → menu ⋮ → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** open the link → Share → *Add to Home Screen*.

## Updating the game
1. Edit `klondike.html` as usual.
2. Copy the changes into `index.html` (keep the `<link rel="manifest">`
   lines in `<head>` and the service-worker `<script>` at the bottom).
3. Bump the version in `sw.js` (`klondike-v1` → `klondike-v2`), or the
   phone will keep the old cached copy.
4. Upload again.# Klondike Kabal

Klondike Kabal for mobil og nettleser — utviklet av [Rune Johansen](https://r-j.no).

**Spill på nettsiden:** [r-j.no/spill.php](https://r-j.no/spill.php)  
**GitHub Pages:** [runej42-stack.github.io/klondike](https://runej42-stack.github.io/klondike/)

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
