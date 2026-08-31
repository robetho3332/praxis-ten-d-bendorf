# Einzugsgebiet-Text aktualisieren

## Ziel
Den Satz zur Erreichbarkeit im Abschnitt „Einzugsgebiet" auf einheitlichen, neutralen Wortlaut umstellen:

> Die Praxis liegt in Dübendorf an der Alten Gfennstrasse 86, mit guter Anbindung an den öffentlichen Verkehr und gut zu erreichen mit dem Auto.

Dabei entfällt die bisherige Nennung der „Glattalbahn".

## Betroffene Seiten
Der Einzugsgebiet-Absatz kommt auf 5 Behandlungsseiten vor. Alle werden einheitlich angepasst:

1. `src/routes/massage.tsx` (Z.156) — bisher „…mit guter Anbindung an die Glattalbahn und dem Auto."
2. `src/routes/ernaehrungsberatung.tsx` (Z.168) — gleicher Wortlaut.
3. `src/routes/hormonberatung.tsx` (Z.187) — gleicher Wortlaut.
4. `src/routes/gesichtspflege.tsx` (Z.219) — bisher „…gut erreichbar mit der Glattalbahn und dem Auto."
5. `src/routes/schroepfen.tsx` (Z.159) — Absatz kombiniert „Krankenkassen & Einzugsgebiet"; zweiter Satz wird auf den neuen Wortlaut (inkl. Adresse + Verkehr/Auto) gebracht, die Aufzählung der Orte bleibt bestehen.

## Umsetzung
- Ersetzung des jeweiligen Eröffnungssatzes durch den neuen Text (Adresse + „öffentlicher Verkehr" statt „Glattalbahn").
- Der anschliessende Satz mit den Orten (Volketswil, Uster, Schwerzenbach, Wallisellen, Wangen-Brüttisellen, Zürich) bleibt unverändert.
- Keine Struktur-, Schema- oder Layoutänderungen.

## Prüfung
- Build/Typecheck nach den Edits prüfen (`build-errors.log`).
- Stichprobenartige Kontrolle, dass „Glattalbahn" nirgends mehr im Text auftaucht.
