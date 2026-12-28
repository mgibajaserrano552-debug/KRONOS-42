# KRONOS-42

A 42-key handwired split ergonomic keyboard (21 keys per half) based on the Polydactyl layout from [KLOR](https://github.com/GEIGEIGEIST/KLOR). It uses a stacked 3 mm laser-cut acrylic case, two ST7735 color LCDs, and Azoteq TPS43 touchpads on both halves.

![3D model top view](docs/media/top-view.png)

## Specs
- **Layout:** 42 keys (21 per side), column-staggered (KLOR Polydactyl inspired)
- **Build:** Handwired using 30 AWG silicone wire and Kailh MX hotswap sockets (secured with silicone)
- **Case:** Stacked 3 mm laser-cut acrylic with 3D-printed parts designed in Fusion 360
- **Displays:** 2x 0.96" IPS TFT LCDs (80x160 RGB, ST7735, SPI)
- **Pointing:** 2x Azoteq TPS43-201A-S capacitive touchpads (XY gestures, IQS572)
- **Interconnect:** USB-C to USB-C via 6-pin screw-mount USB 3.1 female sockets
- **MCU & Firmware:** 2x Raspberry Pi Pico (16 MB Flash), planned QMK support

## Build Status
- [x] Fusion 360 3D design
- [x] Bill of Materials (BOM)
- [ ] Laser cutting 3 mm acrylic layers
- [ ] Handwiring and mounting screens/touchpads
- [ ] QMK firmware and keymap
- [ ] Build log with actual photos

## Repository Layout
- `case/` — Fusion 360 files (`.f3d`/`.step`), DXF/SVG files for laser cutting, and 3D-printed parts *(coming soon)*
- `docs/BOM.md` — Parts list and quantities
- `docs/links-de-compra.md` — Links where I sourced the components
- `docs/media/` — 3D renders and future build photos
- `firmware/` — QMK config and pinout diagram *(coming soon)*

## Credits
- Polydactyl layout inspired by **[KLOR](https://github.com/GEIGEIGEIST/KLOR)** by GEIGEIGEIST.
