# Measured on Rev. 2A board #1

Every figure in this file is from Rev. 2A board #1. The board was reworked close to the Rev. 2B sense chain (G = 14.88, 1.5k input pull-ups, 1.10 V `VREF`, 6K4 / 1K6 dividers, comp caps out, 47 pF left on Ci1), and it has the HT7533-1 regulator. Rev. 3A changes the gain, the dividers and the regulator. Thus every scale and floor below, and the settle gain, apply to the earlier values. No figure here is measured on Rev. 3A copper or values. Board #1 also carries the DRV8212P, so the edge timing and the in-drive zero below are that driver's. Rev. 3A fits the DRV8837.

Board #1 ran on a 2S LiPo, first against a 3.7 Ohm resistor grid (4.4 Ohm at J301 with its cable), then with an MG90 fitted. The grid figures come from [notebook 10](https://github.com/OpenServoCore/open-servo-core/blob/main/notebooks/10-sense-chain-boards.ipynb). That notebook grades the chain against board D, a bodged Rev. B rig. The back-EMF figures come from [notebook 11](https://github.com/OpenServoCore/open-servo-core/blob/main/notebooks/11-back-emf-on-rev-2a.ipynb). The constants used to read a capture are in the `dev-v006-2A` entry of [`notebooks/oscnb/boards.py`](https://github.com/OpenServoCore/open-servo-core/blob/main/notebooks/oscnb/boards.py), and the tables below quote them. Source columns cite notebook sections as `nb10 sec 8`. A source of "firmware" is the configuration of the firmware that ran on board #1. Part names here are the Rev. 3A references. [board-reference.md](board-reference.md#reference-designators) maps them to the Rev. 2 names that the notebooks use.

Ticks are 48 MHz TIM1 ticks (20.8 ns). The PWM half-period is 1200 ticks, so a drive window of `h` ticks is `h / 1200` duty.

## PWM and ADC timing

