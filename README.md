# 5V to 12V Boost Converter

Small boost converter board using the TI TPS61040. Steps 5 V up to ~11.9 V at up to ~50 mA.

![Layout](docs/layout-2d.png)
![3D render](docs/render-3d.png)

Schematic: [docs/schematic.pdf](docs/schematic.pdf)

## Design

- **Controller:** TPS61040DBVR (PFM, constant peak current control, up to 1 MHz)
- **Output voltage:** Vout = 1.233 V × (1 + R1/R2) = 1.233 × (1 + 866k/100k) ≈ **11.91 V**
- **Inductor:** 10 µH shielded (Isat 920 mA); worst-case peak current ≈ 0.5 A
- **Switching frequency:** ≈ 650 kHz max, ≈ 360 kHz at 50 mA
- **Max load:** ≈ 63 mA worst case (5 V in, 12 V out)

## Parts

| Ref | Part | Notes |
|---|---|---|
| U1 | TI TPS61040DBVR | Boost converter, SOT-23-5 |
| L1 | Sunlord SWPA3015S100MT | 10 µH shielded power inductor |
| D1 | onsemi MBR0530T1G | 30 V 0.5 A Schottky |
| C1, C2 | Samsung CL21A106KAYNNNE | 10 µF 25 V X5R 0805 (input / output) |
| C3 | Murata GRM1885C1H100JA01D | 10 pF C0G 0603 (feedforward) |
| R1 | Yageo RC0603FR-07866KL | 866 kΩ 1% 0603 |
| R2 | Yageo RC0603FR-07100KL | 100 kΩ 1% 0603 |
| J1, J2 | Degson DG301-5.0-02P | 2-pin 5.0 mm screw terminals (in / out) |

## Layout notes

- SW node (L1, D1, U1 pin 1) kept small to limit radiated noise
- D1 → C2 → U1 GND hot loop kept tight with a direct top-layer ground return
- Feedback network (R1, R2, C3) placed away from L1 and the SW node, surrounded by ground
- Solid bottom GND pour with stitching vias; all vias tented

## Status

- [x] Schematic and 2-layer PCB designed in Altium
- [ ] Ordered
- [ ] Assembled and tested
