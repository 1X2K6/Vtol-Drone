# Vtol-Drone

# No-Control-Surface Vtol Drone

A custom VTOL search-and-rescue (SAR) drone built **without control surfaces** Pitch, roll, and yaw are achieved strictly through the movement of the motors.

For SAR operations, the drone uses a thermal camera for finding people at night also uses a 24GHZ mmWave radar designed to find people through any obstacle.

---

## Table of Contents
* Features
* List of Materials
* Airframe
* Sensor & Camera Layout
* Notes
* Picture of the drone
---

## Features
* **Control-Surface-Free Flight:** No control surfaces only relies on movement of the motors.
* **Thermal-Camera** For nighttime SAR operations.
* **24ghz-mmWave-Human-Detection-Radar** for detection of humans through walls or any other obstacles.

---

## 🛠 Hardware & Bill of Materials

### Flight, Propulsion & Control
* **Flight Controller:** Matek H743 (Qty: 1) — Main autopilot & motor/actuator mixing
* **Motors:** EMAX ECO II 3115 900KV (Qty: 4) — Hover & forward-flight propulsion
* **ESCs:** Hobbywing Skywalker V2 80A (Qty: 4) — Brushless motor speed control
* **Battery:** 10,000 mAh (Qty: 1) — High-capacity flight pack
* **RC Receiver:** RadioMaster XR3 Nano (Qty: 1) — Control & telemetry link
* **RC Transmitter:** RadioMaster TX16S MkIII (Qty: 1) — Ground pilot controller
* **Radar Sweep Servo:** 180° Servo (Qty: 1) — Sweeps the 24 GHz mmWave radar under the drone

### Sensors, Display & Video
* **Thermal Camera:** 4mm Lens Thermal Camera (Qty: 1) — Front-mounted heat-signature search
* **FPV Camera #1:** RunCam FPV Camera (Qty: 1) — Top-nose forward flight view
* **FPV Camera #2:** RunCam FPV Camera (Qty: 1) — Aimed at 2.4" TFT screen to relay radar data
* **Video Switcher:** 3-Way Video Switcher (Qty: 1) — Selects between Thermal, FPV #1, and FPV #2
* **Video Link:** 1.2 GHz VTX & VRX (Qty: 1 set) — Long-range analog video transmission
* **mmWave Radar:** 24 GHz Human Detection Module (Qty: 1) — Sweeps 180° underneath for human detection
* **Microcontroller:** ESP32 (Qty: 1) — Reads radar UART/IO & drives TFT UI
* **Display:** 2.4" TFT Screen (Qty: 1) — Displays radar sweep & human-detection alerts

### Airframe Materials
* **Carbon Fiber Tubes:** Primary structural booms and spars
* **PolyLite LW-PLA:** Lightweight aerodynamic body and wing shells
* **Creality PETG-CF:** High-rigidity motor mounts, tilting pods, and servo brackets
* **Generic TPU:** the wing tips (also can be used for camera mounts and the radar pod)

## Sensor & Camera Layout
* **Front Nose: 4mm thermal camera with an unobstructed forward/downward search view.
* **Top of Nose: RunCam FPV #1 for standard pilot situational awareness and landing.
* **Underbelly: 24 GHz mmWave radar mounted on a 180° sweep servo for wide-arc human detection.
* **Internal Bay: ESP32 + 2.4" TFT screen enclosed with RunCam FPV #2 in a light-shielded shroud to prevent screen glare on the video feed

## ⚠️ NOTE: The some of the models require a build plate size of 30cmx30cm if your printer cant handel the size you have to orient it at an angle or split the model.

## Below,is a picture of the drone.
<img width="1968" height="1016" alt="IMG_4657" src="https://github.com/user-attachments/assets/0dca171f-f4ae-4832-91ef-b85d6cf56af4" />


