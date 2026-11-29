# Shopify-Schnittstelle auf 2026-10 umstellen

## Ziel
Der Shop spricht künftig die neue Shopify-Schnittstelle (Version 2026-10) an. Für Besucherinnen ändert sich sichtbar nichts.

## Schritte
1. Version in der Shop-Konfiguration von 2025-07 auf 2026-10 ändern (einzige Stelle im Projekt).
2. Prüfen, dass die Vorschau ohne Fehler lädt.
3. Shop in der Vorschau durchspielen:
   - Shop-Seite zeigt den «Vitality Shot – 30 Sticks» mit Preis CHF 44.80.
   - Produktseite öffnet sich.
   - «In den Warenkorb» → Warenkorb zeigt den Artikel.
   - «Zur Kasse» öffnet die Shopify-Kassenseite in einem neuen Tab.
   - Nichts bezahlen, Test-Warenkorb danach wieder leeren.
4. Falls etwas nicht mehr funktioniert: Ursache beheben, statt zurück auf die alte Version zu wechseln.

## Technische Details
- `src/lib/shopify.ts`: `SHOPIFY_API_VERSION = "2026-10"`.
- Abfragen (Produkte, Warenkorb erstellen/ändern) wurden bereits gegen 2026-10 getestet und lieferten Daten; Prüfung per Playwright-Skript gegen localhost:8080.
