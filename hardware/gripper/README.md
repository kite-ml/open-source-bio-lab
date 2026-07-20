# Gripper — custom parallel-jaw end effector

The end effector used for the tray pick-and-place task: a parallel-jaw gripper mounted on the [SO-101](https://github.com/TheRobotStudio/SO-ARM100) follower arm, with a gripper-mounted camera for close-up visual feedback.

## Files

| Path | What it is |
| --- | --- |
| [`3mf/Rail-Pick-Place-Tray.3mf`](3mf/Rail-Pick-Place-Tray.3mf) | Print-ready 3MF project for the tray/rail pick-and-place setup (slicer project with plates, orientation, and settings). |
| [`stl/Gripper_Base_5.0in_rails.stl`](stl/Gripper_Base_5.0in_rails.stl) | Gripper base with 5.0 in centered side rails. |
| [`stl/Gripper_Base_4.5in_rails.stl`](stl/Gripper_Base_4.5in_rails.stl) | Gripper base with 4.5 in centered side rails (shorter-rail variant). |
| [`stl/Gripper_Jaw_Plate_Rail_Teeth.stl`](stl/Gripper_Jaw_Plate_Rail_Teeth.stl) | Jaw plate with a toothed rail gripping surface. |

Print one base (pick the rail length that fits your workspace) plus the jaw plate(s).

> Printing: open the `.3mf` in your slicer (Bambu Studio / PrusaSlicer / OrcaSlicer) — it carries plate layout and print settings. If you only need raw meshes, use the STL files in `stl/`.

## Printing notes

*(To be filled in: recommended material, layer height, infill, supports, and any hardware — fasteners, springs, servo — needed for assembly.)*

## Attribution & inspiration

This gripper design was informed by prior open-source work, in particular:

- **[norma-core](https://github.com/norma-core/norma-core)** — a modular **parallel-jaw gripper for the SO-101** (`hardware/pgripper/`), released under the MIT license. Reference drawing: [Gripper_ElRobot.pdf](https://github.com/norma-core/norma-core/blob/main/hardware/pgripper/Gripper_ElRobot.pdf). Thanks to the norma-core project for open-sourcing their hardware.
- **[SO-ARM100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100)** — the arm and its stock gripper mounting interface.

If you reuse or remix these files, please preserve attribution to the upstream projects above.
