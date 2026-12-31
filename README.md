# Brake Light Driver

A small analog board that turns on the brake light of Team Arion's Formula Student car, AR26. It reads the brake pressure sensor and switches the light with a MOSFET. There is no microcontroller and no firmware.

![PCB layout, top and bottom](docs/pcb-layout.png)

**Status:** version 1 is built, tested and fitted on the car. The main lesson from it is that the comparator needs [hysteresis](#main-lesson-hysteresis).

## Why we made it

Our earlier car used a mechanical switch at the pedal. Its contacts bounced and it did not always actuate, which cost us debugging time at a competition. This board removes the moving contact and uses the brake pressure signal instead.

## How it works

![Schematic](docs/schematic.png)

[Schematic as PDF](docs/schematic.pdf)

1. **Supply:** U1 makes 5 V from the car's 12 V.
2. **Input:** the sensor signal passes through a 470 Ω and 100 nF filter into an op-amp buffer. R3 (1 MΩ) pulls the input to 0 V if the signal wire breaks, so the light stays off.
3. **Second filter:** R4 and C7 (10 kΩ, 1 µF) smooth the buffered signal.
4. **Threshold:** the TLV3701 comparator checks the signal against a voltage set by the trimmer PR1. TP2 is the place to measure it.
5. **Output:** when the signal is higher, the comparator turns on Q1, which connects the light to ground.

| Design value | Result | Basis |
|---|---|---|
| Input filter, R2 and C6 | 47 µs, 3.4 kHz cut-off | Calculated |
| Second filter, R4 and C7 | 10 ms, 16 Hz cut-off | Calculated |
| Threshold range | 0 V to 5 V | From the trimmer connection |
| MOSFET on-resistance | 7.8 mΩ at most, with 4.5 V on the gate | Datasheet |
| Board size | 40 mm × 40 mm | From the layout |

## Main lesson: hysteresis

Version 1 has one threshold for both on and off. When the driver holds the pedal near that point, even a little noise can push the signal across it many times, and the light can flicker. The comparator has only about 3 mV of hysteresis inside it, which is too little for the electrical noise in a car.

The fix is two thresholds: a higher one to turn on and a lower one to turn off.

**Proposed change for version 2, not built yet:**

- Add a 10 kΩ resistor (R5) between C7 and the comparator's + input.
- Add a 1 MΩ resistor (R6) from the comparator output to the + input.

The gap between the thresholds is then:

`5 V × (R4 + R5) / R6 = 5 V × 20 kΩ / 1 MΩ = 100 mV`

With the trimmer at 2.50 V, the light turns on at 2.55 V and off at 2.45 V.

**Why R5 is needed:** without it, R6 connects straight to C7. The capacitor then slows the feedback down, so it acts too late to stop fast switching. R5 lets part of the feedback act at once.

| Choice | Gain | Cost |
|---|---|---|
| Smaller R6, wider gap | More noise rejection | The light turns off later as the pedal is released |
| Larger R6, narrower gap | Closer to a single threshold | Less noise rejection |

The new circuit has to be tested on the car before the final value is chosen.

## Other changes for version 2

- [ ] Add a capacitor from the threshold (REF) to ground, because noise there has the same effect as noise on the signal.
- [ ] Add protection on the 12 V input against reverse polarity and voltage spikes.
- [ ] Widen the light's path to Q1. It uses a bottom trace about 0.2 mm wide, so the light's current sets how much margin there is.
- [ ] Add a ground pour on the bottom. Version 1 has one on the top only.
- [ ] Decide what should happen if the signal wire shorts to the supply. On this version, the light stays on.

## Files

| File | What it is |
|---|---|
| [hardware/BRAKE-V1.eprj2](hardware/BRAKE-V1.eprj2) | EasyEDA Pro project |
| [hardware/brake-light-board.step](hardware/brake-light-board.step) | Board outline for mounting checks. Parts are plain blocks, not true heights |
| [docs/schematic.pdf](docs/schematic.pdf) | Schematic |
| [docs/pcb-layers.pdf](docs/pcb-layers.pdf) | Top, bottom and drill layers |
| [bom/brake_light_bom.csv](bom/brake_light_bom.csv) | Parts list |

## Datasheets

- [TLV3701 comparator, Texas Instruments](https://www.ti.com/lit/gpn/tlv3701)
- SQD40052EL MOSFET, Vishay

## Related

The team's [Brake System Plausibility Device](https://github.com/SHALOM-MASCARENHAS/formula-student-bspd) uses hysteresis resistors on its comparators.

## My role

I designed the schematic and laid out the PCB as part of Team Arion, Nitte Meenakshi Institute of Technology.
