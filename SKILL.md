---
name: godot-combat-polish
description: Plan, implement, and verify targeted Godot 4.x 2D combat changes. Use for combo feel, directional attacks, weapon or class switching, hit feedback, skill previews, and combat regressions. Not for unrelated game-wide rewrites.
---

# Godot Combat Polish

Help developers ship a focused combat improvement without breaking existing gameplay. Respect the user's scope and the repository's instructions.

## 1. Inspect the current project
- Locate project.godot, AGENTS.md, project rules, input actions, combat state machine, animations, damage and cooldown resources, and related tests.
- Identify the current Godot version and renderer. Prefer observed code and runtime behavior over assumptions or old conversation context.
- Record the current behavior, relevant files, and protected resources. Never overwrite protected assets or unrelated uncommitted edits.

## 2. Define the combat change
- State the intended player experience and the smallest change that achieves it.
- For multiple weapons or classes, identify each one's core mechanic, range, attack rhythm, strengths, and tradeoffs. Avoid differences that are only cosmetic.
- Specify the action input, startup, active hit window, recovery, cancellation rules, hit detection, cooldown, and interruption behavior.
- Preserve platforming, save compatibility, unlock conditions, accessibility, and existing input unless explicitly requested otherwise.
- If switching classes, preserve in-flight attack ownership and prevent cooldown exploits.

## 3. Implement in small, testable steps
- Keep damage and state transitions authoritative in combat logic; VFX and audio must not apply extra damage.
- Reuse existing resources and configuration when appropriate. Add independent animation resources rather than overwriting protected sprites.
- Make light combo hits readable and restrained; emphasize the final hit with distinct timing, shape, sound, and feedback.
- Use actual Godot engine features compatible with the project's renderer. Avoid excessive particles, per-frame allocations, and unnecessary full-screen effects.

## 4. Verify through gameplay
- Exercise each changed action in both directions, on the ground and in the air where applicable.
- Test miss, hit, repeated hit, enemy death, interruption, cooldown, class switching, and scene transitions.
- Check that attack effects match actual collision and damage timing.
- Run relevant existing regression tests and distinguish new failures from pre-existing failures.
- For touch controls, test simultaneous movement and attacks. Do not claim mobile performance based solely on desktop-resolution tests.
- Capture genuine runtime screenshots or short gameplay clips of changed actions if the environment supports it. Never use generated mockups as proof of implementation.

## 5. Deliver
Report:
1. What changed and why.
2. Files modified and protected assets verified.
3. Test commands, outcomes, and any known failures.
4. Runtime evidence and device details, where available.
5. Remaining risks and what the developer should personally playtest.

If the user asks for a proposal only, stop after the plan and acceptance criteria. Do not modify files. If a test cannot run, state what was not verified.
