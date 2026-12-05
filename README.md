# NoteBuddy for Windows PC

**NoteBuddy** is a fast, 144Hz note-taking & PDF study studio built for Windows 10/11 and Graphic Pencil / stylus workflows — featuring 1:1 pointer-locked 144Hz ink, Ballpoint Pen & shaded Graphite Pencil, 400% zoom clarity, Word-style Edit PDF mode, Subjects & Folders, Full Screen mode, and automatic updates.

> **Direct Download:** [**Download Latest Release (v1.7.4 for Windows)**](https://github.com/mostyyy32/NoteBuddy-PC/releases/latest)

---

## Highlights (v1.7.4)

- **1:1 Pointer-Locked 144Hz Ink & 400% Zoom Clarity:** Chunk-baked `Path2D` live ribbons track right under your stylus or cursor with zero lag and stay razor-sharp even at 400% zoom.
- **New Pen Lineup:** **Ballpoint Pen** (slot 3 roller ink) + pressure-shaded **Graphite Pencil** (slot 5 with procedural paper tooth grain), alongside Fountain, Calligraphy & Fineliner.
- **Full Screen Mode (`F11`):** One-click Full Screen toggle in the Library and Editor plus `F11` keyboard support.
- **Smart Note Resume & Half-Page Auto-Add:** Reopens right to the exact page, scroll offset, and zoom where you left off, and automatically creates a new page once you write past 50% of the final page.
- **Duck Study Buddy 2.0 & Low-RAM Engine:** 6 illustrated Duck Buddy poses, 4 movable screen spots, 80 study quotes, and 50% lower canvas RAM usage.
- **Built-In Auto-Updates:** Automatically checks NoteBuddy's official locked GitHub update feed so new versions install cleanly without losing your notes.

---

## Installation Instructions (Windows 10 / 11)

1. Open the [**Latest Release**](https://github.com/mostyyy32/NoteBuddy-PC/releases/latest) page and download **`NoteBuddy-PC-v1.7.4-Windows.zip`**.
2. Verify the download integrity using the official SHA-256 checksum (optional, recommended).
3. Right-click the `.zip` file → **Extract All...** into a folder (for example, `C:\Users\<YourName>\Apps\NoteBuddy`).
4. Double-click **`NoteBuddy.exe`** to launch NoteBuddy.
5. *(Requirement)* Windows 10/11 includes Microsoft Edge WebView2 Runtime on almost all systems. If Windows prompts for WebView2 Runtime, install the official Evergreen Runtime from Microsoft.

---

## Verify Official Checksum (SHA-256)

To confirm your downloaded file is official and unmodified, run this command in PowerShell:

```powershell
Get-FileHash .\NoteBuddy-PC-v1.7.4-Windows.zip -Algorithm SHA256
```

Compare the output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) and the Release notes:

- **`NoteBuddy-PC-v1.7.4-Windows.zip`:** `BFC8CE03C59F783F393DCBE45E94CBEB8798EAE3B6D94ED0EFC5325580AD73FE`
- **`NoteBuddy.exe` (extracted):** `E27D3B847467592428EEE21748B08B60969E56010EAB0F4CF67B5F2290F036C9`

---

## Feedback, Questions & Bug Reports

Have an idea, found a bug, or want to share feedback?
- Open a new [**GitHub Issue**](https://github.com/mostyyy32/NoteBuddy-PC/issues) to report bugs or request features.
- Join [**GitHub Discussions**](https://github.com/mostyyy32/NoteBuddy-PC/discussions) or our [**Discord Community**](https://discord.gg/aGerfn2j3q)!

---

## License

Copyright (c) 2026 Mosty (`mostyyy32`). **All Rights Reserved.**  
You are permitted to download and use the official compiled application for personal use only. Modification, reverse-engineering, redistribution, or claiming ownership is strictly prohibited. See [`LICENSE`](./LICENSE) for full terms.
