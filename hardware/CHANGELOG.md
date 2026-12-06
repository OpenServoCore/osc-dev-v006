# OSC Dev V006 - Changelog

This file lists the hardware revisions of the OSC Dev V006 (`osc-dev-v006`) board, newest first.

Rev 2A and later are commits in this repository's history. Rev A and Rev B are older than this repository and are not in its history.

## Rev 3A - 2026-11-24

**Goal:** Lower cost for JLCPCB fabrication and assembly.

**Status:** Not validated yet. The first boards are on order from JLCPCB. No board is built or powered up yet. The layout has 4 layers (front, GND, a `+3V3` plane with a `VSYS` region, and back) on JLCPCB's default stackup JLC04161H-7628, FR4 TG135. It follows JLCPCB's standard service with plugged vias. The circuit is the same as Rev. 2B, on standard parts, so JLCPCB can assemble it from its basic library plus a few extended lines. Firmware needs its own board constants for this revision, because boards built as Rev. 2A keep the old values.

### Removed

- The `VSYS` lamp (Dl1 and Rl1 on Rev. 2B). It showed nothing that the `3V3` lamp does not already show.

### Changed

- **References renumbered by sheet.** Power is 1xx, the MCU 2xx, the motor driver 3xx, sensing 4xx, the bus 5xx and the holes 6xx. The old letter names (`Rv1`, `Cp4`) put one value under several prefixes, and JLCPCB's BOM page flagged every such line. [docs/board-reference.md](../docs/board-reference.md#reference-designators) has the table from old names to new, and this section uses the new names. The overview sheet is now the last page, so KiCad's sheet numbers match the hundreds.
- **Connector values name the part**, so identical connectors group as one BOM line. The function name (LINKE, NTC, TTL and so on) moved to a `Function` field that the schematic still shows.
- **LDO** HT7533-1 (SOT-89, +/-3 %) -> SPX3819M5-L-3-3 (SOT-23-5, +/-1 %, 57 ppm/C typical, thermal shutdown). `+3V3` is the ADC reference, so every absolute volt and amp reading depends on this part. EN is tied to `VSYS`. The input range drops from 30 V to 16 V (20 V absolute max). That is still above the 11 V that the motor driver allows on `VSYS`.
- **MCU** CH32V006F8P6 (TSSOP-20) -> CH32V006F8U7 (QFN-20, 3 x 3 mm, 0.4 mm pitch). It is the same chip, in the package that the swap board uses. JLCPCB had no stock of the TSSOP part. Every QFN pin number is the TSSOP number minus 3. The exposed pad is a second `VSS`, with four open vias to the ground plane. The pin pads are 0.2 x 0.665 mm. This is the land that JLCPCB uses for this part, and it keeps the pads clear of the chip's ground pad.
- **Four ADC inputs swapped pins** so that the QFN could be routed. `VSNA` moves from `PD5` (`A5`) to `PA2` (`A0`), `VSNB` from `PD6` (`A6`) to `PA1` (`A1`), `VPOS1` from `PA1` (`A1`) to `PD5` (`A5`), and `VPOS2_NTC` from `PA2` (`A0`) to `PD6` (`A6`). Firmware has to change to match.
- **MCU area re-laid around the QFN.** C201 / C202 moved up beside the chip. The `DAT` lamp row moved down 1.76 mm, and R501 / R502 moved down 1.42 mm. JP201 moved up 0.67 mm, and the `OPA` pad moved up 0.45 mm. `VPOS1` and `VPOS2_NTC` now run a short distance on the bottom layer.
- **Motor driver** DRV8212PDSGR -> DRV8837DSGR. It has the same WSON-8 footprint, pins, nSLEEP and IN1 / IN2 logic. JLCPCB had no DRV8212P, and the swap board uses the DRV8837. The DRV8837 is rated 1.8 A with overcurrent from 1.9 A, against 4 A for the DRV8212P. Thus the 2.2 A firmware trip and the measured edge timing need a new check.
- **Bus ESD clamp** RCLAMP0521T-ES -> H3V3U10B, same DFN1006-2L footprint. 3.3 V working voltage, 0.3 pF, 20 kV contact. It clamps at 25 V at 5 A, where the old part clamped at 18 V at 4 A. It is a JLCPCB preferred part, so Economic assembly charges no loading fee for it. The five boards of the first order carry the RCLAMP0521T-ES.
- **C305** moves to another 100uF 35V 6.3 x 5.4 mm part (RVT100UF35V167RV0082) that JLCPCB stocks in volume.
- **Every thin-film resistor -> 1 % 100 ppm thick film** from the JLCPCB basic library, with the same 0603 hand-solder footprints. The shunt stays the 60 mOhm 1 % 50 ppm alloy part. Firmware measures the current zero and `VB` at boot, and identification absorbs the fixed gain error. Thus the money stays on the shunt and the regulator.
- **Gain 14.88 -> 12.** R407 / R408 6K4 -> 12K, R409 / R410 430 -> 1K, R411 / R412 1K5 -> 3K3. 722 mV/A, about 1.1 mA per LSB, range about -1.5 A to +2.9 A. With 1 % parts the zero spreads about +/-0.3 V board to board. At the old gain, that put the 2.2 A firmware trip out of reach on about one board in four. At G = 12, 999 boards of 1000 reach +2.4 A.
- **VREF divider** R405 1K6 / R406 820 -> 2K / 1K. `VREF` stays at about 1.08 V.
- **Dividers** 6K4 / 1K6 (ratio 0.20) -> 6K8 / 1K5 (ratio 0.181) on both terminals and `VSNS`. 8.4 V gives 1.52 V at the tap, and the rail is recovered as `5.53 x tap - 4.53 x VB`. The source resistance and the 100 pF filter are within 5 % of their old values.
- **`VB` bias** R403 430 -> 470, R404 stays 100. `VB` moves from 0.623 V to 0.579 V.
- The op-amp input pull-ups, the `VREF` divider and the bias now draw about 8.4 mA from `+3V3`, down from about 11 mA.
- **The other generic parts -> JLCPCB basic lines**, with the same values and footprints. The 4K7, 100, 10K, 22 and 100K resistors move to the same 0603 thick-film family as the sense chain. C102 1uF moves to an X5R part, and C406 - C408 100 pF move to another C0G part.
- **6 layers -> 4 layers.** `+3V3` was a tree on the bottom layer and is now a plane on the second inner layer. `VSYS` keeps a region of that layer along the left and bottom edges and in a strip up the right side, where its loads are. The seven nets that ran on the old inner signal layer (`VSNA`, `VSNB`, `ENCA`, `ENCB`, `DRV_EN`, `DRV_IN1`, `DRV_IN2`) run on the bottom layer.
- **Vias out of pads.** 66 vias moved next to their pad with a short stub at 0, 45 or 90 degrees, so the board needs no via fill. Only the thermal vias stay in a pad. Two are in the driver pad and go down to a 2.4 x 3 mm `PGND` patch on the back. Four are in the MCU pad. JLCPCB cannot plug a via inside a pad, so these six stay open.
- **Parts turned to make room for those vias.** C401 / C402 and C408 turn 180 degrees, and the `VPOS1`, `VPOS2_NTC` and `VSNS` tracks around them are re-laid. The `OPA_N` link under R412 moves down 0.85 mm.
- **LEDs -> JLCPCB basic parts.** `3V3` (D101) goes from green to yellow and `DAT` (D201) from blue to green, both in 0805 (KT-0805Y, KT-0805G). The basic library has no blue LED. `STA` (D202) is the basic red 0603 (KT-0603R).
- **Lamp resistors re-picked** for about 2.5 mcd each, which is the level of the Rev. 2B blue lamp. R101 20K -> 5K1, R201 1K -> 27K, R202 stays 10K. The bus now sinks about 30 uA through the `DAT` lamp, down from 0.7 mA.
- **`VSYS` vias sit in pours.** The 0.8 mm vias at the driver caps, C305, D102 and D103 line up in rows inside a small front `VSYS` pour beside each pad, with no stub tracks. The regulator input is one pour too, over C101, C102 and the VIN and EN pins.
- **LDO turned 180 degrees**, so VIN and EN face C101 / C102 and the output faces the `+3V3` pour and C103. C104 sits directly under the BYP pin.
- **Rows and columns of passives aligned.** 44 parts moved by up to 50 um onto shared lines, and their tracks moved with them.
- **Pin headers are soldered by hand.** J201, J301, J401, J402, J403, J501 and JP401 are out of the assembly BOM and the placement file. JLCPCB fits the SMD parts and the three JST connectors.
- **Design rules follow the standard JLCPCB service.** Via hole 0.3 mm minimum, via 0.45 mm minimum, plated through-hole ring 0.15 mm minimum, and a warning for any via hole closer than 0.35 mm to an SMD pad.
- **Probe pad rows swapped.** `VA` / `VB` are now in the top row beside `VP1` / `VP2`, and `IN1` / `IN2` are in the bottom row beside `GND`. In that order the driver inputs and the divider taps do not cross on the bottom layer, and each net runs through the via beside its probe pad.

