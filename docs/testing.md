---
title: "Testing"
description: "First power-up of the x004 Loaf, its e-stop chain, and the first Slices on it."
---

# Testing

The board is not built, so nothing has been measured. Values marked "calculated" are mine. The Loaf has no
processor and needs no sketch. If a step fails, switch off, do what it says, and repeat it before you go on.

- **You need** a bench supply for 12 V with a current limit and an output switch; a lead with a 5.5 mm plug
  for J1's 2.0 mm pin (5.5 × 2.1 mm); a second supply for 5 V; a meter; a thermometer; two of 1 kΩ, one of
  them soldered between two socket wires; 100 kΩ; a stop button with a normally closed contact; wires with
  2.54 mm sockets; and four resistors of 8.2 Ω, 50 W, on a metal plate. The last section needs 6.5 A at 12
  V. If the bench supply gives less, use the 12 V supply that the Loaf will get, or test to 4.7 A only.
- **What can hurt:** nothing carries a dangerous voltage, but F1 opens only above 8 A, and that is enough
  to burn you. Take rings and watches off. The slot pins stand open, with +12V beside GND: a probe that
  slips shorts them. C1 and C2 can burst if they are reversed: wear safety glasses.
- **"Switch off"** means: the 12 V off at the supply's output switch, then empty C1 and C2: 1 kΩ soldered
  between two socket wires, pushed onto pins 1 and 2 of J2, until the meter reads under 1 V, a few seconds.
  Take it off again. Never hold a bare resistor or a probe on J2 with a Slice seated: pin 3 beside the 12V
  is SCL. The 5 V of the e-stop chain may stay on.
  Where a step has already put two wires on pins 1 and 2 of J2 for the meter, leave them there: hold the 1
  kΩ and the meter across their free ends instead.
- **If something smokes or gets hot: the 12 V off at once,** then every USB cable out. The e-stop does not
  switch the 12 V off.
- **Where things are.** The parts are on the underside. The slot pins, J3 to J6 for SLICE 1 to 4, stand on
  top. J2, with pins, is at the end with SLICE 1, and J7, with sockets, at the end with SLICE 4. Everywhere
  pin 1 is the square pad, at the end with the slot numbers, and the labels count from it: GND, 12V, SCL,
  SDA, GND, ESTOP, INT, SYNC, 12V, GND.

## Before power

No Slice, no plug. Lay the Loaf on something that does not conduct.

1. **Look at the underside.** C1 and C2: the long lead is in the square pad, at the "+". D1 and D2: both
   bands point toward Q1. D1 turned round shorts the 12 V. D2 turned round keeps Q1 off, and Q1 then gets
   hot under load. No solder bridges between the pins of J1 to J7.
2. **Measure,** meter on ohms.

   | Red lead | Black lead | Good | If not |
   | --- | --- | --- | --- |
   | a slot's pin 2 (12V) | pin 1 (GND) | climbs above 10 kΩ, in up to a minute | stays low: a bridge, or D1 reversed. A reversed C1 or C2 does not show here: only the look in step 1 finds it |
   | F1, the end nearer J1 | Q1's tab | under 1 Ω | F1 is open or badly soldered |
   | a slot's pin 1 (GND) | Q1's leg at the small triangle | about 100 kΩ | R1 or the leg is not soldered: Q1 would not turn on |

   Then the meter on diode test, C1 and C2 empty. Red lead on Q1's tab, black on a slot's pin 2: 0.4 to 0.7
   V. Leads swapped: open. If both read near 0: Q1 is shorted or bridged, and would not stop a reversed
   plug. If both read open: a leg is not soldered.

3. **The bus, pin by pin.** From each pin of J2 to the same pin of J3, J4, J5, J6 and J7: under 1 Ω. Then
   pins 3, 4, 6, 7 and 8, each to pin 1, to pin 2 and to the pin after it: open. **Do not skip this:** 12 V
   on one of these five pins destroys parts on every Slice. If not: look for a bridge or a dry joint.

## First power

