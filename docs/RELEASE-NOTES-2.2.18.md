# Fabric Commander Gateway 2.2.18

**Version:** 2.2.18
**Freigegebener Source-Commit:** `591184c4b3a50194c5e1cbbbc6376373680e1abe`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.17

- **MCP-Firewall:** Kann das Regelwerk nicht gelesen werden, lehnt das Gateway ab, statt durchzulassen.
- **Probelauf der Regel-API:** Er zeigt die Verwaltungsfolge korrekt an.
- **Regel öffnen:** Auch bei „Erlaubt durch Regel #N“ öffnet ein Knopf die Regel; #N ist ihre Position im gespeicherten Regelwerk.
- **Sitzungen:** Die Aufräumrunde überspringt Sitzungen, die bei ihrer Prüfung angeheftet sind; bitte vor dem Aufräumen anheften und bei gleichzeitiger Änderung derselben Sitzung erneut anheften.
- **Intern:** Ein Speicher für Mitschnitte: interne Vorbereitung, ohne Oberfläche.

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.18 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten.

## Rollback auf 2.2.17

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Der Rückweg auf 2.2.17 ist mit der Downgrade-Probe geprüft. Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
