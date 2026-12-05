# OSC Dev V006

[![CI](https://github.com/OpenServoCore/osc-dev-v006/actions/workflows/ci.yml/badge.svg)](https://github.com/OpenServoCore/osc-dev-v006/actions/workflows/ci.yml)
[![Hardware license: CERN-OHL-P-2.0](https://img.shields.io/badge/hardware-CERN--OHL--P--2.0-blue)](LICENSE-HARDWARE)
[![Firmware license: MIT OR Apache-2.0](https://img.shields.io/badge/firmware-MIT%20OR%20Apache--2.0-blue)](#license)

OSC Dev V006 is a KiCad development board built around the CH32V006 RISC-V microcontroller. It was built for [OpenServoCore](https://github.com/OpenServoCore), an open smart-servo project.

Firmware for a smart servo has to be brought up and measured against a real motor, potentiometer and bus. This board connects to the motor and the potentiometer of a gutted hobby servo (SG90, MG90 and similar). It has an H-bridge to drive the motor. It senses the bidirectional motor current, both motor terminal voltages, the supply voltage, two position channels and a temperature input. All of this is on one 50 x 40 mm board. The board talks on the same three-wire bus as a servo. This repository holds the board's KiCad project. The `firmware/` folder holds the servo image and its bootloader ([firmware/README.md](firmware/README.md)). [hardware/CHANGELOG.md](hardware/CHANGELOG.md) gives the state of each revision.

![Front](hardware/docs/front.webp)

KiCad render of Rev. 2A. The board in this repository is Rev. 3A.

## Highlights

- CH32V006 (RISC-V, 48 MHz, 62 KB flash, 8 KB RAM) and a DRV8837 H-bridge, 1.8 A peak.
- Low-side current sense on the MCU's own op-amp, in both directions, at about 1.1 mA per count.
- Both motor terminals stay readable while the bridge coasts, so back-EMF can be measured.
- One three-wire half-duplex bus (`GND` / `V+` / `DATA`) for commands and telemetry.
- Runs on a 1S-2S LiPo or on the programmer's 5 V. JLCPCB assembles it for about $12 a board in a batch of five.

## Getting started

1. Open `hardware/osc-dev-v006.kicad_pro` in KiCad 10.
2. Order the board from JLCPCB with these options: 4 layers, 1.6 mm, the default stackup (JLC04161H-7628), HASL or ENIG, and Economic assembly on the top side. Do not select OSP. OSP forces the Standard assembly, which costs far more. JLCPCB fits the SMD parts and the three JST connectors. The 2.54 mm pin headers are soldered by hand. [docs/fabrication.md](docs/fabrication.md) has the full quote and the checks for the first board.
3. Connect the servo's motor to J301 and its potentiometer to J401 (`+3V3` / `GND` / `POS1`, wiper on `POS1`).
4. Connect a WCH-LinkE to J201 (`VPROG` / `GND` / `SWDIO`). The WCH-LinkE alone powers the board.
5. Do the first boot. The op-amp input shares the MCU's reset pin, so the solder jumper JP201 ships open.
   1. Check that JP201 is open.
   2. Flash the bootloader and the servo image, as [Firmware](#firmware) describes.
   3. Run `wlink unprotect` over the WCH-LinkE. It rewrites the USER option byte from `0xF7` to `0xFF`. This sets `RST_MODE=11` and makes `PD7` a GPIO.
   4. Close JP201 with a small solder blob. Current sense works from this step on.

   If JP201 is closed before the option bytes are set, the chip stays in reset. To recover the chip, open the jumper again.

## Firmware

The `firmware/` folder holds two images for the CH32V006. The servo image is built on [osc-servo-ch32](https://github.com/OpenServoCore/osc-servo-ch32). The [tinyboot](https://github.com/OpenServoCore/tinyboot) bootloader runs from the chip's system flash. The build needs nightly Rust with `rust-src` and the `llvm-tools` component (`rustup component add llvm-tools`). `firmware/rust-toolchain.toml` selects nightly Rust with `rust-src`.

The firmware is configured for the Rev. 2B board (`hw_rev = 2` in `firmware/board.toml`). Rev. 3A moves pins, and its board configuration follows when a Rev. 3A board runs.

Build both images from the repository root. The script prints the folder it writes the images to, `~/.cache/osc-build/out/<rev>/` by default:

```sh
scripts/build-image.sh HEAD
```

On a new board, write both images over the WCH-LinkE on J201 from that folder with [wlink](https://github.com/ch32-rs/wlink). The bootloader goes into system flash:

```sh
wlink flash --address 0x1FFF0000 osc-dev-v006-boot.bin
wlink flash --address 0x08000000 osc-dev-v006-app.bin
```

`wlink flash osc-dev-v006-app.elf` also writes the app, from its ELF and with no address.

After that, a new app image can also be installed over the bus, as [firmware/README.md](firmware/README.md) describes.

## Using the board

**Power.** The battery input J101 takes only a 1S-2S LiPo (3.0-8.4 V). The DRV8837 limits the motor rail to 11 V, so 3S is not supported. The battery and the WCH-LinkE's 5 V are OR'd into `VSYS` through two SS54 diodes, so either one or both can be connected. The 3.3 V regulator is small (SOT-23-5, 191 C/W), so the loads on the 3V3 pins have to stay light.

**The bus.** J501 (pin header) and J502 / J503 (JST-PH 3P) carry the same `GND` / `V+` / `DATA` nets, in the order `G` / `V` / `D`. `DATA` is a single-wire half-duplex UART on `PC0`. It has a 22 Ohm series resistor and an ESD clamp, and no buffer. The bus pull-up is at the host end, for example on the [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32) USB adapter. The protocol is osc-native. The [osc-protocol specification](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md) describes it. `V+` is `VSYS` with no protection, so every board on the chain gets the full input voltage of the upstream board.

**Position and temperature.** J401 takes the servo's potentiometer or an analog magnetic encoder on `POS1`. It also takes a dual-output (sin / cos) transducer on `POS1` and `POS2`. `POS2` shares its ADC pin with the temperature input, so the jumper JP401 selects one of them. `NTC`-`IN` selects the onboard thermistor, `EX`-`NTC` selects an external one on J403, and an open JP401 selects `POS2`. A digital encoder goes on the Qwiic connector J202. J402 and J404 take an ADC-sampled IR quadrature encoder, as pins or as a flex landing.

**Current sense.** The shunt is 60 mOhm and the amplifier gain is 12. The range is about -1.5 A to +2.9 A. The resistor network uses 1 % parts, so the zero-current output differs by up to about +/-0.3 V from board to board. Firmware has to measure it at boot and track it. The hardware protection is the DRV8837's own overcurrent trip (1.9 A to 3.5 A) and thermal shutdown. The CH32V006 has no comparator, so any further limit is the firmware's job.

## Further reading

- [docs/board-reference.md](docs/board-reference.md) - MCU pinout, connectors, jumpers, LEDs, probe pads, power and grounding, reference designators and the full first boot.
- [docs/sense-chain.md](docs/sense-chain.md) - the design of the current, terminal, supply, position and temperature sensing.
- [docs/measured-rev-2a.md](docs/measured-rev-2a.md) - PWM and ADC timing and sense-chain figures measured on a Rev. 2A board.
- [docs/fabrication.md](docs/fabrication.md) - the JLCPCB order, surface finish, cost and first-board checks.
- [hardware/CHANGELOG.md](hardware/CHANGELOG.md) - the board revisions and what changed in each.
- [firmware/README.md](firmware/README.md) - the firmware build, flashing and the measurement images.
- [docs/v006-feature-budget.md](docs/v006-feature-budget.md) - what each firmware feature costs in flash, RAM, stack and CPU on this board.
- [firmware/CHANGELOG.md](firmware/CHANGELOG.md) - the firmware releases.
- [osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006) - the swap board that puts the same circuit inside an SG90 case.
- [osc-protocol](https://github.com/OpenServoCore/osc-protocol) - the bus protocol.
- [osc-host-ch32](https://github.com/OpenServoCore/osc-host-ch32) - the USB adapter for the bus.

## Contributing

The board is edited in KiCad 10. Parts that are not in the KiCad standard libraries go into the board library.

### Adding a part

The KiCad project is `hardware/osc-dev-v006.kicad_pro`. The parts that are not in the KiCad standard libraries are in the board library under `hardware/lib/`. Symbols are in `osc-dev-v006.kicad_sym`, footprints in `osc-dev-v006.pretty/` and 3D models in `osc-dev-v006.3dshapes/`. The project's `sym-lib-table` and `fp-lib-table` load the library under the nickname `osc-dev-v006`.

To import a part from LCSC with [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py), run this in `hardware/`:

```bash
easyeda2kicad --full --lcsc_id <LCSC_ID> --output lib/osc-dev-v006 --overwrite --project-relative
```

Then check the new part:

- The symbol's `Footprint` property reads `osc-dev-v006:<FOOTPRINT_NAME>`.
- The footprint's 3D model path reads `${KIPRJMOD}/lib/osc-dev-v006.3dshapes/<MODEL_NAME>.wrl`. If easyeda2kicad wrote another form, correct it by hand.
- The symbol has an `LCSC` property with the part number. easyeda2kicad writes this property as `LCSC Part`, so rename it.
- Every pin has a type. Supply and ground pins are power_in, signal pins are input or output, and connector pins are passive. No pin is `unspecified`.
- The 3D model shows correctly in the KiCad 3D viewer.

### Firmware

CI runs these checks in `firmware/` on every pull request. It also builds the `bench`, `bench-window`, `experiment` and `margin` app images.

```sh
cargo fmt --all -- --check
cargo clippy --workspace -- -D warnings
cargo check --workspace
cargo build --release -p osc-dev-v006-app
cargo build --release -p osc-dev-v006-boot
```

## License

The hardware design files in `hardware/` (schematics, layout and the board library) are licensed under [CERN-OHL-P v2.0](LICENSE-HARDWARE).

The firmware in `firmware/` and the scripts in `scripts/` are licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT) at your option.
