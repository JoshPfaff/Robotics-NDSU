# Robotics-NDSU

This repository contains coursework, exercises, reports, and Webots simulations for the NDSU robotics course. It is organized as a collection of lab folders and Git submodules.

The projects demonstrate:

- Git and repository workflow basics
- Encoder behavior and velocity estimation
- PID and on/off control
- UAV altitude, attitude, position, and surveillance control
- Robotic-arm forward kinematics, inverse kinematics, and pick-and-place tasks

## Repository Structure

| Path | Description |
| --- | --- |
| [`example_pid_control/`](example_pid_control/) | Example Webots worlds for on/off control and PID control, including noise and integral-windup cases. |
| [`lab1_git/`](lab1_git/) | Git exercise containing a list of participant names. |
| [`lab2_encoder_JoshPfaff/`](lab2_encoder_JoshPfaff/) | Encoder exercises for quadrature, absolute, and Gray-code encoders. |
| [`lab3_uav_g5/`](lab3_uav_g5/) | UAV control simulations for altitude, roll/pitch/yaw, position, and surveillance. |
| [`lab4_robotic_arm_g5/`](lab4_robotic_arm_g5/) | UR10e robotic-arm forward and inverse kinematics and a simulated pick-and-place application. |
| [`Lab 2 Report/`](Lab%202%20Report/) | Lab 2 report and associated lecture material. |
| [`Lab 3 Report/`](Lab%203%20Report/) | Lab 3 report and associated lecture material. |
| [`Lab 4 Report/`](Lab%204%20Report/) | Lab 4 report and associated lecture material. |

The `example_pid_control`, `lab1_git`, `lab2_encoder_JoshPfaff`, `lab3_uav_g5`, and `lab4_robotic_arm_g5` folders are Git submodules. The report folders contain source Word documents, PDF reports, or supporting lecture PDFs.

## Prerequisites

- [Webots](https://cyberbotics.com/) R2023a or newer
- Python 3
- Python packages used by the larger projects:
  - `numpy`
  - `scipy`
  - `matplotlib`

Some controllers are run from inside Webots and use modules provided by the Webots Python API, such as `controller.Robot` and `controller.Supervisor`.

## Getting the Repository

Clone the repository with submodules:

```powershell
git clone --recurse-submodules https://github.com/JoshPfaff/Robotics-NDSU.git
cd Robotics-NDSU
```

If it was cloned without submodules, initialize them with:

```powershell
git submodule update --init --recursive
```

Optional Python package installation:

```powershell
py -m pip install numpy scipy matplotlib
```

## Running a Webots Project

1. Open Webots.
2. Open a `.wbt` world file in `worlds/`.
3. Confirm that the Robot or Supervisor controller in the scene uses the matching Python folder under `controllers/`.
4. Use Webots **Run** to start the simulation.

## Labs

### PID Control Examples

Open one of the worlds in [`example_pid_control/worlds/`](example_pid_control/worlds/):

- On/off horizontal-axis control
- PID control on horizontal and vertical axes
- PID control with sensor noise
- PID control with integral windup

The PID implementation is in [`example_pid_control/controllers/webots_pid_controller/pid_controller.py`](example_pid_control/controllers/webots_pid_controller/pid_controller.py).

### Lab 2: Encoders

[`lab2_encoder_JoshPfaff/`](lab2_encoder_JoshPfaff/) contains encoder homework for:

- [`homework21.py`](lab2_encoder_JoshPfaff/homework21.py): quadrature encoder velocity calculation
- [`homework22.py`](lab2_encoder_JoshPfaff/homework22.py): absolute encoder decoding
- [`homework23.py`](lab2_encoder_JoshPfaff/homework23.py): Gray-code absolute encoder decoding

Additional coursework files include `homework21EC.py` and the Lab 2 report PDF.

### Lab 3: UAV Control

[`lab3_uav_g5/worlds/`](lab3_uav_g5/worlds/) contains four simulation worlds:

- Altitude control
- Roll, pitch, and yaw control
- Position control
- Surveillance

Each world has a corresponding controller folder under [`lab3_uav_g5/controllers/`](lab3_uav_g5/controllers/). Supervisor controllers and PID implementations are included for the course exercises.

### Lab 4: Robotic Arm

[`lab4_robotic_arm_g5/`](lab4_robotic_arm_g5/) focuses on a UR10e arm:

- `1.fwd_kin.wbt`: forward kinematics
- `2.inv_kin.wbt`: inverse kinematics
- `3.pick_place.wbt`: vision-guided pick-and-place behavior

The assignment implementation is in [`lab4_robotic_arm_g5/controllers/lab/homework.py`](lab4_robotic_arm_g5/controllers/lab/homework.py), and the Webots supervisor/controller entry point is [`lab4_robotic_arm_g5/controllers/lab/lab.py`](lab4_robotic_arm_g5/controllers/lab/lab.py).

To run the robotic-arm controller modes, the world passes an argument to the `lab` controller:

- `0`: forward kinematics
- `1`: inverse kinematics
- `2`: pick and place

## Development Notes

- Generated Python cache folders and Webots project/cache files are generally ignored inside submodules.
- Controller names should remain consistent with the `controller` field in each `.wbt` world.
- If a submodule does not appear populated after a checkout, run `git submodule update --init --recursive`.

## Reports

The `Lab 2 Report`, `Lab 3 Report`, and `Lab 4 Report` folders contain submitted reports and the lecture PDFs that correspond to each assignment.
