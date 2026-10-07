# rcbench

<sub>[English](Home) · **Deutsch**</sub>

<sub>Diese Seiten werden aus `docs/` im Repository erzeugt und bei jedem Push
auf `main` überschrieben. Die Dateien bearbeiten, nicht das Wiki.</sub>

rcbench ist ein Prüfstand für Motoren, ESCs (Electronic Speed Controller,
Motorregler) und Servos, aufgebaut aus zwei Prozessoren: einem
ESP32-S3-Touchpanel (Bedienoberfläche, Einstellungen, SD-Karte) und einem
RP2350-Koprozessor (Messung, Ausgänge und jedes Protokoll mit
Zeitanforderungen). Beide sind über CAN (Controller Area Network) mit
1 Mbit/s verbunden.

## Den Prüfstand benutzen

| Aufgabe | Seite |
| --- | --- |
| Funktionsliste und Stand jeder Funktion | [Worum es geht](Manifest-de) |
| Die Teile des Beta-Prüfstands kaufen, verkabeln und flashen | [Bauanleitung, PDF](https://github.com/subtilitas/rcbench/releases/latest/download/rcbench-build-guide-de.pdf) (4 Seiten, an jedem Release) |
| Beide Platinen bauen und flashen | [Bauen](Building-de) |
| Die beiden Platinen verkabeln und den Bus prüfen | [Den Link in Betrieb nehmen](Bringup-de) |
| Die Bildschirme bedienen | [Bildschirme](Screens-de) |
| Einen Propeller oder Impeller auswuchten | [Auswuchten](Balance-de) |
| Die eingebaute Endlage eines Servos messen oder zwei Servos abgleichen | [Servoverfahren](Servo-de) |
| Einen ESC über sein Gasknüppel-Menü programmieren | [Stick-Programmierung](StickProgramming-de) |
| Einen Empfänger anschließen und seine Ausgabe prüfen | [Empfängerbusse](Receivers-de) |
| Stoppmechanismen und die externe Schaltung, die sie brauchen | [Sicherheit](Safety-de) |
| BLHeli_32-ESCs: was unterstützt wird und was nicht | [BLHeli_32-Parameter](BLHeli32-de) |

## Referenz

| Seite | Inhalt |
| --- | --- |
| [Der Link](Link-de) | CAN-Verkabelung, Verhalten bei Ausfall, das Page-Protokoll |
| [Das OpenYGE-Protokoll](OpenYGE-de) | Spezifikation des ESC-Telemetrie- und Parameterprotokolls |
| [Performance](Performance-de) | Zeichenbudget in Cache-Line-Fills |

Der Stand des Projekts, die offenen Punkte und die getroffenen Entscheidungen
stehen in
[STATUS.md](https://github.com/subtilitas/rcbench/blob/main/STATUS.md)
(englisch).

Jede Seite gibt es auch auf Englisch; der Umschalter steht oben auf jeder
Seite.
