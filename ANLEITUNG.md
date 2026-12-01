# FitTrack aufs iPhone bringen

FitTrack ist eine Web-App (PWA). Einmal online gestellt, installierst du sie über Safari
auf den Home-Bildschirm – danach verhält sie sich wie eine normale App, auch offline.
Kosten: 0 €. Deine Daten bleiben nur auf deinem iPhone.

## 1. Kostenlos online stellen (GitHub Pages, ca. 5 Minuten)

1. Auf https://github.com ein kostenloses Konto anlegen.
2. Oben rechts **+ → New repository**, Name z.B. `fittrack`, **Public**, dann **Create repository**.
3. Auf **uploading an existing file** klicken und diese Dateien hineinziehen:
   `index.html`, `manifest.json`, `sw.js`, `icon-180.png`, `icon-512.png` → **Commit changes**.
4. **Settings → Pages** → bei *Branch* `main` und `/ (root)` wählen → **Save**.
5. Nach ca. 1 Minute ist die App erreichbar unter
   `https://DEIN-NAME.github.io/fittrack/`

Hinweis: Der Code ist dann öffentlich sichtbar, deine eingetragenen Daten **nicht** –
die liegen nur im Speicher deines iPhones.

## 2. Auf dem iPhone installieren

1. Die Adresse in **Safari** öffnen (nicht Chrome).
2. Unten auf **Teilen** (Quadrat mit Pfeil) → **Zum Home-Bildschirm** → **Hinzufügen**.
3. Ab jetzt nur noch über das **FitTrack-Icon** öffnen. Safari-Tab und App haben getrennte
   Speicher – was du im Safari-Tab einträgst, sieht die App nicht.

## 3. Backup

Profil → **Backup exportieren** → z.B. in *Dateien → iCloud Drive* sichern.
Bei neuem iPhone: App installieren → Profil → **Backup importieren**.

## Schritte aus Apple Health

Web-Apps dürfen Apple Health nicht direkt lesen. Ein Kurzbefehl überbrückt das (einmalig einrichten):

1. App **Kurzbefehle** öffnen → **+**.
2. Aktion **„Health-Messungen suchen"** (Suche: „Health"). Filter: **Typ** = **Schritte**, **Startdatum** = **heute**.
3. Aktion **„Statistik berechnen"** (Suche: „Statistik") → **Summe**.
4. Aktion **„Zahl runden"**.
5. Aktion **„In Zwischenablage kopieren"**.
6. Kurzbefehl genau **FitTrack Schritte** nennen. Beim ersten Ausführen Health-Zugriff erlauben.

Benutzen: Im Tagebuch **❤️ Aus Health holen** → Kurzbefehl läuft → oben links **◀ FitTrack** →
**📋 Einfügen** tippen. (Die Anleitung steht auch in der App hinter dem **?** bei den Schritten.)

## Updates einspielen

Geänderte `index.html` im GitHub-Repo erneut hochladen und in `sw.js` die Version
(`fittrack-v1` → `fittrack-v2`) erhöhen. Die App holt sich die neue Version beim nächsten
Öffnen mit Internet automatisch.
