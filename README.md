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

## Project Images

### Overall AkiPad

![Overall AkiPad](Media/MainPic.png)

### Parts

![Parts](Media/Parts.png)

### PCB

![PCB](Media/PCB.png)

### Schematics

![Schematic 1](Media/Schematic1.png)
![Schematic 2](Media/Schematic2.png)
![Schematic 3](Media/Schematic3.png)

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

- **First case:** designed in Fusion 360. Files are in `CAD/Case V1/` (`TopPart.step`, `Bottom Plate.step`, `MiddleBracket.step`, `RotaryEncoderDial.step`). Took me SO LONG because it was first time doing CAD since junior high.
- **New case:** built in Onshape. Files are in `CAD/Case V2/` (`Top Case.step`, `Bottom Case.step`, `Knob.step`,'AllPartsTogether.step' ). This case is much better than V1, it screws in from the bottom and it is much tigher and cleaner. It has a slight tilt for 'ergonomics'. 

## Firmware

Firmware is in `Firmware/main.py`. Right now it is set up for:

- 6-key macro layout
- dual encoder input
- OLED output
- onboard RGB effects

## Repository Structure

- `Firmware/` - KMK firmware
- `PCB/` - KiCad files
- `CAD/` - full CAD model, plus both cases (`Case V1/` from Fusion 360 and `Case V2/` from Onshape)
- `Production/` - `gerbers.zip` with the gerbers and drill files
- `Media/` - README images

## Notes

Images used in this README are stored in `Media/`:

- `MainPic.png`
- `Parts.png`
- `PCB.png`
- `Schematic1.png`
- `Schematic2.png`
- `Schematic3.png`
