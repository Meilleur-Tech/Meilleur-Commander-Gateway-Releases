# Fabric Commander Gateway 2.2.14

**Version:** 2.2.14
**Freigegebener Source-Commit:** `e1997b1d40c03acff731e6a8d6c6eb84d0fcad70`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.13

### Sicherheit

- **Firewall (#2164):** Eine gespeicherte Regel mit einem Wert, den diese Version nicht kennt (Quellenart, Aktion oder `tool_class`, etwa nach einem Rückroll oder einer Handänderung), erlaubt nie etwas. Eine solche `allow`-Regel wurde in 2.2.10 bis 2.2.13 bei unbekannter Quellenart auf jeden Aufrufer angewendet und hätte allen Zugriff erlaubt. Als `deny` oder mit unbekannter Aktion wirkt sie ablehnend (bei unbekannter Quellenart für alle Aufrufer, bei unbekannter `tool_class` für alle Klassen der gemeinten Quelle). Die Konsole zeigt sie als „Unbekannte Regel“ („wird nicht als Erlaubnis ausgewertet“ bzw. „wirkt ablehnend“).
- **OAuth-Rücksprungadressen (#2171, Backend):** Der Eigentümer verwaltet exakte HTTPS-Rücksprungadressen ohne Neustart über `/api/settings/oauth-redirects` (nur mit Eigentümer-Sitzung und CSRF, Prüfspur ohne Token). Es gelten die Regeln von `MC_OAUTH_HTTPS_REDIRECT_URIS`; deren Liste bleibt unverändert und gesperrt.
- **Wächter (#2147, #2202):** Bestätigt beendete native Prozesse werden nicht mehr endlos abgefragt, und nach entzogenem Zielrecht fragt der Wächter nicht weiter. Eine unbestätigte Antwort der Statusabfrage (etwa `refused` bei Überlast) hebt die Sperre gegen automatische Wiederaufnahme nicht mehr auf: Der Wächter startet eine Aufgabe nicht mehr automatisch neu, solange nicht bestätigt ist, dass ihr Prozess beendet ist. Das verhindert einen möglichen Doppelstart (der Fehler bestand bereits in 2.2.13 und früher) und gilt auch für `orphaned`, für `interrupted`, solange nicht belegt ist, dass die Prozessüberwachung gestartet war, und für unbekannte Zustände.

### Neu im State (additiv)

- `oauth-redirects.json`: die vom Eigentümer verwalteten Rücksprungadressen.
- `process-handles/<scope>/t_<id>.json`: Abschlussnachweis nach einer bestätigten Bereinigung (höchstens 1024 je Bereich). `target_process_status` und `project_process_status` melden danach aus einem anderen Chat `state: removed` (`tombstone: true`) statt `unknown_process`.

### Weitere Änderungen

- MCP-Konsole: Nachfrage bei ungespeicherter Dialog-Eingabe (#2156); Ausnahmeklasse eines fehlgeschlagenen Upstream-Starts im Protokoll (#2082), diese Warnung höchstens einmal je Grund und 60 s (#2090).
- Release-Werkzeug: Der Katalog wird vor dem Signieren geprüft, Signatur zuerst und Katalog zuletzt veröffentlicht (#1988, #2188, #2192).

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.14 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten. Keine automatische PROD-Konfigurationsänderung.

## Rollback auf 2.2.13

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Rückkehr zu 2.2.13 ist möglich: Die in 2.2.14 neu angelegten Dateien (`oauth-redirects.json`, Abschlussnachweise `t_<id>.json`) werden von 2.2.13 ignoriert. **Firewall-Regeln mit unbekannten Werten vor dem Rückschritt entfernen** (2.2.10 bis 2.2.13 werten sie anders aus). Über die Liste des Eigentümers freigegebene OAuth-Rücksprungadressen lehnt 2.2.13 ab (ein dort angemeldeter Connector kann sich dann nicht mehr anmelden); sie vor dem Rückschritt in `MC_OAUTH_HTTPS_REDIRECT_URIS` eintragen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Keine automatische Rechteerweiterung. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich. Das gespeicherte Format der Firewall-Regeln ist unverändert.
