# Improvements

## v2.0 (2026-09-23)

This release implements items 1 (anchor editing), 3 (video export), and 5 (bundled offline face tracking and calibration) from the 2026-09-06 proposals. It also improves OBS integration, editing controls, automatic rigging, and rendering.

### Features

- [x] **OBS sync.** The editor sends the open PSD through `obs_server.py` and streams parameters, expressions, layer settings, anchors, and automatic motion to the OBS view. Newly opened sources receive the current state. The relay also sends microphone levels for lip sync. Use `?model=` and `&settings=` to open a standalone view. The header shows the number of connected OBS sources.
- [x] **Face tracking** (`lib/face-features.js`). Independent blinks and winks, eyebrow height, smiles, a One Euro filter for jitter, and neutral-face calibration. Adjust sensitivity and smoothing for head motion, eyes, mouth, eyebrows, and gaze. Measurements account for the image aspect ratio. Preview the camera feed and detected landmarks.
- [x] **Bundled MediaPipe FaceMesh.** The pinned 0.4.1633559619 SIMD build works offline and is independent of CDN updates.
- [x] **Anchor editing.** Drag or use arrow keys to position the face center, eyes, eyelid closure, mouth, neck pivot, and chest. Editing uses a paused pose. Dragging a closing-position anchor previews that eye closed. Settings, JSON, OBS sync, and editing history include anchor adjustments.
- [x] **Video export** (`lib/recorder.js`). Record at the PSD's original dimensions as transparent WebM (VP9 or VP8) or opaque MP4. Choose length, frame rate, format, and background. Background selection also applies to PNG export.
- [x] **Undo and redo.** Added toolbar controls, Ctrl+Z and Ctrl+Shift+Z, an unsaved-changes marker, and a confirmation before leaving.
- [x] **Keyboard shortcuts.** Expression presets on 1–7 and 0, plus Space, Ctrl+S, Ctrl+O, E, F, B, and ? for the shortcut list.
- [x] **Preview zoom and pan.** Scroll, pinch, and drag. Press F or double-click to fit the preview.
- [x] **Layer panel.** Thumbnails, English role labels such as “Front Hair · 6 strands” or “Closed Eyes · Left · Auto-generated,” original PSD layer names, drag reordering, expandable details, and hover outlines.
- [x] **Model diagnostics.** Lists required, missing, auto-generated, and unclassified layers.
- [x] **Automatic rigging.** Recognizes Japanese and English aliases such as “bangs” and “iris.” Classifies see-through's `hair` as front or back hair by drawing order. Adds roles for side hair, hair tufts, glasses, neck accessories, legs, shoes, tails, wings, and other accessories. Earrings and tails sway like pendulums under **Accessory Sway**. Hair follows body tilt with a delay.
- [x] Drop a settings JSON file onto the preview or import it through the same file picker as PSDs. Version 2 adds anchors. Version 1 files and partially different layer configurations still load.
- [x] Search individual settings and remember which sections are expanded.

### Fixes

- [x] Irises disappeared when their eye-white layer was hidden or absent because the stencil was empty.
- [x] Iris cutout edges were jagged. The renderer now draws the eye-white shape into a mask texture for smooth edges (`lib/renderer.js`).
- [x] Thin parts such as earrings could lose physics when strand detection picked a point outside the opaque artwork. Detection now centers flat peaks and adjusts them to a painted column.
- [x] The OBS view always opened `sample.psd`, so users could not stream their own models.
- [x] Face tracking used an unpinned CDN build that could change unexpectedly.
- [x] The preview's drop outline flickered when dragging across child elements.
- [x] The renderer redrew every frame while paused. It now redraws only when something changes.
- [x] Closed-eye variants were scanned across every layer on every frame.
- [x] The relay could serve files such as `.git` contents and `.py` sources. The server now also sets an explicit MIME type for `.wasm`.
- [x] Status messages stayed on screen indefinitely. They now fade automatically.
- [x] Some browsers did not save downloads because the download link was clicked before being added to the DOM.
- [x] Upstream added `.gitignore` and `.gitattributes` to exclude Python bytecode and use CRLF for `.bat` files.
- [x] Fixed relay errors when logging malformed request lines, handling settings containing NaN, or checking hidden files with an encoded `%2E`.
- [x] Ctrl+S and Ctrl+O triggered browser actions while an input was focused. Holding expression or pause shortcuts repeatedly toggled them.
- [x] Browser timer throttling made face and microphone relay unreliable when the editor was behind OBS or minimized. The relay now uses a worker timer.

