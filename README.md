# RestauranZ

Restaurant-Karte aus Bear-Notizen: alle mit #GASTRO und einem Regionen-Tag oder #SCHWEIZ. #Radar markiert Favoriten, #GASTRO/Sammlung schliesst Sammelartikel aus. Statische Seite auf Vercel mit Passwortschutz.

- `data/restaurants.json`: Einträge aus Bear. Wird von Claude per `scripts/sync_bear.py` aus Bear erzeugt.
- `data/anpassungen.json`: aus dem alten Guide übernommene ausgeblendete Einträge und umbenannte Namen.
- `scripts/build.mjs`: läuft bei jedem Deployment, ergänzt Koordinaten (swisstopo, sonst OpenStreetMap) und schreibt `public/restaurants.json`.
- `middleware.js`: Login. Passwort in der Vercel-Umgebungsvariable `RESTAURANZ_PASSWORD`.

Adressen: In Bear eine Zeile `📍 Adresse: Strasse Nr, PLZ Ort` hat Vorrang vor Adressen im Notiztext. Die App schreibt diese Zeile über den Knopf «In Bear speichern» selbst in die Notiz.

Änderungen: `public/aenderungen.html` (in der App unter «Änderungen»). Bei jeder Änderung oben einen Eintrag ergänzen.

Handbuch: `public/handbuch.html` (in der App unter «ℹ️»): Quellen, Aufbau, Abläufe, Regeln, Begriffe. Bei jeder Änderung an App, Daten oder Abläufen mit nachführen.
