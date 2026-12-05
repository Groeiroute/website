# groeiroute.eu

Website van Groeiroute, het leerlingportret voor de ISK. Gepubliceerd met GitHub Pages (Jekyll) vanaf `main`.

## Binnenkort of live

In `_config.yml` staat `modus: binnenkort` of `modus: live`.

- `binnenkort`: bezoekers zien alleen het logo en "Binnenkort". Het slotje rechtsonder leidt naar deze instelling.
- `live`: bezoekers zien de landingspagina.

De landingspagina is altijd te bekijken op `/voorbeeld/` (niet vindbaar voor zoekmachines).

## Bestanden

- `_includes/binnenkort.html` en `_includes/landing.html`: de twee startpagina's
- `privacy/`, `toegankelijkheid/`, `beveiliging/`, `voorwaarden/`: de verklaringen
- `css/site.css`, `fonts/`: huisstijl, lettertypen meegeleverd (geen verzoeken naar Google)
- `.well-known/security.txt`: contact voor beveiligingsmeldingen

Geen cookies, geen tracking, geen externe verzoeken.
