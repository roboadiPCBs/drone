# ESP32-S3 Mini Drone Flight Controller

I designed this custom 2-layer X-frame PCB in KiCad to act as both the frame and flight controller for an indoor brushed micro quadcopter. Instead of using a separate frame and flight controller stack, everything mounts straight onto one lightweight board.

## What's on the Board

* **Brain:** ESP32-S3-WROOM-1 (runs the flight loop and hosts a simple Wi-Fi web page so I can fly it from my phone)
* **Gyro / Accelerometer:** External MPU-6050 (GY-521) breakout board that plugs into an 8-pin female header (`J1`)
* **Motor Drivers:** Four AO3400 N-channel MOSFETs (`Q1, Q5, Q6, Q7`) with 1N5819 flyback diodes (`D1, D5, D6, D7`) driving four 8520 (8.5x20mm) coreless motors
* **Power & Charging:** Onboard TP4056 LiPo charger (`U3`) with a USB Type-C port (`J2`) and an AMS1117-3.3 regulator (`U2`) running off a single-cell 3.7V 400mAh LiPo battery

## Pinout

| Part | ESP32-S3 Pin | Board Label | What it does |
| :--- | :--- | :--- | :--- |
| **Motor 1 (Bottom-Right)** | `IO4` | `J3` / `Q1` | PWM motor control |
| **Motor 2 (Top-Left)** | `IO5` | `J8` / `Q5` | PWM motor control |
| **Motor 3 (Top-Right)** | `IO6` | `J9` / `Q6` | PWM motor control |
| **Motor 4 (Bottom-Left)** | `IO7` | `J10` / `Q7` | PWM motor control |<img width="1920" height="1080" alt="1000097272" src="https://github.com/user-attachments/assets/ee405e92-9a69-447b-83e5-6f729b29e14e" />
<img width="1920" height="1080" alt="1000097273" src="https://github.com/user-attachments/assets/fb14ca9b-8e62-4944-a8ba-ecd0b28e15b7" />
<img width="1920" height="1080" alt="1000097272" src="https://github.com/user-attachments/assets/12d39665-3dd0-4ecf-9673-e24cceaa2615" />
<img width="1920" height="1080" alt="1000097273" src="https://github.com/user-attachments/assets/a8bace43-0878-47d9-a4ca-3b191a38856f" />

| **MPU-6050 SDA** | `IO8` | `J1` | I2C data (4.7k pull-up) |
| **MPU-6050 SCL** | `IO9` | `J1` | I2C clock (4.7k pull-up) |
| **Status LED** | `IO14` | `J4` | External RGB / status LED |
| **USB D- / D+** | `IO19` / `IO20` | `J2` | Direct USB-C flashing & serial |
| **Reset / Boot** | `EN` / `IO0` | `SW1` / `SW2` | Pushbuttons for flashing |

## Folder Layout

```text
├── README.md
├── bom.csv
├── images/
│   ├── cart.png               # JLCPCB checkout screenshot
│   ├── pcb_3d.png             # 3D render from KiCad
│   └── schematic.png          # Circuit schematic
├── production/
│   ├── gerbers.zip            # Gerber & drill files
│   ├── pro_bom.csv            # KiCad BOM export
│   └── pro_positions.csv      # Component placement file
├── src/
│   ├── pro.kicad_pro
│   ├── pro.kicad_sch
│   └── pro.kicad_pcb
└── firmware/
    └── flight_controller.ino  # Arduino code for Wi-Fi control & stabilization
```

## Cost Breakdown

All parts, quantities, and links are listed in [`bom.csv`](./bom.csv):

* **JLCPCB (5 bare X-frame PCBs + ePost shipping):** $21.29 (₹1,971.66)
* **Robu.in (ESP32-S3, SMD parts, MPU-6050, headers, 3.7V 400mAh battery):** $11.60 (₹1,074.10)
* **Amazon.in (4x 8520 coreless motors + 55mm props + delivery):** $5.39 (₹499.00)
* **Total:** **$38.28 USD** (₹3,544.76)

## How to Build & Flash It

1. Solder the `0805` resistors and capacitors, diodes, MOSFETs, TP4056, AMS1117-3.3, USB-C port, buttons, and the ESP32-S3 module onto the PCB.
2. Cut and solder the female header (`J1`) for the MPU-6050 and the male pin headers (`J3, J4, J8, J9, J10, J11`).
3. Push the four 8520 motors into the frame mounts (check CW/CCW prop directions) and plug the MPU-6050 into `J1`.
4. Hold `BOOT` (`SW2`), press `RESET` (`SW1`), plug in a USB-C cable, and flash `flight_controller.ino` from Arduino IDE (`ESP32S3 Dev Module` with `USB CDC On Boot` enabled).


## Design Screenshots

### 3D View
![3D View](images/pcb_3d.png)

### PCB Layout
![PCB Layout](images/pcb_layout.png)

### Schematic
![Schematic](images/schematic.png)

### Wiring Diagram
![Wiring Diagram](images/wiring.png)
