# Drawings

The Murderbot Service Core plate: the service processor beside the host PC it is meant to live in, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see [`docs/architecture.md`](../architecture.md), [`docs/software.md`](../software.md), and [`docs/power-design.md`](../power-design.md).

![Plate: a tower PC at the left; configuration sheets, a gear, and a conveyor belt down the middle in solid lines; and, in dashed lines, a switch box, a speaker, a lamp strip, a dial, a capture board, a controller board, and a fused power lead](plate.svg)

A decorative plate. It is not a patent or a patent application.

Solid lines are what exists today: the host PC, and the hardware-independent software under `services/` that the tests exercise. Dashed lines are planned: no board has been bought or wired (`hardware/bom.csv` marks every row "not purchased"), so every hardware part, and every path that needs one, is dashed. Because nothing is built and no mechanical layout is designed, the plate draws the system as an apparatus, not an exploded view. It is not to scale, and it is not a wiring diagram: see `docs/wiring.md` before connecting anything.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The host PC that the service processor is to be fitted inside |
| 12 | The configuration sheets: hardware, profiles, and logging, read as YAML (`configs/examples/`, `services/src/murderbot_core/config.py`) |
| 14 | The ATX interface: optoisolated power and reset switching that fails open, and the host-state signal back to the state machine. Planned; today only its interface and a mock exist (`services/src/murderbot_core/hardware/`) |
| 16 | The host state machine, started by the core service (`services/src/murderbot_core/state_machine.py`, `core_service.py`) |
| 18 | Startup audio: an I²S amplifier and speaker. Planned; today only its interface and a mock exist (`services/src/murderbot_core/audio/`) |
| 20 | The event bus, the only way the services talk to each other (`services/src/murderbot_core/events.py`) |
| 22 | Addressable RGB: a level shifter and LED strip, with a brightness cap. Planned; today only its interface and a mock exist (`services/src/murderbot_core/rgb/`) |
| 24 | The HDMI-to-CSI capture bridge that carries the host's picture to PiKVM. Planned |
| 26 | The Raspberry Pi 4 that is to run PiKVM and these services. Planned |
| 28 | Host telemetry. Planned; today only its interface and a mock exist (`services/src/murderbot_core/telemetry/`) |
| 30 | The standby power feed from the host's supply, protected and fused. Planned, with its ratings still to be measured (`docs/power-design.md`) |

Left off the plate: PiKVM itself (third-party software on the board at 26), the USB link to the host, the separate host-on power branch for audio and RGB, the systemd units, and everything in later roadmap phases.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, renamed, or built (dashed becomes solid), edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```

## Drawing set

None yet. The constitution asks for a dimensioned drawing set once a repository holds CAD for a physical component. This repository holds no CAD: `cad/` is a placeholder, and the speaker enclosure and mounting brackets it plans are not designed. Add the set here when they are.
