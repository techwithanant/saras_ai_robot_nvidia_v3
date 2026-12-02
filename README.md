# Saras 3: an AI Robot That Runs Fully Offline

<p align="center">
  <img src="assets/saras3_front.jpg" alt="Saras 3, a black and lime-green four-wheeled robot with glowing green eyes on its screen" width="720">
</p>

<p align="center">
  <img alt="NVIDIA Jetson AGX Orin" src="https://img.shields.io/badge/NVIDIA-Jetson%20AGX%20Orin%2064GB-76B900?style=flat-square&logo=nvidia&logoColor=white">
  <img alt="ROS 2 Jazzy" src="https://img.shields.io/badge/ROS%202-Jazzy-22314E?style=flat-square&logo=ros&logoColor=white">
  <img alt="Nav2" src="https://img.shields.io/badge/Nav2-navigation-22314E?style=flat-square">
  <img alt="Qwen3-VL" src="https://img.shields.io/badge/Brain-Qwen3--VL--30B--A3B-5A4FCF?style=flat-square">
  <img alt="llama.cpp" src="https://img.shields.io/badge/Runtime-llama.cpp-333333?style=flat-square">
  <img alt="ESP32 micro-ROS" src="https://img.shields.io/badge/ESP32-micro--ROS-E7352C?style=flat-square&logo=espressif&logoColor=white">
  <img alt="No cloud" src="https://img.shields.io/badge/Cloud-none-555555?style=flat-square">
</p>

**Video:** https://youtu.be/ZDuFqNho85M

Saras is my home robot, and this is its third version. Saras 2 sent every thought to a cloud model and waited for the
answer. Saras 3 does everything on the robot itself, on an NVIDIA Jetson AGX Orin: it hears, sees, thinks, talks,
maps my home, drives around it, remembers where it saw things and chases a ball outside, with no internet at all.

This repository is the **guide** to that build: the parts, the wiring, the software stack with links to every project
I used, the order I built it in, and the mistakes I made so you don't have to. There is no code here on purpose; the
idea is that you can follow the same steps with your own robot.

---

## The Saras series

