# Spielbuch-Charaktere

Eine eigenständige Web-App zum Verwalten von Charakteren für Solo-Abenteuerspielbücher – läuft komplett offline im Browser, keine Installation, keine Server nötig.

## Enthaltene Vorlagen

- **Abenteuer-Bücher Christopher Bünte** – klassisches System mit Attributen, Fertigkeiten, Lebenspunkten, Waffen/Rüstung, Fragmenten und 2W6+Bonus-Würfelwurf
- **Abenteuer-Bücher Fabled Lands** – Aktionsblatt-System inkl. Schiffsladeverzeichnis, Abenteuer-Notizbuch sowie Codewörter und Tagebuch für Band 1 & 2

## Nutzung

Einfach `index.html` im Browser öffnen – lokal per Doppelklick oder online über GitHub Pages (siehe unten). Alle Daten werden ausschließlich im `localStorage` des Browsers gespeichert; über "Sichern (Export)" lässt sich jederzeit ein JSON-Backup herunterladen und über "Laden (Import)" wieder einspielen.

## Mit GitHub Pages veröffentlichen

1. Dieses Repository auf GitHub hochladen (Datei `index.html` muss im Hauptverzeichnis liegen).
2. Im Repo zu **Settings → Pages** gehen.
3. Unter "Source" den Branch (meist `main`) und Ordner `/ (root)` auswählen, dann speichern.
4. Nach kurzer Zeit ist die App unter `https://<benutzername>.github.io/<repo-name>/` erreichbar.

## Hinweis

Die App speichert Daten pro Browser/Gerät lokal. Für Zugriff von mehreren Geräten aus: Export-Backup auf dem einen Gerät erstellen und auf dem anderen importieren.
