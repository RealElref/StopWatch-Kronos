# StopWatch-Kronos Interactive Focus Stopwatch & Mascot


![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Kronos** is a sleek, dark-themed, responsive focus stopwatch web application featuring an animated SVG robot mascot, interactive environment objects, **3 switchable clock themes**, **1,200+ motivational dialogues**, voice synthesis (TTS), and local session persistence — all built inside a **single self-contained HTML file** with zero build steps required.

---

## ✨ Features

- **3 Switchable Clock Themes**
  - **Obsidian Neon:** Perfectly centered digital display inside a glowing SVG progress ring.
  - **Flip Clock (Mechanical):** Matte-black retro flip-clock design with side hinges and 3D flap animations.
  - **Pocket Watch (Antique):** Brushed bronze/gold bezel with Roman numerals and smooth analog hands.
- **Animated Interactive Mascot (Kronos)**
  - Calm wake-up greeting animation on launch with multiple randomized welcome messages.
  - Excited wiggle animation on **Start**, amber ambient pause mode (`||` face) on **Pause**, and power-cycle reboot animation on **Reset**.
  - Interacts with 5 surrounding clickable objects (*Coffee, Star, Gear, Orb, and Notes Pad*).
- **1,200+ Motivational Dialogue Pool**
  - Automatically delivers unique motivational messages every 10–20 minutes while running.
  - Speech bubbles display under **Kronos Notları** and auto-dismiss smoothly after 5 seconds.
- **Slide-Over Settings Drawer (Glassmorphism)**
  - Toggle themes, mascot/background animations, Web Audio API sound effects, and Text-to-Speech (TTS).
  - Select preferred Turkish voice (prioritizes **Tolga** by default when available), adjust speech rate & pitch, and test voices instantly.
- **Fullscreen Mode & Local Persistence**
  - One-click fullscreen toggle in the header.
  - Saves your latest recorded stopwatch time and all user preferences using `localStorage`.

---

## 🚀 Getting Started

No installation or build tools are required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/RealElref/StopWatch-Kronos.git
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Safari, Firefox).
3. Click **Start** to begin focusing, or open **Settings** in the top-right corner to customize themes, animations, and voice settings.

---

## 🛠️ Tech Stack

- **HTML5 / CSS3** (Custom Keyframes, Glassmorphism, 3D Transforms)
- **Tailwind CSS** (via CDN)
- **Vanilla JavaScript (ES6+)**
- **Web Audio API** (Synthesized UI sound effects)
- **Web Speech API** (Zero-latency Turkish Text-to-Speech)
- **LocalStorage API** (Persistent settings & last saved time)

---

## 👨‍💻 Author

Created and designed by **RealElref**.

- GitHub: [@RealElref](https://github.com/RealElref/)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