### Structure and quality

- Split rendering, devices, recording, OBS sync, and face-feature processing out of `lib/app.js`.
- Consolidated three layers of style overrides into a single theme.
- Added Node.js tests for rigging, runtime, and face features, nine Python relay tests, 47 in-page browser checks, and Playwright coverage for OBS sync and face tracking with a simulated webcam. Upstream added GitHub Actions for `npm test` and `npm run test:browser`.
- Added the read-only `window.Anime25D.state()` diagnostic API for tests and bug reports.

### Proposed future work

1. A motion timeline, saved keyframes, interpolation curves, and audio synchronization.
2. Save complete projects containing the PSD, replacement artwork, and settings, with version migration.
3. More detailed expressions using MediaPipe Tasks FaceLandmarker blendshapes.
4. Render at display resolution to reduce processing load and downscaling artifacts on small screens with large PSDs.

---

## v1.x (2026-09-06)

Reviewed the public and local versions and used the local version with OBS integration and the long-blink variant as the baseline. This release extended the existing 2.5D implementation independently of external avatar SDKs, formats, and source code.

### Implemented

- [x] PSD load progress, cancellation, consecutive file selection, and retention of the current model after a load error.
- [x] Per-model browser settings, restore, and settings JSON import and export.
- [x] Transparent PNG export and playback pause.
- [x] Edit and save layer visibility, opacity, depth, and order.
- [x] Settings search, direct numeric entry, and reset to defaults.
- [x] Black-and-red theme, persistent file controls, support for narrow screens, and keyboard navigation.
- [x] Fixes for empty layers, unusual layer names, missing closed-eye art on one side, and overlapping strands in narrow hair layers.
- [x] Fixes for compositing and color bleed when scaling semitransparent images.
- [x] Left and right iris masking independent of draw order, and offsets and angles for long-blink artwork.
- [x] More stable springs at low frame rates and improved GPU buffer reuse and resource management.
- [x] Stop or cancel camera and microphone startup, and recover when tracking data stops.
- [x] Validate OBS relay inputs and origins and suppress unnecessary relay traffic on static hosts.
- [x] Split source files, add regression tests, verify real PSD files, and update the documentation.

#### Verification and fixes (2026-09-07)

- Node.js coverage included empty layers, unusual names, filling in a missing eye, semitransparent pixels, settings validation, narrow meshes, and springs at 10–144 fps.
- Parsed two real PSDs using the worker pipeline and checked optimized PSD export, reimport, and composited previews. Including generic artwork, `sample.psd` had 17 parts and `sample2.psd` had 20.
- Browser checks covered stopping and canceling simulated devices, settings save and JSON transfer, transparent PNG pixels, both irises after layer reordering, preserving the model on invalid or canceled PSD loads, GPU recovery, and a 390 px layout without horizontal overflow.
- Python checks covered the relay protocol, input format and size, origins, and a Server-Sent Events notification when tracking stops.
- Fixed WebGL recovery accessing old GPU handles. The Windows launcher now validates the Python executable and lets users change the server port.

These checks covered browser and relay behavior using simulated inputs. Physical-camera tracking accuracy and streaming inside the OBS app were outside their scope.

### Proposals from this release

1. An editor for dragging face, eye, mouth, and neck anchors on the canvas.
2. A motion timeline, keyframe storage, interpolation curves, and audio synchronization.
3. Video export with frame rate, background, and transparency controls.
4. Save complete projects containing the PSD, replacement artwork, and settings, with version migration.
5. Bundled offline face tracking and calibration.

The proposals were treated as future features because they affect saved formats or editing workflows.
