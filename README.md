# 5 V timer flasher

A two-layer, through-hole NE555P oscillator. Feed J1 pin 1 with regulated +5 V; pin 2 is ground. No firmware is required. Check the DIP notch, C1 polarity and LED cathode before applying power. This revision has not been built or measured.

| Reference | Part | Purpose |
|---|---|---|
| J1 | 2-pin 2.54 mm header | Power input |
| U1 | NE555P, DIP-8 | Timer |
| R1, R2 | 10 kOhm, 68 kOhm | Charge and discharge timing |
| C1 | 10 uF electrolytic, rated at least 10 V, 2.5 mm pitch | Timing capacitor; positive lead to TIMING |
| C2 | 10 nF ceramic, 2.5 mm pitch | Control pin bypass |
| C3 | 100 nF ceramic, 2.5 mm pitch | Supply bypass |
| R3, D1 | 1 kOhm, 5 mm red LED | Output indicator; cathode to ground |

C1 charges through R1 and R2, then discharges through R2 and U1 pin 7. Nominal high time is 0.693*(R1+R2)*C1 = 0.54 s; nominal low time is 0.693*R2*C1 = 0.47 s. Actual timing depends on component tolerances and leakage. With a scope referenced to J1 pin 2, compare U1 pin 3 (square wave) and C1 positive (charging and discharging between roughly 1.7 V and 3.3 V). Replacing C1 with 4.7 uF approximately doubles the flash rate.

## Rev B layout

The circuit, component values and board outline are unchanged from Rev A. All traces are on the top layer; the bottom layer is a continuous ground pour with thermal reliefs and no signal routing. No vias are required.

| Routed copper path | Rev A | Rev B |
|---|---:|---:|
| C3 supply pad to U1 pin 8 (VCC) | 6.51 mm | 4.07 mm |
| C1 positive to U1 pin 2 (TRIG) | 18.54 mm | 4.00 mm |
| C1 positive to U1 pin 6 (THRES) | 28.63 mm | 12.67 mm |

KiCad 10.0.8: ERC reported no errors or warnings; DRC reported no violations, unconnected pads or schematic parity issues.

Reference: Texas Instruments, xx555 Precision Timers datasheet, Astable Operation.
