# Results and Photos

This page collects the key measured and simulated results for the M2N7000 source-follower project, and references the photos/screenshots used in the report.

## Comparison of Theory, Simulation, and Hardware

| Parameter | Theory | Simulation (PSpice) | Hardware (Breadboard) |
|---|---:|---:|---:|
| Gate Voltage, VG | 3.333 V | 3.333 V | ~3.3 V |
| Drain-Source Voltage, VDS | 8.39 V | 7.11 V | 7.14 V |
| Voltage Gain, Av | 0.85 | 0.853 | 0.86 |

Notes:
- Values are taken from the project report screenshots and simulation schematic included in this repository.
- The source-follower (common-drain) topology yields a voltage gain slightly less than unity; the circuit's strength is buffering (high input, low output impedance).

## Photos and Screenshots

Below are the images referenced in the report. Place the actual image files in `docs/images/` with the filenames used below.

Figure: Breadboard hardware implementation

![Breadboard hardware implementation](images/figure4-2-breadboard.jpg)

Figure: PSpice simulation schematic

![PSpice simulation schematic](images/figure4-1-spice.png)

Figure: Oscilloscope (simulation vs hardware)

![Oscilloscope simulation output](images/figure4-3-oscope.jpg)

![Oscilloscope hardware output](images/figure4-4-oscope-hardware.jpg)


## How to reproduce and add images

1. Add the actual photos/screenshots into `docs/images/` using the filenames referenced above.  Typical source names from the report are:
   - `figure4-2-breadboard.jpg` (breadboard photo)
   - `figure4-1-spice.png` (PSpice schematic)
   - `figure4-3-oscope.jpg` (oscilloscope simulation photo)
   - `figure4-4-oscope-hardware.jpg` (oscilloscope hardware photo)
2. Commit the images and they will render inline in this markdown.

If you want, I can also add the actual images you provided (I'll upload them into `docs/images/`) — tell me to proceed and confirm the filenames you prefer, or I can use the filenames above.