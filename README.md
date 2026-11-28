# Three-Tank Level Control and Pump Sequencing

An industrial automation project developed using Factory I/O and Control I/O. This repository preserves the original simulation scenes, control-logic diagrams, and a demonstration recording.

## Project files

| Folder | Contents |
|---|---|
| `Factory-IO/` | Native Factory I/O saved scenes (`.factoryio`) |
| `Control-IO/` | Native Control I/O diagrams (`.controlio`) |
| `Demo/` | Recorded demonstration video |
| `Documentation/` | Project notes and implementation details |

## Software environment

- Factory I/O scene file metadata: version 2.5.10
- Control I/O project file metadata: version v1.0.0

The original applications were used in a Windows environment. The native project files are included for inspection or reopening in a compatible Windows installation; they are not directly executable on macOS.

## Control-logic contents

The main `tank.controlio` diagram contains:
- An intermediate tank level input
- An overhead tank level input
- Less-than and greater-than comparison blocks
- SR (set-reset) logic blocks
- Assign blocks
- Outputs labelled `sump fill valve` and `intermediate fill valve`

The additional `Diagram1.controlio` diagram contains memory signals labelled:
- `M_FillIntermediate`
- `M_FillHigh`
- `Pump_Run`

It also includes a low-level setting labelled `LowLevel = 30` and a tank level input labelled `Tank 0 (Level Meter)`.

These descriptions are based on the saved project files. Refer to the diagrams and demonstration for the complete implementation context.

## Factory I/O scenes

Two native scene files are preserved:
- `Level Control.factoryio`
- `TANK.factoryio`

## Demonstration

See `Demo/three-tank-demo.mp4` for the recorded system demonstration.

## Reopening the project

1. Use a compatible Windows computer with Factory I/O and Control I/O installed.
2. Open the relevant `.factoryio` scene in Factory I/O.
3. Open the `.controlio` diagrams in Control I/O.
4. Check the I/O mapping and connected driver configuration before running the simulation.

## Notes

- The project files are included in their original formats.
- This repository documents the saved project artifacts; it does not claim that the simulation can be run on macOS.
- Do not upload license certificates, private keys, passwords, or other credentials.
