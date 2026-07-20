# Gripper — custom parallel-jaw end effector

The end effector used for the tray pick-and-place task: a parallel-jaw gripper mounted on the [SO-101](https://github.com/TheRobotStudio/SO-ARM100) follower arm, with a gripper-mounted camera for close-up visual feedback.

## Files

| Path | What it is |
| --- | --- |
| [`3mf/Rail-Pick-Place-Tray.3mf`](3mf/Rail-Pick-Place-Tray.3mf) | Print-ready 3MF project for the tray/rail pick-and-place setup (slicer project with plates, orientation, and settings). |
| `stl/` | STL meshes for each printable part. **← Add the gripper STL files here.** |

> Printing: open the `.3mf` in your slicer (Bambu Studio / PrusaSlicer / OrcaSlicer) — it carries plate layout and print settings. If you only need raw meshes, use the STL files in `stl/`.

## Printing notes

*(To be filled in: recommended material, layer height, infill, supports, and any hardware — fasteners, springs, servo — needed for assembly.)*

## Attribution & inspiration

This gripper design was informed by prior open-source work, in particular:

- **[norma-core](https://github.com/norma-core/norma-core)** — a modular **parallel-jaw gripper for the SO-101** (`hardware/pgripper/`), released under the MIT license. Reference drawing: [Gripper_ElRobot.pdf](https://github.com/norma-core/norma-core/blob/main/hardware/pgripper/Gripper_ElRobot.pdf). Thanks to the norma-core project for open-sourcing their hardware.
- **[SO-ARM100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100)** — the arm and its stock gripper mounting interface.

If you reuse or remix these files, please preserve attribution to the upstream projects above.