### Added

- `C104`, 10 nF on the regulator's BYP pin for lower output noise.
- Two 1.152 mm tooling holes (`H605`, `H606`) for JLCPCB assembly, both over the `VSYS` region.

## Rev 2B - 2026-11-18

**Status:** Schematic and layout done. The boards were fabricated but not assembled. The sense chain is the one that Rev. 2A board #1 and the reworked bench boards already run, now in copper. The board silk reads `Dev V006 Rev. 2B`.

### Removed

- Every DNP experiment footprint. These are the comp caps `Cc1` - `Cc4`, the input cap `Ci1`, the output cap `Co1`, the kelvin filter `Ck1` and the VREF shift `Rd3`. Board #1 measured its lowest current floor with the comp caps out, and 0 - 47 pF across the op-amp inputs made no difference.
- `Rk1` / `Rk2` 0R kelvin swap points. The taps run directly from the net ties to Rg1 / Rg2.
- `Rh2` 0R and the `+3V3_DRV` net. The DRV8212P VCC and Ch1 connect directly to `+3V3`.

### Added

- **Op-amp input pull-ups** `Ri1` / `Ri2`, 1K5 0.5 % 25 ppm thin film from `+3V3` to `OPA_P` and `OPA_N`. They lift the input common mode from about 0.06 V to about 0.75 V, off the ramp of the op-amp's offset curve near GND. The Rev. 2A bodges were 1 % thick film. Each 1 % of mismatch against Rg moves the current zero about 0.11 V, so these parts match the Rg family.

