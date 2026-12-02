# PFANDWERK

Vom Pfandflaschensammler zum Selfmade-Millionär – ein Aufbau- und Idle-Spiel für Android und iOS, inspiriert vom alten Browserspiel „Pennergame“.

## Spielprinzip
Kalle sammelt auf seiner Straßenecke Pfandflaschen, gibt sie am Automaten ab und löst den Pfandbon ein. Mit dem Geld kauft er Essen, Kleidung und Ausrüstung, stellt Helfer ein, gründet Geschäfte, handelt mit Aktien und baut am Ende eine Stiftung auf.

- **5 Stufen**, je ca. 3–5 Stunden Spielzeit
- Pfandbon wachsen lassen oder sofort einlösen (Bon-Erfolge)
- Schnorren und Straßenkunst mit frei wählbarer Dauer
- Hunger und Wärme, Hund, Helfer, Geschäfte, Aktien, Stiftung
- Tagesaufgaben, Erfolge, Level, Kronkorken
- Offline-Ertrag: Wer öfter kurz spielt, wird belohnt
- 3D-Straße in Low-Poly (three.js) mit Licht, Schatten und animierten Figuren; ohne WebGL isometrische 2,5D-Grafik
- Live erzeugte, harmonische mehrstimmige Musik („Abendlicht“)

## Apps (Android & iOS)
Die Apps werden bei jedem Push auf `main` von GitHub Actions gebaut (Capacitor, App-ID `de.daviddigital.pfandwerk`):
- **Android:** unter *Releases* die Datei **PFANDWERK.apk** aufs Handy laden und installieren (Test-Version). Mit den Secrets `PFANDWERK_KEYSTORE_BASE64`, `PFANDWERK_KEYSTORE_PASSWORD`, `PFANDWERK_KEY_ALIAS`, `PFANDWERK_KEY_PASSWORD` entsteht zusätzlich die signierte AAB für den Play Store.
- **iOS:** unsignierte IPA zum Prüfen; mit den Secrets `IOS_TEAM_ID`, `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_P8_BASE64` wird automatisch an TestFlight übertragen.

Lokal: `npm install`, dann `npm run sync` (kopiert `prototype/index.html` nach `www/` und aktualisiert die nativen Projekte).

## Stand
HTML5-Prototyp als einzelne Datei: [`prototype/index.html`](prototype/index.html) im Browser öffnen (am besten Handy-Ansicht, 390 px breit). Spielstand liegt im `localStorage`.

Geplant: Umsetzung als App für Android und iOS, später neue Orte, Freunde, Crews, Crew-Quartiere und Crew-Rangliste.

## Changelog
Siehe [CHANGELOG.md](CHANGELOG.md).

## Lizenzen Dritter
- [three.js](https://threejs.org) r149 – MIT License, © 2010-2023 three.js authors (im Prototyp eingebettet)

© David Pandera · david.digital
