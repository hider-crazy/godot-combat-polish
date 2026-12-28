---
name: godot-pixel-animation
description: Audit and improve Godot 4.x 2D pixel-art sprites, spritesheets and animations. Use for import filtering, frame alignment, animation loops, scale consistency, or integrating approved assets without damaging existing resources.
---

# Godot Pixel Animation

## Inventory before editing
- Read the project art guide, renderer, base viewport, camera zoom, texture settings, sprite sheets, SpriteFrames/AnimationPlayer resources and scene references. Record dimensions, frame order, origin, palette and externally protected files.
- Use existing approved assets. Do not generate new sprites, upscale, recolor, or overwrite source art without approval. Keep old assets and links intact until replacement is verified.

## Implement safely
- Determine frame cells from the actual sheet, not guessed dimensions. Check padding, pivots, foot alignment, atlas boundaries and directional mirroring. Keep collision and movement logic independent unless the task explicitly changes them.
- Choose texture filtering and import settings appropriate to pixel art; avoid atlas bleeding, blurry fractional scaling and unintended texture compression. Check integer scaling under the project's actual stretch policy.
- Set animation durations and loop rules deliberately; keep hit frames and gameplay events tied to the authored animation or state logic. Match existing shader, lighting and layering; isolate changed animations in their own resources when practical.
- For preview UI, use genuine existing animation frames or recorded gameplay, not fabricated depictions of implemented behavior.

## Verify
- Inspect idle, walk/run, jump/fall, impact and attack transitions where applicable, facing both directions. Check foot anchoring, frame boundaries and visual consistency at native scale and target display sizes.
- Exercise scene transitions, animation interruptions, collision and hit timing for changes touching combat. Compare protected file digests or version-control diff before and after.
- If screenshots are possible, capture frame contact sheet and real runtime output; note renderer, version and test environment. A static preview is not proof of runtime behavior.

Return affected assets/resources, before/after descriptions, frame map, tests and unresolved issues. Do not modify unrelated assets or code.
