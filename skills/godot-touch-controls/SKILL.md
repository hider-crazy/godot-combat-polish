---
name: godot-touch-controls
description: Design, audit, and verify touch controls and responsive HUDs in Godot 4.x 2D games. Use for mobile button layouts, multi-touch bugs, safe areas, input parity, orientation, and touch accessibility.
---

# Godot Touch Controls

## Inspect
- Read project instructions, project.godot, InputMap, HUD scenes, touch scripts and current viewport/stretch configuration. Record what desktop input and existing visuals must remain unchanged.
- Identify actual target devices, orientation, renderer and minimum supported display sizes. Never assume a desktop window proves touch works.

## Design and implement
- Map every touch control to the existing semantic action; keep keyboard and controller input working. Design the most-used actions for easy thumb reach and separate conflicting actions.
- Use responsive anchors and safe-area margins; preserve the game world camera and authored pixel scale. Validate layout on narrow, wide and notched displays.
- Handle independent touch indices for movement, jump, attack, dash and menu gestures. Release only the finger's owned action; clear pressed state on cancel, focus loss, pause and scene change. Avoid duplicate mouse-emulated input.
- Define tap, hold and drag thresholds before changing behavior. Do not add delays to attacks or change gameplay timing to compensate for UI bugs. Make pressed, disabled and cooldown states visibly distinct.
- Match existing art direction; reuse approved sprites, fonts and icons. Keep input hit regions usable even when their art is small.

## Acceptance tests
- Movement plus attack, jump plus attack, dash while moving, two fingers swapping order, slide off a button, interrupted gesture and pause/resume.
- All controls accessible at target aspect ratios; no overlap with system cutouts, HUD or menus; no stuck actions after scene reload.
- Repeat equivalent keyboard/controller actions if supported. Measure input latency and frame time on actual hardware when available.
- Record device, resolution, engine version, test command and evidence. Label emulated, headless and physical-device results separately; never claim iOS/Android validation without running on the platform.

Return changed files, control mapping, pass/fail/unverified matrix and remaining risks. If asked for design only, deliver layout and acceptance criteria without editing.
