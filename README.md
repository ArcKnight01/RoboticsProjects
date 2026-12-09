<h1 align="center">RoboticsProjects</h1>

<p align="center">
  <a href="https://www.arduino.cc/"><img src="https://img.shields.io/badge/platform-Arduino-00878F" alt="Arduino" /></a>
  <a href="https://openmv.io/"><img src="https://img.shields.io/badge/camera-OpenMV-2B2B2B" alt="OpenMV" /></a>
</p>

## Table of Contents

- [Usage](#usage)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [References](#references)
- [Authors and Contributors](#authors-and-contributors)
- [Notes](#notes)

Storage for my robotics project code. Currently disorganized — an organized version is planned. Some code was corrupted and is being recovered piece by piece.

Created September 2022.

## Usage

Open a sketch folder in the [Arduino IDE](https://www.arduino.cc/en/software) and upload it; open OpenMV scripts in the [OpenMV IDE](https://openmv.io/pages/download).

## File Structure

```text
Robotics4 (git backed up)/
├── Aidan C/
│   ├── Blink2/  Buzzer/  Buzzer2/  RGBblink1/
│   ├── Drive/  Turning/  Move_Forward_test/  MotorCalibration/  motor1/  motor2/
│   ├── Final_Project/
│   ├── Flex_sensor/  Rotary_Encoder/  touch_sensor/  ultrasound/  accelerometer/
│   ├── Sense_and_avoid/  Servo/  Servo2/  gripper/  copyofGripper/  copyDrive/
│   └── Structuretest/  Vector_math/
├── OpenMV/
├── USB Drive/
│   ├── Aidan C/
│   ├── Arduino/
│   ├── NEW ARDUINO 2020/
│   └── OpenMV/
└── README.md
```

## Key Files

- [`Aidan C/Final_Project/`](Aidan%20C/Final_Project/): Final project sketch (drive, PID control, PID line following, state machines, distance, turning).
- [`Aidan C/`](Aidan%20C/): Individual sensor, motor, servo, and gripper sketches.
- [`OpenMV/`](OpenMV/): OpenMV scripts (color tracking, face detection, shape/rect/template finding, barcode reading, keypoints, mapping, UART and SPI communication) and AprilTag `tag16h5` images.
- [`USB Drive/`](USB%20Drive/): Copy of a USB drive with earlier versions of the same sketches and scripts.

## References

- [GitHub repository](https://github.com/ArcKnight01/RoboticsProjects)

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01): Author.

## Notes

- Many files have `(2)` duplicate copies, and `USB Drive/` largely duplicates `Aidan C/` and `OpenMV/`.
- See also `../Robotics4 - modified on 8-9-2023/`, a later non-git copy.

## Notes

- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
