# 2027 FRC Systemcore & CTRE Swerve Linux Software Stack Guide

> **Living Document:** This Markdown guide consolidates the complete Ubuntu Linux setup for 2027 FRC Systemcore development using RobotPy (`2027.0.0a6`), CTRE Phoenix 6 (`26.50.0a1`), Corvus CLI (`26.50.0`), and the 2027 FIRST Driver Station. Edit and expand sections below as new alpha/beta releases or hardware configurations are added.

---

## 1. Full Software Stack & Compatibility Matrix

### 1.1 Core Robot Development & Control (Required)

| Software | Native Linux? | Version Matching Rules | Controller Support | Installation & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **WPILib All-in-One Installer** (`2027.0.0-alpha-8`) | **Yes** (`x64` & `arm64`) | Must match your **Systemcore OS image** (`alpha-7/8` pairs with **Systemcore image >= 14**; `alpha-5/6` pairs with **image 10–13**). | **2027 Systemcore** (2026 installer is separate for roboRIO) | Installed to `~/wpilib/2027`. Includes WPILib VS Code, Java 25, C++ 23, SimGUI, and AdvantageScope. |
| **VS Code Python Extension** (`ms-python.python`) | **Yes** | Match active WPILib VS Code build. | **Both 2026 & 2027** | Install Microsoft's official Python extension inside WPILib VS Code (`Ctrl+Shift+X`). **Skip** the community RobotPy VS Code extension so it does not auto-create a `.venv` or upgrade `pyproject.toml` to `a8`. |
| **RobotPy + Conda/Miniforge** (`robotpy==2027.0.0a6`) | **Yes** (`pip` inside Python 3.14 Conda) | Pin **`2027.0.0a6`** on `x86_64` Linux (`2027.0.0a8` lacks `x86_64` Linux native wheels on PyPI, and `a6` requires `Python >=3.11,<3.15`). | **2027 Systemcore** (`2027.0.0a*`) or **2026 roboRIO** (`2026.2.2`) | Installed via `pip` inside a Python 3.14 Conda environment. Must stay pinned in `pyproject.toml`. |
| **2027 FIRST Driver Station** (`v2027.0.0-alpha-8`) | **Yes** (`x64` & `arm64`) | Must match your WPILib / Systemcore alpha release. | **2027 Systemcore ONLY** (incompatible with 2026 roboRIO) | Download `FirstDriverStation-linux-x64-2027.0.0-alpha-8.tar.gz`. Requires `input` group permissions and `hidraw` udev rules. *(Official FMS competition play still requires Windows.)* |
| **NI FRC Game Tools** (Legacy NI Driver Station) | **No** (Windows only) | Must match 2026 season for roboRIO. | **2026 roboRIO** (replaced by FIRST Driver Station in 2027) | Not needed when targeting **2027 Systemcore** on Linux. |

### 1.2 Controller & Radio Firmware / Imaging Tools (Required for Hardware Setup)

| Software | Native Linux? | Version Matching Rules | Controller Support | Installation & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Systemcore OS Web Updater** (`.llupdate` image) | **Yes** (Browser UI at `http://robot.local/configure`) | **Image 10–13** pairs with WPILib `alpha-5/6`; **Image >= 14** pairs with WPILib `alpha-7/8`. | **2027 Systemcore ONLY** | Download `.llupdate` from `systemcore-os-public` and upload via web UI. |
| **Limelight Hardware Manager** (`v2.0.13+`) | **Yes** (`x86_64` & `ARM64` AppImage) | Use latest `2.0.13+`. | **2027 Systemcore** (initial recovery flashing) & **Limelight cameras** | Only needed for Systemcore if recovering/flashing a unit stuck below image 11. |
| **Vivid-Hosting VH-109 Radio Config** | **Partial** (Web UI in Linux browser at `http://192.168.69.1`; `.exe` tool is Windows-only) | Radio firmware `1.2.9+`; enable **"Enable SystemCore Mode"** in the web UI for 2027. | **Both 2026 roboRIO & 2027 Systemcore** | Set a static Ethernet IP (`192.168.69.2` / `255.255.255.0`) on Ubuntu and configure via browser without the Windows `.exe`. |

### 1.3 CTRE Vendor Stack (Required for WCP Kraken / CANivore Drivetrain)

