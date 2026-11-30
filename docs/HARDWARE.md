# Hardware

[Back to the README](../README.md)

## Parts

| Part | Notes |
|---|---|
| **NVIDIA Jetson AGX Orin 64 GB** | The whole brain. Uses around 30 W while running. |
| **ESP32, 30-pin** | On a 30-pin expansion board (screw terminals and S/V/G pin rows per GPIO). Logic at 3.3 V. |
| **DBH-12 dual 30 A H-bridge** | Sold as "DC 5-12 V 0-30 A dual-channel H-bridge". Two channels: left motors and right motors. |
| **4x JGA25-370 motors with Hall encoders** | 6-wire cables: M1/M2 (motor power) plus VCC, GND, C1 and C2 (encoder). |
| **LDROBOT LD06 lidar** | UART, 230400 baud, through a CP2102 USB-UART adapter. 10 Hz, about 456 points per scan. |
| **DFRobot SEN0628 8x8 ToF** | Front bumper. I2C address 0x33. |
| **MPU6500 IMU** | Sold as a GY-521 (MPU6050) board, but the chip reports as an MPU6500 (WHO_AM_I 0x70). Address 0x68. |
| **2 USB webcams** | Head camera (about 29 cm up) and floor camera (about 14 cm up). |
| **USB mic and USB speaker** | Through a small USB hub. |
| **7-inch screen** | The face. HDMI through a DisplayPort adapter to the Orin. |
| **3S2P 18650 pack with BMS** | About 7.2 Ah. 12.6 V when full. |
| **15 A inline fuse and a main switch** | Between the pack and everything else. |
| **USB hub** | Mic, speaker, lidar adapter and the screen's power. |

Body: about 30 cm long, 33 cm wide and 33 cm tall including the lidar. Wheels 107.6 mm diameter.

## Power

```mermaid
flowchart LR
    BAT["3S2P 18650 pack<br/>12.6 V max"] --> FUSE["15 A fuse"] --> SW["Main switch"]
    SW --> DRV["DBH-12 motor driver"] --> MOT["4 motors"]
    SW --> ORIN["Jetson AGX Orin<br/>barrel jack"]
    ORIN -- "USB" --> ESP["ESP32<br/>(powered by USB only)"]
    ORIN -- "USB" --> HUB["USB hub"]
```

- **The ESP32 is powered only by USB from the Orin.** No battery wire goes to it.
- The ESP32 and the motor driver **share ground**; the control signals need that.
- The motor driver's **V+ pin stays unconnected**: it carries 5 V from the driver side and can damage the ESP32.
- With the main switch **off**, the Orin's barrel plug reads about 0 V, so the pack can charge with the switch off.
- All four motors starting from rest pull 10-13 A for a few hundred milliseconds, close to the 15 A fuse. A soft-start
  ramp of about 300 ms in the firmware avoids nuisance trips.
- The driver is rated 5-12 V and a full 3S pack is 12.6 V: it works, but it's at the edge.

## How the Orin is connected

**USB only, nothing on the 40-pin header.** That was the lesson from the first board.

| Port | Device |
|---|---|
| USB direct | Head webcam, ESP32, USB hub |
| USB hub | Speaker, mic, lidar (CP2102 adapter), screen power |
| DisplayPort | 7-inch screen (through an HDMI adapter) |

The ESP32 and the lidar adapter both use CP2102 chips with the same serial number, so tell them apart by
`/dev/serial/by-path/...`, not by `ttyUSB` number. If a cable moves to another port, the path changes.

## ESP32 pin map

**I2C buses**

| Device | SDA | SCL | Address |
|---|---|---|---|
| IMU (MPU6500) | GPIO21 | GPIO22 | 0x68 |
| ToF (SEN0628), its own bus | GPIO14 | GPIO15 | 0x33 |

**Motor driver (DBH-12)**

| Channel | Motors | IN1 | IN2 | EN |
|---|---|---|---|---|
| A | Left | GPIO25 | GPIO26 | GPIO27 |
| B | Right | GPIO32 | GPIO12 | GPIO13 |

**Encoders (C1 / C2), VCC on 3.3 V**

| Wheel | C1 | C2 |
|---|---|---|
| Front left | GPIO4 | GPIO16 |
| Rear left | GPIO17 | GPIO18 |
| Front right | GPIO19 | GPIO23 |
| Rear right | GPIO36 | GPIO39 |

Notes:
- GPIO36 and GPIO39 are input-only with no internal pull-ups; they rely on the encoder board's own.
- GPIO12 is a strapping pin: if it's held high at power-up, the ESP32 won't boot. It was fine with the driver
  attached; if the ESP32 ever refuses to start, unplug this wire first.
- Avoid the other strapping pins (0, 2, 5, 15) for outputs.
- Encoder M1/M2 wires go **only** to the motor driver outputs, never to the ESP32 board.
- Directions: on my robot the left side needed reversing in firmware, and the right encoders count up when rolling
  backward. Check yours on the bench with the wheels in the air.

## Lidar mounting

The LD06 sits at the back left like a chimney, about 31 cm above the floor, so it can't see anything lower than the
body. Its zero angle pointed to the robot's left, so the robot's front is at 270° in lidar coordinates (a 90° yaw
offset). Test this on yours before mapping.
