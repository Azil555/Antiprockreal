# Smart Focus Camera Stand & Companion App

A desk-mounted camera stand and mobile app that helps you stay focused during study and work sessions by monitoring movement, tracking study vs. distracting apps, and sending visual/sound alerts over Wi-Fi.

<img src="images/WhatsApp Image 2026-12-02 at 19.19.01 (1).jpeg" width="500" alt="Focus timer and camera status screen">

## What It Does

You place the camera stand in front of your desk while studying or working, turn it on in the app, and let it track your movement automatically.

- **Movement tracking & alerts:** The camera monitors your movement and can light up a red LED or trigger alerts based on signals from the app over Wi-Fi.
- **Study & distraction control:** The companion app lets you turn the camera on/off, use *Free timer* or *Pomodoro* modes, and mark apps as study (allowed) or distracting (excluded from counted study time) using Android Usage Access.
- **Simulation mode:** You can test camera checks and alerts in simulation mode even before physical camera connection is active.
- **Pan & tilt framing:** Two SG90 servos allow horizontal rotation (~180°) and slight up/down tilt.

## Why We Built It

Focus directly affects how fast and well you learn and finish tasks without abrupt interruptions. We built this camera stand and app to reduce external distractions and help people complete work smoothly and consistently—especially people with ADHD who want to study, as well as anyone else who gets distracted easily.

## Tech Stack

- **Mobile App:** Flutter, Dart
- **Firmware / Connectivity:** Python, Wi-Fi
- **Electronics & Mechanics:**
  - Raspberry Pi Zero 2 W
  - Raspberry Pi Camera Module (or V2)
  - 2× SG90 micro servos (`Servo_SG90_Pan`, `Servo_SG90_Tilt`)
  - Red LED (`LED_Red`)
  - Active piezo buzzer (`Active_Buzzer`) + `2N2222` transistor
  - Custom PCB designed in KiCad (manufactured via JLCPCB)
  - 3D-printed enclosure designed in Onshape and mounted on a tripod

## How We Made It & Design Decisions

- **Hardware & PCB:** We designed the schematic (`circuit_kicad.kicad_sch`) and PCB layout for the Raspberry Pi Zero 2 W, connected two SG90 servos for pan (~180°) and tilt, and controlled the red LED and active piezo buzzer through a `2N2222` transistor.
- **3D Enclosure:** We modeled the housing and mounting parts in Onshape for a tripod setup and checked how the camera and board fit inside.
- **Key trade-offs:** We removed the screen and distance sensor because they weren't needed, and we avoided running AI processing directly on the device so the board wouldn't get overloaded
https://cad.onshape.com/documents/e7f7fb40aa73f4ca7c0d52a2/w/e3bbc74f22c64ef2dbaeef9b/e/ab6f494ce1c886f40b0f67b1?renderMode=0&uiState=6b105d69a88e4fc57973b2af

### Hardware & App Gallery

<img src="images/WhatsApp Image 2026-12-02 at 19.18.55 (1).jpeg" width="450" alt="3D model of the camera enclosure in Onshape">
<img src="images/WhatsApp Image 2026-12-02 at 19.18.55.jpeg" width="450" alt="Internal layout of the camera and electronics inside the housing">
<img src="images/WhatsApp Image 2026-12-02 at 19.18.56.jpeg" width="450" alt="Exploded/side view of the enclosure and hardware assembly">
<img src="images/WhatsApp Image 2026-12-02 at 19.18.57 (1).jpeg" width="450" alt="KiCad schematic for Raspberry Pi Zero 2 W, servos, buzzer, and LED">
<img src="images/WhatsApp Image 2026-12-02 at 19.18.57.jpeg" width="450" alt="KiCad PCB layout">
<img src="images/WhatsApp Image 2026-12-02 at 19.19.00.jpeg" width="450" alt="Device pairing screen in the mobile app">
<img src="images/WhatsApp Image 2026-12-02 at 19.19.01.jpeg" width="450" alt="Study and distracting apps selection screen">

### Challenges & Teamwork

At first, it was difficult to figure out 3D modeling, schematic design, and PCB layout from scratch. Early on, our team worked separately on individual parts without refining the shared concept and design together, which led to misunderstandings. Once we addressed those misunderstandings, shared our ideas, and helped each other improve the camera stand, everything became much clearer and easier to work with.

## How to Run the Project

1. **Set up the mobile app:**
   Clone the repository, install dependencies, and run the app:
   ```sh
   git clone <YOUR_REPO_URL>
   cd <YOUR_REPO_FOLDER>
   flutter pub get
   flutter run