| Software | Native Linux? | Version Matching Rules | Controller Support | Installation & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`phoenix6` Python Package** (`26.50.0a1`) | **Yes** (`pip` `abi3` wheel) | **`26.50.0a1`** pairs with WPILib `alpha-5/6` + **26.X device firmware**; **`26.70.0a2`** pairs with WPILib `alpha-7+` + **26.70.X firmware**. | **2027 Systemcore** (`26.50.0a1+` drops roboRIO support) | Listed under `requires` (not `components`) in `pyproject.toml` and cached via `robotpy sync`. |
| **Corvus CLI** (`26.50.0`) | **Yes** (Native Linux binary) | Match major/minor version to `phoenix6` (`26.50.0` for `26.50.0a1`). | **2027 Systemcore** (`swerve.json` -> `tuner_constants.py` / `TunerConstants.java`) | Offline CLI generator for `TunerConstants` on Linux. |
| **Phoenix Tuner X (Preview)** | **No** (Windows Store & macOS/iOS TestFlight only) | Tuner X `2026.10.0.0+` required for 2027 Systemcore. | **Both 2026 roboRIO & 2027 Systemcore** | Needed on a companion Windows/macOS/iOS device to flash firmware onto Kraken motors/CANcoders/Pigeon 2, assign CAN IDs, activate Pro licenses, or run visual Swerve Calibration. |
| **`canivore-usb` Systemcore Package** (`.ipk`) | **Runs on Systemcore** (uploaded from Linux via web UI/SSH) | Must match your exact Systemcore OS image (e.g., `canivore-usb_1.18_systemcoreos_alphabeta_17` for image 17). | **2027 Systemcore ONLY** | **Required** on Systemcore when connecting a USB CANivore (`"ctre"`). |

### 1.4 Dashboards, Visualization & Path Planning (Optional, Recommended)

| Software | Native Linux? | Version Matching Rules | Controller Support | Installation & Notes |
| :--- | :--- | :--- | :--- | :--- |
| **AdvantageScope** | **Yes** (Bundled in WPILib installer + standalone) | Match season year (`2027` alpha/release) for NT4, `.hoot`, and `.wpilog` compatibility. | **Both 2026 roboRIO & 2027 Systemcore** | Located in `~/wpilib/2027/tools`. Ideal for viewing swerve module states, 3D field pose, and live NetworkTables telemetry. |
| **Elastic Dashboard** | **Yes** (Linux binary) | **`alpha 9` or newer** required if using WPILib 2027's `Selectable` API. | **Both 2026 roboRIO & 2027 Systemcore** | Modern replacement for Shuffleboard/SmartDashboard. |
| **PathPlanner (`pathplannerlib`)** | **Yes** (Linux GUI + Python/Java library) | GUI major year must match `robotpy-pathplannerlib` / Java vendordep year. | **Both 2026 roboRIO & 2027 Systemcore** (once 2027 alpha vendordep is released) | Pairs with CTRE's `SwerveWithPathPlanner` template. |
| **Choreo** | **Yes** (Linux AppImage / binary) | Trajectory schema year must match `ChoreoLib` version. | **Both 2026 roboRIO & 2027 Systemcore** (pending 2027 vendordep) | Time-optimal trajectory generator supported by CTRE swerve templates. |

---

## 2. Step-by-Step Ubuntu Linux Setup & Workflow

### Step 1: Create the Python 3.14 Conda Environment & Install RobotPy
1. Create and activate an isolated Python 3.14 Conda environment:
   ```bash
   conda create -n frc2027-py314 python=3.14
   conda activate frc2027-py314
   ```
2. Install RobotPy `2027.0.0a6` (the latest complete `x86_64` Linux wheel set on PyPI):
   ```bash
   python3 -m pip install --pre "robotpy==2027.0.0a6"
   ```
3. In WPILib VS Code (`2027.0.0-alpha-8`), install Microsoft's **Python** extension (`ms-python.python`), press `Ctrl+Shift+P` -> **`Python: Select Interpreter`**, and select `frc2027-py314`.

### Step 2: Fix PyPI / `robotpy sync` IPv6 Stalls on Ubuntu
If `robotpy sync` hangs while connecting to PyPI on Ubuntu, prefer IPv4 over IPv6 in `/etc/gai.conf`:
1. Edit `/etc/gai.conf` and uncomment (or add):
   ```text
   precedence ::ffff:0:0/96  100
   ```
2. Run `sync` with verbose logging:
   ```bash
   python3 -m robotpy -v sync
   ```
3. **Important:** Answer **`n`** if prompted to update RobotPy to `2027.0.0a8` (to avoid the missing `robotpy-native-wpihal` `x86_64` Linux wheel).

### Step 3: Configure `pyproject.toml` for 2027 Alpha & CTRE Phoenix 6
For 2027, vendor hardware libraries are listed under `requires` (not `components`). Keep `version` pinned to `2027.0.0a6`:

```toml
[tool.robotpy]
version = "2027.0.0a6"

components = [
    "commands2",
]

requires = [
    "phoenix6==26.50.0a1",
]
```

Run `python3 -m robotpy sync` after saving to install `phoenix6` locally and cache the `aarch64` Systemcore wheels.

### Step 4: Generate Python & Java Swerve Constants via Corvus CLI
Because Phoenix Tuner X does not run natively on Linux, use the `corvus` CLI binary (`26.50.0`) to generate `TunerConstants`:
1. Install `corvus` on your PATH:
   ```bash
   chmod +x ./corvus
   sudo mv ./corvus /usr/local/bin/
   ```
