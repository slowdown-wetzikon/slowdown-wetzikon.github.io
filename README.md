# Slowdown Wetzikon

Website von Slowdown Wetzikon mit dem Unterschriftenpaket für Tempo 30.
Testadresse: https://slowdown-wetzikon.github.io

Die Dateien in diesem Repository sind die fertige Website. Sie werden gebaut, nicht von Hand bearbeitet.
Der Quellcode liegt in `quellcode.zip`.

## Quellcode

- `build-site.js`: alle Seiten mit ihren Texten, baut die Website in den Ordner `website`
- `site.css`: Gestaltung der Seiten
- `assets/`: Fotos, Logo und Schrift
- `paket-quelle/`: das Unterschriftenpaket (Strassendaten, Texte mit Varianten, sechs PDF-Gestaltungen, Oberfläche)

## Bauen und hochladen

```
cd paket-quelle && npm install && cd ..
TEST=1 node build-site.js          # Testversion: nicht in Suchmaschinen, gelber Hinweis oben
node build-site.js                 # öffentliche Version
DOMAIN=www.slowdown-wetzikon.ch node build-site.js   # öffentlich mit eigener Domain
```

Danach alle Dateien aus `website` hier hochladen (Add file, Upload files). Gleichnamige Dateien werden ersetzt.
GitHub Pages zeigt `/tempo-30` automatisch aus `tempo-30.html`.

## Auf die eigene Domain umstellen

1. Mit `DOMAIN=www.slowdown-wetzikon.ch node build-site.js` bauen und hochladen (legt die Datei CNAME an).
2. Beim Domain-Anbieter (DNS):
   - `www` als CNAME auf `slowdown-wetzikon.github.io`
   - `slowdown-wetzikon.ch` (ohne www) mit vier A-Einträgen: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - die Mail-Einträge (MX, SPF) nicht anrühren
3. In GitHub unter Settings, Pages die Domain `www.slowdown-wetzikon.ch` eintragen und «Enforce HTTPS» einschalten.
4. Erst wenn alles läuft: Wix kündigen.

## Alte Adressen

`/tempo-30-1` und `/über-uns` von der Wix-Seite leiten weiter. `/petition-einreichen`, `/6-mythen-zu-tempo-30`, `/weitere-projekte`, `/kontakt`, `/datenschutz`, `/cookies` und `/impressum` bleiben gleich.
