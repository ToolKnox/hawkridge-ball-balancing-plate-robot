# Ball-Balancing Plate Robot (Raspberry Pi, Vision PID)

![Ball-balancing plate robot with three servos, printed linkages and a clear acrylic plate](images/cover.jpg)

A three-servo platform that keeps a ball balanced on a clear acrylic plate. A Raspberry Pi camera looks up through the plate and finds the ball, and a PID loop on a Raspberry Pi 4 tilts the plate through three servos, a PCA9685 servo board and printed linkages. A good first project for computer vision, inverse kinematics and PID control.

Remix of [Ball-Balancing-Robot](https://github.com/I-M-Robotics-Lab/Ball-Balancing-Robot) by I-M Robotics Lab, updated/refurbished for modern use. Print files unchanged.

## Install and build guide

Files of the original project that this guide mentions (pictures, code, drawings) are in `source/upstream/` of this repository; the print files are in `print-files/`.

### What you are building

A three-servo platform that keeps a ball balanced on a clear plate. A Raspberry Pi camera looks up through the clear acrylic plate, finds the dark ball, and a PID loop on the Raspberry Pi 4 tilts the plate through three servos and linkages. It is a teaching project for programming, inverse kinematics, computer vision and PID control.

Upstream video overview (build and demo): https://www.youtube.com/watch?v=l92hJUUjWb0

Files in this package:

- `Print.3mf` - all printed parts laid out on plates (made for a Bambu Lab A1; other slicers open it too): Base, Bottom, Middle, top ring, three Link1 arms, three Link2 arms and the barrel-jack cover.
- STEP files of every part (`Base`, `Bottom`, `Middle`, `top_panel`, `top_ring`, `Camera_Mount`, `Link1`, `Link2`, `Barrel_Jack_Cover`) for other slicers and for checking where each screw goes.
- `Bottom Plate Revised Holes R4.stl` - the bottom plate with revised holes.

The drill template for the acrylic plate (`BOM and Instructions/Top Ring Drill Template For Acrylic.PDF`) is in the GitHub repository.

### Parts

The Bill of Material PDF lists everything: Raspberry Pi 4, IMX219 camera, PCA9685 servo board, three 20 kg servos, three M5 rod-end joints, standoffs, bearings, inserts, cables, two power supplies, a 7 inch acrylic disc, screws, nuts, washers, a black ball and filament.

Before you order:

- **Servos:** buy the 270 degree version. The code sets a 270 degree range and 500-2500 us pulses (`controller.py` lines 119-120).
- **Ball:** the tracker looks for dark pixels (`camera.py` lines 15-17), so use a black or very dark 40 mm ball. A white ball will not be found.
- **Two supplies:** the 5 V 2 A barrel-jack adapter feeds the servos through the PCA9685; the Raspberry Pi gets its own USB-C 5.1 V 3 A supply. The upstream project recommends keeping servo power off the Pi 5 V rail, with a common ground.
- **Servo supply size:** the upstream build uses 5 V 2 A. Three 20 kg servos moving fast can draw more; if the Pi side stays fine but servos stutter or the plate drops, try a 5 V supply rated 4 A or more.

Tools: hex keys, a soldering iron with a heat-set insert tip, a Dupont crimp tool (or use ready-made jumpers), a ferrule crimper, a drill with 3 mm and countersink bits for the acrylic, a computer with an SD card reader.

### 1. Prepare the Raspberry Pi

1. Use Raspberry Pi Imager to write Raspberry Pi OS (Bookworm) to the microSD card. In the Imager settings enable SSH, set a user name and password, and add your Wi-Fi if you need it.
2. Boot the Pi and log in over SSH.
3. Enable I2C: `sudo raspi-config`, then Interface Options, I2C, Enable. Reboot.
4. Copy the project code to the Pi (clone the GitHub repository or copy the `ballbot` folder).
5. Install it from inside the `ballbot` folder: `bash scripts/Install.sh` (capital I; the upstream README says `install.sh`, which does not exist on a case-sensitive file system). The script installs the apt packages, makes a Python virtual environment in `.venv`, installs the Python packages (OpenCV, picamera2, Adafruit ServoKit and others) and links the `hmi` command to `/usr/local/bin`.
6. The install ends with `Imports OK` when numpy, OpenCV and picamera2 load.

### 2. Print the parts

- Open `Print.3mf` in your slicer. The upstream print profile is for a Bambu Lab A1; the parts on its plates take about 223 g of PLA.
- `Camera_Mount` and `top_panel` are not on the 3MF plates. Import their STEP files into your slicer (most slicers open STEP) and print them as well.
- PLA, 0.2 mm layers. Keep the links and the base solid enough for servo loads (3 walls or more, 25 % infill or more; our recommendation).
- Use the revised bottom plate STL if your 3MF bottom plate holes do not line up with your feet and standoffs.

### 3. Assemble the structure

The upstream instructions for this step are short ("print, assemble platform and servo linkages"). Use the photos and renders in the GitHub repository (`pictures/1.png` to `5.JPG`) and the STEP files as the reference. The outline below is our reading of the CAD, the photos and the screw list; open the STEP files to see the exact hole for each screw.

1. **Inserts:** press the three M4 heat-set inserts into the printed holes with a soldering iron and insert tip.
2. **Base stack:** the robot is a stack of round printed plates held apart by M3 brass standoffs (the upstream kit: 9 standoff columns, 30 mm total height each). Stick three rubber feet under the bottom plate.
3. **Servos:** mount the three servos in the base, spaced 120 degrees apart.
4. **Electronics:** mount the Raspberry Pi, the PCA9685 board and the camera (on its mount in the centre, looking up) with the small M2 and M3 screws from the list. Fit the barrel jack in its cover.
5. **Arms:** fit a Link1 arm to each servo horn. Join each Link1 to a Link2 through an MR104ZZ bearing (4 x 10 x 4 mm) on an M4 bolt with a nylon lock nut. Do not over-tighten: the joint must turn freely.
6. **Rod ends:** screw an M5 rod-end joint into the top of each Link2 and bolt it to the top ring with an M5 x 30 screw, washers and an M5 nylon lock nut.
7. **Plate:** drill the 7 inch acrylic disc with the drill template, countersink the holes, and fix it to the top ring with the M3 x 8 flat-head screws.

Check before you power it (from the upstream README): the platform pivots freely, the linkages do not bind, the servo horns are tight, and the ball rolls smoothly over the plate. Slop or binding in the linkage makes the control loop unstable.

### Wiring

Raspberry Pi to PCA9685 (upstream wiring sheet):

| Raspberry Pi pin | Signal | PCA9685 pin |
|---|---|---|
| 1 | 3.3 V | VCC |
| 3 | GPIO2 (SDA1) | SDA |
| 5 | GPIO3 (SCL1) | SCL |
| 6 | Ground | GND |

The upstream sheet uses a 6-pin (3 x 2) Dupont plug on the Pi and a 6-pin (6 x 1) plug on the PCA9685; the unused positions stay empty.

- **Servos:** motor 1 on PCA9685 channel 13, motor 2 on channel 15, motor 3 on channel 14 (`controller.py` lines 115-117). Plug each servo with the ground (brown or black) wire on the GND row.
- **Servo power:** barrel jack -> PCA9685 V+ screw terminal (crimp ferrules on the wire ends). Check polarity before you plug in the adapter.
- **Camera:** ribbon cable into the Pi CSI camera connector, contacts the right way round.

Check that the Pi sees the servo board: `i2cdetect -y 1` should show address `40`.

### 4. Calibrate

1. Power the servo supply and the Pi.
2. Run `hmi` (over SSH or in a terminal). Choose **Calibrate: Servo offsets**.
3. Jog the servos until the plate is level: `q`/`a` move servo 1, `w`/`s` servo 2, `e`/`d` servo 3; `z`, `x`, `c` and `v` pick coarse to fine steps.
4. Press `Z` (Shift+Z) to capture this level pose as the zero pose.
5. Fine-tune the offsets, then press `S` (Shift+S) to save to `config/calibration.json`. `r` reloads the file, `p` prints the values. Leave with Ctrl+C.
6. Check: the plate returns to level at the neutral command, the servos do not drift or hum at rest, and the ball does not always roll the same way.

### 5. First run

1. In `hmi`, choose **Run: Start balance runtime**, or run it directly from the `ballbot` folder: `PYTHONPATH=src .venv/bin/python -m ballbot.runtime.main`. (The README's `scripts/run_runtime.sh` is not in the repository.)
2. Place the ball near the centre. The camera captures at 1640 x 1232 (`camera.py` lines 10-17) and the PID loop tilts the plate.
3. With a screen attached, a preview window opens; press `q` there to stop. Over SSH the preview is off and the loop still runs. When it stops, the servos disarm.
4. Success looks like: the ball stays near the centre without oscillating, no binding, smooth servos, no runaway tilt at start.
5. PID gains are in `config/pid.json` (upstream values kp 0.0063, ki 0.00005, kd 0.006025).

### Troubleshooting

- **`i2cdetect` shows nothing:** I2C not enabled, SDA/SCL swapped, or no 3.3 V/GND on the PCA9685.
- **Servos do not move:** no power on the V+ terminal, or a servo on the wrong channel.
- **"Hardware busy (lock exists)":** another HMI tool still holds the servos; stop it first.
- **Ball not found:** use a dark ball, light the plate evenly, avoid dark objects in view.
- **Plate oscillates:** check for slop in the linkage first, then lower kp/kd in small steps.
- **`hmi` says the venv is missing:** run `bash scripts/Install.sh` again from the `ballbot` folder.

### Safety

- Low voltage only (5 V supplies). Do not open or modify mains adapters.
- Servos are strong; keep fingers out of the linkage while the servos are armed.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-ball-balancing-plate-robot/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=ball-balancing-plate-robot)
- [Bill of Material (PDF)](docs/Ball-Balancing%20Plate%20Robot%20%28Raspberry%20Pi%2C%20Vision%20PID%29%20-%20remix%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Ball-Balancing%20Plate%20Robot%20%28Raspberry%20Pi%2C%20Vision%20PID%29%20-%20remix%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the print-ready 3MF, the STEP files of every part (including the barrel-jack cover from the original `model/model.zip`) and the revised bottom plate STL, unchanged from the original.
- `source/upstream/` - the original Ball-Balancing-Robot repository at commit `d06e5fd1`: the `ballbot` Python package, the model files under `model/`, the BOM and wiring sheet and the acrylic drill template under `BOM and Instructions/`, photos under `pictures/`, README and the GNU GPL v3 `LICENSE.txt`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, and the upstream file manifest with hashes.
- `images/` - cover image.

## Credits and license

Original design, files and photos: I-M Robotics Lab, Ball-Balancing-Robot - https://github.com/I-M-Robotics-Lab/Ball-Balancing-Robot (commit `d06e5fd1`).

Licensed under the GNU General Public License v3.0 - see `LICENSE.txt` (the upstream licence text, also kept at `source/upstream/LICENSE.txt`).

Changes in this repository: a new build guide and Bill of Material, and the print files collected in `print-files/` (the barrel-jack cover STEP extracted from the original `model/model.zip`). The code and model files are unchanged.
