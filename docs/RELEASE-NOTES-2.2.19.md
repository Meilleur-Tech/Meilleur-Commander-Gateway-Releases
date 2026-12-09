# Fabric Commander Gateway 2.2.19

**Version:** 2.2.19
**Freigegebener Source-Commit:** `afd98e668543dc2ea03be148d9dfac23fd33270f`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.18

- **Warum?:** An einem Werkzeugaufruf in der MCP-Konsole zeigt „Warum?“, wenn möglich, welche Regeln das Gateway nach dem heutigen Regelwerk prüft und welche entscheidet.
- **HEAD-Anfragen:** Das Gateway lehnt HEAD-Anfragen an Anmelde-Rückrufen ab.
- **Weniger Ruckeln:** Das Gateway soll unter Last weniger ruckeln und seltener „Gateway nicht bestätigt“ melden; die Wirkung im Einsatz ist noch nicht gemessen.
- **Intern:** Eine gemeinsame Lese-Schicht für das Regelwerk und Korrekturen an zwei Tests: ohne Oberfläche.

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.19 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten.

## Rollback auf 2.2.18

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Der Rückweg auf 2.2.18 ist mit der Downgrade-Probe geprüft. Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
