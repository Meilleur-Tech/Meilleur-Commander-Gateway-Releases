# Fabric Commander Gateway 2.2.17

**Version:** 2.2.17
**Freigegebener Source-Commit:** `8463d081db55ed236bf083680ae2e7bb802fa1a5`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.16

### MCP-Firewall (Regeln)

- **Verdeckte Regeln:** Die erste passende aktive Regel entscheidet. Eine markierte Regel ist von einer früheren aktiven Regel vollständig verdeckt und trägt in der Regelliste den Hinweis „wird von Regel #N verdeckt, greift nie“. Eine Ablehnung unter einer Erlauben-Regel ist als Warnung markiert; eine Ablehnung unter einer Ablehnung neutral („wirkt weiter auf die Upstream-Verwaltung“). Manche verdeckten Regeln werden nicht erkannt: Markiert wird nur, was sich sicher beweisen lässt. Der Hinweis ändert keine Regel und keine Entscheidung des Gateways.
- **Regel-Editor:** Server und Werkzeug werden aus den bekannten Verbindungen ausgewählt; freie Eingabe bleibt möglich. Vorher zeigte das Feld „Server“ keine Auswahl. Ein unbekannter Wert einer bestehenden Regel erscheint als „(nicht bekannt)“ und bleibt beim Speichern unverändert. Die Listen füllen sich auch, wenn die Verbindungen erst nach dem Öffnen eintreffen; eine getroffene Wahl bleibt erhalten, solange die bearbeitete Regel unverändert bleibt. Regelformat und API sind unverändert. Ein Neuabruf der Daten im offenen Editor baut die Listen bei unveränderten Optionen und Beschriftungen nicht neu auf.
- **Regelwerk exportieren:** Im Reiter „Regeln“ lädt ein Knopf das gespeicherte Regelwerk als JSON herunter. Der Abruf ändert das Regelwerk nicht; wie bei jedem Laden der Konsole kann der Speicher dabei den Löschschutz-Marker ablegen (einen Import gibt es nicht). Die Datei hat eine feste Feldliste (Schema, Standardaktion, Revision und Löschschutz-Kennzeichen sowie je Regel Kennung, Position, Aktion, ein/aus, Quelle, Ziel, Zähler und Zeitstempel, bei einer eingeschalteten Regel, die das Gateway nicht versteht, zusätzlich `unknown_effect`; bei einer Regel für einen bestimmten Client steht dessen Fingerprint, bei einer globalen Regel „*“) und stammt aus einer einzigen, in sich stimmenden Lesung. Kommentare und Aliasnamen stehen nur drin, wenn „Kommentare und Aliasnamen einschließen (Klartext)“ beim Klick gesetzt ist. Das Häkchen ist standardmäßig aus und nach jedem Export, Neuladen und Reiterwechsel wieder aus. Ungespeicherte Änderungen sind nicht in der Datei.

### Darstellung

- **Farbwelt „Blau“** ist neben „Meilleur“ wählbar, nur in der neuen Oberfläche (UI3). Die Farbwerte sind eine geprüfte Kopie aus dem Meilleur-Brand-Paket; die Classic-Ansicht bleibt unverändert.

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.17 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten. Keine automatische PROD-Konfigurationsänderung.

## Rollback auf 2.2.16

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Der Rückweg auf 2.2.16 ist geprüft: Die Downgrade-Probe von 2.2.17 auf 2.2.16 lief mit 47 Schritten ohne Fehler durch (Ergebnis PASS). Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Keine automatische Rechteerweiterung. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