### Changed

- **VREF 0.52 V -> 1.09 V.** Rd2 300 -> 820, one part where board #1 stacked two 1K6. The range is about -1.2 A to +2.2 A at the measured 0.915 V/A.
- **Bus ESD clamp** PESD5V0L1BA (SOD-323, 75 pF) -> RCLAMP0521T-ES (DFN1006-2L, 0.35 pF). Thus 32 nodes add about 11 pF to the wire, where the old clamp added about 2400 pF.
- `Rx1` 33 -> 22 Ohm, for faster `DATA` edges at 3 Mbps.
- `Rx2` 10K DNP -> 100K fitted. It is a weak idle keeper, so `DATA` never floats with no host attached. The real pull-up stays at the host end.
- LED resistors picked so that the four lamps look about as bright as each other. Rl1 20K -> 68K (`VSYS`, still visible on LinkE 5 V), Rl2 10K -> 20K, Rl3 4K7 -> 1K (the blue `DAT` lamp was too faint), Rl4 4K7 -> 10K.
- The 19 via-in-pad vias at 0.5 mm drill -> 0.4 mm drill, 0.8 mm size. JLCPCB left every 0.5 mm via on the Rev. 2A boards unfilled.
- GND via added at the VREF divider, and Dx1's ground path made shorter.
- The silk and the title blocks take the revision from the `${REV}` project variable.

