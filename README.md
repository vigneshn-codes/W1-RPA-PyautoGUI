# PyAutoGUI RPA Demo

A desktop automation demo application built with **PyAutoGUI**. It provides an interactive test suite for mouse, keyboard, screenshot, and image-based automation—useful for learning RPA (Robotic Process Automation) or as a starting point for custom automation scripts.

## Features

- **Mouse operations** — Move, click, double-click, right-click, drag
- **Keyboard operations** — Type text, press keys, hotkeys (e.g. Ctrl+S)
- **Scroll test** — Scroll up/down programmatically
- **Screenshot** — Capture the screen and save as PNG
- **Pixel validation** — Read pixel color at a given coordinate and compare to expected value
- **Image-based click** — Find an on-screen image and click it (with optional confidence)
- **Login flow** — Sample form automation (username/password fields and submit)
- **End-to-end demo** — Combined flow: click, type, Enter, then take a screenshot

## Requirements

- **Python** 3.8+
- **PyAutoGUI** — mouse/keyboard control and screenshots
- **Pillow (PIL)** — image handling (used by PyAutoGUI)
- **OpenCV (opencv-python)** — required for image location with `confidence` (e.g. `locateCenterOnScreen(..., confidence=0.8)`)

On **macOS**, you may also need:

- **pyobjc** (e.g. `pyobjc-core`, `pyobjc-framework-Quartz`) for PyAutoGUI on Mac

## Setup

1. **Clone or download** this project and go to its folder:

   ```bash
   cd W1-RPA-PyautoGUI
   ```

2. **Create and activate a virtual environment** (recommended):

   ```bash
   python3 -m venv myenv
   source myenv/bin/activate   # macOS/Linux
   # myenv\Scripts\activate    # Windows
   ```

3. **Install dependencies**:

   ```bash
   pip install pyautogui opencv-python pillow
   ```

   On macOS, if PyAutoGUI reports missing dependencies:

   ```bash
   pip install pyobjc-core pyobjc-framework-Quartz
   ```

## Usage

Run the interactive menu:

```bash
python demo-automation.py
```

Then choose an option:

| Option | Description |
|--------|-------------|
| 1 | Mouse operations |
| 2 | Keyboard operations |
| 3 | Scroll test |
| 4 | Screenshot test |
| 5 | Pixel validation |
| 6 | Click image element (prompts for image filename, e.g. `button.png`) |
| 7 | Login test |
| 8 | End-to-end demo |
| 9 | Run ALL tests |
| 0 | Exit |

### Safety

- **Fail-safe**: Moving the mouse to the **top-left corner** of the screen aborts the script (`pyautogui.FAILSAFE = True`).
- **Pause**: A short pause (0.5s) is applied after each PyAutoGUI action to avoid runaway automation.

## Project structure

```
W1-RPA-PyautoGUI/
├── demo-automation.py   # Main script with menu and all demos
├── button.png          # Sample image for "Click image element" (option 6)
├── README.md
└── myenv/               # Virtual environment (create with venv)
```

## Notes

- **Coordinates** in the script (e.g. 600, 350 for login) are examples; adjust them for your screen and target application.
- **Image search** (option 6) looks for the given image on the screen; use a clear, visible asset (e.g. `button.png`) for testing.
- Screenshots are saved in the current directory as `screenshot_<timestamp>.png`.

## License

Use and modify as needed for learning or internal automation.
