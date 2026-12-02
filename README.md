# Smart Focus Camera Stand & Companion App

A desk-mounted camera stand and mobile app that helps you stay focused during study and work sessions by monitoring movement, tracking study vs. distracting apps, and sending visual/sound alerts over Wi-Fi.

![Focus timer and camera status screen](<img src="images/WhatsApp Image 2026-12-02 at 19.19.01.jpeg" width="400">)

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
- **Key trade-offs:** We removed the screen and distance sensor because they weren't needed, and we avoided running AI processing directly on the device so the board wouldn't get overloaded.

### Hardware & App Gallery

![3D model of the camera enclosure in Onshape](assets/cad-enclosure.jpg)
![Internal layout of the camera and electronics inside the housing](assets/cad-internal-assembly.jpg)
![Exploded/side view of the enclosure and hardware assembly](assets/cad-exploded-view.jpg)
![KiCad schematic for Raspberry Pi Zero 2 W, servos, buzzer, and LED](assets/kicad-schematic.jpg)
![KiCad PCB layout](assets/pcb-layout.jpg)
![Device pairing screen in the mobile app](assets/app-device-setup.jpg)
![Study and distracting apps selection screen](assets/app-apps-filter.jpg)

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
   ```
   Sign in to your account, configure your timer, and mark which apps are study or distracting.

2. **Set up the camera unit:**
   Assemble the hardware on the Raspberry Pi Zero 2 W (camera module, 2× SG90 servos, red LED, active piezo buzzer with `2N2222` transistor, custom PCB, and 3D-printed tripod enclosure), connect it to Wi-Fi, and start the Python firmware:
   ```sh
   python3 main.py
   ```
   *(Replace `main.py` with your actual script name if different.)*

3. **Connect and start a session:**
   In the app under **My Device** (*Моё устройство*), enter the device's IP address, port, Device ID, and PIN code over Wi-Fi, place the tripod in front of the student, and start the timer.

## AI Usage Disclosure

We used AI to:
- Translate texts into English, including texts added to our project journal.
- Break down project steps and decide where to start and what to do next.
- Implement specific code snippets and functions we hadn't used before.
- Navigate KiCad and Onshape and occasionally fix errors in the electrical schematic.
-
