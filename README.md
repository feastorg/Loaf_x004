# x004 Loaf

Four-Slice Loaf/backplane for building a BREAD from compatible Slices.

## Introduction

[Short introduction on the project.]

## Usage

A Raspberry Pi controller joins the bus at the chain header, through a level shifter: see
[Controller wiring](docs/controller-wiring/index.md).

**A stack does not run until its e-stop line is fed.** Bus pin 6 LOW or open means stop, and the
Loaf puts nothing on it. Wire +5 V, 1 kΩ and the normally closed stop contacts to pin 6 of the chain
header: see [E-stop](docs/controller-wiring/index.md#e-stop).

Seat and remove Slices with the supply off, and with the printed guide of the case's backplane part
on the Loaf. Without the guide a Slice can go in one pin off, which puts +12 V on a signal pin.

## Power

Supply: 12 V ±10 % (10.8-13.2 V), centre positive, into J1 (Same Sky PJ-063AH, 2.0 mm centre pin).

**Never plug in a laptop supply:** a 19 V brick often fits the same jack. D1 clamps from 16.7 to
18.5 V, so at 19 V it carries 2 to 7 A and turns 40 to 140 W into heat, in a part that can shed about
5 W. A 90 W brick gives under 5 A, so F1 does not open.

Continuous budget: **6 A** for the loaf and everything chained from it. That is 1.5 A per slot on
average, or any mix that totals 6 A. The 8 A jack and fuse set the limit (the fuse at 75 % for
continuous load).

**Through a chain connector: 5 A** for all the loaves behind it. It carries +12V on two 3 A contacts,
which do not share the current evenly.

Protection on J1, all on the underside:

- F1, an 8 A very fast fuse (Littelfuse 0453008.MR). It is soldered: replace it with the same part.
- Q1, a P-FET (AOS AOD403) for reverse polarity. A reversed supply does nothing to a loaf that has
  no other supply. **If a slice has its own supply, or a laptop on its USB, and it
  shares its negative with this one,** a reversed plug shorts through that slice's bus pins, and
  neither Q1 nor F1 is in the path. Check that the plug is centre positive with a meter before
  connecting.
- D1, a 15 V TVS (SMBJ15A) that clamps the bus at 24.4 V or less.
- C1 and C2, 660 µF of bulk capacitance (2 x 330 µF 25 V, laid flat). They are
  polarised: the long lead (+) goes in the square pad, beside the "+".

**One supply per chain.** Plug the supply into one loaf and leave J1 empty on the others. The
whole chain's load stays at or under 6 A. Never connect a second supply to a chained loaf: Q1
conducts both ways once it is on, so two supplies would run in parallel, and a reversed second
supply blows its loaf's fuse.

## Fabrication

Order a bare board: 2 layers, 1.6 mm, 1 oz copper, green solder mask, white silkscreen, lead-free
HASL, tented vias, one board per design and no assembly. Every part is soldered by hand.

Take the Gerber and drill files from a CI run (KiBot) on main. The stamp on their silkscreen must end
in a commit: one that holds `PR-<number>`, `+dirty` or `UNSTAMPED` is not a board to order.

## Documentation

Please refer to the [docs](/docs) for more info.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
