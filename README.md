# Happy Birthday Arpita 🌸

[Open the live birthday website](https://banjareashwin20-debug.github.io/happy-birthday-arpita/)

The live website is the HTML and JavaScript edition.

A Python animation of a moonlit sakura bouquet. The program renders the scene with NumPy and Pygame and can export an MP4 using ImageIO and FFmpeg.

## Setup

Python 3.12 is recommended. From this folder in Windows PowerShell, run

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe happy_birthday_arpita.py
```

On macOS or Linux, create the environment with `python3 -m venv .venv` and use `.venv/bin/python` for the following commands.

## Use

The preview opens in a Pygame window. Press **Space** to pause, **R** to replay, **S** to save a lossless MP4, **Shift+S** to save a sharing-friendly MP4, or **Esc** to close.

To export without opening a preview window

```powershell
.\.venv\Scripts\python.exe happy_birthday_arpita.py --export social
```

The MP4 is saved in the `video` folder. Rendering can take several minutes. Use `--scale 0.5` for a smaller, faster render.

To save one frame as a PNG

```powershell
.\.venv\Scripts\python.exe happy_birthday_arpita.py --scale 0.5 --snapshot preview.png --time 5.5
```

## Credits and license

Birthday personalization by Ashwin Banjare. The supplied animation originally displayed the credit `diamondart.dev`. The Python source is available under the MIT License in `LICENSE`.

The song used by the separate web page is not included in this Python project or covered by this license.