2. Generate a starter JSON template (or use your team's pre-filled `swerve.json` mapped from `TunerConstants.java`):
   ```bash
   corvus json swerve "swerve.json"
   ```
3. Verify key hardware settings in `swerve.json`:
   - **Drive motors (Kraken X60):** `"model": "TalonFX"`, `"motor_arrangement": "TalonFx"`, `"free_speed_rps": 96.7`
   - **Steer motors (Kraken X44):** `"model": "TalonFX"`, `"motor_arrangement": "TalonFx"`, `"free_speed_rps": 125.5`
   - **CAN bus & IDs:** Match your CANivore bus name (e.g., `"ctre"`), Pigeon 2 ID, track width (`horizontal_track_size_in`), wheelbase (`vertical_track_size_in`), wheel radius, gear/coupling ratios, inversions, measured CANcoder offsets, and `team_number`.
4. Generate Python and/or Java `TunerConstants` into separate folders:
   ```bash
   mkdir -p swerve-python swerve-java
   corvus swerve python -i "swerve.json" -o "./swerve-python"
   corvus swerve java -i "swerve.json" -o "./swerve-java"
   ```
5. **Project Scaffold Note:** `corvus swerve` generates `generated/tuner_constants.py` (or `TunerConstants.java`). Pair it with the static boilerplate files (`robot.py`, `robot_container.py`, `subsystems/command_swerve_drivetrain.py`, `telemetry.py`) from CTRE's `Phoenix6-Examples` repository, and re-verify that `pyproject.toml` remains pinned to `2027.0.0a6` before running `python3 -m robotpy sync`.

### Step 5: Install the 2027 FIRST Driver Station on Linux
1. Extract `FirstDriverStation-linux-x64-2027.0.0-alpha-8.tar.gz` into `~/wpilib/2027/driverstation`.
2. Grant `input` group permissions so Spacebar (Disable) and Enter (E-Stop) work reliably:
   ```bash
   sudo chgrp input ~/wpilib/2027/driverstation/FirstDriverStation
   sudo chmod g+s ~/wpilib/2027/driverstation/FirstDriverStation
   ```
3. Add a `udev` rule so USB/Bluetooth gamepads are readable without `sudo`:
   ```bash
   echo 'KERNEL=="hidraw*", SUBSYSTEM=="hidraw", MODE="0660", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/72-hidraw.rules
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
4. Launch with `./FirstDriverStation` and press **Spacebar** at startup to verify E-Stop/Disable detection (hold `Esc` + `I` for 1 second to reset a triggered E-Stop).

### Step 6: Simulate, Test, and Deploy
Ensure your `frc2027-py314` Conda environment is active in your project root:
- **Local Simulation (launches SimGUI; connect AdvantageScope to inspect):**
  ```bash
  python3 -m robotpy sim
  ```
- **Run Unit Tests (`pytest`):**
  ```bash
  python3 -m robotpy test
  ```
- **Deploy to 2027 Systemcore (with NetConsole output):**
  ```bash
  python3 -m robotpy deploy --nc
  ```
  *(Use `--no-install` on subsequent code-only deploys when `pyproject.toml` dependencies have not changed.)*

---

## 3. Team Notes & Future Updates (Editable Log)
- **Current Hardware Baseline:** WCP Swerve drivetrain with Kraken X60 drive motors, Kraken X44 steer motors, CANcoders, Pigeon 2, and CANivore (`"ctre"`).
- **Pending Updates to Track:**
  - [ ] Upgrade `robotpy` and Python environment from `2027.0.0a6` (Python 3.14) to `2027.0.0a9` / `beta-1` (Python 3.15) once `x86_64` Linux native wheels are published on PyPI.
  - [ ] Confirm Systemcore OS `.llupdate` image version and install matching `canivore-usb` `.ipk` package on hardware.
  - [ ] Port custom PID gains (`steerGains`, `driveGains`), `TorqueCurrentFOC` mode (if using Phoenix Pro), and current limits into `generated/tuner_constants.py`.


## 4. Basics of robotpy
### Documentation:
- **Python Setup WPILib:** https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/python-setup.html
- **API Information:** https://robotpy.readthedocs.io/en/stable/
- **FRC Python Programming:** https://docs.wpilib.org/en/stable/docs/software/python/index.html

### Basic Commands Overview
- Execute each commands via python3 -m robotpy <command>
| Command | Purpose |
| :--- | :--- |
| init | Scaffolds a new robot project by creating an empty robot.py and a starter pyproject.toml in your current directory. |
| sync | Reads pyproject.toml, installs required packages into your local environment, and downloads/caches the matching ARM64 wheels for offline robot deployment. |
| sim | Launches the local WPILib robot simulator (SimGUI) so you can test code and connect dashboards like AdvantageScope without physical hardware. |
| test | Runs pytest unit tests against your robot code to catch syntax errors, bad imports, or broken autonomous/teleop routines before deploying. |
| deploy | Runs test, uploads your cached wheels and project code to the robot controller over SSH/SFTP, and restarts the robot process. |
