# STM32 Dev Board (KiCad)

A two-layer STM32 development board with USB, laid out in KiCad. It's based on the Black Pill idea: a small STM32 board with a crystal, USB connector, SWD header and all the pins broken out. I built this to learn the full PCB flow, from schematic to routing.

![3D render](docs/board_3d.png)

## About the project

I followed a KiCad 6 tutorial on YouTube for the overall design and worked through each stage myself in KiCad. Link to the video is in the credits at the bottom.

**What's on the board**
- STM32 microcontroller (STM32F103C8T6)
- Decoupling capacitors on every power pin
- External crystal with load capacitors
- USB connector for USB device mode
- SWD header for programming and debugging
- Boot/reset switches and the boot configuration pins
- Power supply section with a 3.3 V regulator
- Pin headers for the GPIOs
- Mounting holes

**Board details**
- Layers: 2
- Size: 44 x 37.5 mm
- KiCad version: 10.0.8

## How I went about it

1. **Schematic.** Started with the STM32 and its decoupling, then added the boot pins, crystal, USB, power supply and connectors. Checked pin functions against the datasheet and the STM32CubeIDE pinout view.
2. **ERC and annotation.** Ran the electrical rules check, fixed the warnings and annotated all the parts.
3. **Footprints.** Assigned a footprint to every symbol, then swapped a few and added 3D models.
4. **Placement.** Put the MCU first, then the decoupling caps right next to the power pins, then the crystal close to the oscillator pins. After that the USB and SWD connectors, switches, and the power supply section.
5. **Board outline and mounting holes.**
6. **Routing.** Decoupling and crystal first, then signals, then power. Kept the USB lines short.
7. **DRC and finishing touches.** Cleaned up the silkscreen and ran the design rules check.

## Repo layout

```
hardware/    KiCad project (.kicad_pro, .kicad_sch, .kicad_pcb, libraries)
docs/        schematic PDF, 3D render, photos
bom/         BOM and placement (CPL) files
```


## Manufacturing

I haven't fabricated this board. It's a design-only project, so there are no Gerber, drill or assembly files in the repo.

## Status

- Design complete (schematic, layout and routing). ERC and DRC pass with no errors. Not fabricated, so the hardware is untested.


## What I learned

- **Datasheets over symbols.** I checked the datasheet for the USB, crystal, boot and SWD pins instead of trusting the symbol.
- **Decoupling caps go right next to the power pins.** Placing and routing them first kept the layout clean.
- **Crystal and USB layout need care.** Short traces, the crystal close to the MCU, and D+/D- kept away from noisy signals.
- **Check every footprint against its datasheet.** One wrong pin order would make the board useless.
- **ERC and DRC warnings each need to be understood.** For example, power pins need a PWR_FLAG, and clearances must match what a fab can make.
- **A two-layer board needs a plan for ground.** I used a ground pour to keep the return paths solid.

## Credits

Based on the KiCad 6 STM32 Black Pill PCB tutorial on YouTube: https://www.youtube.com/watch?v=aVUqaB0IMh4

Component libraries and 3D models come from the KiCad standard libraries and the manufacturers' footprints where noted.

## License

MIT, see the LICENSE file.
