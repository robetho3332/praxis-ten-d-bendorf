# Biogena-Logo in der Rubrik Rabattcodes

- Das hochgeladene Biogena-Logo wird in der Rubrik "Rabattcodes" auf der Startseite eingefügt, direkt oberhalb des Zimmerli-Adaptogene-Logos (also zwischen Sunday Natural und Zimmerli).
- Grösse und Ausrichtung wie die anderen Logos (zentriert). Weisser Rand des Bildes wird zugeschnitten, damit es nicht zu viel Abstand hat.
- Es wird nur das Bild eingefügt, ohne zusätzlichen Text. Text oder Rabattcode kann später ergänzt werden.

## Technisch
- Logo per lovable-assets hochladen (`src/assets/logos/biogena.png.asset.json`), vorher mit magick trimmen.
- In `src/routes/index.tsx` neuer Block vor `{/* Zimmerli */}` mit `<img src={biogenaLogo.url} alt="Biogena" className="h-20 object-contain" />`.