4. Supply at 12 V, **limit 0.1 A**, output off, plug lead connected, plug not in J1. Output on, and measure
   at the plug: the inside is plus, the outside minus. If not: swap the leads at the supply and measure
   again. Output off, plug into J1.
5. Output on. The supply goes back to 0.00 A within a second, and each slot reads the supply's voltage
   within 0.1 V, between pins 2 and 1 and between pins 9 and 10. Pins 3, 4, 6, 7 and 8 read under 0.5 V to
   pin 1.
   - The supply stays at its limit: output off, back to step 1.
   - 0 V at the slots: measure at F1, at both ends. Voltage at one end only: F1 is open.
   - A volt or more on one of the five pins: output off, back to step 3.

I do not test a reversed plug with power: charged capacitors would keep Q1 on, and discharge through it.

6. **A first load.** Switch off. Stand the Loaf on its long edge, so that you reach both sides. One 8.2 Ω
   from pins 2 and 9 of SLICE 1 to its pins 1, 5 and 10, limit 2 A. Output on: about 1.5 A (calculated).
   From Q1's tab to a slot's 12V the meter reads under 0.1 V.
   - 0.4 V or more: Q1 is off, and the current runs through its diode. Output off, and check D2's band, R1
     and Q1's leg at the triangle.
   - In both cases switch off and take the resistor off. It is hot: 18 W.

## E-stop chain

