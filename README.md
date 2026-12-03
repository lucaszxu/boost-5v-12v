# 5V to 12V Boost Converter

Small boost converter board using the TI TPS61040. Steps 5V up to ~11.9V at up to ~50 mA.

![Layout](docs/layout-2d.png)
<br>
![3D render](docs/render-3d.png)

Schematic: [docs/schematic.pdf](docs/schematic.pdf)

## Design

- **Controller:** TPS61040DBVR [(Link)](https://www.ti.com/lit/ds/symlink/tps61041.pdf)
- **Output voltage:** ≈ **11.91 V**
- **Switching frequency:** ≈ 650 kHz max, ≈ 360 kHz at 50 mA
- **Max load:** ≈ 75 mA worst case

Calculations are listed under "Calculations," below

## Parts

- Parts primarily found using Mouser
- Calculations for certain parts are listed under "Calculations," below

| Ref | Part | Notes |
|---|---|---|
| U1 | TI TPS61040DBVR | Boost converter |
| L1 | Sunlord SWPA3015S100MT | 10 µH shielded power inductor |
| D1 | onsemi MBR0530T1G | 30 V 0.5 A Schottky Diode |
| C1, C2 | Samsung CL21A106KAYNNNE | 10 µF 25 V X5R 0805 (C in / C out) |
| C3 | Murata GRM1885C1H100JA01D | 10 pF C0G 0603 (feedforward) |
| R1 | Yageo RC0603FR-07866KL | 866 kΩ 1% 0603 |
| R2 | Yageo RC0603FR-07100KL | 100 kΩ 1% 0603 |
| J1, J2 | Degson DG301-5.0-02P | 2-pin 5.0 mm screw terminals for input / output |

## Other Notes

- 2 layer board with 2 GND pours on both layers
- All vias are tented (1B Altium)
- Traces for current carrying traces (+5V, +12V, SW) are 0.5mm wide. Feedback and signal traces are 0.25mm wide.
- GND pours directly connect to all vias and use thermal reliefs for pads
- Layout done from scratch following the datasheet's general layout guidelines

## Calculations

Formulas are from the TI datasheet

Chose **R2** = 100k off of datasheet guideline R2 < 200k\
To find **R1**: Vout = 1.233V * (1 + R1/R2) --> R1 = (12V/1.233V - 1) × 100k = 873k ≈ 866k (standard resistor value)

**Inductor, L1:** 10 µH shielded (Isat 920 mA), as recommended by datasheet\
Ipeak = 400 mA + Vin/L × 100ns = 400 mA + (5V × 100ns)/10µH = 450 mA

**Switching frequency:** ≈ 650 kHz max, ≈ 360 kHz at 50 mA\
max: fsmax = Vin × (Vout - Vin)/(Ipeak × L × Vout) = 648 kHz\
nominal at 50 mA: fs(Iload) = 1 × Iload × (Vout - Vin + Vd)/(Ipeak^2 × L) = 2 × 50mA × (12V - 5V + 0.3V)/((450mA)^2 * 10µH) = 360 kHz

**Max load:** Iload(max) = η × Ipeak × Vin / (2 × Vout) = 0.8 × 0.45A × 5V / (2 × 12V) = 75 mA

**CFF (aka C3):** 1 / (2π × fs/20 × R1) = 1 / (2π × 360kHz/20 × 866k) = 10 pF

## Acknowledgements

- Learned techniques from various Phil's Lab YouTube videos
