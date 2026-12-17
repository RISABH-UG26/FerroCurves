# FerroCurves

FerroCurves is a KiCad hardware project for an STM32F030-based eight-channel interface board. The design combines an STM32F030C8T6 controller, RS-485 communication, protected power-down circuitry, and eight channel input/output sections.

<p align="center">
  <video src="https://raw.githubusercontent.com/RISABH-UG26/FerroCurves/master/FerroCurves-demo.mp4" controls="controls" muted="muted" style="max-width: 100%;">
    Your browser does not support the video tag.
  </video>
</p>

## Features

- STM32F030C8T6 microcontroller
- Eight channel interface sheet
- MAX3485 RS-485 transceiver
- Dedicated power-down and protection circuitry
- Gerber, drill, and job files ready for fabrication
- Organised KiCad 10 schematic hierarchy

## Repository contents

| Path | Description |
|---|---|
| `FerroCurves.kicad_sch` | Main schematic |
| `FerroCurves.kicad_pcb` | PCB layout |
| `FerroCurves.kicad_pro` | KiCad project configuration |
| `8_channel.kicad_sch` | Eight-channel interface sheet |
| `power_down.kicad_sch` | Power-down and protection sheet |
| `GBR/` | Gerber, Excellon drill, and fabrication job files |
| `FerroCurves.zip` | Exported project archive |
| `FerroCurves-demo.mp4` | Project demonstration video |
| `assets/` | README preview media |

## Open the project

1. Install [KiCad](https://www.kicad.org/) 10 or a compatible later release.
2. Clone or download this repository.
3. Open `FerroCurves.kicad_pro`.
4. Use the schematic and PCB editors to inspect or modify the design.

```bash
git clone https://github.com/RISABH-UG26/FerroCurves.git
cd FerroCurves
```

## Manufacturing

The fabrication output is in `GBR/`. Before submitting an order, review:

- Board outline and dimensions
- Copper, solder-mask, and silkscreen layers
- Drill sizes and through-hole/NPTH requirements
- Stack-up, finish, and impedance requirements
- Current ratings and trace widths
- Component availability and assembly tolerances
- Isolation, grounding, and protection suitability

Generate a fresh fabrication package from KiCad before manufacture if the source files have been changed.

## Project structure

```text
FerroCurves/
├── FerroCurves.kicad_sch
├── FerroCurves.kicad_pcb
├── FerroCurves.kicad_pro
├── 8_channel.kicad_sch
├── power_down.kicad_sch
├── FerroCurves.zip
├── FerroCurves-demo.mp4
├── GBR/
└── assets/
```

## Status

This is a hardware design repository, not a firmware or software repository. Verify the schematic, PCB layout, electrical ratings, and fabrication files before manufacturing or energising the board.

## Contributing

Contributions are welcome. Please open an issue for proposed changes and include schematic/PCB screenshots or test evidence where applicable.

## License

This project is licensed under the [MIT License](LICENSE).
