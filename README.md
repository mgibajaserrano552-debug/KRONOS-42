# KRONOS-42

A 42-key handwired split ergonomic mechanical keyboard (21 keys per half) inspired by the Polydactyl layout from [KLOR](https://github.com/GEIGEIGEIST/KLOR). It features a stacked 3 mm laser-cut acrylic case, dual ST7735 color LCDs, and Azoteq TPS43 capacitive touchpads on both halves.

![KRONOS-42 3D model top view](docs/media/top-view.jpg)

## Specs
- **Layout:** 42 keys (21 per side), column-staggered (KLOR Polydactyl inspired)
- **Build:** Handwired using 30 AWG silicone wire and Kailh MX hotswap sockets (secured with silicone)
- **Case:** Stacked 3 mm laser-cut acrylic with 3D-printed mounts designed in Fusion 360 (M2 through-bolts and nuts, no standoffs)
- **Displays:** 2x 0.96" IPS TFT LCDs (80x160 RGB, ST7735, SPI)
- **Pointing:** 2x Azoteq TPS43-201A-S capacitive touchpads (XY gestures, IQS572)
- **Interconnect:** USB-C to USB-C via 4-pin screw-mount USB 3.1 female sockets
- **MCU & Firmware:** 2x Raspberry Pi Pico (16 MB Flash, RP2040), planned QMK support

## Build Status
- [x] Fusion 360 3D design (`.f3d` and `.step`)
- [x] Laser-cut acrylic layer files (`.dxf`) and 3D-print mount (`.3mf`)
- [x] Bill of Materials (Excel & component reference photos)
- [ ] Laser cutting 3 mm acrylic layers
- [ ] Handwiring and mounting screens/touchpads
- [ ] QMK firmware and keymap
- [ ] Build log with real photos

## Repository Layout
- `case/fusion360/` — Native Fusion 360 (`.f3d`) and universal (`.step`) full assembly files
- `case/acrylic-layers/` — 3 mm acrylic laser-cut files (`.dxf`)
- `case/3d-print/` — 3D-printable touchpad mount (`.3mf`)
- `docs/bom/` — Excel Bill of Materials (`KRONOS-42_BOM.xlsx`) and component photos
- `docs/media/` — 3D renders and future build photos
- `firmware/` — QMK config and pinout diagram *(coming soon)*

## Credits
- Polydactyl layout inspired by **[KLOR](https://github.com/GEIGEIGEIST/KLOR)** by GEIGEIGEIST.
