# Exam Timer

A lightweight, fullscreen exam and assessment countdown timer designed for clear room-wide visibility, with high-contrast black-on-yellow defaults (`#000000` on `#FFE933`), a 3-hour standard duration, start-time countdown, and flexible scheduled messages.

## Features

- **Exam-Ready Defaults**: Starts at `03:00:00` with black text (`#000000`) on a yellow background (`#FFE933`), alarm off by default, and scheduled message defaults set to `Before start` for `60` seconds.
- **Light Grey Setup Screen**: High-readability light grey setup frame with fullscreen toggle (`F11` / `Esc`).
- **Optional Exam Title**: Enter a subject or exam title in setup to display it centered at the top of the fullscreen screen.
- **Start Time Countdown**: Choose `9:30 am`, `2:00 pm`, or a custom time (`HH:MM`, 12-hour or 24-hour). Counts down to the start time (`Exam starting in:`), then automatically switches to counting down the exam duration to the end time.
- **Current, Start, and End Times Row**: Displays all three times horizontally above the timer (configurable font size, default `80`).
- **4-Phase Scheduled Messages**: Display announcements below the timer (black text on the yellow background, non-overlapping):
  - **Before start**: shown while waiting to start the timer
  - **Remaining**: triggered at a specific remaining time during the countdown
  - **Elapsed**: triggered at a specific elapsed time after starting
  - **After finish**: shown after the countdown reaches `00:00:00`
- **Distraction-Free Alerts**: Inline validation in setup (no error popups) and an on-screen finish message, with a toggleable alarm sound.
- **Customizable Appearance**: Adjust timer font size (`12-500`), times row font size, text colour, and background colour with live previews.

## Download

Pre-built binaries are available on the [Releases](https://github.com/Anames-dex/Exam-Timer/releases) page:

- **Windows 10 / 11 (`x86_64`)** *(Primary target)*: `Exam-Timer-windows-x86_64.exe`
- **Debian / Ubuntu Linux (`x86_64`)**: `Exam-Timer-linux-x86_64`
- **Arch Linux (`x86_64`)**: `Exam-Timer-archlinux-x86_64`
- **macOS (`arm64` / Apple Silicon)**: `Exam-Timer-macos-arm64.zip`

## Running from Source

Requires **Python 3.10+** with Tkinter.

### Install Tkinter (Linux only, if not already installed)
- **Debian / Ubuntu**:
  ```bash
  sudo apt update && sudo apt install python3-tk
  ```
- **Arch Linux**:
  ```bash
  sudo pacman -S tk
  ```

### Run
```bash
git clone https://github.com/Anames-dex/Exam-Timer.git
cd Exam-Timer
python Timer.py
```

### Build a Standalone Executable Locally
```bash
pip install pyinstaller
python -m PyInstaller --onefile --windowed --name Exam-Timer Timer.py
```

## Keyboard Shortcuts

| Screen | Key | Action |
|---|---|---|
| Setup | `F11` | Toggle fullscreen |
| Setup | `Esc` | Exit fullscreen |
| Timer | `Space` | Start / Pause countdown |
| Timer | `Esc` | Return to setup |

## License

This project is licensed under the [MIT License](LICENSE).
