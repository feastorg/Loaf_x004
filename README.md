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

### Joining loaves

J2 and J7, the chain connectors, have no key. A joint one pin off puts +12V on GND and on SCL or
SYNC, and a 12 V, 6 A supply does not open F1, an 8 A fuse.

1. **Join loaves with every supply off,** also USB and the Slices' own supplies.
2. Push them together with the side edges of the boards in one line. No pin may stand free.
3. **Before you switch on, measure from +12V to GND** on a free chain connector, positions 2 and 1,
   with the red lead on +12V. The reading climbs while the capacitors charge. If it stays near 0 Ω,
   the joint may be one pin off: do not switch on.

### Switching on

1. With the supply off, seat the Slices and connect their own supplies and loads.
2. Press the stop, then switch the Loaf on. Some parts start with the 12 V, whatever the stop says:
   Slice_IAQM's heaters and Slice_AQEC's excitation, for example.
3. Check the stack, then release the stop. Some hardware comes on at that moment without a command:
   Slice_STEP's motors take holding current and Slice_SERV's servos get power.

**A crashed controller does not stop the stack.** The e-stop line is fed from the controller's +5 V,
so a controller that hangs but keeps its power holds the line at run. Most Slices have no command
timeout and carry on with their last command. Keep a stop button within reach. For an automatic
stop, let something independent of the controller's program open the line or pull it LOW.

### Slot order

- Put the Slices that get hot (STEP, DCMT, BUCK, IOCT, LEPD, IAQM) at one end, with an empty slot
  beside them. A closed case between two others cools mostly through its edges. How warm it gets is
  estimated, not measured.
- Put probe and thermocouple Slices at the other end.
- Put mains Slices (RLAY, RLHT, VCAC) at one end with an empty slot beside them, and tie their mains
  cables apart from all others. Their READMEs say when mains may be connected at all.

### Finding a dead Slice

A Slice that has lost its 5 V can hold SCL and SDA low, so that no Slice answers. It can also pull the
e-stop line to a level that some Slices read as stop and others as run (calculated, not measured).

If the bus is dead, or only some Slices show a stop, **press the stop first and keep it pressed** until
the fault is found. Look for a Slice whose Nano has no power LED lit. If there is none, switch the Loaf
off, take out half of the Slices, switch on and look again. Always switch the Loaf off before you move a
Slice. Repeat with the half that fails until one is left.

## Power

Supply: 12 V ±10 % (10.8-13.2 V), centre positive, into J1 (Same Sky PJ-063AH, 2.0 mm centre pin).

**Never plug in a laptop supply:** a 19 V brick often fits the same jack. D1 clamps from 16.7 to
18.5 V, so at 19 V it carries 2 to 7 A and turns 40 to 140 W into heat, in a part that can shed about
5 W. A 90 W brick gives under 5 A, so F1 does not open.

Continuous budget: **6 A** for the loaf and everything chained from it. That is 1.5 A per slot on
average, or any mix that totals 6 A. The 8 A jack and fuse set the limit (the fuse at 75 % for
continuous load).

**Add up the worst-case +12V current of every Slice, and keep the sum at 6 A or less.** Nothing else
warns you: F1 is an 8 A fuse and does not open between 6 and 8 A. The large ones:

| Slice | Typical | Worst | When |
| --- | --- | --- | --- |
| STEP | 1.2 A | 3.0 A | J5 at 12V. At CUSTOM the motors take nothing from the Loaf |
| DCMT | 1.0 A | 3.1 A | both motors on BUS, 1.5 A each. On EXT they take nothing from the Loaf |
| BUCK | 1.0 A | 3.0 A | 3 A out at full duty |
| IOCT | 0.4 A | 2.1 A | field supply taken from the bus (JP1 at 2-3) |
| USBP | 0.5 A | 1.4 A | four ports at their limits |
| SERV | 0.3 A | 1.3 A | servos on the bus supply, 2 A at 6.1 V |
| STPC | 0.2 A | 1.0 A | its motors have their own supply |
| IAQM, FPSG | 0.5 A, 0.3 A | 0.6 A each | |

Every other Slice takes 0.3 A or less. A PRTO or TEMP board takes what you build on it. The typical
figures are estimates, and the worst ones are the Slices' own ratings plus their logic: none is
measured. STEP and BUCK alone can reach 6 A. STEP, BUCK, DCMT and SERV reach 10.5 A at worst, 3.6 A
typically: then feed STEP and DCMT from their own terminals.

**Through a chain connector: 5 A** for all the loaves behind it. It carries +12V on two 3 A contacts,
which do not share the current evenly. **If one of the two loses contact, the other carries all of it,
and nothing shows that.** Up to 3 A one contact is enough. Above 3 A, check the connector after an
hour at load, by touch or with a thermometer. If it is hot, switch off, and clean and rejoin it.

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
