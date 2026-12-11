# Weihnachtsdorf – Beta 1.1
Node.js 22+, keine externen npm-Abhängigkeiten. `npm test`, `npm start`.

## GitHub / Render
ZIP entpacken. Inhalte des Ordners (nicht den ZIP-Ordner selbst) ins bestehende Repository übernehmen. Insbesondere public/print mit allen fünf PDFs und public/roles mit allen 23 Bildern beibehalten. GitHub Desktop empfiehlt sich für die Ordnerstruktur. Änderungen gemeinsam committen und pushen. Render: bestehender Dienst, Build `npm test`, Start `npm start`, Health `/api/health`. Kein neuer Dienst erforderlich. Ein Neustart löscht laufende Räume (RAM).

## Test
Startseite, Online-Lobby mit mehreren Browsern, doppelte Namen, Entfernen, Wiederverbindung nach kurzem Abbruch, Ablauf nach 60 Sekunden, Spielstart, Karten, Dorf und Offline-Modus prüfen. Offline-Komplettdownload enthält die Druck-PDFs; die schnelle Webansicht lädt sie erst beim Anklicken. Die Offline-Regeln bleiben unverändert. Bilder wurden für die Webansicht verkleinert. Browser-/Gerätetests sind zusätzlich zu npm test erforderlich.
