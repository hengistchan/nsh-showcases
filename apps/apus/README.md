# Apus

Apus is an open-source, native macOS 15+ screenshot and screen recording app built with Rust and Native Shell (NSH). It lives quietly in the menu bar without Dock clutter and puts capture, annotation, offline OCR, scrolling screenshots, screen recording, and floating pins directly on top of your workspace.

![Apus Recording Preview and Timeline Trim](preview0.png)

## Highlights

- **Crash-Resilient Screen Recording (fMP4 & GIF)**: Powered by ScreenCaptureKit and AVAssetWriter with 10-second periodic movie fragments, H.264 and HEVC encoding at 30, 60, or 120 FPS (ProMotion), system audio and microphone capture, presentation click ripples, Keystroke HUD, and an inline timeline trim preview modal.
- **Per-Display Retina Capture & Smart Snap**: Freezes every connected display at its native backing scale factor with Display P3 ICC export support, 120fps window and optional Accessibility element snapping, and a circular pixel loupe.
- **Inline Frosted-Glass Toolbar & Annotations**: Vector shapes, numbered steps, IME-aware text, spotlight cutouts, Undo/Redo, and 4-way redaction (pixelated mosaic or Gaussian blur in area or brush modes) right beneath the selection.
- **Bidirectional Scrolling Capture**: Background streaming stitcher supporting both downward and upward scrolling with a live side-pane preview.
- **Offline In-Selection OCR**: Local Apple Vision text recognition executed in an isolated worker subprocess that exits when idle, keeping memory lean.
- **Smart Pin-to-Screen**: Borderless always-on-top reference windows with cursor-anchored zoom, opacity control, and direct in-pin OCR.
- **Lean Memory Design**: Bounded image and preview caches, explicit cache eviction on window close, and debounced macOS heap reclamation.

![Apus Preferences](preview1.png)

![Apus Smart Pin](preview2.png)

Learn more on the [official website](https://apus.rivus.cc) or explore the [source repository](https://github.com/hengistchan/apus).
