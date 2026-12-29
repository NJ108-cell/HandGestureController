# Hand Gesture Controller

[![Stars](https://img.shields.io/github/stars/NJ108-cell/HandGestureController?style=flat-square)](https://github.com/NJ108-cell/HandGestureController/stargazers) [![Last commit](https://img.shields.io/github/last-commit/NJ108-cell/HandGestureController?style=flat-square&branch=master)](https://github.com/NJ108-cell/HandGestureController/commits/master) [![Primary language](https://img.shields.io/github/languages/top/NJ108-cell/HandGestureController?style=flat-square)](https://github.com/NJ108-cell/HandGestureController)

**Project dashboard:** [Repository](https://github.com/NJ108-cell/HandGestureController) · [Issues](https://github.com/NJ108-cell/HandGestureController/issues) · [Commits](https://github.com/NJ108-cell/HandGestureController/commits/master) · [Releases](https://github.com/NJ108-cell/HandGestureController/releases)

<table><tr><td><strong>CAMERA INPUT</strong><br>Hand landmarks</td><td align="center"><strong>GESTURE ROUTER</strong><br>Mode selection</td><td align="right"><strong>DESKTOP OUTPUT</strong><br>Cursor / scroll / audio</td></tr><tr><td colspan="3"><code>TRACK</code> → <code>INTERPRET</code> → <code>CONTROL</code></td></tr></table>

<details><summary>Open the gesture-control map</summary>

[Capabilities](#core-capabilities) · [Feature modes](#feature-breakdown) · [Project structure](#project-structure)

</details>


<table>
<tr><td colspan="5" align="center"><strong>GESTURE CONTROL / LIVE REPOSITORY PULSE</strong><br><sub>Project-level counters and activity, not account-wide profile totals.</sub></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/HandGestureController/stargazers"><img src="https://img.shields.io/github/stars/NJ108-cell/HandGestureController?style=for-the-badge&amp;color=60A5FA&amp;logo=github&amp;logoColor=white" alt="HandGestureController Stars"></a> <a href="https://github.com/NJ108-cell/HandGestureController/network/members"><img src="https://img.shields.io/github/forks/NJ108-cell/HandGestureController?style=for-the-badge&amp;color=60A5FA&amp;logo=github&amp;logoColor=white" alt="HandGestureController Forks"></a> <a href="https://github.com/NJ108-cell/HandGestureController/issues"><img src="https://img.shields.io/github/issues/NJ108-cell/HandGestureController?style=for-the-badge&amp;color=60A5FA&amp;logo=github&amp;logoColor=white" alt="HandGestureController Issues"></a> <a href="https://github.com/NJ108-cell/HandGestureController/graphs/contributors"><img src="https://img.shields.io/github/contributors/NJ108-cell/HandGestureController?style=for-the-badge&amp;color=60A5FA&amp;logo=github&amp;logoColor=white" alt="HandGestureController Contributors"></a> <a href="https://github.com/NJ108-cell/HandGestureController/pulse"><img src="https://img.shields.io/github/commit-activity/m/NJ108-cell/HandGestureController?style=for-the-badge&amp;color=60A5FA&amp;logo=github&amp;logoColor=white" alt="HandGestureController Monthly commits"></a></td></tr>
<tr><td colspan="5" align="center"><a href="https://github.com/NJ108-cell/HandGestureController/pulse">Activity timeline</a> · <a href="https://github.com/NJ108-cell/HandGestureController/graphs/languages">Language mix</a> · <a href="https://github.com/NJ108-cell/HandGestureController/graphs/contributors">Contributor graph</a> · <a href="https://github.com/NJ108-cell/HandGestureController/issues">Issue tracker</a></td></tr>
</table>

<details><summary>Explore the live project dashboard</summary>

[Repository overview](https://github.com/NJ108-cell/HandGestureController) · [Commit history](https://github.com/NJ108-cell/HandGestureController/commits) · [Release history](https://github.com/NJ108-cell/HandGestureController/releases)

</details>

## Overview

HandGestureController uses webcam-based hand tracking to control desktop interactions.  
The documented capabilities include cursor movement, scrolling, clicks, and Windows volume controls.  
It is implemented in Python with OpenCV and MediaPipe.  

## Features

- Track hand gestures through a webcam.
- Control cursor movement, scrolling, and mouse actions.
- Switch gesture modes and control Windows volume.

## Technology stack

- **Languages / implementation:** Python.
- **Frameworks and services:** Refer to the detailed project documentation; no additional dependencies are asserted here.

## Getting started

Install the documented Python dependencies and run the application as described below.

## Usage

Use the supported hand gestures described in the detailed documentation to control desktop actions.

## Contributing

1. Open an issue describing the proposed change or problem.
2. Submit focused changes with a clear description and verification notes.
3. Keep configuration and credentials out of commits.

## Detailed documentation

##  Overview

**AI Virtual Hand Gesture Controller** is a real-time gesture recognition system that lets you control your computer using only your hand in front of a webcam. It uses **OpenCV**, **MediaPipe**, and **PyAutoGUI** to translate natural finger positions into system actions like cursor movement, clicks, scrolling, and volume control.

The goal is to showcase **AI-driven human–computer interaction** with a smooth, responsive, and visually intuitive flow — like a 2D animated control layer on top of your desktop.

---

##  Core Capabilities

-  **Cursor movement** using your index finger.
-  **Left & Right clicks** using pinch gestures.
-  **Smooth scrolling** using vertical two-finger gestures.
-  **Volume control** using the distance between fingers (Windows, via Pycaw).
-  **Mode-specific behavior** for navigation, scrolling, and audio control.
-  **FPS overlay** to monitor real-time performance.

---

##  Technologies Used

| Component           | Technology          |
|--------------------|---------------------|
| Hand Detection     | MediaPipe Hands     |
| Computer Vision    | OpenCV             |
| System Control     | PyAutoGUI, Pycaw   |
| Math / Arrays      | NumPy              |
| OS Audio (Windows) | Pycaw, comtypes    |
| Language           | Python 3.x         |

---

##  Project Structure

```bash
Hand-Gesture-Controller/
├── HandTrackingModule.py   # Hand detection & landmark utilities
├── main.py                 # Gesture logic and system control
└── README.md
```

---

##  Feature Breakdown

###  Real-Time Hand Tracking
- Uses **MediaPipe Hands** to detect 21 key landmarks.  
- Tracks up to **one hand** with configurable detection and tracking confidence.  
- Draws connections for clear visual feedback.

###  Cursor Control Mode
- Move the mouse pointer using the **index finger tip**.  
- Coordinate mapping from camera space → screen space.  
- **Smoothing / interpolation** reduces jitter for a stable 2D cursor animation.  
- **Left click** with thumb–index pinch.  
- **Right click** with thumb–pinky pinch (configurable).

###  Volume Control Mode (Windows)
- Uses **thumb–index distance** as a volume slider.  
- Mapped to system audio range with interpolation.  
- Visual volume bar overlay for feedback.  
- Powered by **Pycaw** and **comtypes**.

###  Scroll Mode
- Two-finger vertical movement = scroll gesture.  
- Scroll direction (up/down) detected from relative finger movement.  
- Scroll “readiness” logic to avoid accidental scrolling.

###  Performance Overlay
- FPS display rendered on the frame.  
- Tunable detection and tracking confidence.  
- Adjustable smoothing factor for motion.

---

## ✋ Gesture Controls

| Gesture                    | Action           |
|---------------------------|------------------|
| ✊ All fingers closed      | Neutral / Idle   |
| ☝ Index finger up         | Scroll Mode      |
|  Thumb + Index up       | Volume Mode      |
| ✋ All fingers open        | Cursor Mode      |
|  Thumb pinch            | Left Click       |
|  Pinky pinch            | Right Click      |

> These gestures can be extended or customized in `main.py`.

---

## ⚙ Installation Guide

### 1 Clone the Repository

```bash
git clone https://github.com/your-username/hand-gesture-controller.git
cd hand-gesture-controller
```

### 2 Install Dependencies

```bash
pip install opencv-python mediapipe numpy pyautogui pycaw comtypes
```

> ⚠ **Note:** Pycaw-based volume control works only on **Windows**.

---

## ▶ How to Run

```bash
python main.py
```

- The app opens a webcam window.  
- Perform gestures in front of the camera.  
- Press **Q** to exit.

---

##  How It Works (High Level)

1. **Hand Detection**
   - Capture frame → convert to RGB.  
   - Process with **MediaPipe Hands**.  
   - Extract 21 landmark points per detected hand.

2. **Gesture Recognition**
   - Determine which fingers are up/down.  
   - Match patterns to predefined gesture states.  
   - Switch between **Cursor**, **Scroll**, **Volume**, and **Neutral** modes.

3. **Cursor Mapping**
   - Map landmark coordinates from camera resolution to **screen resolution**.  
   - Apply smoothing:  
     \- New position = previous + (current - previous) / smoothing factor.  
   - Use **PyAutoGUI** to move the cursor and trigger clicks.

4. **Volume Mapping (Windows)**
   - Measure thumb–index distance.  
   - Interpolate to system volume range via Pycaw.  
   - Update system master volume in real-time.

---

##  Performance Tuning

- **Detection confidence**: adjust for more stable or more sensitive detection.  
- **Tracking confidence**: tune for robustness vs responsiveness.  
- **Smoothing factor**: higher value = smoother but less snappy cursor.  
- **Frame size / camera resolution**: balance between clarity and FPS.

---

##  System Requirements

- **OS**: Windows (for full feature set, especially volume control).  
- **Hardware**:  
  - Webcam  
  - Decent CPU for real-time processing  
- **Software**:  
  - Python 3.7+  
  - Good lighting for optimal detection.

---

##  Limitations

- Works best with **a single hand** visible in the frame.  
- Volume control currently **Windows-only** (Pycaw).  
- Strong backlight or cluttered backgrounds can reduce accuracy.  
- Designed for desktop usage, not mobile.

---

##  Future Improvements

- Multi-hand support and multi-user modes.  
- GUI interface for configuration and gesture visualization.  
- Mac/Linux-compatible audio control.  
- Per-user **gesture customization** and profiles.  
- ML-based gesture learning (train your own gestures).  
- Enhanced overlays with dynamic 2D effects.

---

##  Contributing

Contributions are welcome.

1. Fork the repo  
2. Create a feature branch  
3. Implement your changes  
4. Add/update relevant documentation  
5. Open a Pull Request

```bash
git checkout -b feature/add-custom-gesture
git commit -m "Add three-finger screenshot gesture"
git push origin feature/add-custom-gesture
```

---

##  Author

Developed using **OpenCV** and **MediaPipe** to demonstrate real-time **AI-based human–computer interaction** through hand gestures and 2D motion control.

<div align="center">

### Wave your hand. Command your system.

</div>
