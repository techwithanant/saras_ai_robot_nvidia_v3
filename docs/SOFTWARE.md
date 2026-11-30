# Software

[Back to the README](../README.md)

Everything below runs on the Jetson AGX Orin. Nothing talks to the internet once it's set up.

## 1. Operating system

- **[JetPack 7.2.1](https://developer.nvidia.com/embedded/jetpack)** (L4T R39.2.1, Ubuntu 24.04).

## 2. ROS 2

- **[ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html)**, the desktop install.
- One workspace for your robot's packages and one for the micro-ROS agent.
- Run each always-on part (agent, lidar, cameras, brain, voice, navigation) as a **systemd service**, so the robot
  comes up on its own at boot without a laptop.

## 3. ESP32 and micro-ROS

- **[micro-ROS](https://micro.ros.org)** on the ESP32, with
  [micro_ros_arduino](https://github.com/micro-ROS/micro_ros_arduino) built for Jazzy.
- **Pin the ESP32 Arduino core to 2.0.x** (I used 2.0.17). The precompiled micro_ros_arduino library for Jazzy is built
  for core 2.x; on 3.x its timers ran at 1 Hz for me.
- The ESP32 publishes wheel ticks, IMU and ToF, and subscribes to motor commands.
- Link to the Orin: USB serial at **921600 baud**, with the micro-ROS agent on the Orin:

```
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/serial/by-path/<your-esp32-port> -b 921600
```

## 4. Lidar, mapping and navigation

- **LD06 driver** for ROS 2 (230400 baud through the USB-UART adapter).
- **[SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox)** to build the map of your home. Drive slowly, close
  loops, then save the map.
- **[Nav2](https://nav2.org)** on the saved map for path planning and obstacle avoidance. Get "send a goal in RViz and
  it drives there" working **before** adding any AI.
- Odometry from the wheel encoders plus the IMU. Calibrate ticks per metre against a wall with the lidar (mine was
  about 6,500 ticks per metre).

## 5. The brain

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** `llama-server`, running
  **[Qwen3-VL-30B-A3B](https://huggingface.co/Qwen/Qwen3-VL-30B-A3B-Instruct)** (a mixture-of-experts vision-language
  model; only about 3B parameters are active per token, which is why it's fast on the Orin).
- About **40 tokens per second** on the Orin, which beat **[Google Gemma](https://ai.google.dev/gemma)** (about 26) in my
  tests. Speed matters more than you'd think when a robot is waiting to answer.
- Keep the server local (`127.0.0.1`) and give the model a **small set of tools** instead of raw motor control:
  go to a place, look with a camera, remember or recall an object, stop.

## 6. Ears and voice

- **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** with the `small.en` model on the GPU for speech-to-text.
  Simple wake word: act when the transcript contains the robot's name.
- **[Piper](https://github.com/OHF-Voice/piper1-gpl)** for the voice, on the CPU. I used the
  `en_US-hfc_female-medium` voice, pitched up slightly with a light robot effect.

## 7. Vision for the ball game

- **[YOLOX-S](https://github.com/Megvii-BaseDetection/YOLOX)** (COCO "sports ball" class), converted to a **TensorRT
  FP16 engine** on the Orin. About 446 ms per picture on the CPU, about 4.8 ms on the GPU.
- The detector answers "where is the ball" many times a second; the language model only writes what Saras says.

## 8. Letting Saras write its own code

- **[OpenCode](https://opencode.ai)** pointed at the same local `llama-server`, running on the robot.
- Give it one clear goal, the hardware it can touch (ESP32 port, pin map) and a way to test safely (wheels in the
  air). If it keeps returning the same broken code, ask it to **start over from scratch** instead of fixing.

## 9. The 3D map app

A small web app on the Orin shows the map, Saras's live position, its home spot, the lidar points, the sensors and
the path Nav2 is planning. The map labels came from Saras's own photos while exploring; I corrected the wrong ones
by hand (it put a window in the middle of a room and called my living room an office).