7. **Build the chain** ([E-stop](controller-wiring/index.md#e-stop)) with everything off. Second supply at
   5.0 V, limit 20 mA: plus to the 1 kΩ, then the stop button, then J2 pin 6 (ESTOP). Its minus to J2 pin
   5 (GND). Pins 2 and 9 of J2 carry 12 V: nothing goes there. The 100 kΩ goes from ESTOP to GND of
   SLICE 1. It stands for one Slice.
8. 12 V on, limit 0.1 A, then the 5 V. Button released: pin 6 of every slot and of J7 reads 4.9 to 5.0 V.
   Button pressed: under 0.1 V everywhere. Released again: 4.9 to 5.0 V.
   - It does not fall: the button has a normally open contact, or something else feeds the line.
   - 0 V with the button released: check the 5 V, its minus and the order of the wires.
9. **The line pulled LOW.** Button released, a wire from ESTOP to GND at SLICE 4: pin 6 of every slot reads
   under 0.1 V, and the 5 V supply shows about 5 mA. If it goes to its limit: the 1 kΩ is missing, and a
   Slice or controller that pulls the line LOW would short the 5 V. Take the wire off.
10. **The 5 V fails.** Button released, the 5 V supply off or its plus taken off: pin 6 of every slot falls
    under 0.1 V. That is a stop, as it should be. Then switch off, the 5 V too, and take the 100 kΩ off.

## The first Slices

Only Slices that have passed their own page, with their loads and their own supplies disconnected, no USB,
and their jumper "OPEN IN LOAF" or "BENCH" open. Put the printed slot guide on the Loaf: without it a Slice
can go in one pin off, with 12 V on a signal pin.

11. **One Slice.** Switch off, press the stop, seat the Slice in SLICE 1. Before power, 12V to GND climbs
    and does not stay near 0. Limit 0.5 A. Push socket wires onto pins 1 and 2 of J2, clip the meter to
    their ends, and keep the ends apart. The 12 V on, then the 5 V. Measure there: 12 V within 0.1 V, and
    the current of the Slice's own page. ESTOP, read at the chain's wire between the button and J2, is
    under 0.1 V.
    - A Slice with a sketch that shows the stop has a red LED. Release the button: the LED goes green, and
      ESTOP reads 4.8 to 5.0 V (calculated). Press it: red, and under 0.1 V again.
    - ESTOP does not fall with the button pressed: that Slice holds the line up. Its jumper is closed, or it
      has no e-stop buffer. It must not stay on this Loaf.
    - The supply is at its limit: the 12 V off. Look first whether the Slice sits one pin off.
12. **One after the other.** Press the stop, switch off, seat the next one, measure 12V to GND at the two
    wires, switch on, and repeat step 11. Raise the limit by the current of each Slice. With four of them
    ESTOP reads 4.7 to 4.9 V (calculated), all LEDs are red with the button pressed and green when it is
    released.
    - Something fails with the new one only: switch off, take it out, and try it alone in the same slot.
      Alone it works: try it with each of the others. Alone it fails: back to its own page.
    - Never move a Slice with the 12 V on.
13. **USB on the Loaf.** With one Slice seated, switch on, and put its USB cable in last. When you switch
    off, USB comes out first. A Slice on USB alone feeds about 4 V back into the Loaf: if 12V reads that
    with the supply off, a USB cable is still in.

## At its limits

14. **6 A for the whole Loaf.** Switch off, and take every Slice and the e-stop chain off. One 8.2 Ω on each
    slot, from pins 2 **and** 9 to pins 1, 5 **and** 10, with wires for 2 A, and wires for 6 A to the plug.
    Limit 6.5 A. If you use another 12 V supply, check its plug as in step 4 first. With a 5 A supply leave
    SLICE 1's resistor off: 4.0 to 4.7 A, and the Loaf is then good for that much only.
    - Switch on: 5.4 to 6.2 A (calculated). Each resistor takes about 18 W and gets far too hot to touch, so
      it stays on its metal plate, away from the Loaf. Stay beside it the whole time.
    - Measure on the top side: from J1's square pad (12 V) to SLICE 4's pin 2, and from the oval pad next to
      it (GND) to SLICE 4's pin 1. Together under 0.3 V, my own limit: I have no resistance for F1 and Q1.
      If more: measure across F1, then from Q1's tab to a 12V pin, and solder that part again.
    - Read J1, F1, Q1, C1 and C2, and the slot pins, after 5, 15 and 30 minutes, or until nothing rises by
      more than 1 °C in 5 minutes. **Stop at 85 °C:** J1 is made for no more. Hot at J1 only: the plug fits
      badly. Hot at Q1 only: repeat step 6.
    - Switch off, let it cool, and take the resistors off.

**If you have an electronic load,** it replaces the resistors on SLICE 3 and 4 in step 14. Its plus goes to
pins 2 and 9 of SLICE 4, its minus to pins 1, 5 and 10: many loads conduct at once if they are reversed.
Constant current, 0 A before you switch on, then 1, 2 and 3 A, a minute each, and 3 A for the heat. Not
more on one slot: a Slice's socket is rated 3 A per contact, and two contacts share the current unevenly.
The supply then shows the load's current plus 2.7 to 3.1 A for the two resistors. Set 0 A before you switch
off. With a 5 A supply use only the resistor on SLICE 2: 3 A plus 1.4 to 1.6 A.

**A Loaf that passes this page is still not ready for** more than 6 A, a second loaf (see
[Joining loaves](../README.md#joining-loaves)), or a stack that runs unattended. Also not tested: F1
opening, D1 clamping, the bus with a controller, and INT and SYNC beyond their wiring.

## Results

Write the values here, then make a
[bench record](https://github.com/feastorg/bread-infra/blob/main/spec/slice/bench-records.md) with the
Loaf's stamp and the instruments.

| What (step first) | Expected | Read | Date |
| --- | --- | --- | --- |
| Loaf's stamp, supplies, instruments | | | |
| 2: 12V to GND / Q1's gate to GND | above 10 kΩ / about 100 kΩ | | |
| 5: slots 1, 2, 3, 4 | the supply's voltage within 0.1 V | | |
| 6: Q1's tab to 12V at 1.5 A | under 0.1 V | | |
| 8: ESTOP, released / pressed | 4.9 to 5.0 V / under 0.1 V | | |
| 9: current of the 5 V supply | about 5 mA | | |
| 11: which Slice, its current | as on its page | | |
| 12: ESTOP with four Slices | 4.7 to 4.9 V | | |
| 14: current / voltage lost / hottest part | 5.4 to 6.2 A / under 0.3 V / under 85 °C | | |
| 2 (diode test), 3 and 10: as written | yes | | |
