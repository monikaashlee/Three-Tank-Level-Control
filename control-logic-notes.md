# Control Logic Notes

## Main diagram: `tank.controlio`

The saved diagram contains 20 nodes and 20 links. The node labels and function-block identifiers show the following elements:

- Intermediate level meter input (memory-mapped address 3)
- Overhead level meter input (memory-mapped address 5)
- Less-than and greater-than comparison blocks
- Two SR function blocks
- Assign function blocks
- Sump fill valve output (memory-mapped address 0)
- Intermediate fill valve output (memory-mapped address 2)

## Additional diagram: `Diagram1.controlio`

The saved diagram contains:
- `M_FillIntermediate` memory bit
- `M_FillHigh` memory bit
- `Pump_Run` memory bit
- `LowLevel = 30` integer setting
- `Tank 0 (Level Meter)` input
- A less-than comparison block

The saved file contains no connection/link records in this diagram. The notes therefore describe the elements present in the file without assuming additional wiring.

## Important

Confirm the intended sequence, thresholds, interlocks, and I/O mapping against the original assignment/report or a working Windows installation before treating this as a complete operating specification.