|Item|Value|Source|
|---|---|---|
|PWM|Center-aligned, ARR 1200 at 48 MHz, 2400 ticks a period (20 kHz).|firmware|
|ADC clock|24 MHz (HCLK / 2).|firmware|
|Aperture|13.5 ADC clocks on every channel. A conversion is 26 clocks (1.083 us, 52 ticks), for 0.92 Msps.|firmware, nb10 sec 8|
|Trigger|TIM1 CH4 (CCR4 = ARR - 52) starts a two-conversion injected group before the crest. The group reads the low-side tap (tap B forward, tap A reverse), then the shunt. The end of the group, 56 ticks past the crest, is the kernel tick. TIM1 update (TRGO) at the counter crest and at the trough starts the two regular scans of a period. The crest scan is triggered during the injected group and runs directly after it.|firmware|
|Scan order|High tap, low tap, shunt, pos, vbus, ntc. Thus vmA is before vmB forward, and vmB is before vmA reverse. The order follows a direction flip from the trough scan after the tick that writes it, or a period later when that tick reaches the swap outside the idle gap. The chip's 1.2 V reference is not scanned. Boot reads it once, alone, at 239.5 cycles.|firmware|
|Sample closes from the crest|Injected: low-side tap -21, shunt +31. Crest scan: high-side tap +87, its own low-side tap +139 and shunt +191 (neither is read), pos +243, vbus +295, ntc +347. Trough scan, from the trough: high-side tap +31, low-side tap +83, shunt +135 (the zero tracker's sample). The figures are the same in both directions and include the ADC's 2-clock trigger delay. The crest scan's instants assume that it starts 4 ticks after the end of the injected group. The reference manual states this only as a postponement.|firmware|

The bridge runs slow decay, so the drive window is centered on the crest and the crest's samples read the driven half.

**Why 24 MHz and not 48.** With the ADC's low-power comparator buffer on, a bit trial at 48 MHz gets 20.8 ns and the buffer does not settle. A pot sweep on board D reported 63% of the codes the wiper crossed at 48 MHz, against 96% at 24 MHz, with the 55 codes under 1024 unreachable. The aperture cannot be shorter either. At 3.5 and 7.5 clocks a slot runs at 1.5 and 1.2 Msps. Datasheet Table 3-23 rates these speeds only from VDD 4.5 V, and the MCU rail here is 3.3 V.

## Current sense

|Quantity|Design|Board #1|Source|
|---|---|---|---|
|Scale|1108.5 counts/A, 0.902 mA per count|Amplifier and ADC +0.5% (-0.7 to +2.3%). A meter across R414 read 93-94 mV during a 100% grid lap, against 93.3-95.1 mV from the chip's current times 60 mOhm.|`boards.py` `current_chain_scale_measured`, nb10 sec 7|
|Rest output|1.10 V (`VREF`)|About 0.15 V under `VREF` with torque off at room temperature. That is 0.37 V over the original 0.52 V `VREF`. This is offset, and firmware tracks it.|board #1 bench|
|Rest drift|-|In normal mode, 1178 counts at 28 C, 1174 at 44 C, 1170 at 60 C, about -0.25 counts/C. In high-speed mode, measured earlier over the 0.52 V `VREF`, 467 counts at 28 C, 398 at 43 C, 260 at 60 C. The on-chip op-amp has no drift spec.|board #1 bench|
|In-drive zero|-|10 counts over the torque-off rest. The DRV8212P's own supply current returns through R414 when the driver wakes.|nb11 sec 1|
|Rest noise|-|1.28 counts RMS (1.15 mA). Board D 1.7.|`rest_current_noise_measured`, nb10 sec 3|
|Step response|-|Half-way 48 ticks (1.00 us) after the ON compare, then a 13.1-tick (273 ns) exponential and a slow tail, 3.3% at half-way +48 ticks and 0.7% at +96. High-speed mode was 44 ticks, 10.1 ticks and 2.6%, with the same 0.7%. Steepest about 2.4 V/us.|board #1 bench bursts, shunt over the terminal difference|
|Settled to 1%|-|156 ticks (3.25 us) after the ON compare, always approached from below. Measured in high-speed mode. Normal mode's tail matches it within 0.1% from 130 ticks.|`shunt_settle_measured`|
|Crest honest to 3%|-|From 7% duty on the 2S grid. Board D 15%.|`crest_floor_measured`, nb10 sec 5|
|ON pulse against the command|DRV8212P dead time 500 ns (24 ticks) typ|30 ticks short at half height on the grid. On the MG90, 10-15 ticks short at about 0.1 A and 20-25 at 0.2 A and up.|nb10 sec 8.1, nb11 sec 4|

**Op-amp temperature.** The op-amp runs in its normal mode. High-speed mode loses the factory offset trim (WCH AN24000), and on board #1 that cost more than the extra bandwidth gave. Board #1 drove the 3.7 Ohm grid at four DC levels, 54 to 99 mV across R414 on a meter. It did this at room (28 to 30 C board), 44 C and 60 C, then at room again, once per mode.

|Mode|Gain, room to 60 C|Zero, torque off|In-drive offset|
|---|---|---|---|
|Normal|-0.26%, back within 0.1% at room again|1178 to 1170 counts|About +10 counts, steady|
|High-speed|+0.8% at 44 C, +4.3% at 60 C|1106 to 916 counts|21 counts at room to 46 at 60 C, level-dependent|

High-speed mode bends above 43 C. In normal mode the meter reads 1110.9 counts/A through zero at room, +0.22% on the 1108.5 design. Counts per level fall 0.4% from 54 to 99 mV. This looks like compression. The cause is the +10-count step between the torque-off zero and the in-drive zero (see In-drive zero above), which a fit through the torque-off zero spreads over the levels. The winding-R ladder holds within 1% of its 30-40% reference from 15% duty and within 3% from 10%, in both modes at every temperature. That floor comes from the sample timing of tap B and not from the op-amp.

**Window floor.** The firmware reads a current only when the drive window is at least `i_window_min_ticks` wide. Without correction, the grid's crest sample reads low under every floor, never high. This table gives the normal-mode floors, from the high-speed grid ladder (nb10 sec 8.2) times the measured ratio between the modes:

|Within|Window|Duty|
|---|---|---|
|1%|125 ticks|10.4%|
|2%|88 ticks|7.3%|
|3%|72 ticks|6.0%|
|5%|58 ticks|4.8%|

Board #1 runs at 64 ticks (5.3% duty), because a slightly low reading is better than no reading. Also, `i_settle_gain` multiplies every window-valid current by the inverse of the step response at its sample instant. It has 21 Q15 bands of 8 ticks from 40 ticks (x1.133) to 208, and it is unity past that. In normal mode the grid ladder reads about 4.5% low at 60 ticks and 1.1% low at 120, and it is settled from about 208. This is the same in both drive signs. The table is the high-speed table times the ratio between the modes. The high-speed table put every grid rung from 60 to 300 ticks within 0.16%. The scaled table predicts every rung from 64 ticks within 0.5%. Telemetry's `current_raw` and `current_trough` and the bias tracker stay raw.

The gain cannot remove two things:

- **The motor's edge spike.** The MG90 has about 10 nF at its terminals. The high side charges it through the shunt at every turn-on. Under about 72 ticks that reads a fixed few counts high, which is 10-15% of a 30-count current at the 64-tick floor. The spike is additive, so no gain removes it. Under about 48 ticks, a stalled MG90 reads high overall.
- **The bias tracker's reach.** The in-drive zero is learned only from brake troughs of at least 960 ticks (`bias_brake_min_ticks`, up to 20% duty). The reason is that the amplifier's tail after a pulse holds a shorter trough above rest. That tail was measured on board D and carried over.

## Terminal voltage and back-EMF

|Quantity|Board #1|Source|
|---|---|---|
|Tap difference|4.028 mV at the terminals per count of `vA - vB` (r = 5), bias free.|`boards.py`|
|One terminal|`5 x tap - 4 x VB` in counts. A driven-low terminal reads 618 counts, not 0.|`boards.py` `term_v`, nb11|
|`VB` at rest|Taps 769.8 and 771.0 counts against 772.8 nominal (tap A 620 mV).|nb10 sec 3|
|`VB` under drive|With tap B disconnected from its terminal, tap B read the node itself. It read +68 mV (84 counts) at the forward 100% rung, against +67 mV from the 81 Ohm source.|nb10 sec 9|
|Tap A rest noise|0.86 counts, 3.5 mV at the terminal.|nb10 sec 3|
|Low-side path|0.218 Ohm on the A side (switch, shunt and copper).|nb10 sec 5.1|
|Window edge|The terminal starts to fall 8.5-9 ticks after the OFF compare. With the high-side tap at +83 and the injected low-side tap at -37, the high side read the window from about 74 ticks, the low side from about 90, and the trough scan's low-side tap, then at +135, from about 126. Not measured at +87 and -21.|nb10 sec 8.4, board #1 bench|
|Coast EMF|1.24 mV per ripple Hz both ways on the MG90. Board D 1.21-1.23.|nb11 sec 3|
|Low-duty over-read|The 15% rung reads 3.0% (forward) and 3.6% (reverse) high against a `Ke` fitted on 25-30%. Board D 7.7-7.8% on the same motor.|nb11 sec 3|

`v_window_min_ticks` is 93 (7.7% duty), read with the low-side tap 37 ticks before the crest and the high-side tap at +83. The floor of the low-side tap is its rise after the ON edge. On the grid, forward drive reads R within 1.1% from 84 ticks. When tap B sat in the scan's third slot, it read 3.8% high at 96. Reversed, with tap B sampled early as the high side, the same ladder read 3-5% high from 96 to 180 ticks against the 30-40% rungs. The early sample catches the overshoot of the high side after the edge. Thus the taps swap with the drive direction. The low side is always early and the high side is always late. The same ladder then reads R within 0.9% from 96 ticks in both directions. At -21 and +87 the same rule gives the low side about 77 ticks (21 + the 42-tick ON lag + 14 of settle) and the high side about 73 (87 less the OFF edge's 14-tick lag). The floor stays at 93 until the ladder is read at those instants. The coast reading shows that the terminal chain reads the EMF as well as board D's chain does. The low-duty over-read comes from the drive pulse, which is shorter than commanded. A crest sample cannot see this (11-16 ticks explains all of it on the MG90). The floor of the back-EMF observer (`bemf_window_min_ticks`) is the same as the floor of the taps, 93 ticks. The observer reads wherever both terminal taps read. Under that floor the back-EMF is void.

