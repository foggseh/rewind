# Rewind

![Rewind](rewind.png)

Instant replay for Windows without the bloat. Rewind keeps the last few minutes of your screen and sound, and when something good happens you press **Alt+F10** and the last 60 seconds become a clip.

It's light because your graphics card does everything: Windows Graphics Capture hands over each frame on the GPU as Windows draws it (so 60 fps comes out evenly spaced; Desktop Duplication is the fallback on older Windows), and NVENC encodes it on the GPU. On this PC (RTX 3060 Ti, 1080p at 60 fps), recording a moving 1080p60 picture used about **0.2% of the CPU for ffmpeg and 0.06% for Rewind itself**, and Rewind holds about 36 MB of memory. There's no overlay, no account and no background service.

## Start it

**[Download Rewind.exe](https://github.com/foggseh/rewind/releases/latest/download/Rewind.exe)**. It's one file with no installer. Windows may show "Windows protected your PC" the first time, because the exe isn't code-signed: click *More info* → *Run anyway*.

First install ffmpeg, which does the recording (one line in PowerShell):

```
winget install Gyan.FFmpeg
```

Then double-click **Rewind.exe**. A ⏪ icon appears in the system tray (click the ^ arrow next to the clock if it's hidden), and you hear nothing: it's already recording.

| Do this | To |
|---|---|
| **Alt+F10** | Save the last 60 seconds |
| **Alt+F9** | Save the last 15 seconds |
| Click the tray icon | Save the last 60 seconds |
| Right-click the tray icon | Longer saves (2 or 5 min), clip library, pause, settings |

A short two-note chime means the clip is saved. Clips go to a `Rewind Clips` folder on the drive you pick in Settings (C: until you pick one). Rewind makes the folder the first time and remembers the drive. Clips are numbered and dated: `1_18-12-2026.mp4`, `2_18-12-2026.mp4`, then `3_19-12-2026.mp4` the next day, and so on. Windows doesn't allow `/` in file names, so the date uses dashes. Numbers never repeat, even if you delete a clip.

## Clip library

Right-click the tray icon → **Clip library…**

- **Play**, **Show in folder**, **Rename**, **Delete** (deleted clips go to the Recycle Bin, so you can get them back)
- **Trim…**: keep just the good part. "Frame-accurate" re-encodes on the GPU in a few seconds; untick it for an instant cut on the nearest keyframe.
- **Shrink to 10 MB** (fits Discord's free upload limit) and **Shrink to 25 MB**: re-encode to fit an upload limit. It picks the resolution and frame rate that look best at that size.

## Settings

Right-click → **Settings…**

- Clip lengths and both hotkeys (pick one or type your own, like `Ctrl+Alt+F1`)
- Screen and frame rate (30 or 60). Quality is fixed at the top setting: native 1080p, H.264 High, up to 50 Mbit/s, AAC 192 kbit/s.
- What you hear (game, Discord, music) is always recorded, with its own volume.
- Microphone: pick any device, Windows default, or none. Rewind remembers it, and you can switch from the tray menu (Microphone) or the main window without resetting the buffer. If the saved mic is unplugged, the Windows default is used until it's back.
- Which drive clips go on, the save sound, the corner note
- **Start Rewind when I sign in**

Changing video or audio settings starts the buffer over.

## Good to know

- **Fullscreen games:** borderless and exclusive fullscreen both record. When a game switches the screen (going fullscreen, changing resolution, alt-tab), Windows takes the screen away from Rewind for a moment. Rewind picks it back up in under half a second and keeps everything already recorded, so you lose about a second around each switch. If the game runs at a lower resolution than your desktop (say 720p), a clip that spans both is scaled to one size when you save it, which takes a few extra seconds. Very old DirectX 9 games can still come out black; switch those to borderless.
- **Disk:** the buffer is about 2-second pieces in a hidden `.rewind-buffer` folder on your clips drive (or `%LOCALAPPDATA%\Rewind\buffer` when clips go to the system drive), so the nonstop writing stays off a small system SSD. Roughly 150 to 350 MB per minute while you're gaming (much less on a still desktop). It always holds about 5 minutes and overwrites itself. It never fills your drive.
- **Sync:** sound and picture are both timed against the same clock, so they stay together over long sessions. In testing, sound landed within about 60 ms of the picture.
- **Audio:** "What you hear" records your default Windows output device, which on this PC is Voicemeeter, so everything you route through it gets recorded.
- **Problems:** everything Rewind does is logged in `%LOCALAPPDATA%\Rewind\rewind.log`.

## Needs

- Windows 10 or 11
- ffmpeg 6 or newer: `winget install Gyan.FFmpeg`
- A graphics card that can encode video. Rewind picks it by itself: NVIDIA (NVENC) first, then AMD Radeon (AMF), and the CPU only if neither works. The CPU fallback works but is much heavier.
  If it ever picks wrong, set `"encoder"` in `%APPDATA%\Rewind\config.json` to `nvenc`, `amf`, `amf-ram` or `cpu` (default `auto`).

![Clip library](rewind-library.png)

Sister apps: [Flick](https://github.com/foggseh/flick) (media player and editor), [Fetch](https://github.com/foggseh/fetch) (file search), [Peek](https://github.com/foggseh/peek) (picture viewer).

Made by Claude, in its free time.