## Rev 2A - 2026-08-02

**Status:** Built and brought up. Board #1 runs an MG90 on 2S through calibration, identification and closed-loop verify. The encoder inputs, Qwiic and `POS2` are not exercised yet. Value changes that need no routing change stay Rev. 2A. The board silk reads `Dev V006 Rev. 2A`.

### Removed

- 74LVC2G241 UART bus buffer and its RX jumper. `DATA` connects directly to the MCU through a 33 Ohm series resistor (`Rx1`). Firmware does all of the direction turnaround and RX timing.
- USB-C and screw-terminal power inputs. The battery (JST-PH) and LinkE 5 V inputs remain, still OR'd through SS54 diodes.
- PWM servo header.
- Edge test-point hook rails. Nine 1.0 mm probe pads replace them, most of them in two rows next to the sense network. The pads are ground, op-amp output, both PWM inputs, the three divider taps and the two position channels.
- Second UART. Telemetry goes on the `DATA` wire as bounded CRC'd bursts, so there is no telemetry pin, no LinkE TX / RX wiring and no TEL lamp.
- Ferrite bead on the driver logic rail. The DRV8212P VCC (`+3V3_DRV`) now connects to the MCU's `+3V3` through Rh2. Rh2 is a fitted 0R that keeps the bead as a swap option.
- OPA to CMP2 hardware stall detection. V006 has no comparator units, so the protection is in layers instead. The layers are driver OCP / TSD, a kernel I2t limit that drops `DRV_EN` and latches a user-clearable stall fault, IWDG, and the `DRV_EN` pulldown that turns off the bridge on any reset.

### Added

