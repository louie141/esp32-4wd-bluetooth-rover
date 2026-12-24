# esp32-4wd-bluetooth-rover
4WD ESP32 Bluetooth Rover with Dual H-Bridge Motor Control &amp; Iterative Hardware Architecture (V1–V3)
# LouieRover V2: Wi-Fi Controlled 4WD ESP32 Rover

An iterative embedded robotics project built around an **ESP32 Dev Module** and a **TB6612FNG dual H-bridge motor driver**, featuring a zero-latency Wi-Fi touch-joystick web server (`192.168.4.1`), active short-braking, and differential skid-steering.

## Hardware Pinout & Architecture

| Subsystem | Component | ESP32 GPIO | TB6612FNG Pin | Function |
| :--- | :--- | :--- | :--- | :--- |
| **Left Drive (Ch A)** | 2× 6V TT Motors (Parallel) | `GPIO 14` | `PWMA` | Left PWM speed control (0–255) |
| **Left Direction** | TB6612FNG Channel A | `GPIO 27` | `AIN1` | Forward logic input |
| **Left Direction** | TB6612FNG Channel A | `GPIO 26` | `AIN2` | Reverse logic input |
| **Right Drive (Ch B)** | 2× 6V TT Motors (Parallel) | `GPIO 23` | `PWMB` | Right PWM speed control (0–255) |
| **Right Direction** | TB6612FNG Channel B | `GPIO 32` | `BIN1` | Forward logic input (polarity-corrected) |
| **Right Direction** | TB6612FNG Channel B | `GPIO 33` | `BIN2` | Reverse logic input |
| **Driver Control** | TB6612FNG Logic | `GPIO 13` | `STBY` | Active-high driver enable |
| **Power Rails** | 4×AA Pack (6V) / USB Bank | `3V3` / `GND` | `VM` / `VCC` / `GND` | Isolated 3.3V logic & 6V motor supplies with common ground |

## Media & Demo
* **[V1 Demo Video](media/v1/demo.mp4)** – Initial BLE (`DabbleESP32`) prototype testing.
* **[V2 Demo Video](media/v2/demo.mp4)** – Zero-lag Wi-Fi web joystick, instant launch response, and 360° skid turns.
* ![V1 Wiring](media/v1/wiring.jpg)
* ![V2 Wiring](media/v2/wiring.jpg)

## Iterative Engineering Log (V1 → V2 → V3)
* **V1 (BLE Prototype):** Built initial 4WD Foamex chassis using `DabbleESP32`. Identified ~1s Bluetooth packet-queuing lag on iOS and diagnosed single-channel H-bridge faults via 3.3V rail isolation testing.
* **V2 (Current Wi-Fi Build):** Replaced BLE with an on-chip ESP32 Wi-Fi Access Point (`WebServer`) hosting a custom HTML5 touch joystick (`192.168.4.1`) with a 600ms failsafe timeout, active short-braking (`HIGH`/`HIGH`), and zero-ramp PWM output for snappy acceleration.
* **V3 (Planned High-Speed Upgrade):** Scaling linear velocity from ~1.5 mph to ~10 mph (4.47 m/s) using 1000+ RPM metal gearmotors, 85 mm high-grip tires, high-current motor drivers, and a 3S LiPo battery pack.
