---
name: godot-save-regression
description: Plan and run safe regression and save compatibility checks for Godot 4.x 2D games. Use for save schema changes, game state, checkpoints, inventory unlocks, scene transitions, release smoke tests and bug reproduction.
---

# Godot Save and Regression

## Scope and protect data
- Read project rules, version, current test commands, autosave paths, schema/version, state owners and existing fixtures. Reproduce the reported bug before editing if possible; log observed baseline failures.
- Never delete or reset a real user save. Back up relevant files before migrations and test only on fixtures or an isolated user data directory. Do not expose save contents or secrets unnecessarily.

## Implement
- Define explicit invariants: schema keys and types, defaults, unique IDs, checkpoint location, unlocked abilities, currency, inventory and completed encounters. Preserve unknown compatible fields when appropriate.
- Use a versioned, narrowly scoped migration for old saves. Validate data before applying game state. Write safely (temporary file plus replacement where supported); report read/write failures and retain recoverable originals. Respect the game's existing backup strategy.
- Treat new game, continue, save/load and checkpoint respawn as distinct transitions. Avoid applying rewards or unlocking content twice on reload. Do not silently change progression or rebalance unrelated mechanics.

## Test matrix
- Fresh game; previous schema fixture; current schema round trip; missing/invalid field; corrupted or truncated fixture; missing save; restart; checkpoint death; map transition; repeated load; interrupted save if safely reproducible.
- Compare serialized and loaded game state after each relevant case. Run existing tests and a representative runtime smoke test. Add focused reproducible fixtures/tests when appropriate, not broad rewrites.
- Record exact command, engine version, fixture provenance and result. Distinguish automated assertions, visual checks, and unverified scenarios. Do not claim backwards compatibility without a representative old fixture.

Return a migration summary, save protection evidence, regression matrix and remaining manual verification. If the task is read-only, do not alter source or save files.
