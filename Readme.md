# Hacker Typer — Faux Coding Terminal (HTML‑Only)

A **single‑file, HTML‑only Hacker Typer simulation** that recreates the look and feel of movie‑style “hacker” typing.  
It is **purely a visual simulation** — **nothing is actually hacked**.

Designed for **demos, portfolios, presentations, ice‑breakers, and fun**.  
No libraries. No build tools. No installation. Works offline.

---

## What This Project Is (and Is Not)

### ✅ What it is
- A **front‑end visual simulation** of a fast‑typing terminal.
- A **single `Hacker Coding Screen.html` file** containing all HTML, CSS, and JavaScript.
- A **keyboard‑driven experience**: press keys → code appears.
- Safe to run locally or share.

### ❌ What it is not
- Not a real terminal
- Not a hacking tool
- Not connected to any system, network, or files
- Not executing commands

All on‑screen code is **decorative pseudo‑code** only.

---

## How to Use It

### 1. Open the file
1. Save the project as `Hacker Coding Screen.html`. (or whatever name you want to give it)
2. Open the file in **any modern web browser** (Chrome, Edge, Firefox, Safari).
3. No internet connection is required.

### 2. Start typing
- Click anywhere on the screen if needed.
- **Press any key** on your keyboard.
- Faux code will begin streaming onto the screen immediately.

You do **not** need to type real commands — random keys work.

### 3. Keyboard shortcuts

| Shortcut | What it does |
|--------|--------------|
| **Any key** | Outputs faux code |
| **ESC** | Clear the screen and restart |
| **ALT × 3 (quickly)** | Show `ACCESS GRANTED` overlay |
| **CAPS LOCK × 3 (quickly)** | Show `ACCESS DENIED` overlay |

> Tip: Press the modifier keys three times within about half a second.

### 4. Reset and repeat
- Press **ESC** at any time to clear the terminal.
- Start typing again for a fresh run.

---

## Features

- **Modern terminal aesthetic**
  - Dark background
  - Monospace font
  - Subtle text glow
  - Blinking block cursor
- **Any‑key typing**
  - Press almost any key to reveal code
  - Configurable speed (characters per keystroke)
- **Smooth auto‑scroll**
  - New output always stays in view
- **Theatrical overlays**
  - “ACCESS GRANTED”
  - “ACCESS DENIED”
- **Keyboard‑first design**
  - No mouse required
- **Accessibility aware**
  - Respects `prefers-reduced-motion`
  - High‑contrast themes available
- **Offline & zero‑dependency**

---

## How It Works (High Level)

1. A block of **preloaded pseudo‑code** is stored as a string in JavaScript.
2. Each keypress reveals the **next few characters** from that string.
3. The terminal auto‑scrolls as new text is appended.
4. When the end of the text is reached, it **loops back to the start**.
5. Special key sequences trigger **fictional overlays** for dramatic effect.

Nothing is parsed, executed, or sent anywhere.

---

## Configuration (Edit in `Hacker Coding Screen.html`)

Inside the `<script>` section:

```js
const CHARS_PER_KEY = 3;        // Increase for faster output
const OVERLAY_TIMEOUT = 1500;  // Overlay duration in milliseconds