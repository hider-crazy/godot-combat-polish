# Godot 2D Developer Skill Pack

Five reusable Agent Skills for developing and verifying Godot 4.x 2D games with Codex. The original Combat Polish skill remains compatible with its original installation path.

**Status:** Experimental instruction workflows. File structure and instructions have been reviewed; these skills have not yet been validated across real projects or physical devices. They are not engine plugins, runtime code, or a substitute for playtesting.

## Skills

| Skill | Use it for |
| --- | --- |
| [godot-combat-polish](SKILL.md) | Combo feel, directional attacks, hit feedback, cooldowns, classes and combat regression checks |
| [godot-touch-controls](skills/godot-touch-controls/SKILL.md) | Mobile HUD, multi-touch inputs, safe areas and keyboard/controller parity |
| [godot-pixel-animation](skills/godot-pixel-animation/SKILL.md) | Sprite sheet alignment, pixel scale, animation transitions and protected artwork |
| [godot-save-regression](skills/godot-save-regression/SKILL.md) | Checkpoints, save migrations, progression and reproducible regression tests |
| [godot-coop-prototype](skills/godot-coop-prototype/SKILL.md) | Two-player room prototypes, host authority, state replication and local/remote test plans |

## Install in Codex

Download or clone the repository outside your target project. From the root of your Godot project, create the desired subdirectories beneath .agents/skills/ and copy the corresponding SKILL.md into each one:

~~~text
.agents/skills/
  godot-combat-polish/SKILL.md    (copy the repository root SKILL.md)
  godot-touch-controls/SKILL.md  (copy from skills/godot-touch-controls/)
  godot-pixel-animation/SKILL.md  (copy from skills/godot-pixel-animation/)
  godot-save-regression/SKILL.md  (copy from skills/godot-save-regression/)
  godot-coop-prototype/SKILL.md   (copy from skills/godot-coop-prototype/)
~~~

Install only the skills you need. Restart the Codex session if new skills do not appear. Invoke a skill using its name prefixed with $.

## Example tasks

- $godot-combat-polish: Improve a three-hit sword combo while preserving collisions and movement.
- $godot-touch-controls: Fix a stuck movement button when two fingers lift in different orders; verify the target phone layout.
- $godot-pixel-animation: Fix foot alignment and frame bleeding in a new sprite sheet without modifying original artwork.
- $godot-save-regression: Verify a save schema migration using isolated fixtures; preserve existing player progress.
- $godot-coop-prototype: Start an isolated two-player room and verify movement, attacks and enemy HP in two local instances before any remote deployment.

## Contributing

Issues and pull requests with reproducible examples, test outcomes or focused workflow improvements are welcome. Please avoid private game source/assets, real saves or credentials. Report the exact engine version, renderer and device; distinguish automated, local and physical-device tests. No dependencies or API keys are shipped.

## License

[MIT](LICENSE)

---

## 中文简介

面向 Godot 4.x 2D 游戏的模块化 Codex Skill 集合：战斗手感、手机触屏、像素动画、存档与回归测试、双人联机原型。每个 Skill 都有独立的触发说明、实施步骤和验收要求，可按需安装。优先保护原有资源和存档，不假设项目结构，不以生成图代替实机证据。当前为实验版，尚未完成独立项目实测，欢迎提供真实使用反馈。
