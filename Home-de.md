# rcbench

<sub>[English](Home) · **Deutsch**</sub>

<sub>Diese Seiten werden aus `docs/` im Repository erzeugt und bei jedem Push
auf `main` überschrieben — bearbeite die Dateien, nicht das Wiki.</sub>

Ein **Motor-, ESC- und Servoprüfstand** in zwei Hälften: ein
ESP32-S3-Touchpanel, das entscheidet, zeichnet und speichert, und ein
RP2350-Koprozessor, der misst, treibt und alles bedient, was eine Deadline
hat.

## Hier anfangen

| Wenn du … willst | Lies |
| --- | --- |
| wissen, was der Prüfstand heute kann und was jedem Punkt noch fehlt | [Worum es geht](Manifest-de) |
| beide Platinen bauen und flashen | [Bauen](Building-de) |
| die beiden Platinen verkabeln und die Leitung beweisen | [Den Link in Betrieb nehmen](Bringup-de) |
| die Bildschirme bedienen | [Bildschirme](Screens-de) |
| einen Propeller oder Impeller auswuchten | [Auswuchten](Balance-de) |
| die echte Endlage eines Servos finden oder zwei Servos abstimmen | [Servoverfahren](Servo-de) |
| einen Empfänger anschließen und sehen, was er wirklich sendet | [Empfängerbusse](Receivers-de) |
| verstehen, wie der Prüfstand anhält und was dafür zu verdrahten ist | [Sicherheit](Safety-de) |
| einen BLHeli_32-Regler programmieren | [BLHeli_32-Parameter](BLHeli32-de) — erkennen und ansteuern ja, Parameter nein |

## Referenz

Für die Arbeit an der Firmware statt am Prüfstand:

| | |
| --- | --- |
| [Der Link](Link-de) | Der CAN-Link zwischen den Platinen: zuerst die Verkabelung, dann das Protokoll |
| [Das OpenYGE-Protokoll](OpenYGE-de) | ESC-Telemetrie und Parameter, von der Leitung aufwärts spezifiziert |
| [Performance](Performance-de) | Warum Zeichencode in Cache-Line-Fills budgetiert wird |

Diese Seiten erklären, wie man benutzt und anschließt, was es gibt. [STATUS.md](https://github.com/subtilitas/rcbench/blob/main/STATUS.md) im
Repository ist das laufende Protokoll — Designentscheidungen, ihre Gründe und
die offenen Fragen stehen dort.

Jede Seite gibt es auch auf Englisch — der Umschalter steht oben auf jeder.
