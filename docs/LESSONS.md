# Lessons and mistakes to avoid

[Back to the README](../README.md)

## 1. How I fried the first Orin

- I was excited, moving quickly, and wiring things the way I always had: jumper wires straight onto the board's pins.
- I was powering the lidar from one of the Orin's 5 V pins, and one of the jumper wires had a loose bare end.
- That end touched something on the battery side, and battery voltage went straight into the Orin's 5 V line.
  The wire melted right onto the case.
- After that, the power light just kept blinking and the board wouldn't boot, not even in recovery mode.

That was completely my mistake, not the board's. NVIDIA sent me a replacement board, along with three tips I now
follow every time:

1. **Unplug the battery before you rewire anything.**
2. **Insulate and secure every loose wire.**
3. **Check your wiring against the pinout** before power-on.

And my own: **keep the Orin on USB only.** Sensors go to the ESP32 or to USB adapters, never straight onto the
Orin's header from a robot that also has a big battery on board.

## 2. The motor driver

- My first motor test did nothing, even at 95 %. A multimeter found about **13 V on a signal pin**, and a faint glow
  pointed to wires sitting on the wrong rail (the V/G rows) of the ESP32 expansion board. After rewiring, the wheels
  turned. **Measure every pin of a cheap driver with the ESP32 disconnected before you wire it.**
- Leave the driver's **V+ pin unconnected** (it carries 5 V back toward the ESP32).
- Motors started turning at about 40-50 % duty; at 25 % they only beep. Keep the PWM below about 95 %.

## 3. Rebuild one part at a time

After the smoke I didn't rush a single step. I rebuilt Saras one part at a time, testing each one before adding the
next: the ESP32 board first, then the motor driver, then the motion sensor and the lidar, and finally the Orin itself,
with everything plugged in over USB. It's slow, but when something breaks you know exactly what did it, and the next
power-on had no smoke and no burning smell.
