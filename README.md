# Godot Combat Polish

A reusable Agent Skill for improving combat in Godot 4.x 2D games without losing existing gameplay or overwriting protected assets.

**Status:** Initial experimental version. The workflow is ready to try, but has not been independently benchmarked or validated in a real project yet.

## What it does

- Audits the current combat implementation before editing.
- Defines distinct attack mechanics, readable hit feedback, and safe combo and class switching rules.
- Checks gameplay, cooldowns, hit detection, regressions, and touch input.
- Requires real runtime evidence when available and reports unverified behavior honestly.

## Installation

From the root of your Godot project, create the directory `.agents/skills/godot-combat-polish/` and place [SKILL.md](SKILL.md) inside it. Alternatively, clone this repository into that directory. Restart your Codex session if the skill does not appear immediately.

Invoke `$godot-combat-polish` when starting a relevant task.

## Example request

> Use $godot-combat-polish to improve a three-hit sword combo. Make the final hit feel heavier, preserve existing hitboxes and movement, and verify the actual game behavior.

The skill is an instruction workflow, not a Godot plugin or a replacement for playtesting. No game source code, dependencies, or API keys are included.

## Contributing

Issues and pull requests with reproducible Godot examples, specific failures, or improved verification checks are welcome. Please avoid submitting private game assets or credentials.

## License

[MIT](LICENSE)

---

## 中文简介

这是一个面向 Godot 4.x 2D 游戏开发的 Codex Skill，用于梳理战斗改动、优化连招与打击感、保护已有资源，并通过实机测试确认修改结果。初版尚未经独立项目验证，欢迎反馈。
