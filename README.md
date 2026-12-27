# Gesture-Controlled Virtual Mouse & Keyboard System 🖐️

A contactless computer input system that allows users to control their computer's mouse and keyboard using hand gestures captured through a standard webcam.

This project combines **Python, C++, Computer Vision, and Object-Oriented Programming (OOP)** to create a virtual input system without requiring a physical mouse or keyboard.

## 🚀 Features

### 🖱️ Mouse Control
Control your mouse using hand gestures:

- Cursor Movement
- Left Click
- Right Click
- Double Click

### ⌨️ Keyboard Control
Use hand gestures to generate keyboard inputs:

- Numeric keys (0–9)
- Backspace

### 🔄 Mode Switching
- Switch between Mouse Mode and Keyboard Mode.
- Use a wrist-cross gesture to toggle between modes.
- A cooldown mechanism prevents accidental repeated switching.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main gesture detection and control logic |
| C++ | Keyboard input injection |
| OpenCV | Webcam access and image processing |
| MediaPipe | Real-time hand landmark detection |
| NumPy | Coordinate mapping |
| PyAutoGUI | Mouse cursor and click control |
| UDP Sockets | Communication between Python and C++ |
| WinSock2 | UDP socket implementation in C++ |
| Windows SendInput API | Generating keyboard inputs |

## ⚙️ System Architecture

The project consists of two independent programs that communicate through a UDP socket on localhost.

**Working Flow:**

Webcam → Python (MediaPipe) → UDP Socket (Port 5005) → C++ Program → Windows SendInput API → Operating System

- **Python:** Detects hand gestures and controls mouse actions. It also sends keyboard commands to the C++ program.
- **C++:** Receives keyboard commands through UDP and generates the corresponding keyboard inputs using the Windows API.

Both programs must run simultaneously.

## 📋 Prerequisites

Before running the project, make sure you have:

- Windows Operating System
- Python installed
- MinGW C++ Compiler (g++)
- A working webcam
- Required Python libraries

### Install Python Dependencies

Open your terminal and execute:

```bash
pip install opencv-python mediapipe pyautogui numpy
```

## ▶️ How to Run

Follow these steps in the given order.

### Step 1: Compile the C++ Program

Open a terminal in the project directory and execute:

```bash
g++ CPP_Main_Body.cpp Keyboard_KeyReceiver.cpp -o Virtual_Project_V2.exe -lws2_32
```

This compiles the C++ source files and creates the executable.

### Step 2: Run the C++ Program

Start the compiled executable:

```bash
Virtual_Project_V2.exe
```

The C++ program will initialize the UDP socket and wait for incoming commands on port `5005`.

### Step 3: Run the Python Program

Open a second terminal in the project directory and execute:

```bash
python PYTHON_Main_Body.py
```

The webcam window should open, and hand gesture recognition will become active.

### Step 4: Exit the Program

Press **E** or **e** on your physical keyboard while the camera window is in focus to terminate the program.

## 🖐️ Gesture Controls

The system recognizes different hand gestures for mouse and keyboard operations.

### Mouse Mode
- Cursor Move
- Left Click
- Right Click
- Double Click

### Keyboard Mode
- Digit 0 to Digit 9
- Backspace

### Mode Switching
- Cross both wrists to switch between Mouse Mode and Keyboard Mode.

Refer to the project report for visual examples of the supported hand gestures.

## 🧠 Object-Oriented Programming Concepts

This project demonstrates several fundamental OOP concepts:

- **Classes and Objects:** Implementation of Hand_Detection, Mouse_Fingers_Detection, and Keyboard_Fingers_Detection classes.
- **Encapsulation:** Internal data and functionality are managed within their respective classes.
- **Abstraction:** Complex gesture detection and input operations are accessed through simple methods.
- **Constructors:** Used to initialize objects and their required configurations.
- **Composition:** The main program coordinates multiple specialized objects.

## ⚠️ Limitations

- Currently supports Windows only.
- Keyboard input is limited to numeric keys (0–9) and Backspace.
- Gesture recognition may be affected by poor lighting and background conditions.
- Mouse control primarily uses the first detected hand.

## 🔮 Future Improvements

- Add support for alphabetic keyboard inputs using ASL fingerspelling.
- Introduce gesture confidence scoring to improve recognition accuracy.
- Add scrolling functionality through hand gestures.
- Provide customizable gesture-to-key mappings.
- Add an on-screen gesture guide.
- Explore cross-platform compatibility.

## 👥 Project Team

**Group # 7 — Namal University Mianwali**

| Team Member | Contribution |
|---|---|
| Muhammad Abubakar | C++ Backend and Keyboard Input Injection |
| Muhammad Touseef Akhtar | Hand Tracking, Main Loop, and Supporting Functions |
| Iqra Bibi | Mouse Events and Gesture Detection |
| Sehrish | Keyboard Events and Gesture Detection |

**Course:** Object-Oriented Programming  
**Semester:** 2nd Semester  
**University:** Namal University Mianwali

---

## 📌 Project Overview

This project demonstrates how computer vision and object-oriented programming can be combined to develop a contactless computer interaction system.

By integrating Python and C++, it provides an alternative way to interact with a computer using only hand gestures and a standard webcam.

**Developed as an academic project for the Object-Oriented Programming course at Namal University Mianwali.**
