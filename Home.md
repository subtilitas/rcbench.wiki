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

## Using the bench

| Task | Page |
| --- | --- |
| Go from the parts to the menu with the release assets, no instrument needed | [Quick start](FirstRun#quick-start-from-the-release-assets) |
| Feature list | [What this is for](Manifest) |
| Choose the parts of a bench and wire them | [Bench configurator](https://subtilitas.github.io/rcbench/) (web page: parts list, shopping list with manufacturer pages and web search links, wiring diagram and pin-to-pin table for the selected setup) |
| Build and flash both boards | [Building](Building) |
| Wire the two boards and verify the bus | [Bringing up the link](Bringup) |
| Flash both boards and run the bench for the first time | [First run on hardware](FirstRun) |
| Operate the screens | [Screens](Screens) |
| Balance a propeller or a ducted fan | [Balancing](Balance) |
| Measure a servo's installed limit, or synchronise two servos | [Servo procedures](Servo) |
| Read, back up and change the settings of a KST or Chaservo servo | [Servo programmer for KST and Chaservo servos](ServoProgrammer) |
| Read, back up and change the settings of a Hitec servo | [Servo programmer for Hitec servos](HitecProgrammer) |
| Program an ESC through its throttle-stick menu | [Stick programming](StickProgramming) |
| Connect a receiver and inspect its output | [Receiver buses](Receivers) |
| Stop mechanisms and the external circuit they require | [Safety](Safety) |
| Stop with STOP, and reset it | [STOP as an emergency stop](Stop) |
| ESCs with BLHeli_32 firmware: what is and is not supported | [Parameters of ESCs with BLHeli_32 firmware](BLHeli32) |

## Reference

| Page | Content |
| --- | --- |
| [The rbmod carrier](Carrier) | The carrier board's pins, connectors, power and rev 1 rework |
| [The link](Link) | CAN wiring, failure behaviour, the page protocol |
| [The programming port for KST and Chaservo servos](LinkKST) | The wire protocol of the programming port for KST and Chaservo servos |
| [The programming port for Hitec servos](LinkHitec) | The wire protocol of the programming port for Hitec servos |
| [The ESC settings pages](LinkEsc) | The pages that read and write an ESC's settings over its signal wire |
| [The INA3221 map and windows](LinkSensors) | The INA3221 current monitors' map and sample windows |
| [The bench console](BenchConsole) | The IOmcu's command console on its USB serial port, a bench tool |
| [DShot and the output drivers](DShot) | DShot frames, telemetry and the output drivers |
| [The OpenYGE protocol](OpenYGE) | ESC telemetry and parameter protocol specification |
| [ESC programming profiles](EscProfiles) | The profiles for ESC programming |
| [ESC signal wire](EscWire) | Reading and writing an ESC's settings over its signal wire: AM32, Bluejay, BLHeli_S, ESCape32 |
| [YGE ESC programming](YgeProgramming) | Reading and writing a YGE ESC's parameter table over its telemetry wire |
| [Performance](Performance) | Rendering budget in cache-line fills |
| [Interface language](Language) | The interface language and its texts |

The state of the project, the open items and the settled decisions are recorded
in [STATUS.md](https://github.com/subtilitas/rcbench/blob/main/STATUS.md).

Maker, product, protocol and firmware names belong to their owners and are
used only to describe compatibility:
[Legal notice and disclaimer](https://github.com/subtilitas/rcbench/blob/main/README.md#legal-notice-and-disclaimer).

Every page has a German version; the switch is at the top of each page.
