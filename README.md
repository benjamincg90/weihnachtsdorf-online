# Weihnachtsdorf Online – V7.0 Beta 1 (Testpaket)

## Lokal starten
Node.js 22 oder neuer installieren. Im Projektordner `npm test` und `npm start` ausführen. Im Browser http://localhost:3000 öffnen. Für mehrere Geräte im selben WLAN die lokale IP des Servercomputers und Port 3000 verwenden, sofern das Netzwerk dies erlaubt.

## Kostenloser Hosting-Test mit Render
1. Mit einem zulässigen GitHub-Konto ein privates Repository anlegen. Bei Minderjährigen die Altersbedingungen beachten und gegebenenfalls eine erwachsene Person um Unterstützung bitten.
2. ZIP entpacken und den **Inhalt** dieses Projektordners (einschließlich render.yaml, server.js, game.js, package.json und public/) in das Repository hochladen.
3. Bei https://render.com anmelden, New > Web Service wählen und das Repository verbinden. Runtime Node, Tarif Free, Build Command `npm test`, Start Command `npm start`, Health Check Path `/api/health`. Alternativ die enthaltene render.yaml als Blueprint verwenden, falls verfügbar.
4. NODE_VERSION auf 22.16.0 setzen. Kein kostenpflichtiges Upgrade auswählen. Aktuelle Tarifbedingungen vor dem Start prüfen.
5. Nach erfolgreichem Deploy die von Render angezeigte HTTPS-Adresse öffnen und mit anderen Testern teilen. Keine Sitzungsschlüssel weitergeben.
6. Eine Person erstellt einen Raum, mindestens drei weitere treten mit dem fünfstelligen Code bei. Zunächst 3 Dorfbewohner und 1 Frostwolf testen; danach Sonderrollen ergänzen.

## Grenzen
Alle 23 Rollen sind grundsätzlich implementiert, aber nicht alle Kombinationen geprüft. Ein Liebespaar, keine Geisterstimmen, Polling alle zwei Sekunden, keine dauerhafte Speicherung. Serverneustart löscht laufende Räume. Wiederverbindung im selben Browser via localStorage. Zeitlimits 60 Sekunden für Aktionen, 180 Sekunden für Diskussion. Spielleitung spielt selbst mit. Nur Testbetrieb mit Spitznamen; keine echten Namen erforderlich. Keine öffentliche Veröffentlichung für unbeteiligte Personen empfohlen. Kostenloses Hosting kann schlafen oder sich ändern. Keine tatsächliche Render-Bereitstellung oder Smartphone-Prüfung erfolgt.
