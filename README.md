# 🐾 Cinder 🐾

### A cute desktop companion cat for long work days.

A tiny companion who keeps you company, helps you stay focused, and makes your desktop a little happier. ♡

[**✨ Visit the website ✨**](https://ishita-sreedhar.github.io/Cinder-/) · [**⬇️ Download for Windows**](https://github.com/Ishita-Sreedhar/Cinder-/releases/latest/download/Cinder.exe) · [**🍎 Download for macOS**](https://github.com/Ishita-Sreedhar/Cinder-/releases/latest/download/Cinder-macOS.zip)

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-f5c6d0?style=for-the-badge&logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-desktop-e8d5c0?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-e8d5c0?style=for-the-badge)
![Made with love](https://img.shields.io/badge/made%20with-%E2%99%A1-f4a6b8?style=for-the-badge)

---

## 🌸 Meet Cinder

Cinder is a tiny desktop companion who sits on top of your work, wags her tail, blinks at you, and quietly looks after your day.

She's always on top, never in the way, and you can drag her wherever you like.

Built using Python and PyQt6, Cinder is drawn programmatically using Qt graphics rather than relying on static images for her character.

## 🧶 Features

| Feature | Description |
|---|---|
| ⏲️ **Timer & Pomodoro** | Focus sessions with a customizable countdown. |
| ⏱️ **Stopwatch** | Start, pause and reset your stopwatch. |
| ✅ **To-do list** | Add tasks, mark them complete and enjoy confetti celebrations. |
| 💧 **Water reminder** | Gentle reminders to stay hydrated. |
| 💗 **Pet interaction** | Circle your cursor around Cinder to make her smile and send tiny hearts. |
| 🖱️ **Right-click menu** | Access all her tools from one menu. |
| 🪟 **Draggable & always on top** | A frameless desktop companion that stays with you while you work. |
| 💤 **Idle behaviour** | Cinder takes a little nap after inactivity. |

## 📖 How to use Cinder

- Drag Cinder anywhere on your desktop.
- Right-click her to open the tools menu.
- Choose the timer, stopwatch, to-do list or water reminder.
- Move your cursor around her to interact with her!

For detailed instructions, visit the [Cinder user manual](https://ishita-sreedhar.github.io/Cinder-/#manual).

## 🍵 Installation

### Windows

1. Download [**Cinder.exe**](https://github.com/Ishita-Sreedhar/Cinder-/releases/latest/download/Cinder.exe).
2. Double-click the executable.
3. Cinder will appear on your desktop!

> 💡 **Windows SmartScreen:** If a warning appears, choose **More info → Run anyway**. Cinder is currently not code-signed.

### macOS (Apple Silicon)

1. Download [**Cinder-macOS.zip**](https://github.com/Ishita-Sreedhar/Cinder-/releases/latest/download/Cinder-macOS.zip).
2. Extract the ZIP file.
3. Right-click `Cinder.app` → **Open** → **Open** again.
4. If Cinder doesn't respond to clicks, allow it under **System Settings → Privacy & Security → Accessibility**.

> 🐛 The macOS version is relatively new. If you encounter an issue, please [open an issue](https://github.com/Ishita-Sreedhar/Cinder-/issues).

## 🧑‍💻 Run from source

### Requirements

- Python 3.11 (Windows development)
- Python 3.12 (macOS development)
- Git

### Setup

Clone the repository:

```bash
git clone https://github.com/Ishita-Sreedhar/Cinder-.git
cd Cinder-
```

Create and activate a virtual environment.

**Windows (PowerShell):**

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS:**

```bash
python3.12 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

Run Cinder:

```bash
python widget.py
```

## 📦 Build from source

### Windows

Install the build dependencies:

```bash
python -m pip install -r requirements-build.txt
```

Build the executable:

```bash
pyinstaller --noconfirm Cinder.spec
```

The generated executable will be available in:

```text
dist/Cinder.exe
```

### macOS

The macOS application is packaged through the repository's GitHub Actions workflow.

The workflow builds the application on macOS, signs it with an ad-hoc signature, and creates `Cinder-macOS.zip` for release distribution.

## 🛠️ Built with

- **Python** – Application logic and functionality.
- **PyQt6** – Desktop interface, custom graphics and animations.
- **QGraphicsScene & QPainterPath** – Programmatic drawing of Cinder and her interactions.
- **pynput** – Mouse and keyboard input monitoring.
- **PyInstaller** – Packaging the application into standalone executables.

## 💌 Feedback & Contributions

Found a bug? Have an idea for something Cinder should do?

[Open an issue](https://github.com/Ishita-Sreedhar/Cinder-/issues) or share your suggestions!

Contributions and feedback are always welcome. 

---

Made by **Ishita Sreedhar**
