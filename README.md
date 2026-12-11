# BrickBot

**Winner, CIJE Innovation Day 2026 · Toshiba ExploraVision submission**

A machine that sorts LEGO bricks by color and size. Dump unsorted bricks in the top bin and BrickBot sorts them into drawers. The prototype handles three colors (red, green, blue) and three sizes (2×2, 2×3, 2×4): nine brick types.

Team project with Max Moore (fabrication lead, electronics co-lead) and Orli Perler (marketing lead). I was code lead and electronics co-lead. Team site: [operler.wixsite.com/brickbot-1](https://operler.wixsite.com/brickbot-1)

## Why
Builders spend too long digging through mixed bins, and colorblind users struggle to tell bricks apart. We observed 20 LEGO users at home: 75% build at least weekly, 65% said BrickBot would help them, and 60% would pay $70 for it. No sorter on the market handles both color and size. The closest, the BRICK SORT3R LEGO set, is discontinued.

## How it works
1. **Conveyor:** a stepper-driven belt carries bricks from the bin. A HuskyLens in object-tracking mode watches the belt and pauses it when a brick reaches the trigger line (y ≤ 120), feeding the chamber one brick at a time.
2. **Color:** in the chamber, a color sensor reads the brick's red, green, and blue values.
3. **Aim:** a servo rotates the chamber to that color's track (red 90°, blue 63°, green 123°).
4. **Release:** a solenoid holding the brick opens for 1 s and drops it onto the track.
5. **Size:** each track has three holes of different sizes. The brick falls through the hole that matches its size and slides down a chute to its drawer.

## Hardware
| Part | Role |
|---|---|
| Arduino [TODO: board model] ×2 | Conveyor controller and sorting controller |
| DFRobot HuskyLens (UART, pins 10/11) | Detects bricks on the belt |
| Stepper motor + driver (STEP 3, DIR 4) [TODO: models] | Conveyor belt |
| Color sensor, TCS3200-type (S0-S3 on 8-11, OUT 12) [Verify: model] | Brick color |
| Servo (pin 13) | Rotates the chamber |
| Solenoid (pin 7) | Chamber trapdoor |
| 3D-printed parts | Conveyor ends and rollers, chamber, tracks, ramps, 9 chutes, drawers, motor and driver mounts |

## Software
- Arduino IDE, C++ (`Servo`, `SoftwareSerial`, `HUSKYLENS`)
- Fusion 360 for all mechanical parts; full assembly in `THE BRICKBOT.f3z`
- ClickUp for project management

| File | Purpose |
|---|---|
| [`BrickBotConveyorBelt.ino`](BrickBotConveyorBelt.ino) | Steps the belt and stops it when a brick reaches the chamber |
| [`BrickBotColorSorting.ino`](BrickBotColorSorting.ino) | Reads color, aims the chamber, fires the solenoid |
| `*.f3d`, `THE BRICKBOT.f3z` | CAD for every printed part |

## How to run
1. Print the parts from the `.f3d` files and assemble per `THE BRICKBOT.f3z`.
2. Set the HuskyLens protocol to UART and teach it a brick in Object Tracking mode.
3. Upload each sketch to its Arduino.
4. Power on and pour bricks into the bin. Sort time depends on how many bricks you add.

## Results
Sorts three colors and three sizes. Won CIJE Innovation Day 2026.

## Status
Working prototype. Next steps:
- More colors and sizes
- Identify any LEGO part with the Brickognize recognition API
- Stackable sorting layers for faster throughput
