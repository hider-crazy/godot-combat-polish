---
name: godot-coop-prototype
description: Design and validate an isolated two-player co-op prototype for Godot 4.x 2D games. Use for lobbies, host authority, movement/combat replication, join/leave, reconnection, and multiplayer test planning; not for unrequested infrastructure deployment.
---

# Godot Co-op Prototype

## Establish scope
- Inspect project.godot, networking dependencies, player and enemy state, input, combat, spawn, scene changes, save owners and target platforms. Keep the existing single-player flow working. Prefer a separate test scene or branch with the user's approval.
- Start with a fixed two-player room, one representative encounter and the existing assets. Determine local/LAN versus remote testing. Explain transport, host authority, NAT/relay, account requirements and any costs before choosing a provider; do not sign up, deploy or spend money without authorization.

## Build in milestones
1. Connect host and client; spawn one distinct player per peer and reject extra peers. Use Godot networking APIs compatible with the actual engine and target platform. No hardcoded credentials or public secrets.
2. Sync movement and facing. Separate local input from remote representation; use stable entity IDs and explicit ownership. Interpolate remote state as appropriate; prevent stale packets from overwriting newer state.
3. Keep enemy AI, damage, HP, rewards and scene transitions authoritative on the host/server. Validate remote inputs, cooldowns and action eligibility. Replicate effects without applying damage twice. Use reliable messages for critical events and appropriate transient state transport; do not trust client-reported hits or rewards.
4. Test join, leave, pause, scene loading and disconnect. If host migration is out of scope, show a clear return-to-lobby path rather than pretending recovery works. Keep persistent progression separate until save consistency is designed and tested.

## Verification
- Launch two isolated game instances with separate temporary user data and logs. Verify join, IDs, movement, simultaneous actions, hit/miss, enemy HP/death, rewards exactly once and clean disconnect.
- Record peer logs with event IDs and timestamps; compare state after each key event. Simulate reasonable lag or loss when supported, but do not present local tests as proof of internet connectivity.
- For remote device testing, confirm same build/version, actual platforms, latency and connection route. Verify gameplay with two humans; never call network access or fun validated from local automation alone.

Return the milestone reached, architecture decision, exact tests and observed outcomes, bugs, and the next smallest step. Do not implement extra modes, paid services or game-wide refactors without explicit scope.