## Supply voltage

|Quantity|Board #1|Source|
|---|---|---|
|`VSNS` scale|Ratio 5 (R419 6K4 / R420 1K6 to `GND`), 4.028 mV at `VSYS` per count.|firmware, `boards.py`|
|Pack voltage|`VSYS` + 0.25 V at rest, the firmware's `rail_drop_mv` for the SS54.|firmware|
|2S under load|7.73 V at rest, 7.40 V at the grid's 100% rung. The difference is 0.21 Ohm of pack, diode and wiring.|nb10 sec 7|
|Rest noise|3.8 mV.|nb10 sec 3|

## Temperature

On Rev. 2A, TH401 (10K / 3950 to `GND`) under R413 10K reaches `A0` with JP401 on `NTC`-`IN`. An external 10K / 3950 on J403 reads the same way under a 10K pull-up to `+3V3`, with JP401 on `EX`-`NTC`. The firmware publishes only `ntc_raw` counts, and the host converts them:

R = 10K x raw / (4095 - raw), T = 1 / (1 / 298.15 K + ln(R / 10K) / 3950) - 273.15 °C

`ntc_c` in [`oscnb/thermal.py`](https://github.com/OpenServoCore/open-servo-core/blob/main/notebooks/oscnb/thermal.py) does this conversion. An external NTC taped to the MG90's can logged it every minute through the overnight rest series in [`notebooks/telemetry/mg90-a__dev-v006-2A__2s__rest`](https://github.com/OpenServoCore/open-servo-core/tree/main/notebooks/telemetry/mg90-a__dev-v006-2A__2s__rest) (`ambient.csv.gz`).

## Position

The pot is ratiometric on `VDD`, so reference drift cancels. The 24 MHz ADC clock above keeps the pot's codes (96% of those crossed, against 63% at 48 MHz). Calibration, the position table and identification are per servo and stored on the servo. On board #1 the MG90's table moves slowly as the servo runs ([notebook 12](https://github.com/OpenServoCore/open-servo-core/blob/main/notebooks/12-pot-table-free-vs-governed.ipynb)), so it needs a recalibration from time to time.

## Not measured

- Board power draw (idle, torque off).
- `VDD` on board #1 is not metered. Absolute volts and amps use the declared 3.300 V. Board D measured 3.28 V.
- There is no meter lap on the terminals or the rail, and no grid dataset with both taps live. Thus the terminal chain against a meter, the B-side low path and drive-direction symmetry are ungraded.
- The truth checks of the settle gain. These are a normal-mode grid ladder with the table on, whether the slow tail scales with the step (grid bursts at about 13 and 40 Ohm), and a stalled motor ladder against a series meter. If they disagree, the table gets tuned.
- The MG90 terminal capacitance behind the edge spike is inferred from the current, not metered.
- Every floor figure is on 2S. The LinkE 5 V supply is not characterised.
- The encoder inputs (J402 / J404), Qwiic and `POS2`.
- The ON pulse, edge lag and settle figures were measured on the DRV8212P. The DRV8837 on Rev. 3A needs its own pass. Its overcurrent can trip from 1.9 A, which is under a 2.2 A firmware trip.
- The settle gain table was measured at a noise gain of 20. Rev. 3A runs the amplifier at about 16.6, so the table has to be measured again.
