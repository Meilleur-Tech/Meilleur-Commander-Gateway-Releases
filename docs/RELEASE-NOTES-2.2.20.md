# Fabric Commander Gateway 2.2.20

**Version:** 2.2.20
**Freigegebener Source-Commit:** `de29523a24cd151072cfeeb02409ccd5c8686583`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Signatur: ab 2.2.20 nur Sigstore

- Der Katalog dieses Updates wird mit Sigstore signiert, ohne RSA-Signatur: neben `latest.json` liegt das Bundle `latest.json.sigstore.json` statt `latest.json.sig`.
- Ein Gateway nimmt ihn an, wenn sein Kit den Sigstore-Prüfer mitbringt (ab 2.2.16 mit cosign und TrustedRoot im Kit) und dieser auf dem Host startet.
- Ein Gateway ohne startfähigen Prüfer (Kit bis 2.2.15, oder ohne cosign und TrustedRoot) bekommt kein Update und meldet im Update-Center „Katalog nicht erreichbar oder Signatur ungültig“. Der Weg ist zuerst ein Kit ab 2.2.16.
- Hat ein Gateway einmal einen Sigstore-Katalog angenommen, nimmt es danach nur noch Sigstore-Kataloge an.

## Änderungen gegenüber 2.2.19

- **Ablauf:** Im Tab „Verkehr“ zeigt „Ablauf“ die letzten Aufrufe als Schritte zwischen Client, Gateway und Zielsystem, soweit das Protokoll sie gespeichert hat; ist das Protokoll nicht lesbar, nennt die Ansicht den Grund.
- **Zählung:** In der Ansicht „Ablauf“ zählt „Zählung“ auf Knopfdruck die Protokollzeilen der letzten 24 Stunden oder 7 Tage nach Client, Server und Werkzeug, soweit das Protokoll sie noch hält; schlägt die Abfrage fehl, nennt der Abschnitt den Grund.
- **Schnellsperre:** In „Verkehr“ › „Einzeln“ legt „Sperren …“ an einer Zeile nach einer Vorschau eine Ablehnen-Regel nach einem von drei Mustern an, wenn sie mindestens einen beobachteten Aufruf neu ablehnt; sonst bietet die Vorschau keine Sperre an und nennt den Grund (etwa „Bereits abgelehnt durch Regel #N“).
- **Werkzeug-Karte:** Im Tab „Objekte“ zeigt „Werkzeug“ den gespeicherten Stand eines Werkzeugs, soweit die Übersicht lesbar ist; auf Klick fragt die Karte den Server nach Beschreibung und Schema und nennt sonst den Grund (etwa „meldet dieses Werkzeug nicht“).
- **Regelnummer:** Die Nummer in „Regel #“ öffnet die Regel und nennt sie in einem Satz, sofern es sie im Regelwerk noch gibt; sonst steht dort Text mit dem Grund (etwa „Regel entfernt“).
- **Behoben:** Eine beschädigte Versionsangabe im Speicher der MCP-Firewall ergibt in Protokoll und Zählung den Fehler 503 statt 500. Eine installierte Gateway-Installation nimmt den RSA-Prüfschlüssel aus ihrem eigenen Verzeichnis; eine Umgebungsvariable lenkt ihn nicht mehr um.

## Installation und Update

Beide binary-only-Kits werden über den mit Sigstore signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.20 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten.

## Rollback auf 2.2.19

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. 2.2.19 kann die gespeicherten Daten von 2.2.20 weiter lesen und benutzen (gemessen mit der Downgrade-Probe); zurück geht es über das vorgehaltene Known-Good-Image, einen eigenen Betriebsschritt, den die Probe nicht abdeckt. Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Katalogsignatur (Sigstore), Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
