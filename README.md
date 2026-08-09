# Spielbuch-Charaktere

Eine eigenständige Web-App zum Verwalten von Charakteren für Solo-Abenteuerspielbücher – läuft komplett offline im Browser, keine Installation, keine Server nötig.

## Enthaltene Vorlagen

- **Abenteuer-Bücher Christopher Bünte** – klassisches System mit Attributen, Fertigkeiten, Lebenspunkten, Waffen/Rüstung, Fragmenten und 2W6+Bonus-Würfelwurf
- **Abenteuer-Bücher Fabled Lands** – Aktionsblatt-System inkl. Schiffsladeverzeichnis, Abenteuer-Notizbuch sowie Codewörter und Tagebuch für Band 1 & 2

## Nutzung

Einfach `index.html` im Browser öffnen – lokal per Doppelklick oder online über GitHub Pages (siehe unten). Alle Daten werden ausschließlich im `localStorage` des Browsers gespeichert; über "Sichern (Export)" lässt sich jederzeit ein JSON-Backup herunterladen und über "Laden (Import)" wieder einspielen.

## Zum Startbildschirm hinzufügen

Die App hat ein eigenes Icon (fünf `icon-*.png`-Dateien) und ein `manifest.json`, damit sie sich wie eine echte App verhält:

- **iPhone/iPad (Safari):** Seite öffnen → Teilen-Symbol → "Zum Home-Bildschirm"
- **Android (Chrome):** Seite öffnen → Menü (⋮) → "Zum Startbildschirm hinzufügen" bzw. "App installieren"

## Mit GitHub Pages veröffentlichen

1. Dieses Repository auf GitHub hochladen: bei **Add file → Upload files** einfach **alle Dateien auf einmal** (index.html, manifest.json, sw.js, README.md und alle `icon-*.png`) in das Upload-Feld ziehen – alles liegt bewusst flach im Hauptverzeichnis, es gibt keinen Unterordner mehr, den man extra anlegen müsste.
2. Im Repo zu **Settings → Pages** gehen.
3. Unter "Source" den Branch (meist `main`) und Ordner `/ (root)` auswählen, dann speichern.
4. Nach ein bis zwei Minuten ist die App unter `https://<benutzername>.github.io/<repo-name>/` erreichbar.

### Falls kein Icon erscheint oder "Zum Startbildschirm hinzufügen" nicht wie eine App wirkt

- Im Repo auf GitHub prüfen, ob wirklich alle `icon-*.png`-Dateien sowie `sw.js` und `manifest.json` mit hochgeladen wurden (oben in der Dateiliste des Repos sichtbar).
- Die Seite einmal im Browser per Hard-Refresh neu laden (bei iPhone/Android: Seite schließen und die URL neu öffnen), da Browser und GitHub Pages Dateien zwischenspeichern.
- Auf dem iPhone erscheint das Icon nur, wenn die Seite über Safari (nicht Chrome) geöffnet und über "Zum Home-Bildschirm" hinzugefügt wird.
- Auf Android braucht Chrome den Service Worker (`sw.js`), um die "App installieren"-Option überhaupt anzubieten – ohne ihn gibt es nur einen normalen Lesezeichen-Shortcut ohne eigenes Fenster.

## Hinweis

Die App speichert Daten pro Browser/Gerät lokal. Für Zugriff von mehreren Geräten aus: Export-Backup auf dem einen Gerät erstellen und auf dem anderen importieren.
