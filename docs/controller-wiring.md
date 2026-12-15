---
title: "Controller wiring"
description: "Wiring a Raspberry Pi controller to the x004 Loaf's chain header through a level shifter."
---

# Controller wiring

The Loaf is passive: a Raspberry Pi controller joins its bus at the chain
header J2, a horizontal 1x10 male header with the Slice Interface 1 pin map
([SI1](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md)).
The Pi's I²C pins are 3.3 V and the Slices are 5 V ATmega328P boards, so the
Pi reaches the bus through a level shifter, which puts the bus at 5 V. Why,
and what the bus level does without one, is in SI1's
[Logic levels and pull-ups](https://github.com/feastorg/bread-infra/blob/main/spec/slice/slice-interface-1.md#logic-levels-and-pull-ups).

## Through a BSS138 level shifter

![A Raspberry Pi 4's 40-pin header wired to a 4-channel BSS138 level-shifter board, and the board to the x004 Loaf's chain header J2. Pi pin 1 (3V3) to LV, pin 2 (5V) to HV, pin 3 (SDA) to LV2, pin 5 (SCL) to LV1, pin 6 (GND) to GND. HV1 to J2 pin 3 (SCL), HV2 to J2 pin 4 (SDA), GND to J2 pin 1. J2 pins 2 and 9 carry +12 V and have no wire.](controller-wiring/pi-shifted.svg)

*Eight Dupont wires: five from the Pi to the shifter, three from the shifter
to the Loaf.*

- **Power for the shifter.** The Pi's 5 V supplies the shifter's HV side and
  the Pi's 3.3 V its LV side; nothing on the Loaf powers the shifter.
- **Signals.** SCL: Pi pin 5 to LV1, HV1 to J2 pin 3. SDA: Pi pin 3 to LV2,
  HV2 to J2 pin 4. Ground: Pi pin 6 to the shifter's GND, and its GND to J2
  pin 1. Any two of the board's four channels work; the drawing uses 1 and 2.
- **Leave J2 pins 2 and 9 empty.** They carry the Loaf's +12 V supply.
- **Pull-ups.** The board pulls each channel up through 10 kΩ on both sides,
  to HV and to LV (resistors marked `103`, read from the markings). On the LV
  side that is in parallel with the Pi's onboard 1.8 kΩ. The Slices fit no
  SDA or SCL pull-ups (SI1), apart from the ATmega328P's internal ones.
- **Colours** in the drawing are a suggested scheme; use any, as long as
  each signal keeps one colour end to end.

Configure the Pi's I²C rate and core clock as in CRUMBS'
[The I²C bus](https://github.com/feastorg/CRUMBS/blob/main/docs/platform-setup.md#the-ic-bus).
This is the wiring CRUMBS calls the
[shifted bus](https://github.com/feastorg/CRUMBS/blob/main/docs/platform-setup.md#the-shifted-bus)
in its measurements.

The drawing's source is `controller-wiring/pi-shifted.yml`. Regenerate the
SVG with [WireViz](https://github.com/wireviz/WireViz) from that directory:
`wireviz -f s pi-shifted.yml`.
