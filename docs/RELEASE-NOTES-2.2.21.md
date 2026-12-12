# Fabric Commander Gateway 2.2.21

**Version:** 2.2.21
**Freigegebener Source-Commit:** `0afb4401ac993c5daf07e692b9143dd8f41c7ba0`
**Kompatibilität:** x86_64 Debian/Ubuntu Linux-VM und Unraid; native Desktop-Clients haben eigene Releasekanäle.

## Änderungen gegenüber 2.2.20

- **Seite „Live“:** Sie zeigt die MCP-Zahlen des Gateways für 1 Stunde, 24 Stunden oder 7 Tage mit Balken und Tabelle und erneuert sie alle 5 Sekunden, solange sie sichtbar ist; schlägt eine Abfrage fehl, nennt sie den Grund und zeigt den letzten Stand mit seiner Zeit.
- **Was wäre, wenn:** Im Tab „Regeln“ zeigt es für einen gewählten Absender, Server und ein Werkzeug, was das gespeicherte Regelwerk entscheidet; das ist eine Auskunft, kein Probeaufruf, und sonst nennt es den Grund.
- **Gruppen für Regeln:** Eine Regel kann über die API statt eines einzelnen Clients oder Servers eine Gruppe nennen; die Oberfläche legt noch keine an. Solange gespeicherte Gruppendefinitionen bestehen, speichern Regel-Editor, Schnellsperre und Aliasse der Oberfläche nicht und nennen den Grund.
- **Schlüsseldatei:** Die Recovery-Plane legt für den späteren LLM-Zugang eine Schlüsseldatei an, wenn sie fehlt, und bindet sie schreibgeschützt ein; das Gateway liest sie noch nicht.
- **Schwärzung:** Audit-Protokoll und Sitzungsjournal ersetzen zusätzlich Google-Schlüssel (`AIza…`), Groq-Schlüssel (`gsk_…`) und angemeldete Geheimnisse durch `<secret-redacted>`; ein Ziel, dessen Werkzeug-Schema einen vollständigen Google-Schlüssel enthält, meldet „Tool-Katalog ungültig“.
- **Pfadsperre:** Die Datei-Werkzeuge (`local_*`) verweigern mit „protected path“ die Pfade der Schlüssel-Mounts, der Anbieter-Schlüssel und der Schlüsseldatei, unter Linux auch `/proc/self` und `/proc/<pid>`.
- **Seite „Live“ ohne Aufrufe:** Enthält die Antwort keine Aufrufe, steht der Hinweis über dem leeren Diagramm; beginnt die Zählung am Anfang des Zeitraums, verschiebt sich die Seite darunter dabei um höchstens 2 px (gemessen in Chrome bei 1024, 1400 und 1920 px).

## Hinweise

- Ein nicht angemeldeter Schlüssel ohne Kennzeichen wird von der Schwärzung nicht erkannt.
- Die Seite „Live“ ist in Chrome gemessen; andere Browser sind nicht gemessen.
- Über `start_process` bleibt `/proc/self/environ` lesbar, solange die Prozesse im selben Container und als derselbe Benutzer laufen.
- Unter macOS ist die Pfadsperre nicht gemessen und lässt sich über eine andere Schreibweise des Pfads umgehen.

## Installation und Update

Über das Update Center bewusst installieren, erst wenn 2.2.21 im mit Sigstore signierten Katalog erscheint; Kits und SHA-256-Prüfsummen sind daran gebunden; vorher Backup prüfen.

## Rollback auf 2.2.20

2.2.20 kann die gespeicherten Daten von 2.2.21 weiter lesen und benutzen (gemessen mit der Downgrade-Probe); zurück geht es über das vorgehaltene Known-Good-Image, einen eigenen Betriebsschritt, den die Probe nicht abdeckt. Für ältere Versionen ist der Rückweg nicht geprüft und nicht empfohlen. Nach einem Rückgang auf 2.2.20 sind Gruppen dort unbekannt; 2.2.20 liest und bearbeitet die daraus erzeugten Regelzeilen.
