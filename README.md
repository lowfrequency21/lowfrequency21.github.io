# Musikerwebseite für GitHub Pages

Eine statische, responsive Jazz-Kontrabass-Webseite. Keine laufenden Hostingkosten bei GitHub Pages. Alle Inhalte in `inhalt.json` bearbeitbar.

## Veröffentlichung auf GitHub
1. Auf github.com anmelden und ein **öffentliches** Repository `BENUTZERNAME.github.io` erstellen (BENUTZERNAME durch deinen GitHub-Namen ersetzen).
2. Den Inhalt dieses ZIP-Archivs entpacken. **Alle Dateien und den Ordner `bilder` direkt in das Repository hochladen**, nicht den übergeordneten Ordner `kontrabass-webseite`.
3. Unter **Settings → Pages → Build and deployment** `Deploy from a branch`, Branch `main`, Ordner `/ (root)` wählen und speichern.
4. Die Seite ist anschließend unter `https://BENUTZERNAME.github.io` erreichbar. Für eine eigene Domain siehe GitHub-Dokumentation: https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

## Inhalte ändern
- Auf GitHub die Datei `inhalt.json` öffnen, Stiftsymbol klicken, Inhalte ändern und **Commit changes** wählen.
- `name`, `intro`, `about`, `email`, `phone`: persönliche Angaben.
- `tracks`: `title`, `description`, `file` (z.B. `audio/mein-stueck.mp3`). Audiodateien in einen neu angelegten Ordner `audio` hochladen. Leerer `file`-Wert zeigt „Audio folgt“.
- `concerts`: `date` **JJJJ-MM-TT**, `title`, `venue`, `city`, `info`. Die Webseite sortiert Termine automatisch in zukünftige und vergangene.
- `photos`: `file` (z.B. `bilder/konzert.jpg`) und `caption`. Bilder ins Verzeichnis `bilder` hochladen.
- Beispieltermine sind **frei erfunden** und müssen vor Veröffentlichung entfernt oder ersetzt werden. Die beiden Fotos sind KI-generierte Stimmungsbilder, keine Fotos von Frank.
- Bitte keine sensiblen persönlichen Daten veröffentlichen, die nicht öffentlich sein sollen.

## Hinweise
- Audioaufnahmen und Fotos nur verwenden, wenn du die entsprechenden Rechte besitzt.
- Für eine öffentliche deutsche Webseite Impressumspflicht und Datenschutzfragen individuell prüfen; vor Livegang ggf. Impressum/Datenschutzhinweise ergänzen.
- Die Schriftarten werden über Google Fonts geladen; für datenschutzfreundlicheren Betrieb empfiehlt sich lokales Hosting der Schriften oder der Einsatz von Systemschriften. Zum Verzicht auf Google Fonts die erste `@import`-Zeile in `style.css` löschen.
- Ein visueller Editor wie Pages CMS kann später ergänzt werden. Die aktuelle Fassung nutzt bewusst eine leicht editierbare JSON-Datei und benötigt keinen zusätzlichen Dienst.
- **Bildnachweis:** Visual in this file was generated with Microsoft Copilot. (Beide Beispielbilder.)
