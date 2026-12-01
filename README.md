# ◈ Project Prank

<p align="center">   \<img src="assets/banner.png" alt="PRANK Banner" width="100%"> </p>

<p align="center">   An interactive browser-based prank experience powered by visual glitch effects and procedural audio. </p>


<p align="center">
  <a href="https://isbandurahuman-r.github.io/PRANK/">
    <img src="https://img.shields.io/badge/PLAY-LIVE_PRANK-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play Project Prank">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript ES6">
  <img src="https://img.shields.io/badge/Web_Audio_API-FF6F00?style=for-the-badge&logo=webaudio&logoColor=white" alt="Web Audio API">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Zero-Dependencies-2EA44F?style=for-the-badge" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/Client--Side-Application-6C63FF?style=for-the-badge" alt="Client Side">
  <img src="https://img.shields.io/badge/Platform-Web-4285F4?style=for-the-badge" alt="Web Platform">
</p>

---

## ✴︎ About

Project Prank is a client-side interactive web animation and audio experiment. It combines rapid CSS keyframe glitch transformations, viewport jitter animations, and procedural sound synthesis to create a lighthearted visual prank experience directly inside the browser.

## ❖ Key Features

- Viewport glitch effects and CSS keyframe camera vibration.
- Real-time procedural audio synthesis using the Web Audio API.
- No external audio files required.
- Single-file, zero-dependency architecture.
- Runs entirely on the client side.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User Interaction"] --> B["Event Listener"]
    B --> C["Prank State Activator"]

    C --> D["Visual Effects Engine"]
    D --> E["CSS Glitch Animation"]
    D --> F["Viewport Jitter"]
    D --> G["Color Inversion"]

    C --> H["Web Audio API"]
    H --> I["AudioContext"]
    I --> J["Oscillator Generator"]
    I --> K["Procedural Noise Buffer"]
    J --> L["Gain Modulator"]
    K --> L
    L --> M["Audio Output"]
```

## ⬢ Technologies Used

- HTML5
- CSS3 Keyframe Animations
- JavaScript ES6
- Web Audio API

## ⟡ Requirements

- Modern web browser with JavaScript and Web Audio API support.

## ▲ Installation

```bash
git clone https://github.com/ISBANDURAHUMAN-R/PRANK.git
cd PRANK
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

Alternatively, open `index.html` directly.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

An interactive browser-based experiment combining glitch animations and procedural audio.
