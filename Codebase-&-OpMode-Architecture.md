# Tech Titans FTC #24109 — Codebase & OpMode Architecture

This guide provides an overview of how our robot's software is structured. It assumes you already understand basic Object-Oriented Programming (OOP) and Java concepts such as classes, interfaces, enums, and inheritance.

---

## 1. Understanding OpModes
An **OpMode** (Operation Mode) is the fundamental building block of FTC programming. It is the actual program you select and activate on the Driver Station preview to run the robot. OpModes come in two types:

* **Autonomous (Auto):** The robot runs completely on pre-programmed instructions for the first 30 seconds of the match.
* **TeleOp:** The driver controls the robot using gamepads for the remaining 2 minutes of the match.

> 📖 **Getting Started:** Before diving into our specific codebase, read the official [FIRST FTC OpMode Tutorial](https://ftc-docs.firstinspires.org/en/latest/programming_resources/tutorial_specific/android_studio/creating_op_modes/Creating-and-Running-an-Op-Mode-%28Android-Studio%29.html) to understand how to create and run basic OpModes in Android Studio.

---

## 2. Directory Structure
All production robot code lives inside the directory:  
` /TeamCode/src/main/java/org/firstinspires/ftc/teamcode`

Within this directory, our code is organized into specific functional folders:

| Folder Name | Description |
| :--- | :--- |
| **`game/`** | Contains the code specific to the current season's game, including the actual executable OpModes. |
| **`controllers/`** | Contains low-level code that interfaces directly with hardware to control specific subsystems (e.g., Drivetrain, Intake, Lift). |
| **`action/`** | Contains discrete actions or routines used primarily during the Autonomous period (e.g., `ScoreSpecimen`, `IntakeSample`). |
| **`sensor/`** | Contains dedicated wrappers and logic for processing sensor data (e.g., color sensors, distance sensors, cameras). |
| **`root /`** | Contains core architectural pieces, such as our base `ExtendableOpMode` class and life-cycle interfaces like `Startable` and `Stoppable`. |

---

## 3. Code Execution & Inheritance Flow
We use strict OOP hierarchy to keep our code clean, modular, and reusable. The control flow moves from abstract setup down to granular hardware actions.

### Autonomous (Auto) Flow
```
[ExtendableOpMode] -> [DecodeOpMode] -> [MatchOpMode] -> [Multiple Actions] -> [Controllers]
```

### TeleOp Flow
```
[DecodeTeleOp] -> [Controllers]
```

* **`ExtendableOpMode` / Core Root:** Sets up the baseline lifecycle environment.
* **`DecodeOpMode` / `DecodeTeleOp`:** Handles hardware mapping and parsing configurations.
* **`MatchOpMode`:** Coordinates the specific timeline and sequencing for the autonomous match.
* **Actions & Controllers:** The execution layers that actually make the robot move.

---

## 4. Recommended Learning Path
To get up to speed with this codebase without feeling overwhelmed, we recommend studying the files in the following order:

1.  **Controllers:** Learn how we control individual hardware subsystems first.
2.  **Actions:** See how those controllers are combined into single autonomous tasks.
3.  **Action Usage:** Look at how multiple actions are chained together within an autonomous routine.
4.  **TeleOp:** Study how human driver inputs map directly to the controllers.
5.  **OOP Architecture:** Finally, examine the root classes (`ExtendableOpMode`, interfaces) to see how everything is tied together seamlessly.