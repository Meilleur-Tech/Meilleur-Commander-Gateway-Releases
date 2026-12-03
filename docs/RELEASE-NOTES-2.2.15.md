# Fabric Commander Gateway 2.2.15

**Version:** 2.2.15
**Freigegebener Source-Commit:** `7a9f05a5c49766409772dd43e966ddd1aa36244b`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.14

### Prozess-Werkzeuge

- **Journal:** Das Journal der `target_process_*`-Werkzeuge schreibt in einem eigenen Pool statt auf dem Event-Loop. Eine langsame Platte hält MCP-Sitzungen, Login und Health nicht mehr an. Sind alle Plätze des Journals belegt, endet ein `start` mit `process_journal_busy` vor dem Senden; die Wiederholung ist sicher. Andere Schreibstellen (Relay-Zustand, Login-Begrenzer) sind nicht geändert.
- **`list`:** Ein Handle, das aus einem anderen Chat bereinigt wurde, erscheint nicht mehr in der Liste und wird nicht mehr mitgezählt.
- **Abgebrochener `start`:** Wird ein `start` in der Warteschlange des vollen Austauschpools abgebrochen, gilt er als nie gestartet. Das Handle wird zurückgenommen, wenn die Sperre des Bestands frei ist; sonst bleibt es als `outcome_unknown` stehen, die Wiederholung ist trotzdem sicher.
- **Guard-Läufe:** Die Warteschleife der Owner-Guard-Läufe auf registrierten Linux- und macOS-Zielen endet bei `removed`, `orphaned` und `target_restarted` sofort mit `ok: false` statt nach bis zu 1800 s.

### OAuth-Speicher

- Ist der OAuth-Speicher der ausgehenden NOC- und Provider-Anmeldung gesperrt oder beschädigt, antworten die OAuth-Endpunkte der WebUI (Start, Status, Trennen und Registrierungsvorschau des Providers, Start und Widerruf der NOC-Anmeldung) mit 503 und einem Code statt mit 500 oder einer Antwort ohne Code: `store_locked` (vorübergehend, mit `Retry-After: 5`), `store_corrupt` oder `store_unreadable`. Die Statusabfrage der NOC-Anmeldung antwortet weiter mit 200, `available: false` und demselben Code. Netzwerkfehler der Anmeldung sind davon nicht betroffen.
- Das Gateway startet trotzdem; die Anmeldeart bleibt abgelehnt und fällt nie auf ein statisches Token zurück.
- Eine neue Anmeldung über das Gateway braucht nach einem gesperrten oder beschädigten Start einen Neustart (bei einem beschädigten Speicher erst, nachdem die Datei repariert oder wiederhergestellt ist). Bereits gespeicherte Anmeldungen lädt das Gateway bei einem ausgehenden Aufruf einer Registrierung mit OAuth-Anmeldung frühestens 30 s nach dem letzten Versuch neu.
- Der Guard von `upstream_manage` liest den aktuellen Provider-Zustand.

### Soul und Projekt-Policy

- Die Antwort auf Laden oder Speichern erscheint nur im Editor, zu dem sie gehört, nicht in einem inzwischen geöffneten anderen.

### Darstellung

- Neu in den Einstellungen der neuen Oberfläche: **Darstellung Hell / Dunkel / Automatisch**. Standard ist **Automatisch** (folgt der Einstellung des Geräts). Die Wahl gilt in allen zehn Ansichten und wird im Browser gespeichert.
- Status-Chips sind ruhig getönt; die Schrift der Chips hat in Hell und Dunkel mindestens 4,5:1 Kontrast. „Offline“ und „zuletzt gesehen“ erkennt man zusätzlich an der gestrichelten Kante.

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.15 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten. Keine automatische PROD-Konfigurationsänderung.

## Rollback auf 2.2.14

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Rückkehr zu 2.2.14 ist möglich; ein gespeichertes Format ändert 2.2.15 nicht.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Keine automatische Rechteerweiterung. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
