# OSC Dev V006 board reference

This file describes Rev. 3A. It covers the MCU pinout, the connectors, the jumpers, the lamps, the probe pads, the power and grounding layout, the reference designators and the first-boot procedure. [sense-chain.md](sense-chain.md) describes the sense chain.

## MCU pinout

The MCU is a CH32V006F8U7 (RISC-V, 48 MHz, 62 KB flash, 8 KB RAM), QFN-20, 3 x 3 mm. Every pin is used, including the reset pin. The "Function used" column gives what the board uses the pin for.

Rev. 3A swaps four ADC inputs relative to Rev. 2B, so that the QFN can be routed. The terminal taps `VSNA` / `VSNB` are on `A0` / `A1`, and the position channels `VPOS1` / `VPOS2_NTC` are on `A5` / `A6`. Firmware written for Rev. 2B reads these two pairs the other way round.

|Pin|Port|Net|Function used|
|---|---|---|---|
|1|`PD7`|`RST`|`nRST` from the factory. After the option byte flip it becomes the op-amp `+` input (`OPP1`) through JP201. See [First boot](#first-boot).|
|2|`PA1`|`VSNB`|ADC `A1`, motor terminal B sense.|
|3|`PA2`|`VSNA`|ADC `A0`, motor terminal A sense.|
|4|-|`GND`|`VSS`.|
|5|`PD0`|`OPA_N`|Op-amp `-` input (`OPN1`), difference network summing node.|
|6|-|`+3V3`|`VDD`.|
|7|`PC0`|`DATA`|USART1 TX (remap 3), half-duplex (HDSEL) servo bus. Also TIM2 CH1 (remap 4) as the input of the bus break wake.|
|8|`PC1`|`SDA`|I2C1 SDA, Qwiic (J202).|
|9|`PC2`|`SCL`|I2C1 SCL, Qwiic (J202).|
|10|`PC3`|`DRV_EN`|GPIO to the DRV8837 nSLEEP. A 10K pulldown (R301) keeps the driver asleep at reset.|
|11|`PC4`|`VSNS`|ADC `A2`, `VSYS` supply divider.|
|12|`PC5`|`DRV_IN2`|TIM1 CH2 (remap 8), H-bridge PWM.|
|13|`PC6`|`DRV_IN1`|TIM1 CH3 (remap 8), H-bridge PWM.|
|14|`PC7`|`STAT`|STAT LED, active low, driven as a plain GPIO. The only lamp that firmware drives.|
|15|`PD1`|`SWDIO`|1-wire debug, 100 Ohm series (R207) to J201.|
|16|`PD2`|`ENCB`|Encoder B. ADC `A3`, analog quadrature sampling.|
|17|`PD3`|`ENCA`|Encoder A. ADC `A4`, analog quadrature sampling.|
|18|`PD4`|`OPA_OUT`|Op-amp output (`OPO0`). The same pin is ADC `A7`, which samples it.|
|19|`PD5`|`VPOS1`|ADC `A5`, position channel 1. Pot wiper or the first transducer output (RC-filtered).|
|20|`PD6`|`VPOS2_NTC`|ADC `A6`, position channel 2 for a dual-transducer sensor, or the NTC divider when JP401 is jumped.|
|21|-|`GND`|Exposed pad, a second `VSS`. Four open vias tie it to the ground plane.|

TIM1 runs center-aligned PWM on IN1/IN2 at 20 kHz. Its update event triggers the ADC scans at the counter crest and trough (see [PWM and ADC timing](measured-rev-2a.md#pwm-and-adc-timing)). Remap 8 puts TIM1 CH4 on `PC7`. However, the CH4 output stays off and STAT is a GPIO. The CH4 compare starts the ADC's injected group.

## Connectors

All 2.54 mm pin headers are vertical through-hole.

### Battery - J101

JST-PH 2P horizontal. **1S-2S LiPo only (3.0-8.4 V).** The DRV8837 limits the safe motor rail to 11 V, so 3S is not supported. This input is OR'd into `VSYS` through an SS54 (D102), so it can be connected at the same time as LinkE power.

### WCH-LinkE - J201

1x03 pin header (2.54 mm) for the WCH-LinkE programmer / debugger.

|Pin|Net|Notes|
|---|---|---|
|1|`VPROG`|LinkE 5 V rail, OR'd into `VSYS` through an SS54 (D103).|
|2|`GND`||
|3|`SWDIO`|1-wire debug, through a 100 Ohm series resistor (R207).|

Telemetry goes on the servo bus, so the LinkE's TX / RX are not connected to anything.

The LinkE alone powers the board. That is enough for sessions that only flash and debug firmware.

### Qwiic - J202

SH 1.0 mm 4P (GND / +3V3 / SDA / SCL), standard [Qwiic](https://www.sparkfun.com/qwiic) pinout. 4K7 pull-ups (R203 / R204) are on the MCU side. 100 Ohm series resistors (R205 / R206) are between the MCU and the connector.

J202 is meant for an encoder module, which is an I2C magnetic encoder (MT6701 / AS5600 breakout) or a quadrature encoder adapter. It is not meant for generic sensors. The board has no hardware quadrature counting (see J402), so an encoder on Qwiic is the stand-in for it. I2C1 is polled.

### Motor - J301

1x02 pin header. It carries `MOT_A` / `MOT_B` directly from the DRV8837 outputs. It is through-hole, so the high-current path has no vias.

### Position - J401

1x04 pin header, `+3V3` / `GND` / `POS1` / `POS2`. It takes:

- The gutted servo's potentiometer on `POS1`. The excitation comes from `+3V3` and the wiper goes into `POS1`. The excitation and the ADC reference use the same rail, so the reading is ratiometric and supply drift cancels out.
- An analog-output magnetic encoder (for example, an MT6701 in ratiometric analog mode) in place of the pot, on the same first three pins.
- A dual-output transducer (sin / cos style) on `POS1` and `POS2`. `POS2` shares its ADC pin with the NTC, so JP401 stays open in this mode. The board then has no onboard temperature reading, because the pin reads the second channel. Both channels have identical 4K7 / 100nF filters (R401 / C401 and R402 / C402), so the pair stays phase-matched.

With a pot or a single-output encoder, `POS2` stays unconnected and JP401 is jumped for the NTC. A digital magnetic encoder goes on Qwiic (I2C) instead.

### Encoder - J402

2x02 pin header. One row has `+3V3` / `GND`. The other row has `ENCA` / `ENCB`, which go into ADC channels `A4` / `A3`. The silk labels the two phases `QA` / `QB`.

J402 is an expansion connector for an ADC-sampled custom IR quadrature encoder, in the style of [ServoProject](https://github.com/adamb314/ServoProject). The analog A/B phases are oversampled and interpolated for sub-count resolution. Hardware quadrature counting is not possible here, because `PD2` / `PD3` do not carry TIM2 CH1/CH2. A digital encoder goes on Qwiic instead.

### Motor encoder flex - J404

J404 is six bare pads at 1.0 mm pitch for the motor-shaft encoder flex. The flex is attached tin-and-iron. The flex fingers are pre-tinned, laid on the pads and pressed with an iron. Hot glue over the pad row then takes the strain. The landing footprint `Flex_Landing_1x06_P1.0mm` is in the board library (`hardware/lib/osc-dev-v006.pretty`). The matching footprint for the flex is `Flex_Fingers_1x06_P1.0mm`, in the [open-servo-core shared library](https://github.com/OpenServoCore/open-servo-core/tree/main/hardware/shared.pretty). The swap board ([osc-sg90-v006](https://github.com/OpenServoCore/osc-sg90-v006)) has the same landing, so the attach can be tried on the dev board first. Pin 1 is at the bracket mark.

|Pin|Net|Notes|
|---|---|---|
|1|`GND`|Outer ground, guards the pair.|
|2|`+3V3`|Emitter and phototransistor supply.|
|3|`ENCA`|IR sensor A, ADC `A4`. Same net as J402. Silk `QA`.|
|4|`ENCB`|IR sensor B, ADC `A3`. Same net as J402. Silk `QB`.|
|5|`VNTC_EXT`|Thermistor on the motor can, into the external leg of JP401. The divider resistor is on the flex. Silk `NTC`.|
|6|`GND`|Outer ground.|

J402 and J404 are the same encoder input in two shapes. J402 has pins for a wired breakout or the bench coupon. J404 is the landing for the flex. Populate only one of them.

### External NTC - J403

1x03 pin header, `VNTC_EXT` / `+3V3` / `GND`, for an external NTC thermistor or temperature sensor. Select it with JP401. The `+3V3` pin lets the external part have its own pull-up or supply. A bare thermistor divides against a resistor at the connector. A sensor with a driven output takes its supply from the rail. R413 10K is only for the internal TH401 leg, so nothing on the board loads the external node. If a 10K from the J403 `+3V3` pin to `VNTC_EXT` divides against it, a bare 10K / 3950 thermistor on J403 uses the same conversion as the onboard 10K / 3950 part under its 10K pull-up.

### Servo TTL bus - J501 / J502 / J503

OpenServoCore talks over a single-wire half-duplex UART. This is the same electrical layer as a TTL servo bus. The bus has only three wires (`GND` / `V+` / `DATA`), which is the same pin count as a hobby servo cable. The wire protocol on top is **osc-native**. It is OpenServoCore's own break-framed protocol, made for MCUs that cost less than $0.20 ([spec](https://github.com/OpenServoCore/osc-protocol/blob/main/docs/specification.md)).

Three connectors share the same nets:

- **J501** - 1x03 pin header for breadboard / daisy-chain wiring.
- **J502, J503** - JST-PH 3P vertical for cables.

The pin order is `G` / `V` / `D` with `V` in the center. Thus a reversed bench header only swaps `DATA` and `GND`, never power.

`DATA` connects directly to `PC0`. There is no buffer and no TX_EN, so direction turnaround and RX timing are the firmware's job. Telemetry goes on the same wire as bounded CRC'd bursts, so the board has no second UART.

The powered board puts `VSYS` onto `V+` to power downstream boards over the same cable. On the `DATA` line the order is connector, then ESD clamp (D501, H3V3U10B, 0.3 pF), then the 22 Ohm series resistor (R501), then the pin. R501 is 22 Ohm and not the usual 100 Ohm. `DATA` is the one line where edge speed matters at 3 Mbps over a whole chain, and the clamp does the protection work.

R502 is a 100K idle keeper to `+3V3`, so `DATA` never floats with no host on the wire. It is too weak to be the bus pull-up. The bus pull-up is at the host end.

**`V+` is `VSYS` directly, with no protection.** Anything daisy-chained to the bus must tolerate the full input voltage of the upstream board (up to 8.4 V at 2S full charge).

## Jumpers

### Bootstrap - JP201 (solder jumper)

JP201 connects the op-amp `+` input network (`OPA_P`) to the shared `nRST` / `OPP1` pin (`PD7`). It is open on new boards. The last step of [first boot](#first-boot) closes it. Current sense does not work until JP201 is closed.

### NTC source select - JP401

1x03 pin header, silk `EX` / `NTC` / `IN`. The center pin is the common signal, routed to ADC `A6` through R402 / C402. Jump it to either side, or leave it open:

- `NTC` to `IN` uses the onboard R413 / TH401 divider.
- `EX` to `NTC` uses the external thermistor on J403.
- With JP401 open, the pin is position channel 2 (`POS2` on J401) and there is no temperature reading.

## LEDs

All three LEDs are dim on purpose. Each resistor is picked for about 2.5 mcd, which is the level of the Rev. 2B blue `DAT` lamp at 1K. The 2.5 mcd figure is a datasheet estimate, with mcd per mA scaled down to these small currents. It is not a measurement.

|LED|Ref|Color|Meaning|
|---|---|---|---|
|`3V3`|D101|yellow|Logic rail up. R101 5K1, about 0.3 mA.|
|`DAT`|D201|green|Servo bus activity (active low). Passive lamp on the `DATA` line, with no firmware involved. R201 27K, about 30 uA while the bus is low. That current flows into the node that pulls the bus low.|
|`STA`|D202|red|Status lamp on `PC7`, active low, driven by firmware. R202 10K, about 0.15 mA.|

## Test points and probing

The board has nine 1.0 mm probe pads, labeled on the silk. Seven are in two rows between the position header and the sense network. `OPA` is beside the MCU on the op-amp output, and `VS` is beside the LinkE header. The pads take a scope tip or a pogo pin. A clip does not hold on them, so a wire loop soldered to the pad is the way to capture hands-free.

|Silk|Ref|Net|What it is|
|---|---|---|---|
|`GND`|TP401|`GND`|Ground for the two-row group.|
|`OPA`|TP402|`OPA_OUT`|Op-amp output, ADC `A7`. Inline on the trace into `PD4`.|
|`IN1`|TP301|`DRV_IN1`|H-bridge PWM input 1 (`PC6`, TIM1 CH3).|
|`IN2`|TP302|`DRV_IN2`|H-bridge PWM input 2 (`PC5`, TIM1 CH2).|
|`VA`|TP403|`VSNA`|`MOT_A` divider tap, ADC `A0`. On the trace into `PA2`.|
|`VB`|TP404|`VSNB`|`MOT_B` divider tap, ADC `A1`. On the trace into `PA1`. Not the bias node `VB`, which is probed at C404.|
|`VS`|TP405|`VSNS`|`VSYS` divider tap, ADC `A2`.|
|`VP1`|TP406|`VPOS1`|Position channel 1 after its RC filter, ADC `A5`.|
|`VP2`|TP407|`VPOS2_NTC`|Position channel 2 or the NTC divider after its RC filter, ADC `A6`. Follows JP401.|

`OPA` is in the signal path, so the pad adds no stub to that net. `VA`, `VB`, `IN1` and `IN2` are 1 mm beside a via that their trace runs through. The other pads are short spurs off filtered or driven nodes. `VREF` has no pad. Probe it at `C405`. The kelvin pair `ISNS+` / `ISNS-` has no pad on purpose. The four M2 mounting holes (2.2 mm) are tied to `GND` for an alligator clip.

## Power and grounding

The battery (`VBAT`) and the LinkE 5 V (`VPROG`) are OR'd into `VSYS` through D102 / D103. The SS54s drop about 0.25 V at rest. A host adds that drop back to `VSYS` to get the pack voltage. The diodes also stop regenerated current from flowing back into either supply. `VSYS` is the raw motor rail and also supplies the LDO. `+3V3` supplies the logic and the DRV8837 VCC.

The LDO is an SPX3819M5-L-3-3 (U101, SOT-23-5). It has a +/-1 % output, a 2.5-16 V input (20 V absolute max), a current limit and thermal shutdown. `+3V3` is also the ADC reference. EN is tied to `VSYS`, and C104 (10 nF) is on the BYP pin. At 191 C/W, a 30 mA load at 8.4 V is about 155 mW and a 30 C rise. Thus the add-ons on the 3V3 pins have to stay light, and a probe slip on a 3V3 header is a risk.

The bridge decoupling (C301 100nF on the driver's VCC pin, C302 100nF plus C303 / C304 10uF plus C305 100uF on `VSYS`) returns to `GND`, not `PGND`, on purpose. At PWM timescales the motor current loops from the cap to the bridge, to the motor, to `PGND` and back to the cap. If those caps connected to the `PGND` side, the loop would close without crossing the shunt. The ADC would then see only the average draw and not the real chopped current.

`PGND` is a small island on the top layer. It holds the driver's GND pins and thermal pad, R301, NT401 and the `PGND` side of the shunt. No other part connects to `PGND`.

On this layout, heat limits the DRV8837's continuous current to about 1.4 A at room temperature. That figure was calculated for a ground plane 0.1 mm under the top layer. The default stackup puts the plane 0.2 mm down. Thus 1.4 A is the upper end until the driver temperature is measured. The exposed pad is on the small `PGND` island, and it sends most of its heat through the prepreg into the ground plane. Two vias in the pad take some of the heat down to a 2.4 x 3 mm `PGND` patch on the back, directly under the driver.

The board is 50 x 40 mm, 4-layer 1.6 mm FR4 TG135 on JLCPCB's default stackup (JLC04161H-7628). The inner layers are a `GND` plane and a `+3V3` plane. The `+3V3` layer has a `VSYS` region along the left and bottom edges and in a strip up the right side.

## Reference designators

References are numbered by schematic sheet, the same way KiCad's annotator does it with "sheet number x 100". Power is 1xx, the MCU 2xx, the motor driver 3xx, sensing 4xx and the bus 5xx. The holes on the overview sheet are 6xx, and H605 / H606 are the tooling holes.

Rev. 2A and 2B boards and the measurement notebooks use the older names, where a letter named the job of a part. For example, `Rv1` and `Cv1` were part of the same divider. This table maps the old names to the new ones, in the same order.

|Family|Rev. 2 names|Rev. 3A names|
|---|---|---|
|OPA feedback|Rf1, Rf2|R407, R408|
|OPA gain|Rg1, Rg2|R409, R410|
|OPA input pull-ups|Ri1, Ri2|R411, R412|
|VREF divider|Rd1, Rd2, Cd1|R405, R406, C405|
|Shunt and its net ties|Rs1, NT1, NT2|R414, NT401, NT402|
|Terminal and supply dividers|Rv1 - Rv6, Cv1 - Cv3|R415 - R420, C406 - C408|
|VB bias|Rb1, Rb2, Cb1, Cb2|R403, R404, C403, C404|
|NTC|Rn1, TH1, JP2|R413, TH401, JP401|
|Angle sensor (pot)|Ra1, Ra2, Ca1, Ca2|R401, R402, C401, C402|
|Power input and LDO|U1, Cp1 - Cp4, Dp1, Dp2|U101, C101 - C104, D102, D103|
|Lamps (LEDs and their resistors)|Dl2 - Dl4, Rl2 - Rl4|D101, D201, D202, R101, R201, R202|
|MCU, its supply and debug|U2, Cu1, Cu2, Ru1, JP1|U201, C201, C202, R207, JP201|
|Qwiic I2C|Rq1 - Rq4|R203 - R206|
|H-bridge|U3, Ch1 - Ch5, Rh1|U301, C301 - C305, R301|
|One-wire bus|Rx1, Rx2, Dx1|R501, R502, D501|
|Connectors|J1 - J11|J101, J201, J202, J301, J401, J402, J403, J501, J502, J503, J404|
|Test points|TP1 - TP9|TP401, TP402, TP301, TP302, TP403, TP404, TP405, TP406, TP407|
|Mounting holes|H1 - H4|H601 - H604|

## Programming

A WCH-LinkE on J201 programs the board with [wlink](https://github.com/ch32-rs/wlink). The LinkE uses the CH32V006's 1-wire protocol on `SWDIO`.

### First boot

The MCU's `nRST` and the op-amp `+` input share pin `PD7`. New chips come from the factory with `RST_MODE=10`, so the pin is the reset input. The sense network holds the pin at about 0.8 V. If the network were connected, that voltage would keep the MCU in reset. JP201 breaks the connection until the option byte is flipped:

1. Check that JP201 is open (no solder bridges the pads).
2. Flash the board ([firmware/README.md](../firmware/README.md#flashing)).
3. Run `wlink unprotect`. It rewrites the USER option byte from `0xF7` to `0xFF`. This sets `RST_MODE=11` and makes `PD7` a GPIO.
4. Close JP201 with a small solder blob.

Do not close JP201 before step 3 is done. On an unprovisioned chip the op-amp network holds the pin low, and the chip stays in reset. Opening the jumper again recovers it.

After these steps, the board runs as designed and current sense works.
