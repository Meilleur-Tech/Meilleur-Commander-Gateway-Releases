# Fabric Commander Gateway 2.2.16

**Version:** 2.2.16
**Freigegebener Source-Commit:** `d13f2a05c71eeffed2830e8744f08d6d3733e16e`
**Plattformen:** x86_64 Debian/Ubuntu Linux-VM und Unraid.

## Änderungen gegenüber 2.2.15

### MCP-Konsole

- **Verkehr:** Live und Protokoll sind ein Tab mit dem Schalter „Einzeln“ / „Zusammengefasst“. Einzeln zeigt die letzten 100 Aufrufe, neueste zuerst, mit Datum und Uhrzeit.
- **Filtern:** Zeitraum von/bis; Anzahl der Zeilen (20, 50, 100; 500 nur angehalten); eine Sitzung als Filter, auf allen Seiten.
- **Anhalten und Fortsetzen:** Wer im angehaltenen Zustand einen Filter ändert, bleibt angehalten; die Leiste zählt neue Aufrufe („3 neue“, „etwa 3 neue“, „1000+ neue“) und sagt sie an. Ein Fehler beim Anhalten bleibt sichtbar, bis der nächste Klick ihn löscht.
- **Sortieren** in Clients, Verbindungsdetail und Karte, mit Ansage.
- **Prüfstatus:** Ein „nicht registrierter Server“ wird erklärt, der Status sagt, was geprüft wurde; Ziele behalten beim Neuaufbau Fokus und Aufklappzustand.
- **Ausgeschaltete Regeln** tragen die Marke „aus“ und einen Balken statt blasser Schrift.
- **NOC-Status:** Ein gesperrter oder nicht lesbarer OAuth-Speicher zeigt nicht mehr fälschlich „nicht verbunden“; die gewählten Berechtigungen bleiben. „Bereits gewährt“ erscheint nur bei bestätigter Anmeldung.

### Gateway und Protokoll

- **Aufbewahrung:** bis zu 14 000 erlaubte Aufrufe und 6 000 Ablehnungen, höchstens 30 Tage; vorher 2 000 und 1 000.
- **Je Aufruf** zusätzlich Dauer, Antwortgröße und ein fester Fehlercode, ohne Inhalt. Das Protokoll liefert Seiten mit stabilen Cursorn, Zeitraumfilter, Volltext und „ist nicht“ (nur Schnittstelle, kein Feld in der Konsole).
- **Geänderte Upstream-Werkzeuge:** Ändert eines sein Schema, wird nur dieses gesperrt („gehalten“) und im Katalog genannt; die übrigen der Verbindung bleiben nutzbar, jeder Aufruf prüft das Schema weiter. Ein nach einer Synchronisierung dauerhaft gehaltenes Werkzeug bleibt gesperrt, fehlt aber in der Liste der gehaltenen.
- **Prozess-Wächter:** Altersgrenze, gespeicherte Eskalation (Zustand, API, Prüfspur), Backoff. Die Pakete werden mit dem Katalogprüfer gebaut, wenn der Release-Lauf ihn mitgibt (fehlende oder nicht passende Prüferdateien brechen den Bau ab); Unraid sortiert die Rückweg-Container nach der Zeit des Anhaltens.

### Darstellung

- Das Meilleur-Zeichen ersetzt „MC“; die Titelleiste sagt einmal „Fabric Commander“ (auch Login und Classic-Ansicht). Überarbeitet: Abstände, Kontrast der Navigations-Unterzeile, Reflow der Classic-Ansicht, Server-Tab im Theme, Rand der Kontrollkästchen und Radios (3:1).

### Hinweise

- Die Seitengröße im Verkehr-Tab ist 100 statt 200; Blättern folgt in einem späteren Release. Nicht enthalten: Einstufung „lesend/schreibend“ je Upstream-Werkzeug.
- **Bekanntes Verhalten:** Wird eine Verbindung genau während der Werkzeugübernahme nach einem Login deaktiviert, kann sie wieder aktiv werden. Bitte nach dem Login kurz prüfen.

## Installation und Update

Beide binary-only-Kits werden über den RSA-SHA256-signierten Gateway-Katalog und die gebundenen SHA-256-Prüfsummen angeboten. Über das Gateway Update Center bewusst installieren, erst wenn 2.2.16 im geprüften Katalog erscheint; vorher Backup prüfen, das bekannte gesunde Vorgänger-Image behalten. Keine automatische PROD-Konfigurationsänderung.

## Rollback auf 2.2.15

Die Recovery Plane stellt bei fehlgeschlagenem Update den bekannten gesunden Vorgänger wieder her. Der Rückweg auf 2.2.15 ist geprüft: Beim nächsten Aufräumen gehen alle Protokolleinträge über 2 000 erlaubte Aufrufe bzw. 1 000 Ablehnungen hinaus verloren: bei vollem Protokoll 17 000 Einträge. Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen.

## Kompatibilität und Sicherheit

Native Desktop-Clients haben separate Releasekanäle. Keine automatische Rechteerweiterung. Katalogsignatur, Quellidentität, Paketprüfsummen und Recovery-Checks bleiben verbindlich.
