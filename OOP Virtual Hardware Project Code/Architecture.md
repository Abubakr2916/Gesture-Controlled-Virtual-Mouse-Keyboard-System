├── PYTHON_Main_Body.py       # Main entry point, webcam loop, and mode coordinator
├── Hands_Tracking.py         # Hand_Detection class wrapping MediaPipe Hands
├── Mouse_Events.py           # Mouse_Fingers_Detection class for cursor & click actions
├── Keyboard_Events.py        # Keyboard_Fingers_Detection class & UDP socket sender
├── Suporting_Functions.py    # Coordinate mapping, landmark extraction & wrist-cross detection
├── CPP_Main_Body.cpp         # WinSock2 UDP listener on port 5005
├── Keyboard_KeyReceiver.h    # Header file for Windows key injection
└── Keyboard_KeyReceiver.cpp  # SendInput() implementation for OS-level key presses
``` [0.1.1]

---

## 🧩 OOP Concepts Applied
* **Encapsulation:** Internal cooldown timers (`prev_left`, `prev_right`, `prev_double`) and socket configurations are kept inside their respective classes [0.1.1].
* **Abstraction:** Complex landmark math, coordinate interpolation, and OS API calls are hidden behind clean methods like `cursor_movement()` and `pressing_keyboard_key()` [0.1.1].
* **Composition:** `PYTHON_Main_Body.py` instantiates and coordinates `Hand_Detection`, `Mouse_Fingers_Detection`, and `Keyboard_Fingers_Detection` rather than relying on rigid inheritance [0.1.1].

---

## ⚠️ Limitations & Future Scope
* **Current Limitations:** Windows-only (`WinSock2`/`SendInput`), supports numeric keys (`0–9`) and `Backspace` only, and sensitive to low-light conditions [0.1.1].
* **Future Improvements:** Full A–Z alphabet support via ASL fingerspelling, two-finger scroll gestures, an on-screen gesture overlay, and custom key-mapping settings [0.1.1].

---

## 👥 Contributors (Group #7)
* **Muhammad Abubakar** (`NUM-BSCS-2025-28`) — C++ Backend & Windows `SendInput` Integration [0.1.1]
* **Muhammad Touseef Akhtar** (`NUM-BSCS-2025-40`) — Hand Tracking Pipeline, Main Loop & Utilities [0.1.1]
* **Iqra Bibi** (`NUM-BSCS-2025-21`) — Mouse Gesture Logic & Click Cooldowns [0.1.1]
* **Sehrish** (`NUM-BSCS-2025-52`) — Keyboard Gesture Mappings & UDP Client [0.1.1]
