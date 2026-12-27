# BMO — AI-Powered Interactive Mini Robot

**BMO (Mini Robot)** is an interactive companion robot system that integrates **Computer Vision & Voice AI**, a **Flutter mobile control app**, and **multi-board IoT hardware** over Wi-Fi, WebSockets, mDNS, and UART.

It can recognize registered faces, register new guests directly from the mobile app, detect objects with YOLOv8, wave/dance/walk using 6 servo motors, speak responses via I2S audio, and express emotions on an OLED face in response to touch.

---

## System Architecture

```text
+--------------------+    HTTP POST (/flutter)    +---------------------------+
|    Flutter App     | -------------------------> |    FastAPI AI Server      |
|  (mini_robo/BLoC)  |   modes & guest photos     |     (AI/Server.py:8000)   |
+--------------------+                            +-------------+-------------+
                                                                |
                         +--------------------------------------+--------------------------------------+
                         | WebSocket (/ws/esp_cam)                                                     | WebSocket (/esp/ws/esp_audio)
                         | VGA JPEG frames                                                             | Mode/Motion commands + PCM audio
                         v                                                                             v
              +--------------------+                                                        +--------------------+
              |     ESP32-CAM      |                                                        |  ESP32 Audio/Relay |
              |   (esp_cam.ino)    |                                                        |    (esp32.ino)     |
              +--------------------+                                                        +---+------------+---+
                                                                                                |            |
                                                                                   I2S (PCM)    |            | UART (Serial2, 9600)
                                                                                   22050Hz/16b  v            v
                                                                                         +-----------+  +--------------------+
                                                                                         |  Speaker  |  |    Arduino Uno     |
                                                                                         +-----------+  |   (uno1.ino)       |
                                                                                                        | 6-DOF Servo Motion |
                                                                                                        +--------------------+

              +--------------------+
              |  OLED Face & Touch |   128x64 SH1106G I2C + RoboEyes
              | (1Mini_Robot.ino)  |   1 / 2 / 3+ taps -> Happy / Default / Angry
              +--------------------+
```

---

## Repository Structure

```text
.
├── AI/                      # FastAPI server, YOLOv8 detection, Face ID, TTS & audio
│   ├── Server.py            # Main FastAPI backend (HTTP + WebSockets)
│   ├── MainFlow.py          # Face recognition flow orchestration
│   ├── FaceId.py            # Face identification logic
│   ├── facenet_flow.py      # FaceNet embedding flow
│   ├── GuestAddPhoto.py     # Register new guest photos sent from Flutter
│   ├── Compare.py           # Face embedding comparison
│   ├── DetectObject.py      # YOLOv8 object detection helper
│   ├── HandShake.py         # Handshake/greeting trigger
│   ├── tts.py               # Text-to-Speech worker (FastPitch PCM synthesis)
│   ├── best.pt              # Trained YOLOv8 weights
│   └── faces.json           # Registered faces store
├── Flutter/                 # Cross-platform mobile app (mini_robo, Dart/Flutter)
│   ├── lib/
│   │   ├── core/            # Networking (HTTP, WebSocket, API constants) & theme
│   │   ├── logic/           # BLoC/Cubit state management (Camera & Movement)
│   │   ├── features/        # Home, Camera Modes, Movement, Feedback & Info screens
│   │   └── shared/          # Reusable UI components
│   └── pubspec.yaml
├── IOT/                     # Embedded firmware for ESP32 & Arduino boards
│   ├── esp_cam.ino          # ESP32-CAM JPEG WebSocket streamer
│   ├── esp32.ino            # ESP32 WebSocket client, I2S audio player & UART bridge
│   ├── uno1.ino             # Arduino Uno 6-servo motion controller
│   └── 1Mini_Robot.ino      # OLED RoboEyes expressions & touch sensor moods
├── BMO_Project_Report.pdf   # Full project documentation / report
└── app.apk                  # Prebuilt Android application package
```

---

## Core Subsystems

