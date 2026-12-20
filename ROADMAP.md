# bsnes-android development roadmap

**Status — planning.** This is a proposed standalone Android port of [bsnes](https://github.com/bsnes-emu/bsnes). All Android milestones below are open. The first release goal is a reliable, root-free ARM64 app with a native Android interface, accurate saves and consistent frame pacing. Bundle the core with the APK. No external frontend or core downloads are required.

## 1. Get a game running

- [ ] Build the C++ core with the Android NDK and CMake. Expose a small JNI interface for loading, input, audio, video, save data and lifecycle events. Keep Android changes separate from upstream logic wherever possible.
- [ ] Add a Gradle debug build and CI smoke test with a redistributable test ROM. Record the upstream revision and toolchain versions in build artifacts.
- [ ] Run emulation at the original system rate. Pace video against the display, buffer audio through Oboe and release surfaces cleanly on backgrounding, rotation and screen lock.
- [ ] Preserve battery-backed SRAM with atomic writes. Support import, export and recovery after process death. Keep save states versioned and separate from SRAM.

**Exit test** — From a clean install, open a game using Android's file picker, play with sound, save, close the process and resume from the in-game save. Repeat with a controller and touch input.

## 2. Make the Android interface usable with one hand

- [ ] Build the library, game details, pause menu and settings with Kotlin, Jetpack Compose and Material 3 Expressive. Use One UI 9–inspired collapsing headers, grouped settings and lower-screen actions. Support dynamic color, OLED black, larger text and TalkBack.
- [ ] Put Continue Playing first. Show the last screenshot, elapsed playtime and a direct resume action. Let players choose a folder, add local art and pin favorites.
- [ ] Offer named save slots with thumbnails, overwrite protection, rewind, fast-forward, controller remapping and a movable touch layout. Keep controls clear of game text in portrait and landscape.
- [ ] Support IPS and BPS patch profiles without modifying the original ROM. Track the patched game identity separately so different translations do not overwrite each other's saves.

**Exit test** — Launch, quick-save, compare thumbnails, restore and change one per-game setting without leaving the app. Repeat with a gamepad only. Verify the unpatched game still has its own saves.

## 3. Separate internal rendering from display scaling

Use the [nx2androidX](https://github.com/Ragnarok93/nx2androidX) controls as a reference. Start with native pixels, integer scaling and optional aspect correction. Measure each enhancement against that baseline. Keep Android menus and touch controls at display resolution.

| Control | Implementation target | Evidence required |
| --- | --- | --- |
| Internal Resolution Scaling | 75%–200% in 5% steps, default 100%, adjustable during play. Start with the [HD Mode 7 renderer](https://github.com/bsnes-emu/bsnes/blob/master/bsnes/sfc/ppu-fast/mode7.cpp). Prototype fractional sampling and define rounding for each axis. | Log requested and effective sample dimensions before composition. Capture a moving map at 75%, 100%, 125% and 200% with display scaling disabled. |
| Display output | Auto, 1080p, 1440p and 2160p where supported. Preserve the selected aspect ratio and account for overscan, interlace and high-resolution modes. | Report source, intermediate, viewport and surface dimensions separately. Verify edge pixels and menu text. |
| FSR | Start with FSR 1 spatial upscaling. Provide Off, nearest and bilinear comparison modes. Support independent RCAS sharpening from 0–100%. | Compare text, sprite outlines and gradients at identical output size. Verify sharpening can be turned off independently. |
| GSR1 | Add the spatial path after checking shader licenses and device capabilities. | Compare output and GPU cost with FSR 1 on the same input. Record the active path. |
| GSR2 | Prototype temporal reconstruction. Evaluate motion estimation and history rejection for scrolling, animated tiles, sprites and fixed dialogue boxes. | Check for trails, flicker and stale frames after scene cuts, loads and resolution changes. Fall back to GSR1 or native output with a visible reason. |

The SNES has a fixed pixel grid for ordinary tiles and sprites. Keep those pixels faithful. Higher internal sampling can improve transformed layers such as Mode 7. For unsupported scenes or renderers, show that internal scaling is inactive. Never label a resize of a completed frame as an internal resolution change.

- [ ] Apply graphics settings at frame boundaries, retain per-game preferences and invalidate old frame history safely. No game rebuild or app restart.
- [ ] Exercise all 26 scale settings in both directions. Test mixed Mode 7 and sprite scenes, renderer transitions and repeated changes under memory pressure. Compare native output at 100% with upstream.

## 4. Evaluate LSFG frame generation

- [ ] Evaluate the existing [nx2androidX LSFG integration](https://github.com/Ragnarok93/nx2androidX/tree/android/nxnative/dm/android/lsfg) and review the separate rights for any required models, shaders and runtime components before distribution. Keep LSFG optional and off by default.
- [ ] Prototype fixed 2× and adaptive modes on high-refresh displays. Use actual source timestamps and display deadlines. Preserve emulation speed, input sampling and audio pitch. Skip generated frames when late and prioritize the next real frame.
- [ ] Reset history on load, rewind, fast-forward, pause, orientation changes and scene cuts. Check scrolling text, battle flashes, HUD edges and repeated source images. Bypass interpolation when it makes the image worse.
- [ ] Count emulated frames, unique source images, generated submissions, confirmed presentations and drops separately. Mark display confirmation unavailable when the platform cannot verify it. Compare latency, frame intervals and sustained power cost with generation off.

**Exit test** — On a 120 Hz display, demonstrate additional displayed frames during scrolling without speeding up gameplay. Reject a result that only increases the submission counter. Keep native playback available when dependencies or timing budgets are unavailable.

## 5. Validate before release

| Test | What to inspect |
| --- | --- |
| Final Fantasy IV | Dialogue borders, combat transitions, audio continuity and SRAM recovery |
| Final Fantasy V | English patch profiles, text legibility, job menus and save isolation |
| Final Fantasy VI | Airship and world-map motion, fixed sprites over Mode 7, battle effects and scene cuts |
| Final Fantasy Mystic Quest | Scrolling, tile edges, input latency and save-state restoration |

Use locally supplied games for device tests. Keep commercial ROMs, artwork, saves and proprietary dependencies out of CI artifacts.

- [ ] Test on Galaxy S25 FE (Xclipse 940) and Galaxy S20+ (Adreno 650), including 60 Hz and 120 Hz where available. Run a 30-minute baseline and repeat with each enhancement separately before combining them.
- [ ] Export build ID, active graphics settings, fallback reasons, CPU/GPU time, median and p95/p99 frame intervals, missed deadlines, audio underruns, memory and thermal state. Compare identical routes and publish limitations beside the results.
- [ ] Retain upstream credits and license notices, provide corresponding source and build instructions, and verify dependency redistribution terms. Mark experimental features clearly. Ship the stable native path independently of optional enhancements.
