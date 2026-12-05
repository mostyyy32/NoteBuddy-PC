# NoteBuddy for Windows PC

**NoteBuddy** is a fast, 144Hz note-taking & PDF study studio built for Windows 10/11 and Graphic Pencil / stylus workflows — featuring the Lite Ink & Memory Engine (5× lower GPU RAM), 6-pen studio with restored SoftPaint Pen, Viewport-Clipped 400% HiDPI Zoom, Word-style Edit PDF mode, Subjects & Folders, Full Screen mode, and automatic updates.

> **Direct Download:** [**Download Latest Release (v1.7.4.5 for Windows)**](https://github.com/mostyyy32/NoteBuddy-PC/releases/latest)

---

## Highlights (v1.7.4.5)

- **Lite Engine & 5× Lower GPU RAM:** Adaptive canvas bounds, single-entry paper bitmap caching, tighter scroll eviction, and streamlined WebView2 GPU flags drop memory footprint dramatically.
- **Restored SoftPaint Pen (6-Pen Studio):** **SoftPaint Pen** joins Fountain, Calligraphy, Ballpoint, Fineliner & shaded Graphite Pencil — with faster pointer-locked live ribbons for ultra-snappy writing.
- **Crisp 400% Viewport-Clipped HiDPI Zoom:** Dynamically renders only the visible zoomed viewport slice at native Retina DPR so strokes remain razor-sharp at every zoom level.
- **Fixed Narrow-Window Full Screen (`F11`) & Free-Drag Duck Buddy:** Smooth full-screen toggling at any window width plus click-and-drag Duck Study Buddy positioning anywhere on screen.
- **Built-In Auto-Updates:** Automatically checks NoteBuddy's official locked GitHub update feed so new versions install cleanly without losing your notes.

---

## Installation Instructions (Windows 10 / 11)

1. Open the [**Latest Release**](https://github.com/mostyyy32/NoteBuddy-PC/releases/latest) page and download **`NoteBuddy-PC-v1.7.4.5-Windows.zip`**.
2. Verify the download integrity using the official SHA-256 checksum (optional, recommended).
3. Right-click the `.zip` file → **Extract All...** into a folder (for example, `C:\Users\<YourName>\Apps\NoteBuddy`).
4. Double-click **`NoteBuddy.exe`** to launch NoteBuddy.
5. *(Requirement)* Windows 10/11 includes Microsoft Edge WebView2 Runtime on almost all systems. If Windows prompts for WebView2 Runtime, install the official Evergreen Runtime from Microsoft.

---

## Verify Official Checksum (SHA-256)

To confirm your downloaded file is official and unmodified, run this command in PowerShell:

```powershell
Get-FileHash .\NoteBuddy-PC-v1.7.4.5-Windows.zip -Algorithm SHA256
```

Compare the output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) and the Release notes:

- **`NoteBuddy-PC-v1.7.4.5-Windows.zip`:** `6BFEBFCFF11183D3F35EFC0F94CF59FA03B8DBBC569F3767BF43C9852D6F1E28`
- **`NoteBuddy.exe` (extracted):** `3B0F47CB27946CD47F43C3387EF54E4EDED1DF861C5EBB4D9C74A7BCB7D871D7`

---

## Feedback, Questions & Bug Reports

Have an idea, found a bug, or want to share feedback?
- Open a new [**GitHub Issue**](https://github.com/mostyyy32/NoteBuddy-PC/issues) to report bugs or request features.
- Join [**GitHub Discussions**](https://github.com/mostyyy32/NoteBuddy-PC/discussions) or our [**Discord Community**](https://discord.gg/aGerfn2j3q)!

---

## License

Copyright (c) 2026 Mosty (`mostyyy32`). **All Rights Reserved.**  
You are permitted to download and use the official compiled application for personal use only. Modification, reverse-engineering, redistribution, or claiming ownership is strictly prohibited. See [`LICENSE`](./LICENSE) for full terms.
