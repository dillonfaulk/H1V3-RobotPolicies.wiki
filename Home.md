# H1V3 Robot Policies

This project collects reinforcement-learning locomotion policies, training code, and simulation-validated checkpoints for four open-source robots: **asimov-1**, **v1x1**, **BDX-R**, and **Microduck**.

> **Start with the training stack.** These policies were trained in two different simulators and are not interchangeable. asimov-1, v1x1, and BDX-R use NVIDIA Isaac Lab; Microduck uses mjlab (MuJoCo Warp).

For the complete project documentation—including detailed training history, validation results, commands, and known limitations—see the [repository README](https://github.com/dillonfaulk/H1V3-RobotPolicies/blob/main/README.md).

## Policies at a glance

| Robot | Available policies | Training stack | Notes |
|---|---|---|---|
| [asimov-1](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/checkpoints/asimov1) | Omnidirectional walking; fall recovery | Isaac Lab | Walking uses PPO + AMP. The phase machine combines walking and recovery; its latest measured recovery-to-walking handoff success is 90% (36/40) in simulation. |
| [v1x1](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/checkpoints/v1x1) | Omnidirectional velocity walking; single-vector walking | Isaac Lab | The velocity policy is used by the ROS 2 keyboard teleop bridge. |
| [BDX-R](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/checkpoints/bdxr) | Flat-ground velocity walking | Isaac Lab | Plain PPO; the included checkpoint is validated in simulation. |
| [Microduck](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/microduck) | VelStand walk/get-up; right- and left-foot ball kick; precision stepping; waypoint navigation | mjlab | Policies and missions are simulation-validated, not hardware-tested. |

The [checkpoint index in the README](https://github.com/dillonfaulk/H1V3-RobotPolicies#policy-index) lists observation/action dimensions, control rates, checkpoint paths, and validation status.

## Choosing and using a checkpoint

- **Isaac Lab policies:** use the project-specific assets and tasks with Isaac Lab `v3.0.0-beta2.patch1`. The README explains how to restore the `isaaclab/` tree into a fresh Isaac Lab checkout and how to install BDX-R separately.
- **Microduck policies:** use the mjlab-based workflow described in [`microduck/velstand/README.md`](https://github.com/dillonfaulk/H1V3-RobotPolicies/blob/main/microduck/velstand/README.md); the Isaac Lab setup does not apply.
- **Portable inference:** most validated Isaac Lab checkpoints include `.pt`, `.safetensors`, and `.onnx` exports. Check each checkpoint's metadata before deployment: some asimov-1 fall-recovery checkpoints require observation normalization, and that normalization is not baked into their ONNX exports. Microduck ONNX policies have their normalizer baked in.
- **Hardware caution:** results described here are simulation validation unless the project documentation explicitly says otherwise. Do not treat a simulation result as a hardware safety or performance guarantee.

## Repository map

- [`isaaclab/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/isaaclab) — Isaac Lab task definitions, robot assets, and training/play/teleop scripts.
- [`checkpoints/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/checkpoints) — Isaac Lab checkpoint files and exports.
- [`bdxr/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/bdxr) — BDX-R package and scripts.
- [`microduck/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/microduck) — mjlab policies, configs, mission supervisors, and evaluation notes.
- [`ros2_packages/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/ros2_packages) — ROS 2 robot description and related files.
- [`tools/`](https://github.com/dillonfaulk/H1V3-RobotPolicies/tree/main/tools) — checkpoint conversion and ONNX export utilities.

## Important limitations

- The repository is a training and continuity snapshot, not a polished release.
- Isaac Lab policies depend on the pinned simulator version; newer versions may require compatibility changes.
- Microduck policies and missions are simulation-only and have not been tested on the physical robot.
- PyTorch `.pt` checkpoints use pickle-based serialization. Only load checkpoint files from sources you trust; prefer `.safetensors` for safer weight loading.
