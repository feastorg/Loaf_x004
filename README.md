# x004 Loaf

Four-Slice Loaf/backplane for building a BREAD from compatible Slices.

## Introduction

[Short introduction on the project.]

## Usage

A Raspberry Pi controller joins the bus at the chain header J2, through a level shifter: see
[Controller wiring](docs/controller-wiring/index.md).

## Power

Supply: 12 V ±10 % (10.8-13.2 V), centre positive, into J1 (Same Sky PJ-063AH, 2.0 mm centre pin).

Continuous budget: **6 A** for the loaf and everything chained from it. That is 1.5 A per slot on
average, or any mix that totals 6 A. The 8 A jack and fuse set the limit (the fuse at 75 % for
continuous load), and so do the two 3 A +12V contacts of the chain connectors.

Protection on J1, all on the underside:

- F1, an 8 A very fast fuse (Littelfuse 0453008.MR). It is soldered: replace it with the same part.
- Q1, a P-FET (AOS AOD403) for reverse polarity. A reversed supply does nothing to a loaf that has
  no other supply.
- D1, a 15 V TVS (SMBJ15A) that clamps the bus at 24.4 V or less.
- C1 and C2, 660 µF of bulk capacitance (2 x 330 µF 25 V, laid flat).

**One supply per chain.** Plug the supply into one loaf and leave J1 empty on the others. The
whole chain's load stays at or under 6 A. Never connect a second supply to a chained loaf: Q1
conducts both ways once it is on, so two supplies would run in parallel, and a reversed second
supply blows its loaf's fuse.

## Fabrication

Order a bare board: 2 layers, 1.6 mm, 1 oz copper, green solder mask, white silkscreen, lead-free
HASL, tented vias, one board per design and no assembly. Every part is soldered by hand.

Take the Gerber and drill files from a CI run (KiBot) on main. The stamp on their silkscreen must end
in a commit: one that ends in `preview`, `+dirty` or `UNSTAMPED` is not a board to order.

## Documentation

Please refer to the [docs](/docs) for more info.

---

<div align="center">
  <p>
    <img src="https://img.shields.io/badge/Developed_by-UWO--FAST--et--al-orange" alt="Developed by UWO-FAST et al.">
    <img src="https://img.shields.io/badge/Powered_by-Open_Source-blue" alt="Powered by Open Source">
  </p>
</div>
