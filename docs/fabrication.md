# Fabricating the OSC Dev V006

This file covers the order of Rev. 3A from JLCPCB. It gives the board options, the assembly service, the cost of the order and the checks on the first board.

## The order

- 4-layer, 1.6 mm, FR4 TG135, on JLCPCB's default stackup JLC04161H-7628, 50 x 40 mm. The layout follows JLCPCB's standard service with plugged vias and no via fill.
- The design rules in `hardware/osc-dev-v006.kicad_dru` follow the standard JLCPCB service: via hole 0.3 mm minimum, via 0.45 mm minimum, plated through-hole ring 0.15 mm minimum, and a warning for any via hole closer than 0.35 mm to an SMD pad.
- JLCPCB fits the SMD parts and the three JST connectors (J101, J502, J503) with Economic assembly, on the top side. The pin headers (J201, J301, J401, J402, J403, J501, JP401) are out of the assembly BOM and the placement file, and are soldered by hand.
- Two 1.152 mm tooling holes (H605, H606) are for JLCPCB assembly.

## Surface finish

The surface finish sets which assembly service JLCPCB offers:

|Finish|Extra cost|Economic assembly|Logo|
|---|---|---|---|
|HASL with lead|none|yes|tin|
|ENIG|$17.20 per order|yes|gold|
|OSP|none|no, Standard only|bare copper under the coating|

HASL and ENIG both work with Economic assembly. ENIG gives flatter pads and the gold logo. The quote below uses HASL with lead, because it costs less.

> **Do not select OSP.** It is free, but it switches the order to Standard assembly, and that about doubles the assembly cost.

Standard assembly costs about twice as much on a board like this. It charges a feeder fee for every part type, not only for the extended ones, and its setup and stencil fees are higher. By JLCPCB's fee table that comes to about $97 for 5 boards, against $49.63 for Economic assembly. That figure is an estimate from the fee table, not a quote. Standard assembly also needs a board of at least 70 x 70 mm with edge rails and fiducials. This board is 50 x 40 mm and has neither.

## Cost at JLCPCB

This is the JLCPCB quote for 5 boards of Rev. 3A, assembled on the top side, from November 2026.

|Item|Price|
|---|---|
|PCB, 5 pcs (4 layers, 1.6 mm, green, HASL with lead)|$8.00|
|Economic assembly, 5 pcs|$49.63|
|Shipping (estimate)|$11.70|
|Coupon|-$6.00|
|**Total**|**$63.33**|

That is about $12.67 a board delivered, or $11.53 a board before shipping and the coupon.

The assembly price breaks down like this:

|Item|Price|
|---|---|
|Setup fee|$8.24|
|Stencil|$1.55|
|Components (33 BOM lines)|$8.47|
|Extended components fee|$24.72|
|SMT assembly|$1.42|
|Hand-soldering labor|$3.61|
|Manual assembly|$0.71|
|Nitrogen reflow|$0.91|

The extended fee is eight parts at $3.09 each. Eight SMD parts are outside the JLCPCB basic library: U201, U301, U101, R414, TH401, D501, C305 and J202. None of them has an equivalent in the basic library. The board in this repository fits the H3V3U10B as D501. The H3V3U10B is a JLCPCB preferred part, and Economic assembly fits it with no loading fee. Thus seven parts carry the extended fee. The hand-soldering lines are the three JST connectors (J101, J502, J503).

The pin headers are not in this price.

The setup, stencil and extended fees are per order and not per board, so a bigger batch costs less per board.

## Checks on the first board

- Six thermal vias are inside a pad, two in the driver pad and four in the MCU pad. JLCPCB cannot plug a via there, so they stay open, and some solder can run into them at reflow. Every other via clears its pad by 0.35 mm, measured from the hole. Measured from the via copper, most vias are 0.20 to 0.22 mm from their pad. JLCPCB does not say which edge its rule means.
- The board has no fiducials. Economic assembly does not need them, but Standard assembly would.
- The 1.4 A continuous figure for the driver was calculated for a 0.1 mm prepreg. The default stackup has 0.2 mm, so the driver temperature under load needs a measurement.
- The back QR code has bottom-layer tracks and about fifteen vias under it. Check that it scans.
- The SPX3819 datasheet names only electrolytic and tantalum output capacitors. The board uses ceramics, so check the `+3V3` rail for ringing.