### 1. AI & Backend Server (`AI/`)
- **Framework:** FastAPI + Uvicorn (port `8000`) with async WebSockets.
- **Vision Modes:**
  - **Face Recognition (`F`):** Identifies known individuals via `MainFlow` / FaceNet flow, triggers greetings and a hand-wave signal (`H`) on `"hello"` responses.
  - **Object Detection (`O`):** Runs Ultralytics **YOLOv8** (`best.pt`, confidence threshold `0.6`) on incoming ESP32-CAM frames.
- **Guest Registration:** Accepts uploaded images on `POST /flutter` with the guest's name in the `mode` header, adds the face via `GuestAddPhoto`, and reloads the recognition pool.
- **Voice / TTS:** Synthesizes speech using `fast_pitch` and streams/plays audio responses (`send_audio_to_esp` chunks PCM audio over WebSocket; `speak` handles server-side playback).

### 2. Flutter Mobile App (`Flutter/`)
- Built with **Flutter** (Dart SDK `^3.9.2`) and **BLoC/Cubit** (`flutter_bloc`).
- Key packages: `http`, `web_socket_channel`, `flutter_joystick`, `image_picker`, `flutter_image_compress`, `google_nav_bar`, `flutter_svg`.
- Allows switching between AI/device modes, capturing and uploading guest photos, controlling robot movement via joystick and action buttons, and viewing project info/feedback screens.

### 3. IoT & Robotics Hardware (`IOT/`)
- **ESP32-CAM (`esp_cam.ino`):** Streams VGA JPEG frames over WebSocket (`/ws/esp_cam`) using mDNS server discovery and supports temporary stream pause (`W`).
- **ESP32 Audio & Command Relay (`esp32.ino`):** Connects to `/esp/ws/esp_audio`, resolves the server via mDNS, plays 22050 Hz / 16-bit mono PCM audio over **I2S** (`BCLK=26`, `LRC=25`, `DOUT=22`), and forwards control commands via **UART (`Serial2`, 9600 baud)** to the Arduino Uno.
- **Arduino Uno (`uno1.ino`):** Drives **6 servo motors** (Right/Left Hand, Right/Left Leg, Right/Left Foot on pins `11, 10, 9, 8, 7, 6`) with smooth interpolated movement for walking, waving, dancing, and manual arm control.
- **Expressive Display (`1Mini_Robot.ino`):** Renders animated eyes (`FluxGarage_RoboEyes`) on a **128×64 SH1106G I2C OLED** with auto-blinking and touch-driven mood changes (1 tap: Happy, 2 taps: Normal, 3+ taps: Angry).

---

## Control Command Protocol

Commands sent from the Flutter app to `POST /flutter` (via the `mode` HTTP header) and relayed to the ESP32 / Arduino boards:

| Command | Action |
| :---: | :--- |
| `F` | Face Recognition / Greeting mode |
| `O` | YOLOv8 Object Detection mode |
| `H` | Greeting hand wave |
| `D` | Dance routine |
| `S` | Stop / neutral legs |
| `ON` / `OFF` | Enable / disable manual movement mode |
| `MF` / `MB` | Move forward / backward |
| `LU` / `LD` | Left hand up / down |
| `RU` / `RD` | Right hand up / down |
| `A`, `I`, `R`, `T`, `M` | Additional device modes forwarded to ESPs |

---

## Getting Started

1. **AI Server:**
   - Install dependencies listed in `AI/Requirements` (Python, OpenCV, Ultralytics, FastAPI, Uvicorn, etc.).
   - Place `best.pt` and `faces.json` in `AI/`, then run:
     ```bash
     cd AI
     python Server.py
     ```
2. **IoT Boards:**
   - Update Wi-Fi credentials (`WIFI_SSID` / `WIFI_PASS`) and `SERVER_HOSTNAME` (used for mDNS discovery) in `IOT/esp32.ino` and `IOT/esp_cam.ino`.
   - Flash `esp_cam.ino`, `esp32.ino`, `uno1.ino`, and `1Mini_Robot.ino` to their respective boards.
   - Ensure all boards, the server machine, and the phone are on the same local network.
3. **Flutter App:**
   - Install `app.apk` directly on Android, **or** build from source:
     ```bash
     cd Flutter
     flutter pub get
     flutter run
     ```

## Documentation
See [`BMO_Project_Report.pdf`](./BMO_Project_Report.pdf) for the full technical documentation and report.
