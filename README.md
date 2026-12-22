# AkiPad V1

This is my custom macro pad project built around the Seeed Studio XIAO RP2040.  
It has a compact 6-key layout, two rotary encoders, a 0.91" OLED, and RGB lighting.

I built this hackpad to start learning about PCB design and CAD. I also wanted to use the keys to somehow make my photography editing workflow quicker, not exactly sure how yet, but I'll figure it out soon enough.

This was my first ever end-to-end project where I designed both the PCB and the CAD! It was possibly the most fun project I've done. I loved taking the time to figure things out and really push the limits of the Hackpad kit to get the most out of it. Thank you, Hack Club, for this amazing opportunity!!

## Features

- 6 MX-style mechanical switches
- 2 EC11 rotary encoders
- 0.91" I2C OLED display (128x32)
- 6 SK6812 MINI-E RGB LEDs
- Custom 2-layer PCB designed in KiCad
- Custom case: first designed in Fusion 360, new case built in Onshape
- KMK-based firmware configuration

## Matrix

Since I really wanted to have two rotary encoders but ran out of pins, I used this rogue method called the [Japanese duplex matrix](https://kbd.news/The-Japanese-duplex-matrix-1391.html). It's different from the usual matrix because the diode directions are swapped, which let me have pins for the rotary encoders.

## Project Images

### Overall AkiPad

![Overall AkiPad](assets/MainPic.png)

### Version 1 of the case

My first case, made in Fusion 360.

![V1 case](assets/V1_Case.png)
![V1 layout in Fusion](assets/V1_Layout.png)

### Parts

![Parts](assets/Parts.png)

### PCB

![PCB](assets/PCB.png)

### Schematics

![Schematic 1](assets/Schematic1.png)
![Schematic 2](assets/Schematic2.png)
![Schematic 3](assets/Schematic3.png)

## Bill of Materials (BOM)

| Item | Quantity | Description |
| :--- | :---: | :--- |
| MCU | 1 | Seeed Studio XIAO RP2040  |
| Switches | 6 | MX-Style Mechanical Switches |
| Keycaps | 6 | White Blank DSA Profile Keycaps |
| Encoders | 2 | EC11 Rotary Encoders |
| OLED Display | 1 | 0.91" I2C OLED (Pinout: GND-VCC-SCL-SDA) |
| Diodes | 8 | 1N4148 Through-hole Diodes |
| LEDs | 6 | SK6812 MINI-E RGB NeoPixels |
| Screws | 4 | M3x16mm Socket Head Cap Screws |
| Inserts | 4 | M3 Brass Heat-Set Inserts (5mm OD, 4mm Length) |
| PCB | 1 | Custom 2-Layer AkiPad PCB |
| Feet | 4 | Adhesive rubber bumpons (optional) |
| Soldering Iron | 1 | Still trying to find one |

## Case

- **First case:** designed in Fusion 360. The V1 case files aren't in the repo anymore, but they're still in the git history (pictured above). Took me SO LONG because it was first time doing CAD since junior high.
- **New case:** built in Onshape. The full model is `cad/AkiPad_v2.step`, and the print-ready STLs are in `production/` (`top case.stl`, `bottom case.stl`, `knob.stl`). This case is much better than V1, it screws in from the bottom and it is much tighter and cleaner. It has a slight tilt for 'ergonomics'. 

## Firmware

Firmware is in `firmware/KMK/main.py`. Right now it is set up for:

- 6-key macro layout
- dual encoder input
- OLED output
- onboard RGB effects

## Repository Structure

- `assets/` - README images
- `cad/` - full CAD model of the current case (`AkiPad_v2.step`)
- `firmware/` - KMK firmware (`KMK/main.py`) and flashing steps (`README.md`)
- `pcb/` - KiCad files, with the custom libraries in `pcb/libraries/`
- `production/` - `gerbers.zip` (gerbers and drill files), `main.py` (firmware) and the case STLs (`top case.stl`, `bottom case.stl`, `knob.stl`)

## Notes

Images used in this README are stored in `assets/`:

- `MainPic.png`
- `V1_Case.png`
- `V1_Layout.png`
- `Parts.png`
- `PCB.png`
- `Schematic1.png`
- `Schematic2.png`
- `Schematic3.png`
