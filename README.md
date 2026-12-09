# Sakurai Game Development Skills

**English** · [简体中文](README.zh-CN.md)

A Codex skill pack distilled from Masahiro Sakurai's *Creating Games* series. Use it to turn a game idea into a playable hypothesis, specify and build features, review a build, or design a playtest. The relevant decisions, trade-offs, and checks live in each `SKILL.md`. [Official YouTube series](https://www.youtube.com/@sora_sakurai_en)

## User-invoked workflows

In Codex, type `$skill-name` to start a workflow. It can draw on the specialist skills below. The split between user-invoked workflows and agent-invoked skills is inspired by Matt Pocock's skill library. [Matt Pocock Skills](https://github.com/mattpocock/skills#reference)

| Skill | What it delivers |
| --- | --- |
| [sakurai-concept](skills/user-invoked/sakurai-concept/SKILL.md) | Comparable gameplay concepts, prototype hypotheses, and a recommendation |
| [sakurai-plan-feature](skills/user-invoked/sakurai-plan-feature/SKILL.md) | Feature rules, tunable parameters, a playable first scope, and acceptance scenarios |
| [sakurai-build-feature](skills/user-invoked/sakurai-build-feature/SKILL.md) | A playable implementation, its entry point, and verification results |
| [sakurai-review-build](skills/user-invoked/sakurai-review-build/SKILL.md) | Evidence-backed findings, fix priorities, and steps to verify the changes |
| [sakurai-plan-playtest](skills/user-invoked/sakurai-plan-playtest/SKILL.md) | Test conditions, player behaviors to record, and criteria for choosing what to change |

## Agent-invoked specialist skills

| Skill | Use it for |
| --- | --- |
| [sakurai-core-loop](skills/model-invoked/sakurai-core-loop/SKILL.md) | Core loops, risk and reward, and strategic choices |
| [sakurai-mechanic-spec](skills/model-invoked/sakurai-mechanic-spec/SKILL.md) | Rules, event order, parameters, and acceptance cases |
| [sakurai-level-design](skills/model-invoked/sakurai-level-design/SKILL.md) | Routes, encounters, pacing, and checkpoints |
| [sakurai-difficulty](skills/model-invoked/sakurai-difficulty/SKILL.md) | Onboarding, challenge, retry costs, and competitive balance |
| [sakurai-implementation](skills/model-invoked/sakurai-implementation/SKILL.md) | Implementing a complete player path and checking regressions |
| [sakurai-runtime](skills/model-invoked/sakurai-runtime/SKILL.md) | Frame timing, input latency, tuning, and reproducible diagnosis |
| [sakurai-game-feel](skills/model-invoked/sakurai-game-feel/SKILL.md) | Input response, animation, hit stop, and effects |
| [sakurai-player-clarity](skills/model-invoked/sakurai-player-clarity/SKILL.md) | Visual hierarchy, menus, HUD, and readable feedback |
| [sakurai-audio](skills/model-invoked/sakurai-audio/SKILL.md) | Sound cues, ambience, and mixing |
| [sakurai-production](skills/model-invoked/sakurai-production/SKILL.md) | Scope, dependencies, handoffs, and decisions |
| [sakurai-market-positioning](skills/model-invoked/sakurai-market-positioning/SKILL.md) | Audience, trailers, store pages, and playable demos |

## Example workflow

```text
$sakurai-concept Compare three mechanics for a two-player local co-op game about carrying a crate. Use one room and two controllers.
$sakurai-plan-feature Specify a level with a narrow bridge, shared grips, drops, respawns, and a clear.
$sakurai-build-feature Add the level to this project so two people can carry the crate across, drop it, and retry.
$sakurai-review-build Check what happens when one player releases while the other grabs in the same simulation step. Check grip state after a restart.
$sakurai-plan-playtest Find out whether players miss the crate's tilt or see it and react too late.
```

## Install in a Codex project

Clone or download this repository. From the target project's root, point `sakurai_bundle` to the downloaded directory and run the commands below. Start a new Codex session and type `$sakurai-concept` or another workflow name. [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)

```sh
sakurai_bundle='/absolute/path/to/sakurai-skills'
mkdir -p .agents/skills
cp -R "$sakurai_bundle/skills/user-invoked" "$sakurai_bundle/skills/model-invoked" .agents/skills/
```

English is the default. The [Chinese edition](README.zh-CN.md) has its own install instructions. Install one language edition per project.

## Course sources

The [design principles](docs/design-principles.md) summarize the reasoning behind the skills. The [Chinese course notes](docs/course-notes/index.md) cover 260 episodes and one introduction, with analysis, development checks, and video timestamps.
