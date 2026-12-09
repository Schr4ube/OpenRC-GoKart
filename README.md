# OpenRC GoKart

This is the repository for the OpenRC GoKart, a 1:10 RC go-kart built from 3D-printed
parts. The complete kart is here as an assembly for
SolidCraft: chassis, front and rear axles, steering, motor,
body, screws, a motor cover and a steering wheel.

The printable parts (STL) and the build documentation are on Printables:
**https://www.printables.com/model/56062-openrc-gokart**

![OpenRC GoKart in SolidCraft](images/OpenRC-GoKart_SolidCraft_Lenkrad.png)

## Repository contents

```
cad/
  OpenRC-GoKart.sc        SolidCraft assembly (open in the SolidCraft app)
source/step/
  OpenRC-GoKart.stp       original Siemens NX assembly (STEP, Y-up)
  Motor-V2.step           motor cover assembly (combustion-engine look)
images/                   renders from SolidCraft
```

The STL print files used to live in `STLFiles/` here. They have been removed because the
assembly now holds every part, and the print files are on Printables. The old files are
still in the Git history.

## What is in the assembly

- **Chassis and axles:** from the original NX model (`source/step/OpenRC-GoKart.stp`).
- **Body:**
  - Rear: two parts (`KaroHinten_1`, `KaroHinten_2`).
  - Front: the newer version (`KaroVorne_1`). The old front from the STEP file is hidden.
- **Screws:** the M3 screws that were missing are added (rear axle holders, steering
  supports, steering mount, front and rear body mounts).
- **Motor:**
  - TrackStar 21.5T brushless, swung into the slots of the motor plate.
  - Held by 2× M3x10 countersunk screws.
  - The pinion to spur gear centre distance is 25.06 mm.
- **Motor cover:** a combustion-engine dummy (crankcase, cylinder, head with fan,
  carburettor, exhaust) around the electric motor. It is fitted to the motor's shaft,
  face and bolt pattern.
- **Steering wheel:** sits on the steering column.

## Open points

- **Motor cover:**
  - The crankcase sits about 1 mm too deep and touches the chassis.
  - It also touches the right rear axle holder slightly.
- **Imported bodies:** A few bodies from the STEP files came in as surfaces only
  (e.g. the exhaust).
- **Mesh parts:** The body panels and the steering wheel are meshes, so the interference
  check does not cover them.

## Credits

- **OpenRC:** The OpenRC GoKart reuses parts and ideas from the OpenRC project by
  Daniel Norée (barspin). The OpenRC F1 car is published under
  [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/):
  https://www.thingiverse.com/thing:1193309
- **Motor cover:** "RC Engine Cover for Go-Kart" by DW1988 on Thingiverse, released
  under a Creative Commons license: https://www.thingiverse.com/thing:4136574
  `source/step/Motor-V2.step` is the CAD assembly of this cover.
- **Print files and build notes:**
  https://www.printables.com/model/56062-openrc-gokart

## Usage

This design was published to be used and printed free of charge and not to be
distributed or sold for profit. Parts from other authors (see Credits) keep their own
licenses.
