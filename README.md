# Anime2.5DRig

[Upstream demo](https://852wa.github.io/Anime2.5DRig/)

Drop a layered PSD into the browser to rig and animate a 2.5D avatar. The app builds the meshes, sets up deformation, and adds physics automatically. The editor runs in the browser without installation.

## Getting started

1. Publish the repository with GitHub Pages (Settings → Pages → main branch, root folder) or run `python3 obs_server.py` locally and open [the editor](http://127.0.0.1:8000). A static server such as `python3 -m http.server 8000` also works for editing. Use `obs_server.py` for OBS integration.
2. Drop in a layered PSD or click **Load Sample A** (`sample2.psd`) or **Load Sample B** (`sample.psd`). The **Sample A** and **Sample B** buttons in the toolbar let you switch models later.
3. The app builds the rig and starts idle motion, blinking, lip sync, and hair physics.

## What's new in v2.0

- **OBS integration.** The PSD, adjustments, expressions, and anchors from the editor sync to the OBS browser source. You can stream your own model.
- **Face tracking.** Track each eye independently, eyebrows, gaze, mouth movement, and smiles. Calibrate a neutral expression, adjust sensitivity and smoothing, and preview the camera feed. The bundled version of MediaPipe FaceMesh works offline.
- **Anchor editing.** Drag the face, eye, eyelid closure, mouth, neck, and chest anchors in the preview.
- **Video export.** Record motion at the PSD's original dimensions as transparent WebM or opaque MP4.
- **Editor controls.** Undo and redo, switch expressions with the keyboard, zoom and pan the preview, reorder layers, view layer thumbnails and roles, inspect model diagnostics, and search individual settings.
- **Automatic rigging.** Recognize English and Japanese layer names and see-through output, and apply sway to earrings and tails.
- **Iris rendering.** Iris masks use antialiased edges and continue to work when the eye whites are hidden.

See [IMPROVEMENTS.md](IMPROVEMENTS.md) for the full change history.

## Editing and saving

- Use **Open PSD** (Ctrl+O) to switch models. The loading screen displays progress and lets you cancel. If the new file fails to load, the current model remains open.
- Use **Search settings** to filter controls by terms such as eye, hair, or mouth. Click a section heading or press Enter or Space on it to expand or collapse it. The editor remembers which sections are open.
- Type a number next to a slider to set an exact value. Double-click the slider to reset that setting.
- Use ↶ and ↷ or Ctrl+Z and Ctrl+Shift+Z to undo and redo changes to parameters, expressions, layers, anchors, and the background.
- In **Layers**, change visibility, opacity, depth, or drawing order. The list runs from back to front. Drag thumbnails or use ↑ and ↓ to reorder. Open ▸ to adjust opacity and depth. Hover over a layer card to see where it appears in the preview. Depth controls how far the layer moves as the head turns.
- Use **Save Adjustments** (Ctrl+S) to save parameters, automatic motion, the background, layer settings, and anchors in this browser for the current model. A dot on the button marks unsaved changes, and the browser asks before leaving. Loading the same PSD restores its adjustments. **Restore Saved Adjustments** restores the last saved state.
- To move adjustments to another browser or computer, use **Export Settings JSON**. Open the same PSD there, then use **Import Settings JSON** or drop the file onto the preview. Version 1 settings files are supported. The JSON contains adjustments, while the PSD and camera and microphone activation stay separate. Editing the PSD makes the app recognize it as a different model.
- Press Space or choose **Pause** to stop motion while adjusting values.
- **Save Optimized PSD** saves a cleaned and trimmed PSD. Export a settings JSON file to keep motion, drawing order, and depth adjustments.
- Expression presets take priority over automatic blinks and random lip sync. Live camera tracking also takes priority over those automatic motions.
- **Model Information and Diagnostics** lists detected, auto-generated, and unclassified layers.

## Keyboard and mouse controls

| Control | Action |
|---|---|
| `Space` | Pause or play |
| `1`–`7` | Neutral, Smile, Half-Closed Eyes, Surprise, Side-Eye, Left Wink, Right Wink. Press the same key again to clear the preset. |
| `0` | Clear the expression preset |
| `Ctrl+Z` / `Ctrl+Shift+Z` or `Ctrl+Y` | Undo / redo |
| `Ctrl+S` / `Ctrl+O` | Save adjustments / open a PSD |
| `E` | Edit anchors. Press `Esc` to exit. |
| `F` or double-click | Fit the preview |
| `B` | Cycle the preview background |
| Scroll or pinch / drag | Zoom / pan |
| `?` | Show keyboard shortcuts |

## Editing anchors

The app detects the eyes, mouth, and neck automatically. Choose **Edit Anchors** (`E`) to adjust the anchor points on a paused pose.

- **Face Center.** Reference point for depth during head turns and for splitting the front hair into sections.
- **Left Eye and Right Eye.** Centers for iris scaling and gaze movement.
- **Closing Position** (blue). Sets the height at which the eyelid closes. The corresponding eye closes while you drag the point.
- **Mouth.** Center for opening, scaling, and rotating the closed mouth.
- **Neck Pivot.** The point around which the head rotates.
- **Chest** (purple). Center for chest movement when the model includes a topwear layer.

Drag a point or select it and press the arrow keys to move it 1 px. Hold Shift to move it 10 px. Anchor adjustments support save, JSON export, OBS sync, and undo. Use **Reset to Detected Positions** to restore automatic placement.

## Camera and microphone

- **Camera Tracking** follows head orientation, blinking, gaze, mouth opening, eyebrows, and smiles. **Show a small camera preview** toggles the camera feed and detected landmarks in the top-left corner.
- To use your neutral expression as a baseline, turn on tracking, face forward with your face relaxed, and choose **Calibrate Neutral Face**. This helps account for naturally narrow eyes or a naturally upturned mouth. The browser saves the calibration.
- Turn off **Link blinks** to detect winks. Eyebrow and smile tracking can be disabled independently.
- Adjust sensitivity for head movement, blinking, mouth movement, eyebrows, and gaze. Increase smoothing to reduce jitter.
- **Microphone Lip Sync** supports input sensitivity and a noise gate that ignores sounds below the threshold. The meter displays the input level.
- The bundled [MediaPipe FaceMesh notice](lib/vendor/face_mesh/NOTICE.md) covers the pinned version under `lib/vendor/face_mesh/`. It works offline in browsers that support WebAssembly SIMD. Older browsers fetch the same version from the CDN.

Camera and microphone access requires HTTPS or localhost. Opening `index.html` directly still lets you drop in and animate a PSD.

## Export

- **Save PNG** exports the current pose at the PSD's dimensions, without the editor controls.
- **Record** exports a video at the PSD's dimensions. Under **Export**, choose the duration (3–60 seconds), frame rate (30 or 60 fps), and format. Click **Stop Recording** to save early.
- Both image and video export support **Transparent**, **Green Screen**, and **Dark** backgrounds. Transparency requires WebM in a compatible browser such as Chrome, Edge, or Firefox. MP4 is opaque.

## Transparent OBS output

1. On Windows, double-click `start_obs.bat` to start the local server and open the editor. On macOS or Linux, run `python3 obs_server.py` and open the local address in your browser. Allow camera access if you're using tracking.
2. Add a **Browser** source in OBS. Set its URL to `http://127.0.0.1:8000/?obs=1` and its width and height to the PSD's dimensions. The **OBS Integration** section has the URL and a copy button.
3. Open a PSD in the editor. The model, adjustments, expression presets, anchors, face tracking, and microphone lip sync sync to OBS. A browser source opened later receives the current state. The header shows how many OBS sources are connected.

- The OBS view has a transparent background and hides all editing controls and the frame-rate display.
- If the editor closes, OBS keeps the last model and adjustments and continues its idle motion. If face tracking data stops for about 1.2 seconds, OBS returns to regular motion.
- Keep the editor open while streaming. The relay and tracking can continue in a background browser window. If tracking slows down, keep the window from being minimized.
- To load your model directly in OBS, put the PSD and settings JSON in the repository folder and use `http://127.0.0.1:8000/?obs=1&model=mymodel.psd&settings=mymodel.rig.json`. Both parameters are optional. The default model is `sample.psd`.
- Turn off **Sync to OBS** to keep displaying the last sent state.

Python 3 is required. On Windows, set `ANIME25D_PYTHON` to the path to `python.exe` if the launcher cannot find it. If port 8000 is taken, use `python3 obs_server.py --port 8001 --open-browser --camera` and match the OBS URL to the new port.

The relay listens on the local computer at `127.0.0.1` and accepts verified data from the same origin. It relays tracking values, microphone levels, settings, and the PSD. Raw camera video and audio stay in the editor. The relay holds the PSD in memory.

An optional `eye_close2` or `eyeclose2` layer is used in 20% of blinks and stays closed ten times as long as a regular blink. The app also recognizes the Japanese alias.

## What the app does automatically

- Accepts layered PSDs from [see-through](https://github.com/shitagaki-lab/see-through). It maps `mouth` to `mouth_open` and treats an unspecified `hair` layer as front hair if it draws above the face, or back hair if it draws below it.
- Recognizes English and Japanese aliases for layer roles. See the table below and [the full alias list](lib/rigger.js).
- Generates generic closed eyes and a closed mouth when those layers are missing. It sizes and positions them from the anchors and matches the eyelash and mouth colors. Adjust the placement and angle in **Eyes** or **Mouth**.
  - The app first tries the repository's `eye_close.psd` (one image with both eyes separated by a gap) and `mouth_close.psd`, then falls back to bundled artwork.
- Removes isolated low-opacity noise using connected-component filtering and reads visible image layers recursively, including those inside layer groups.
- Splits the eyes, eyebrows, eyelashes, and closed-eye art into left and right sides based on the centers of connected components.
- Detects eyelid height, iris centers, the mouth, the neck pivot, and other anchors. You can adjust them in **Edit Anchors**.
- Detects up to six hair strands per layer by finding peaks in the hair-tip outline.
- Applies pendulum-like sway to earrings and tails, and assigns depth to layers for head turns using parallax and shear.
- Uses two springs per strand for a firmer root and a softer tip. Hair follows body tilt with a delay, and the body can breathe and sway.
- Crossfades open and closed eyes and mouths, and masks each iris with the shape of the eye white. The iris mask works independently of layer order, opacity, and visibility.

## Layer naming

Layer name recognition handles copy suffixes (including Photoshop's Japanese suffix), full-width characters, letter case, spaces, underscores, and hyphens. The aliases listed here are English examples. Japanese aliases are also supported.

| Layer | Example aliases | Artwork | Requirement | Notes |
|---|---|---|---|---|
| `face` | `facebase` | Base face | Required | Anchor reference |
| `eyewhite` | `sclera` | Both eye whites | Recommended | Split automatically and used to mask the irises |
| `irides` | `iris`, `pupils` | Both irises | Recommended | Used for gaze and iris scale |
| `eyelash` | `eyelashes`, `eyeline` | Open-eye lashes | Recommended | |
| `eye_close` | `closedeyes` | Closed eyes | Recommended | Crossfades during blinks |
| `eye_close2` / `eyeclose2` | `eyeclose2` | Long-blink eyes | Optional | Used in 20% of blinks and holds ten times longer |
| `eyebrow` | `brow`, `eyebrows` | Both eyebrows | Recommended | Adjustable height and angle |
| `mouth_open` | `mouth`, `openmouth` | Open mouth | Recommended | The chin drops as the mouth opens |
| `mouth_close` | `closedmouth` | Closed mouth | Recommended | |
| `nose` | | Nose | Optional | |
| `ears` | `ear` | Ears | Optional | |
| `earwear` | `earrings` | Ear accessories | Optional | Pendulum sway |
| `eyewear` | `glasses` | Eyewear | Optional | Follows the head |
| `facedetail` | `blush`, `cheeks` | Face details | Optional | |
| `neck` | | Neck | Optional | The upper edge follows the head |
| `neckwear` | `necktie`, `choker` | Neck accessories | Optional | |
| `topwear` | `shirt`, `body`, `torso` | Upper body clothing | Optional | Breathing and chest sway |
| `bottomwear` | `skirt`, `pants` | Lower body clothing | Optional | |
| `handwear` | `arms`, `hands` | Arms and hands | Optional | Adjustable arm height |
| `legwear` / `footwear` | `legs`, `socks` / `shoes` | Legs and shoes | Optional | |
| `headwear` | `hat`, `hairpin`, `hairband` | Headwear | Optional | |
| `front hair` | `bangs`, `fringe` | Front hair | Optional | Strand physics and three adjustable sections |
| `side hair` | `sidelocks` | Side hair | Optional | Shares the front-hair sway settings |
| `ahoge` | | Hair tuft | Optional | Shares the front-hair sway settings |
| `back hair` | `hairback` | Back hair | Optional | Strand physics |
| `hair` | | Hair without a front or back designation | Optional | Above the face is front hair. Below the face is back hair. |
| `tail` / `wings` | `tail` / `wing` | Tail and wings | Optional | Tails sway |

- Number separate hair layers, for example `front hair_1` and `front hair_2`. The app simulates each group independently and determines its strand count from the layer width.
- Unrecognized names still load. The app estimates whether they should follow the head or body and lists them as unclassified in **Model Information and Diagnostics**.
- Visible image layers inside groups are supported. Hidden layers and all layers under hidden groups are skipped.
- If a see-through PSD shows a seam between the neck and torso as the head moves, merge the neck into `topwear` and remove the separate `neck` layer.
- Square canvases are recommended. The upstream project tested sizes from 768×768 to 2048×2048.

## Features

Expression presets and keyboard switching, independent left and right eye openness, mirrored and independent eyebrow angles, gaze and iris scale, adjustable thresholds for closing each eye and the mouth, three front-hair sections with independent sway and softness controls, arm height and position, adjustable chest sway and position, accessory sway, body tilt, idle and random motion, random and microphone lip sync, mouse tracking, calibrated face tracking, anchor editing, undo and redo, PNG and video export, background selection, and OBS sync.

## Repository layout

```
index.html           Editor layout
lib/app.css          Theme and responsive layout
lib/app.js           Editor, animation, and OBS view
lib/renderer.js      WebGL rendering, meshes, and iris masks
lib/runtime.js       Input and settings validation, history, mesh limits, springs
lib/face-features.js Facial landmark processing, calibration, and filtering
lib/devices.js       Camera (MediaPipe FaceMesh) and microphone input
lib/recorder.js      Video export
lib/obs-sync.js      Synchronization between the editor and OBS
lib/psd-worker.js    Background PSD parsing and automatic rigging
lib/rigger.js        Typed-array-based rig generation, testable in Node.js
lib/ag-psd.min.js    ag-psd parser (MIT)
lib/genericparts.js  Built-in fallback images for closed eyes and mouth
lib/vendor/face_mesh Bundled MediaPipe FaceMesh 0.4.1633559619 (Apache-2.0)
eye_close.psd        Optional replacement artwork for closed eyes
mouth_close.psd      Optional replacement artwork for the closed mouth
sample2.psd          Sample A
sample.psd           Sample B and default model for the OBS view
obs_server.py        Local server and relay for tracking, settings, and PSDs
start_obs.bat        Windows launcher
tests/               Node.js, Python, and browser regression tests
```

The renderer uses WebGL 1 for mesh deformation and iris masks. PSD processing stays in the browser. When OBS sync is active, the editor sends the open PSD to `obs_server.py` on the same computer.

## Development and testing

The Node.js and Python tests need no extra packages. Use Node.js 18 or newer and Python 3.

```sh
npm run test:node
python3 -m unittest discover -s tests -p 'test_*.py'
```

If Python 3 is available as `python`, `npm test` runs both suites.

- For the in-page browser tests, start the local server, open `http://localhost:8000/tests/browser.html`, and select **Run Tests**. The suite uses a synthetic PSD and simulated inputs to test settings, history, anchors, search, zoom, transparency, iris masking, load cancellation, WebGL recovery, and a narrow layout. It uses no physical camera or microphone.
- For the full browser suite, run `npm install --no-save playwright`, `npx playwright install chromium`, and `npm run test:browser`. The suite adds OBS sync and face tracking tests using the simulated webcam recording in `tests/fixtures/face.y4m`.
- Upstream runs the same suites in GitHub Actions.

## Known limitations

- Start from a layered PSD. To separate a flat illustration, use a layer separation tool such as the [official see-through demo](https://huggingface.co/spaces/24yearsold/see-through-demo).
- Mouth animation switches and deforms images. Adding intermediate mouth shapes can make the motion smoother.
- The initial depth assignment is based on layer names. You can adjust depth after loading.
- PSDs must be RGB, 8 bits per channel, no more than 128 MB, no more than 24 megapixels, and no greater than 16,384 px on either side. The total layer pixel count, analysis memory, and GPU capabilities can further limit supported sizes.
- The app respects group visibility. Flatten essential effects into the image layers if they rely on group compositing, inherited group opacity, special blend modes, adjustment layers, or masks.
- Opening the editor directly with `file://` can put parsing on the main thread, which can prevent cancellation during parsing. Serve the editor on localhost or HTTPS for progress reporting, cancellation, camera access, and OBS integration.
- Settings use browser local storage. Export a JSON file if private browsing or storage limits prevent saving.
- Use WebM for transparent video. Choose an opaque background if your browser cannot record transparent WebM.
- Face tracking accuracy depends on lighting, the camera, and factors such as glasses. Try neutral-face calibration and sensitivity adjustments if tracking drifts.

## License

The project and bundled ag-psd are MIT licensed. Bundled MediaPipe FaceMesh uses Apache-2.0.

[shitagaki-lab/see-through](https://github.com/shitagaki-lab/see-through) (Apache-2.0, SIGGRAPH 2026) can separate an illustration into layers for use here. Anime2.5DRig is an independent third-party post-processing and rigging tool. The distribution contains no see-through code or models.

**The original artists retain the rights to the sample PSD artwork.** Use artwork you have permission to distribute when sharing your own models.