| Version | Brain | Video | Repository |
|---|---|---|---|
| **Saras 1** | Raspberry Pi + ChatGPT | [I Built a ChatGPT AI Robot That Moves, Talks, and Thinks on Its Own](https://www.youtube.com/watch?v=e-nbSGRFP4Q) · [Hardware build](https://www.youtube.com/watch?v=IT1uBUsOmUY) | [saras-ai-robot](https://github.com/techwithanant/saras-ai-robot) |
| **Saras 2** | Raspberry Pi + Claude (cloud) | [What Happens When You Give Claude a Body?](https://www.youtube.com/watch?v=zrvFgxxDrIU) | [saras_ai_robot_v2](https://github.com/techwithanant/saras_ai_robot_v2) |
| **Saras 3** | Jetson AGX Orin, fully local | _coming soon_ | this repository |

---

## What Saras 3 can do

- **Answers out loud with no cloud.** Ask "who are you?" and it replies in about **2.8 s**, versus about 9 s for Saras 2.
- **Recognises its owner, and can't be fooled by a photo.** Holding up a printed face gets "are you pretending to be him?".
- **Drives by voice.** "Move back a little", "turn to your left".
- **Wrote its own motor code** with OpenCode and the same local model, on the robot, with no internet.
- **Explores a home it has never seen,** talking about what it finds and remembering where it saw it.
- **Builds a map** from the lidar and its own photos, then navigates it with Nav2 ("go to the kitchen", "go to your home").
- **Plans around obstacles** and recovers when a path opens up.
- **Remembers objects:** it saw my sneakers in the kitchen and could still tell me where they were after driving back to the couch, a whole room away.
- **Plays ball outside,** using a GPU object detector for speed and the language model for its personality.

<p align="center">
  <img src="assets/saras3_outdoor.jpg" alt="Saras 3 outdoors in a parking lot at golden hour" width="720">
</p>

---

## How it fits together

```mermaid
flowchart LR
    subgraph Orin["NVIDIA Jetson AGX Orin 64 GB"]
        STT["Ears<br/>whisper.cpp small.en (GPU)"]
        LLM["Brain<br/>Qwen3-VL-30B-A3B<br/>llama.cpp server"]
        TTS["Voice<br/>Piper"]
        DET["Ball finder<br/>YOLOX-S, TensorRT (GPU)"]
        ROS["ROS 2 Jazzy<br/>Nav2 + SLAM Toolbox"]
        MAP["Map app<br/>(3D home map)"]
    end
    MIC(("USB mic")) --> STT --> LLM
    CAM(("2 webcams")) --> LLM
    CAM --> DET --> ROS
    LLM --> TTS --> SPK(("USB speaker"))
    LLM -- "tools: go to, look, remember" --> ROS
    LID(("LD06 lidar")) --> ROS
    ROS <--> MAP
    ROS <-- "micro-ROS over USB serial" --> ESP["ESP32<br/>motors, encoders, IMU, ToF"]
    ESP --> MOT(("4 motors"))
```

The split that made it work: **the language model decides what to do, and ROS 2 and Nav2 do it.** The model never
steers the wheels directly; it calls tools like "go to the kitchen", and Nav2 plans and follows the path. For the ball,
the fast part (where is the ball, many times a second) is a small detector on the GPU, and the slow part (what to say)
is the language model.

---

## Hardware

Full list, wiring and pin maps: **[docs/HARDWARE.md](docs/HARDWARE.md)**

| Part | What it does |
|---|---|
| NVIDIA Jetson AGX Orin 64 GB | Runs everything: speech, vision, language model, voice, ROS 2 |
| ESP32 (30-pin) on an expansion board | Motors, encoders, IMU and ToF, talking to the Orin over micro-ROS |
| DBH-12 dual 30 A H-bridge | Drives the four motors |
| 4x JGA25-370 motors with encoders | Movement and odometry |
| LDROBOT LD06 lidar (via a CP2102 USB adapter) | Mapping and obstacle avoidance |
| DFRobot SEN0628 8x8 ToF | Close obstacles at the front bumper |
| MPU6500 IMU (GY-521 board) | Turning and orientation |
| 2 USB webcams (head and floor) | Vision |
| USB mic, USB speaker, 7-inch screen | Ears, voice and face |
| 3S2P 18650 pack with BMS, 15 A fuse, switch | Power |

---

## Software

Install notes and links for every piece: **[docs/SOFTWARE.md](docs/SOFTWARE.md)**

| Layer | What I used |
|---|---|
| OS | [JetPack 7.2.1](https://developer.nvidia.com/embedded/jetpack) (Ubuntu 24.04) |
| Robot framework | [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/) |
| Navigation and mapping | [Nav2](https://nav2.org) and [SLAM Toolbox](https://github.com/SteveMacenski/slam_toolbox) |
| Microcontroller link | [micro-ROS](https://micro.ros.org) on the ESP32 |
| Brain (vision + language) | [Qwen3-VL-30B-A3B](https://huggingface.co/Qwen/Qwen3-VL-30B-A3B-Instruct) on [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Also tested | [Google Gemma](https://ai.google.dev/gemma) |
| Ears | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| Voice | [Piper](https://github.com/OHF-Voice/piper1-gpl) |
| Ball detector | [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) as a TensorRT engine |
| Self-written motor code | [OpenCode](https://opencode.ai) with the same local model |

---

## Numbers from the video

| Test | Result |
|---|---|
| "Who are you?" answer time | **2.8 s** (Saras 2 with a cloud model: about 9 s) |
| Brain speed, Qwen3-VL-30B-A3B | about **40 tokens/s** (Gemma: about 26) |
| Spotting the ball, CPU vs GPU | about **0.45 s** vs about **5 ms** per picture (about 90x faster) |
| Power while running | around **30 W** |

---

## Build order

The order I rebuilt Saras in after the smoke, testing each part on its own before adding the next:

1. **The ESP32 board first.** Check it shows up over USB.
2. **Then the motor driver.** Test the motors with the wheels in the air, then the encoders.
3. **Then the motion sensor and the lidar,** one at a time.
4. **Finally, the Orin itself,** with everything plugged in over USB.
5. **micro-ROS:** ESP32 firmware plus the micro-ROS agent on the Orin. Confirm the topics arrive.
6. **Mapping:** drive it around and build a map of your home. Save it.
7. **Nav2** on the saved map: send it goals before any AI is involved.
8. **The brain:** the vision-language model, then speech-to-text and the voice.
9. **Connect the brain to ROS 2** through a small set of tools (go to a place, look, remember an object).
10. **Explore and label:** let it drive around, take pictures and name the rooms; fix the wrong labels yourself.
11. **Only then,** the fun extras: following a ball, its own motor code, a face.

---

## Mistakes to avoid

The full list with the details: **[docs/LESSONS.md](docs/LESSONS.md)**

**I fried my first Orin.** I was powering the lidar from one of the Orin's 5 V pins, and one of the jumper wires had
a loose bare end. It touched something on the battery side, battery voltage went straight into the Orin's 5 V line,
and the wire melted onto the case. After that the power light just kept blinking and the board wouldn't boot, not even
in recovery mode. That was completely my mistake, not the board's. NVIDIA went one step further and sent me a
replacement board, with three tips I'll pass on:

1. **Unplug the battery before you rewire anything.**
2. **Insulate and secure every loose wire.**
3. **Check your wiring against the pinout** before you power on.

In Saras 3 the Orin uses **USB only, nothing on its GPIO header**, and that's what I'd recommend.

---

## Where it still struggles

- **Tight doorways.** It still has trouble getting through narrow gaps.
- **No way around an obstacle:** it gets a bit confused and goes around in circles, but finds its way as soon as the
  path opens up again.
- **Battery life.** When I asked Saras what to upgrade, its first answer was a better battery.
- **Its own motor code** works, but it's slower and sometimes not very reliable.

---

## Let Saras write its own code

The one instruction I gave Saras (OpenCode running the same local model, on the robot):

```
Build the logic to move yourself forward and backward using the motors and the ESP32 connected to you.
```

What happened: its first attempt only ever drove forward, and it would never have switched the motors on. Twice it
told me "yes, you are absolutely right, let me fix that" and sent back exactly the same code. When I asked it to start
over from scratch, the fifth attempt worked: forward, backward and stop. It's slower and sometimes not very reliable,
but this is a robot writing its own code, for its own body, on its own hardware.

---

## Learn the ideas behind it

How local AI models, quantization and robot software work, explained simply on my other channel:
**[Anant Explains](https://www.youtube.com/@anantexplainstech)**. A good start for this build:
[What Is Quantization? Why a Giant AI Fits on a Small PC](https://www.youtube.com/watch?v=EU_wJSy68uE).

---

**Tech With Anant** · [YouTube](https://www.youtube.com/@techwithanant-yt) · Tell me in the video's comments what Saras 4 should be.
