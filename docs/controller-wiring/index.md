---
title: "Controller wiring"
description: "Wiring a Raspberry Pi controller to the x004 Loaf's chain header through a level shifter."
---

# Controller wiring

The Loaf is passive: a Raspberry Pi controller joins its bus at the chain
header, the right-angle 1x10 male header at the Loaf's end, which carries the
Slice Interface 1 pin map
([SI1](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md)).
Its reference differs between board revisions (J2 on the design in
`hardware/`), so the steps below go by the header's silkscreen labels and
count positions along it in SI1 order.
The Pi's I²C pins are 3.3 V. Through a level shifter, as below, the bus runs
at 5 V, the level of the ATmega328P (Arduino Nano) Slices. Why, and what the
bus level does without a shifter, is in SI1's
[Logic levels and pull-ups](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md#logic-levels-and-pull-ups).

**Do not fit a Slice with 3.3 V parts on this bus.** A 5 V bus puts 5 V on
their SDA and SCL. SI1 lists those Slices under
[Logic levels and pull-ups](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md#logic-levels-and-pull-ups).

## Through a BSS138 level shifter

![A Raspberry Pi 4's 40-pin header wired to a 4-channel BSS138 level-shifter board, and the board to the x004 Loaf's chain header. Pi pin 1 (3V3) to LV, pin 2 (5V) to HV, pin 3 (SDA) to LV2, pin 5 (SCL) to LV1, pin 6 (GND) to GND. HV1 to chain-header position 3 (SCL), HV2 to position 4 (SDA), GND to position 1. Positions 2 and 9 carry +12 V and have no wire.](pi-shifted.svg)

*Eight Dupont wires: five from the Pi to the shifter, three from the shifter
to the Loaf.*

- **Wire with the Loaf's supply off.**
- **Find position 1.** Both ends of the header are labelled `GND`. Position
  1 is the end where the silkscreen beside the header reads `GND`, `12V`,
  `SCL`, `SDA` in turn; land the three wires on the positions labelled `GND`,
  `SCL` and `SDA` there. On the design in `hardware/` position 1 is also the
  square pad. A plug one position off puts the Loaf's +12 V where GND should
  be.
- **No labels beside the header?** With the supply off, check continuity
  against a Slice slot header, whose pin 1 is its square pad: chain-header
  position 3 connects to slot pin 3 (SCL), and position 1 to slot pin 1
  (GND).
- **Leave positions 2 and 9 empty.** They carry the Loaf's +12 V supply.
- **Power for the shifter.** The Pi's 5 V supplies the shifter's HV side and
  the Pi's 3.3 V its LV side; nothing on the Loaf powers the shifter.
- **Signals.** SCL: Pi pin 5 to LV1, HV1 to position 3. SDA: Pi pin 3 to
  LV2, HV2 to position 4. Ground: Pi pin 6 to the shifter's LV-side GND, and
  its HV-side GND to position 1. Any two of the board's four channels work;
  the drawing uses 1 and 2.
- **The shifter's two GND pins** are usually joined on boards like this one,
  which is what carries the ground from the Pi to the Loaf. Check them with a
  meter before relying on it, or run a ground wire from the Pi to position 5
  or 10 as well.
- **Pull-ups.** The shifter board pulls each channel up through 10 kΩ on both
  sides, to HV and to LV (resistors marked `103`, read from the markings). On
  the LV side that is in parallel with the Pi's onboard 1.8 kΩ. What the
  Slices add is in SI1.
- **Colours** in the drawing are a suggested scheme; use any, as long as
  each signal keeps one colour end to end.

Configure the Pi's I²C rate and core clock as in CRUMBS'
[The I²C bus](https://github.com/feastorg/CRUMBS/blob/main/docs/platform-setup.md#the-ic-bus).
CRUMBS calls this wiring the
[shifted bus](https://github.com/feastorg/CRUMBS/blob/main/docs/platform-setup.md#the-shifted-bus)
and records which Slice bench records were taken on it.

The drawing's source is `pi-shifted.yml`, next to this page. Regenerate the
SVG with [WireViz](https://github.com/wireviz/WireViz) 0.4.1 from this
directory: `wireviz -f s pi-shifted.yml`.
