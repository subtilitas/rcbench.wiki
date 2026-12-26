# rcbench

<sub>[English](Home) · **Deutsch**</sub>

<sub>Diese Seiten werden aus `docs/` im Repository erzeugt und bei jedem Push
auf `main` überschrieben. Bearbeite deshalb die Dateien im Repository.</sub>

rcbench ist ein Prüfstand für Motoren, ESCs (Electronic Speed Controller,
Motorregler) und Servos mit zwei Prozessoren. Das Panel, ein Waveshare
ESP32-P4 7B, übernimmt die Bedienoberfläche auf einem 1024x600-Display an
MIPI DSI (Mobile Industry Processor Interface, Display Serial Interface),
die Einstellungen, die SD-Karte (Secure Digital) und WLAN über seinen
ESP32-C6. Der RP2350-IOmcu (Input/Output-Mikrocontroller) übernimmt Messungen,
Ausgänge und alle Protokolle mit Zeitanforderungen. CAN (Controller Area
Network) mit 1Mbit/s verbindet die beiden.

Drei Wege führen weiter: [Aufbauen](#aufbauen), [Benutzen](#benutzen) und
[Entwickeln](#entwickeln). Wenn etwas nicht funktioniert:
[Probleme und Lösungen](Problems-de).

## Aufbauen

| Aufgabe | Seite |
| --- | --- |
| Die Teile eines Prüfstands auswählen und verkabeln | [Bench configurator](https://subtilitas.github.io/rcbench/) (Webseite: Teileliste, Einkaufsliste mit Herstellerseiten und Links zur Websuche, Verdrahtungszeichnung und Pin-zu-Pin-Tabelle für den gewählten Aufbau) |
| Platinen bestellen, die es bei Amazon.de gibt | [Teile bei Amazon.de](AmazonParts-de) (Affiliate-Links, Werbung) |
| Mit den Release-Assets von den Teilen bis zum Menü, ohne Messgerät | [Schnellstart](FirstRun-de#schnellstart-aus-den-release-assets) |
| Die Firmware eines Release im Browser auf die Platinen schreiben | [Web-Flasher](https://subtilitas.github.io/rcbench/flash/) (Webseite, Chrome oder Edge auf einem Desktop-Computer) |
| Beide Platinen flashen und den Prüfstand beim ersten Einschalten nachmessen | [Erster Lauf auf der Hardware](FirstRun-de) |
| Den rbmod-Carrier löten, durchmessen und zum ersten Mal einschalten | [Den Carrier aufbauen](BuildCarrier-de) |
| Pins, Stecker, Versorgung und Nacharbeit an Rev 1 der Trägerplatine nachschlagen | [Der rbmod-Carrier](Carrier-de) |
| Die beiden Platinen verkabeln und den Bus prüfen | [Den Link in Betrieb nehmen](Bringup-de) |
| Ein Funkmodul bauen, flashen und binden | [Die Sensormodule](Nodes-de) |
| Das Auswuchtmodul ohne Indexsensor bauen | [Das ADXL345-Auswuchtmodul](Nodes-adxl345-de) |
| Ein Gehäuse oder Teil drucken, das ein Nutzer konstruiert hat | [Modelle von Nutzern](https://subtilitas.github.io/rcbench/contributions/de/) (Webseite: Bilder, Änderungen, STEP- und STL-Dateien) |
| Die Einlage einer Transportbox entwerfen | [Der Inlay-Creator](Inlay-de) |
| Die Ursache dessen finden, was das Panel zeigt oder was du am Prüfstand siehst | [Probleme und Lösungen](Problems-de) |

## Benutzen

| Aufgabe | Seite |
| --- | --- |
| Nachlesen, was eine Seite des Panels zeigt und tut | [Panel-Hilfe](https://subtilitas.github.io/rcbench/help/de/index.html) (Webseite: jede Seite des Panels mit Bildern) |
| Die Ursache dessen finden, was das Panel zeigt oder was du am Prüfstand siehst | [Probleme und Lösungen](Problems-de) |
| Die Stoppmechanismen und die nötige externe Schaltung kennen | [Sicherheit](Safety-de) |
| Mit STOP stoppen und STOP lösen | [STOP als Not-Aus](Stop-de) |
| Jede Einzelheit einer Seite nachschlagen | [Bildschirme](Screens-de) |
| Ein Servo testen, seine mechanische Endlage im eingebauten Zustand messen oder zwei Servos abgleichen | [Servoverfahren](Servo-de) |
| Alle Servos eines Modells nacheinander einstellen und die Seiten vergleichen | [Modelle](Planes-de) |
| Die Einstellungen eines KST- oder Chaservo-Servos auslesen, sichern und ändern | [Servoprogrammierung für KST- und Chaservo-Servos](ServoProgrammer-de) |
| Die Einstellungen eines Hitec-Servos auslesen, sichern und ändern | [Servoprogrammierung für Hitec-Servos](HitecProgrammer-de) |
| Ein Hitec-Servo bewegen, während seine Einstellungen offen sind | [SERVO BEWEGEN in der Hitec-Programmierung](HitecMove-de) |
| Einstellungen von AM32, Bluejay, BLHeli_S und ESCape32 auslesen und schreiben | [ESC-Signalleitung](EscWire-de) |
| Die Parametertabelle eines YGE-ESC über sein Telemetriekabel auslesen und schreiben | [YGE-ESC-Programmierung](YgeProgramming-de) |
| Einen ESC über sein Gasknüppel-Menü programmieren | [Stick-Programmierung](StickProgramming-de) |
| Sehen, was bei ESCs mit BLHeli_32-Firmware unterstützt wird und was nicht | [Parameter von ESCs mit BLHeli_32-Firmware](BLHeli32-de) |
| Einen Empfänger anschließen und seine Ausgabe prüfen | [Empfängerbusse](Receivers-de) |
| Einen Propeller oder Impeller auswuchten | [Auswuchten](Balance-de) |
| Einen Winkel mit einer Bluetooth-IMU (Inertial Measurement Unit) messen | [Die Bluetooth-IMU](IMU-de) |
| Werte mit dem kabellosen Drehknopf verstellen | [Das M5Stack Dial](Dial-de) |
| Den Winkel eines Ruders messen | [Das Winkelmodul am Panel](Nodes-angle-de) |
| Die 9 Ports des Servo Moduls vom Panel aus ansteuern | [Das Servo Modul in den Bildschirmen des Prüfstands](RemoteServo-de) |
| Das Servo Modul an seinem eigenen Bildschirm bedienen | [Der Bildschirm des Servo Moduls](Nodes-servo-de) |
| Das runde Modul bedienen | [Die Bildschirme des runden Moduls](Nodes-round-de) |
| Das 1.69-Modul bauen und bedienen | [Das 1.69-Modul](Nodes-ws169-de) |
| Ein Modul an seinem eigenen Bildschirm einstellen | [Die eigenen Einstellungen der Module](Nodes-setup-de) |
| Die Status-LED eines Moduls mit dem ESP32-C6-Zero lesen | [Die Status-LED des C6-Zero-Moduls](Nodes-led-de) |
| Einen Etikettendrucker über eine Beschreibungsdatei ergänzen | [Druckerdateien für Etikettendrucker](Printers-de) |
| Eine Lauf-Datei im Browser ansehen | [Log-Viewer](https://subtilitas.github.io/rcbench/logs/) (Webseite; die Dateien bleiben im Browser) |

## Entwickeln

| Thema | Seite |
| --- | --- |
| Anforderungen und ihre Umsetzung | [Worum es geht](Manifest-de) |
| Regeln und Prüfungen für eine Änderung | [CONTRIBUTING.md](https://github.com/subtilitas/rcbench/blob/main/CONTRIBUTING.md) (englisch) |
| Toolchains, Befehle, Quellbaum, CI (Continuous Integration), Releases | [Bauen](Building-de) |
| Die Programmierschnittstelle des C-Codes | [C-API-Referenz](https://subtilitas.github.io/rcbench/api/) (Webseite, englisch) |
| Die Sprache der Oberfläche und ihre Texte | [Sprache der Oberfläche](Language-de) |
| Zeichenbudget in Cache-Line-Fills | [Performance](Performance-de) |
| WLAN und Bluetooth über den ESP32-C6, sein Image, Update und Wiederherstellung | [Der Funk über den ESP32-C6](C6-de) |
| Der gemeinsame Code der Module und des Dial, und wie ein Board dazukommt | [Der Node-Kern](Nodes-core-de) |
| DShot-Frames, Telemetrie und die Ausgangstreiber | [DShot und die Output-Treiber](DShot-de) |
| Die Profile für die ESC-Programmierung | [ESC-Programmierprofile](EscProfiles-de) |
| Spezifikation des ESC-Telemetrie- und Parameterprotokolls | [Das OpenYGE-Protokoll](OpenYGE-de) |
| CAN-Verkabelung, Verhalten bei Ausfall, das Page-Protokoll | [Der Link](Link-de) |
| Das Drahtprotokoll des Programmierports für Servos von KST und Chaservo | [Der Programmierport für Servos von KST und Chaservo](LinkKST-de) |
| Das Drahtprotokoll des Programmierports für Servos von Hitec | [Der Programmierport für Servos von Hitec](LinkHitec-de) |
| Pages zum Auslesen und Schreiben von ESC-Einstellungen über die Signalleitung | [Die Pages für ESC-Einstellungen](LinkEsc-de) |
| Pages zum Auslesen und Schreiben der Einstellungen eines YGE-ESC | [Programmierung für YGE-ESCs](LinkYge-de) |
| Pages, die den Bus eines Empfängers übertragen | [Empfängerbus an einem Programmierport](LinkRx-de) |
| Die Map der INA3221-Strommonitore und ihre Abtastfenster | [Die INA3221-Map und ihre Fenster](LinkSensors-de) |
| Die Befehlskonsole des IOmcu an seinem seriellen USB-Anschluss (Universal Serial Bus), ein Werkzeug für den Prüfstand | [Die Prüfstandskonsole](BenchConsole-de) |
| Das Logic-Analyser-Image des IOmcu und seine Aufzeichnungen | [Der Logic Analyser des Prüfstands](LogicAnalyser-de) |
| Die Lizenzen des Projekts und der Teile, die es verwendet | [Lizenzen](Licenses-de) |

Der Stand des Projekts, die offenen Punkte und die getroffenen Entscheidungen
stehen in
[STATUS.md](https://github.com/subtilitas/rcbench/blob/main/STATUS.md)
(englisch).

Hersteller-, Produkt-, Protokoll- und Firmware-Namen gehören ihren Inhabern
und dienen nur dazu, Kompatibilität zu beschreiben:
[Rechtliche Hinweise und Haftungsausschluss](https://github.com/subtilitas/rcbench/blob/main/README-de.md#rechtliche-hinweise-und-haftungsausschluss).

Jede Seite gibt es auch auf Englisch; der Umschalter steht oben auf jeder
Seite.
