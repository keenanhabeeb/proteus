# Proteus

**Keenan Habeeb — a phone-sized stealth computer I designed and built**

![Proteus enclosure in Blender — top shell, iteration 13](proteus-enclosure-cad.jpg)

## What it is

Proteus is a complete computer roughly the size of a phone, just thicker. I designed the whole device, integrated every system, and built it to be carried and used anywhere without a desk, monitor, or outlet.

## Hardware

- **Raspberry Pi 5** (8GB) with active cooler
- **PiSugar battery board + 5000mAh battery** — untethered power
- **AI camera** on one end of the back panel — intended for facial recognition during red-team work, e.g. identifying security personnel in a building (concept in progress, not finished)
- **Infrared camera** on the opposite end of the back panel — for seeing in dark areas and finding heat sources such as servers
- Both cameras also serve for quick capture of sensitive information in the field
- **Bluetooth keyboard** for input — wireless also means it can tether to other devices in the area, not just Proteus
- **Xreal AR glasses** as the display — the screen lives on my face, not on the device
- **USB-C splitter to HDMI + HDMI to micro-HDMI adapters** — the display chain that connects the glasses to the Pi
- Swappable microSD cards as the operating system layer

![Proteus hardware — Pi 5, battery board, and camera ribbons](proteus-hardware.jpg)

## Enclosure

I designed the case in Blender and iterated it until the hardware fit the way I wanted: the top shell reached **iteration 13** (`proteus-top-13.stl`) and the bottom shell **iteration 30** (`bottom-30.stl`). Thirty revisions of a bottom shell is what fitting a battery, two cameras, cooling, and ports into a phone-sized footprint actually takes.

## Software

Three operating systems, ready on separate cards, swapped by task:

1. **RF/radio Linux distribution** — spectrum and signal work
2. **Kali Linux** — security testing in my own lab
3. **Game emulator** — built in for discretion: swap the card and the device is just a game machine

I set up ease-of-access shortcuts across the systems so switching contexts stays fast in the field.

## Companion computer for field tools

Proteus was also built to work alongside my Flipper Zero and other field devices that need a real computer behind them. Example workflow from my own lab: the Flipper captures a Wi-Fi handshake during a deauth test against my own network, then Proteus running Kali does the heavy lifting — cracking the captured handshake with John the Ripper. The handheld captures; Proteus computes.

## Why I built it

I wanted one device that could do field diagnostics, RF work, security lab practice, and general computing — without a laptop bag. Proteus was designed as a stealth computer for penetration testing practice on my own equipment.

## Skills demonstrated

- Embedded Linux system integration (Pi 5 + battery + dual cameras)
- Blender enclosure design through 30+ iterations
- Power budgeting for portable battery operation
- Multi-OS deployment on swappable media
- AR display integration
- Designing a complete device from concept to working hardware
