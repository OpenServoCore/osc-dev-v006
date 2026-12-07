# OSC Dev V006 sense chain

This file describes the Rev. 3A design of the current sense, the motor terminal and supply sense, the position inputs and the temperature input. [measured-rev-2a.md](measured-rev-2a.md) gives the figures measured on an earlier revision.

## Current sense

Motor return current flows through R414 (60 mOhm, 1 %, 50 ppm, 1206) between `PGND` and `GND`. R414 is the only tie between the two grounds, so all of the motor return current has to go through it. Net-tie kelvin taps (NT401 on the `PGND` pad, NT402 on the `GND` pad) feed the MCU's on-chip op-amp. The op-amp runs in bare mode behind an external four-resistor difference network. The scheme of a ground-return shunt read through the MCU's on-chip op-amp comes from pat92fr's [Smarter Micro Servo (SMS) Mod](https://hackaday.io/project/176678-smarter-micro-servo-sms-mod) ([source](https://github.com/pat92fr/SMSMod)).

- **Gain.** R407 / R408 12K over R409 / R410 1K gives G = 12. With the 60 mOhm shunt and the source resistance of the `VREF` divider, the scale is 722 mV/A at the ADC, about 1.1 mA per LSB.
- **Input common mode.** R411 / R412 (3K3) pull `OPA_P` and `OPA_N` up from `+3V3` to about 0.79 V. Without them the inputs sit at about 0.06 V. WCH AN24000 gives a flat offset only from 0.6 V to VDD - 0.6 V. Each 1 % of mismatch between a pull-up and its gain resistor moves the current zero about 0.09 V. The parts are 1 %, so the zero spreads about +/-0.3 V board to board, and firmware has to measure it at boot.
- **Bias.** The amplifier references `VREF` = 1.08 V (R405 2K from `+3V3` over R406 1K, decoupled by C405), so negative current from regen or reversal is visible too. The usable range is about -1.5 A to +2.9 A nominal. The amplifier's output ceiling near VDD - 0.16 V sets the top. With every resistor at 1 %, 999 boards of 1000 still reach +2.4 A, which is above a 2.2 A firmware trip. On Rev. 2A board #1 the rest output is about 0.15 V under `VREF`. This is the op-amp's input offset times its noise gain, and it is inside the part's spec. The offset drifts with board temperature (see [measured-rev-2a.md](measured-rev-2a.md#current-sense)). Thus firmware has to measure the rest at boot and keep tracking it whenever the shunt carries no current. The shunt carries no current with torque off, in a brake or coast, and in the brake half of a slow-decay drive.
- **No compensation or input caps.** Board #1 measured its lowest current floor with the 22 pF comp caps out, and 0 - 47 pF across the inputs made no difference, so there are no footprints for them. If a layout ever rings, the fix is 22 pF across R408, with a matching one across R407.

The kelvin taps run directly from NT401 / NT402 into R409 / R410.

The precision money goes to the shunt (1 %, 50 ppm) and the regulator (1 %, because it is the ADC reference). The feedback and gain quad (R407, R408, R409, R410), the pull-up pair (R411 / R412) and the dividers are 1 % 100 ppm thick film from the JLCPCB basic library. Their mismatch gives a fixed zero error and a fixed gain error on each board. Firmware measures the zero at boot and tracks it, and motor identification absorbs the gain error. What is left is drift with temperature. Numbers typed in absolute amps or volts also carry about 1.6 % from the network and the shunt.

The board is still for swapping parts and measuring, so the populated values are a starting point. However, it has no DNP footprints. Every experiment from Rev. 2A is settled, and a different value goes on the same pads as the fitted part.

The shunt has no alternate footprint. Other values (22 to 150 mOhm, all 1206) go on R414's own pads, so the kelvin taps never move. A second shunt in parallel would split the current by pad and trace resistance and break the symmetric entry, so there is no pad for one.

### Protection

The DRV8837's own OCP / TSD is the first protection layer. OCP trips somewhere between 1.9 A and 3.5 A. That range is inside what the sense chain reads, and OCP can trip below a 2.2 A firmware trip. An MG90 stalls at about 1.7 A on 8.4 V, just under the lowest trip point. Thus its hard stall triggers TSD first, and the driver hiccups until firmware drops `DRV_EN`. A bigger motor trips OCP before that. The bridge then switches off after about 1 us and tries again every 1 ms. The ADC does not see these pulses. V006 has no comparator units, so the rest of the protection is the firmware's job. Examples are a current limit that drops `DRV_EN` and a watchdog for hung firmware. Any reset turns off the bridge through the R301 pulldown.

## Motor terminal voltage

`MOT_A` / `MOT_B` go through R415 / R417 (6K8) into ADC `A0` / `A1`, with R416 / R418 (1K5) and C406 / C407 (100 pF) returning to `VB` instead of `GND`.

`VB` is a 0.579 V bias node (R403 470 / R404 100 from `+3V3`, bulk C403 10uF and C404 100nF). The divider ratio is 0.181, so a tap reads `0.181 x terminal + 0.819 x VB`:

- A 2S rail at 8.4 V gives about 1.99 V at the tap, well inside the ADC range.
- During coast, the free terminal sits a diode below `PGND` or a diode above `VSYS`. At -0.9 V the tap is still 0.31 V, and at 9.3 V it is 2.15 V, so neither phase clips.

The bias keeps both terminals readable while the bridge coasts. Thus `vA - vB` is real back-EMF and not a rail-clamped stub. The rail is recovered as `5.53 x tap - 4.53 x VB`.

`VB` can be read at boot with the driver parked. With the bridge Hi-Z, no current flows in either leg. Both taps then sit at `VB` itself, and firmware recovers the bias with no extra pin. With these values the nominal reading is 719 counts. The bias also shifts with drive current, because the divider bottoms inject current into the `VB` node against its own 82 Ohm source impedance. The shift is about +70 mV at full duty on a 2S rail. Through the 0.181 ratio, that becomes 0.3 V on a single-terminal reading. The back-EMF path reads `vA - vB`, which this shift does not affect. Both terminals are measured, so a host that needs the absolute voltage of one terminal under drive can correct `VB` from the two taps with one multiply-add.

## Supply voltage

`VSYS` has its own divider directly to `GND`. It is R419 6K8 / R420 1K5 with C408 100 pF, into ADC `A2`. The divider divides by 5.53, so 8.4 V gives 1.52 V at the ADC. It has the same reels and the same phase as the terminal dividers. Thus the two chains track each other, and rail minus terminal gives the bridge drop. The drop does not disappear into a ratio mismatch between the chains.

## Position

The two position channels have the same filter. `POS1` goes through R401 4K7 and C401 100nF into ADC `A5`. `POS2` goes through R402 4K7 and C402 100nF into ADC `A6`. JP401 also drives that node, so `A6` reads either the second transducer output or the NTC, never both.

## Temperature

R413 10K pulls up against the onboard 10K / 3950 TH401 on the internal leg of JP401. JP401 routes that divider (or the external thermistor on J403) onto the shared `A6` node. On that node C402 100nF is the filter for every source. R402 is only in the `POS2` path.
