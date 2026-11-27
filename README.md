# Inklab 1.6 (Trial / Public Beta)

**Inklab** is a lightweight, 100% offline drawing and wiggle-line (*boil line*) animation app for **Android (`.apk`)**, **Windows Desktop (`.exe`)**, and **Web**. Designed with a clean, canvas-first studio interface inspired by Procreate and Procreate Dreams, Inklab focuses on smooth sketching, intuitive gestures, and effortless animated exports.

This **Public Trial / Beta release** unlocks **100% of all drawing, brush, layer, reference, and animation features** so you can test the full experience — the only trial difference is a subtle **`inklab trial` watermark** on exported files.

---

## Features (All Unlocked!)

- **Smooth Drawing Engine:** Real-time EMA + Lazy Brush stabilizer (levels 0–10) with Quadratic Bezier curve interpolation across all freehand tools.
- **Custom Brush Creator & Importer (`.abr`, `.sut`, `.png`):** Pure-JS binary importer for Photoshop `.abr` (v6+ PackBits RLE & v1/v2), Clip Studio Paint `.sut`, and `.png` brush tips, plus **6 default textured pencil brushes** included out of the box.
- **Floating Reference Window:** Draggable, resizable reference viewer with independent pan, zoom, flip horizontal, drag-and-drop image loading, and **direct pixel Eyedropper**.
- **Procreate-Style Touch Gestures (Android):**
  - **2-finger pan, zoom & rotate** (with subtle `0°`/`90°`/`180°` magnetic snap and a Settings toggle)
  - **Quick Pinch** to smoothly snap the canvas back to center & `0°`
  - **2-finger tap** to Undo · **3-finger tap** to Redo
- **GPU-Accelerated Zoom:** Smooth zooming up to `1000%` with responsive **Portrait & Landscape** layouts.
- **Wiggle & Frame-by-Frame Animation:** Up to **10 layers** (Still & Animated), **120 frames** per animated layer, Onion Skin (`±1` to `±3`), Frame Hold, and Lasso Selection (Move/Scale/Rotate/Copy/Paste).
- **Offline Gallery & Multi-Format Export:** Unlimited local Gallery (IndexedDB), portable `.inklab` project files, and export to **PNG, transparent GIF, Video (MP4/WebM), Sprite Sheet, and Timelapse** (`1×`–`3×` scale, with a subtle `inklab trial` watermark).

---

## Desktop Shortcuts (Windows `.exe`)

- **`0` / `Ctrl+0` / `Home`**: Reset canvas to center, 100% fit & `0°` rotation
- **`Space` + drag**: Pan canvas
- **`R` + drag** or **`Alt` + scroll**: Free rotate canvas
- **`4` / `6` / `5`**: Rotate left/right `15°` / reset rotation
- **`[` / `]`**: Decrease / increase brush size
- **`Ctrl+Z` / `Ctrl+Shift+Z`**: Undo / Redo
- **`H`**: Toggle focus mode · **`W`**: Color wheel · **`V`**: Flip view horizontally

---

## Installation Notes

- **Android (`.apk`):** Download `inklab-1.6.0-trial.apk` from Releases and allow *Install unknown apps* if prompted.
- **Windows (`.exe`):** Extract `inklab-1.6.0-trial-win.zip` and run `inklab-trial.exe`. If Windows SmartScreen appears, click **More info → Run anyway** (the trial binary is unsigned).
- **Web:** Open `inklab-trial-offline.html` directly in any modern browser—no internet connection required.

## Feedback & Bug Reports
Found a bug or have ideas for the full release? Please open an issue in the **Issues** tab!
