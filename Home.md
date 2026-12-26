# rcbench

<sub>**English** · [Deutsch](Home-de)</sub>

<sub>These pages are generated from `docs/` in the repository and overwritten
on every push to `main`. Edit the files, not the wiki.</sub>

rcbench is a motor, ESC (electronic speed controller) and servo test bench
with two processors. The Waveshare ESP32-P4 7B panel handles the user
interface on a 1024x600 MIPI DSI (Mobile Industry Processor Interface,
Display Serial Interface) display, settings, the SD (Secure Digital) card
and Wi-Fi through its ESP32-C6. The RP2350 IOmcu (input/output
microcontroller) handles measurements, outputs and every protocol with
timing requirements. CAN (Controller Area Network) at 1Mbit/s connects the
two.

Three doors lead on: [Build](#build), [Use](#use) and [Develop](#develop). If
something does not work: [Problems and solutions](Problems).

## Build

| Task | Page |
| --- | --- |
| Choose and wire the bench components | [Bench configurator](https://subtilitas.github.io/rcbench/) (web page: parts list, shopping list with manufacturer pages and web search links, wiring diagram and pin-to-pin table for the selected setup) |
| Order boards that have a listing on Amazon.de | [Parts on Amazon.de](AmazonParts) (affiliate links, advertising) |
| Set up the bench from release files without an instrument | [Quick start](FirstRun#quick-start-from-the-release-assets) |
| Write the firmware of a release to the boards in the browser | [Web flasher](https://subtilitas.github.io/rcbench/flash/) (web page, Chrome or Edge on a desktop computer) |
| Flash both boards and measure the bench at its first power-up | [First run on hardware](FirstRun) |
| Solder the rbmod carrier, measure it and power it for the first time | [Build the carrier](BuildCarrier) |
| Look up the carrier board's pins, connectors, power and rev 1 rework | [The rbmod carrier](Carrier) |
| Wire the two boards and verify the bus | [Bringing up the link](Bringup) |
| Build, flash and bind a wireless node | [The sensor nodes](Nodes) |
| Build the balance node without an index sensor | [The ADXL345 balance node](Nodes-adxl345) |
| Print a case or a part that a user designed | [Models from users](https://subtilitas.github.io/rcbench/contributions/) (web page: pictures, changes, STEP and STL files) |
| Design the inlay of a transport box | [The inlay creator](Inlay) |
| Find the cause of what the panel shows or of what you see on the bench | [Problems and solutions](Problems) |

## Use

| Task | Page |
| --- | --- |
| Learn what a screen shows and does | [Panel help](https://subtilitas.github.io/rcbench/help/) (web page: every screen of the panel with pictures) |
| Find the cause of what the panel shows or of what you see on the bench | [Problems and solutions](Problems) |
| Know the stop mechanisms and the external circuit they require | [Safety](Safety) |
| Use STOP and clear the latched stop | [STOP as an emergency stop](Stop) |
| Look up every detail of a screen | [Screens](Screens) |
| Test a servo, measure its installed limit, or synchronise two servos | [Servo procedures](Servo) |
| Set every servo of a plane, one after the other, and see left against right | [Planes](Planes) |
| Read, back up and change the settings of a KST or Chaservo servo | [Servo programmer for KST and Chaservo servos](ServoProgrammer) |
| Read, back up and change the settings of a Hitec servo | [Servo programmer for Hitec servos](HitecProgrammer) |
| Move a Hitec servo while its settings are open | [MOVE SERVO on the Hitec programmer](HitecMove) |
| Read and write the settings of AM32, Bluejay, BLHeli_S and ESCape32 | [ESC signal wire](EscWire) |
| Read and write a YGE ESC's parameter table over its telemetry wire | [YGE ESC programming](YgeProgramming) |
| Program an ESC through its throttle-stick menu | [Stick programming](StickProgramming) |
| See what is and is not supported on ESCs with BLHeli_32 firmware | [Parameters of ESCs with BLHeli_32 firmware](BLHeli32) |
| Connect a receiver and inspect its output | [Receiver buses](Receivers) |
| Balance a propeller or a ducted fan | [Balancing](Balance) |
| Measure an angle with a Bluetooth IMU (inertial measurement unit) | [The Bluetooth IMU](IMU) |
| Turn values with the wireless knob | [The M5Stack Dial](Dial) |
| Measure a control surface's angle | [The angle node on the panel](Nodes-angle) |
| Drive the 9 ports of the servo node from the panel | [The servo node in the bench's screens](RemoteServo) |
| Operate the servo node at its own screen | [The servo node's screen](Nodes-servo) |
| Operate the round node | [The round node's screens](Nodes-round) |
| Build and operate the 1.69 node | [The 1.69 node](Nodes-ws169) |
| Set up a node at its own screen | [The nodes' own settings](Nodes-setup) |
| Read the status LED of a node on the ESP32-C6-Zero | [The C6-Zero node's status LED](Nodes-led) |
| Add a label printer with a description file | [Label printer files](Printers) |
| Look at a run file in the browser | [Log viewer](https://subtilitas.github.io/rcbench/logs/) (web page; the files stay in the browser) |

## Develop

| Topic | Page |
| --- | --- |
| Requirements and how each is met | [What this is for](Manifest) |
| Rules and checks for a change | [CONTRIBUTING.md](https://github.com/subtilitas/rcbench/blob/main/CONTRIBUTING.md) |
| Toolchains, commands, source tree, CI (continuous integration), releases | [Building](Building) |
| The programming interface of the C code | [C API reference](https://subtilitas.github.io/rcbench/api/) (web page) |
| The interface language and its texts | [Interface language](Language) |
| Rendering budget in cache-line fills | [Performance](Performance) |
| Wi-Fi and Bluetooth through the ESP32-C6, its image, update and recovery | [The ESP32-C6 radio](C6) |
| The code the nodes and the Dial share, and how to add a board | [The node core](Nodes-core) |
| DShot frames, telemetry and the output drivers | [DShot and the output drivers](DShot) |
| The profiles for ESC programming | [ESC programming profiles](EscProfiles) |
| ESC telemetry and parameter protocol specification | [The OpenYGE protocol](OpenYGE) |
| CAN wiring, failure behaviour, the page protocol | [The link](Link) |
| The wire protocol of the programming port for KST and Chaservo servos | [The programming port for KST and Chaservo servos](LinkKST) |
| The wire protocol of the programming port for Hitec servos | [The programming port for Hitec servos](LinkHitec) |
| The pages that read and write an ESC's settings over its signal wire | [The ESC settings pages](LinkEsc) |
| The pages that read and write the settings of a YGE ESC | [Programming for YGE ESCs](LinkYge) |
| The pages that carry a receiver's bus | [Receiver bus on a programming port](LinkRx) |
| The INA3221 current monitors' map and sample windows | [The INA3221 map and windows](LinkSensors) |
| The IOmcu's command console on its USB serial port, a bench tool | [The bench console](BenchConsole) |
| The IOmcu's logic analyser image and its captures | [The bench logic analyser](LogicAnalyser) |
| The licences of the project and of the parts it uses | [Licences](Licenses) |

The state of the project, the open items and the settled decisions are recorded
in [STATUS.md](https://github.com/subtilitas/rcbench/blob/main/STATUS.md).

Maker, product, protocol and firmware names belong to their owners and are
used only to describe compatibility:
[Legal notice and disclaimer](https://github.com/subtilitas/rcbench/blob/main/README.md#legal-notice-and-disclaimer).

Every page has a German version; the switch is at the top of each page.
