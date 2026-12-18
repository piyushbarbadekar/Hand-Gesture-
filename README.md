# BTP-1-Project — BMW iDrive Gesture-Driven Media Control System

A **touchless gesture-driven media & volume control system** inspired by BMW iDrive gesture controls. Built with **OpenCV** and **MediaPipe**, it supports both **Desktop (macOS / Windows / Linux)** and **Raspberry Pi (with Phone IP Webcam over Wi-Fi + Bluetooth Audio)**.

---

## 🌟 Key Features

- **Cross-Platform & Raspberry Pi Ready**:
  - **macOS**: Native AppleScript control for Spotify, Apple Music, and system volume.
  - **Windows**: `pycaw` audio endpoint control and virtual media keys.
  - **Linux / Raspberry Pi**: `pactl` / `wpctl` / `amixer` for volume (including `bluez` Bluetooth sinks), `playerctl` for MPRIS media players, and BlueZ AVRCP D-Bus fallback.
- **Phone as Wireless Camera (Raspberry Pi Edition)**:
  - Stream video from your Android phone over the same Wi-Fi using **IP Webcam** (`http://<PHONE_IP>:8080/video`), with threaded frame capture and automatic reconnect.
  - Supports `--headless` mode (auto-enabled over SSH when no display is attached).
- **3-Second Global Gesture Cooldown**:
  - Prevents accidental double-triggers or overlapping gestures by locking gesture detection for **3.0 seconds** after any gesture fires (with a live HUD countdown).
- **Smooth Tracking & BMW-Style HUD**:
  - EWMA landmark smoothing to eliminate hand jitter.
  - Circular dynamic volume gauge, glassmorphic HUD cards, and expanding ripple feedback.

---

## 📁 Project Structure

```text
BTP-1-Project/
├── version4_2.py       # Desktop / Laptop version (macOS, Windows, Linux)
├── version4_2_pi.py    # Raspberry Pi version (IP Webcam + Bluetooth + Headless)
├── setup_pi.sh         # One-command installer for Raspberry Pi OS (64-bit)
├── requirements.txt    # Python dependencies
├── README.md           # Main project documentation
├── README_PI.md        # Detailed Raspberry Pi + Bluetooth + IP Webcam guide
└── .gitignore
```

---

## 🤚 Gesture Controls

| Gesture | Action |
| :--- | :--- |
| ☝️ **Index Finger + Clockwise Rotation** | Volume **UP** |
| ☝️ **Index Finger + Counter-Clockwise Rotation** | Volume **DOWN** |
| 👉 **Long Swipe / Drag Hand Right** | **Next Track** |
| 👈 **Long Swipe / Drag Hand Left** | **Previous Track** |
| 👉 **Point Index Forward (Push)** | **Play / Pause** |
| ✌️ **Two Fingers (Peace / V Sign)** | **Mute / Unmute** Toggle |
| ✋ **Open Palm** | **Standby / Cancel** |

### Keyboard Shortcuts (when GUI window is open)
- `Q` or `ESC` — Quit
- `H` — Toggle HUD overlay
- `M` — Toggle Mute
- `R` — Reset volume to 50%

---

## 🚀 Quick Start — Desktop (macOS / Windows / Linux)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Sudhanshu230310/BTP-1-Project.git
   cd BTP-1-Project
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate        # macOS / Linux
   # venv\Scripts\activate         # Windows
   ```

3. **Install dependencies:**
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Run:**
   ```bash
   python version4_2.py
   ```

---

## 🍓 Quick Start — Raspberry Pi (8 GB RAM) + IP Webcam + Bluetooth

1. **Clone & run the Pi setup script:**
   ```bash
   git clone https://github.com/Sudhanshu230310/BTP-1-Project.git
   cd BTP-1-Project
   chmod +x setup_pi.sh
   ./setup_pi.sh
   source venv/bin/activate
   ```
   > **Note:** If you encounter `AttributeError: module 'mediapipe' has no attribute 'solutions'` on Raspberry Pi, install a compatible version inside `venv`:
   > ```bash
   > pip uninstall -y mediapipe
   > pip install "mediapipe==0.10.18"
   > ```

2. **Connect your Bluetooth speaker/device** to the Raspberry Pi (desktop Bluetooth icon or `bluetoothctl`) and start your music player.

3. **Start IP Webcam on your phone** (on the **same Wi-Fi** as the Pi) and note the IP shown on screen (e.g., `10.196.182.142:8080`).

4. **Run on Raspberry Pi:**
   ```bash
   # With a monitor attached:
   python version4_2_pi.py --camera http://<PHONE_IP>:8080/video

   # Over SSH (no monitor attached):
   python version4_2_pi.py --camera http://<PHONE_IP>:8080/video --headless

   # Using a USB webcam instead:
   python version4_2_pi.py --camera 0
   ```

For detailed Bluetooth pairing and troubleshooting steps, see [README_PI.md](README_PI.md).

---

## 🛠️ Tech Stack

- **Python 3.9+**
- **OpenCV** (`opencv-python`) — Video capture & glassmorphic HUD rendering
- **MediaPipe** (`mediapipe`) — Real-time 21-point 3D hand landmark detection
- **NumPy** — Coordinate smoothing & angle math
- **Linux Audio/Media**: `pactl`, `wpctl`, `amixer`, `playerctl`, `bluez` / `dbus`
