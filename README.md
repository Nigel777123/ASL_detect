# American Sign Language (ASL) Translator

A lightweight, 100% client-side **American Sign Language (ASL)** detector and translator built with vanilla HTML, CSS, JavaScript, and **Google MediaPipe Hands**. It captures live webcam video in the browser, tracks 21 3D hand landmarks in real time, translates hand signs into text, and supports text-to-speech output—with no backend server or build step required.

## Features

- **100% Client-Side Execution:** Runs directly in the browser using plain HTML5, CSS3, and ES6+ JavaScript—your webcam feed never leaves your device.
- **Real-Time Hand Landmark Tracking:** Uses Google MediaPipe Hands (`@mediapipe/hands` and `@mediapipe/camera_utils`) to detect and track 21 hand landmarks on an HTML5 `<canvas>`.
- **Live ASL Gesture Recognition:** Classifies hand postures into ASL characters and builds words/sentences on the fly.
- **Built-In Text-to-Speech:** Speaks translated text aloud using the browser's Web Speech API (`speechSynthesis`).
- **Dark & Light Glassmorphic UI:** Responsive interface with a built-in dark/light theme toggle (`data-theme`).
- **Zero-Build Deployment:** Packaged as a single `index.html` file ready for one-click hosting on GitHub Pages or Netlify.

## Tech Stack

- **HTML5 & CSS3:** Responsive glassmorphic UI with CSS custom properties for dark/light themes
- **Vanilla JavaScript (ES6+):** Landmark geometry classification, canvas rendering, and Web Speech synthesis
- **Google MediaPipe Hands:** Real-time browser ML hand tracking via CDN (`@mediapipe/hands`, `@mediapipe/camera_utils`)

## Getting Started

### Prerequisites

- A modern browser with WebRTC webcam support (Chrome, Edge, Firefox, or Safari)
- A working webcam
- Internet connection (to load MediaPipe Hands from jsDelivr CDN)

### Run Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Nigel777123/ASL_detect.git
   cd ASL_detect
   ```

2. **Serve locally** (recommended so browser webcam permissions work reliably over `localhost`):

   ```bash
   python3 -m http.server 8000
   ```

3. Open [http://localhost:8000](http://localhost:8000) in your browser and allow webcam access.

## Deployment (GitHub Pages)

1. Go to **Settings → Pages** in your GitHub repository.
2. Under **Build and deployment**, select **Deploy from a branch** → `main` / `(root)`.
3. GitHub Pages will serve `index.html` directly over HTTPS (required for webcam access in production).
