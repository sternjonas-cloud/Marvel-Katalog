# Marvel-Katalog

Der Große Marvel Film- & Serien-Katalog als installierbare Web-App (PWA).

- `index.html` – der Katalog (eine Datei)
- `version.json` – Versionsnummer und Änderungsliste (löst den „Neue Version“-Hinweis aus)
- `sw.js` – Offline-Modus und Update-Prüfung
- `manifest.webmanifest`, `icon-*.png` – App-Name und Symbole

Update veröffentlichen: `index.html` ändern, in `version.json` die Versionsnummer erhöhen, in `sw.js` dieselbe Nummer bei `VERSION` eintragen, hochladen.
