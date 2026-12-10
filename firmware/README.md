# AkiPad Firmware

This is KMK firmware running on a Seeed XIAO RP2040. `KMK/main.py` is the whole thing.

## How to flash it

1. Install CircuitPython on the XIAO RP2040. Hold BOOT, plug it in, then drag the CircuitPython `.uf2` onto the `RPI-RP2` drive. It comes back as `CIRCUITPY`.
2. Grab the KMK library from https://github.com/KMKfw/kmk_firmware and copy the `kmk` folder onto `CIRCUITPY`.
3. Copy `KMK/main.py` onto `CIRCUITPY`, replacing the one that's there.

It reboots on its own and you're good to go. If it doesn't show up, check the serial console, that's usually where it complains.