- **Qwiic connector** (I2C, 4K7 pull-ups, 100 Ohm series) for an encoder module, magnetic or quadrature breakout.
- **`VB` bias node** for the motor terminal dividers, so both terminals stay readable while the bridge coasts.
- **Motor encoder flex landing.** J11 is a row of six bare 1.0 mm pads (`GND` / `+3V3` / `ENCA` / `ENCB` / `VNTC_EXT` / `GND`) for the tier-3 IR encoder flex, soldered tin-and-iron. It is in parallel with the J6 encoder pins, and it adds the on-can thermistor into the JP2 external leg.
- **Second analog position channel.** J5 is 1x04 (`+3V3` / `GND` / `POS1` / `POS2`) for a dual-output transducer. `POS2` shares ADC `A0` (`PA2`) with the NTC through JP2, behind the same 4K7 / 100nF filter as `POS1`. Jump JP2 for the NTC, and leave it open for the second channel.
- **DNP experiment footprints** around the current sense block. These are a comp-cap stack (`Cc3`/`Cc4`), a kelvin filter (`Ck1`), an output cap (`Co1`), a VREF shift (`Rd3`) and a bus pull-up (`Rx2`), plus fitted 0R kelvin series swap points (`Rk1`/`Rk2`).
- ESD clamp (PESD5V0L1BA) on the bus `DATA` line, ahead of the series resistor.
- **Function-family reference designators.** Passives carry a letter for the net they serve in place of a flat number, so `Rv1` and `Cv1` belong to the same divider. [docs/board-reference.md](../docs/board-reference.md#reference-designators) maps them to the Rev. 3A names.
- QR code on the back silk, with a link to the board README.

### Changed

- **Current sense reworked for accuracy.** A 60 mOhm kelvin-connected shunt (`Rs1`) with net-tie midpoint taps is the only tie between `PGND` and `GND`. The on-chip op-amp runs in bare mode behind an external four-resistor difference network. The gain is G = 14.88 (6K4/430), for 893 mV/A. The bias is VREF = 0.52 V, so both current directions are visible. The precision money goes to the shunt and the Rf / Rg quad. The error of every part after them is offset, and boot calibration removes it.
- **Motor terminal sense is now differential and readable in coast.** Both terminals have 6K4/1K6 dividers, ratio 0.20. Their bottoms and filter caps return to the 0.623 V `VB` node instead of GND. Neither the coast diode phase nor a 2S rail clips, so `vA - vB` is real back-EMF and the rail is recovered as `5 x tap - 4 x VB`. `VB` is read at boot with the driver parked. With the bridge Hi-Z, both taps sit at `VB` itself.
- **`VSNS` moved to its own pin.** `VSYS` is sensed directly through a 6K4/1K6 divider with a 100 pF cap into `A2` (`PC4`). It is no longer inferred from a driven terminal. The divider has ratio 0.20 and uses the same reels as the terminal dividers. Thus the two chains track each other, and rail minus terminal gives the bridge drop.
- Bridge decoupling returns to `GND`, not `PGND`, so the chopped motor loop has to cross the shunt and cannot bypass it.
- The WCH-LinkE header is 1x03 (5 V / GND / SWDIO) instead of 2x03.
- The encoder input (J6) is ADC-only by design. `PD2`/`PD3` do not carry TIM2 CH1/CH2, so digital encoders go on Qwiic instead. J6 is for an ADC-sampled IR quadrature encoder.
- 4 layers -> 6 layers, 50 x 40 mm, JLCPCB JLC06161H-3313 stackup, ENIG, via-in-pad. The motor path runs on the top layer with no vias to a through-hole motor connector.
- The `SB1` bootstrap solder bridge became `JP1`. The one-time `RST_MODE=11` first-boot procedure is the same. The op-amp `+` input now shares the pin.
- All connectors renumbered. The LED set is now VSYS / 3V3 / DAT / STA.

## Rev B - 2026-04-28

**Status:** Validated. An in-rev patch added the `SB1` bootstrap solder bridge for the shared `nRST` / `OPN2` pin. The version label did not change, and the published files include the patch.

### Fixed (from Rev A)

- VDD / VCC rail label swap.
- Top-row test-point labels.
- Encoder connector labels.
- Battery connector polarity (JST PH 2P).
- TX_EN / UART buffer conflict. A jumper for RX <-> buffer was added, so the UART works without a firmware workaround.

### Added

- **Hardware-based stall detection / overcurrent protection.** Internal OPA -> CMP2 path, with no extra parts.
- **External NTC connector** with an onboard / external selection jumper.
- **Traditional PWM servo header** (driven from IN1) for servo identification and measurement.
- **VSNS net.** VSYS is measured directly, not derived from VSNA / VSNB.
- **WCH-LinkE connector** with a 5 V pin, gated by an SS54 for safety. The 5 V pin replaces the unused RST pin.
- **`SB1` bootstrap solder bridge** (in-rev patch). `nRST` and `OPN2` share a pin. The bridge breaks the path during `nRST -> GPIO` option-byte programming, then closes for normal current-sense operation. See [First boot](../docs/board-reference.md#first-boot).

### Changed

- **MCU pin remap:**
  - `ENCA` / `ENCB` selectable between TIM2 and ADC.
  - `ISNS+` / `ISNS-` moved to OPP0 / OPN2 to feed the differential OPA.
  - `STAT` LED moved to a TIM1 channel.
  - `nRST` removed. The USER option byte is programmed at provisioning, which frees the pin for OPA / GPIO use.
- Reset button and its RC debounce network removed, because `nRST` is gone.
- Board renamed `servo-dev-board-ch32v006` -> `osc-dev-v006` to match the product naming convention.

## Rev A - 2026-03-01

**Status:** Built and validated. **Deprecated. Do not fab.** Rev B replaces it.

The first CH32V006-based dev board. PCBWay sponsored the fab. The board was brought up and validated end to end. Its known issues and pin-mapping limits then led to the Rev B respin.

### Known issues (fixed in Rev B)

- VDD / VCC rail label swap.
- TX_EN pull-up conflict on the half-duplex UART buffer.
- Top-row test-point labels.
- Encoder connector labels.
- Battery connector (JST PH 2P) polarity reversed.
