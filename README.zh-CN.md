# 游戏开发技能组

[English](README.md) · **简体中文**

从樱井政博《游戏制作谈》的逐集分析提炼出的游戏开发技能组。判断方法、适用条件和验收步骤直接写进各自的 `SKILL.md`。把游戏构思做成可玩假设，把策划规则交给程序实现，再用版本评审和试玩验证。可从手头任务直接进入，也可在同一个功能上串起来用。 [樱井政博官方频道](https://www.youtube.com/@sora_sakurai_en)

## 人主动调用

在 Codex 输入 `$技能名` 发起完整工作流。工作流可按需组合 Agent 技能。调用分工参考了 Matt Pocock 的技能组。 [Matt Pocock Skills](https://github.com/mattpocock/skills#reference)

| 技能 | 交付 |
| --- | --- |
| [sakurai-concept](locales/zh-CN/skills/user-invoked/sakurai-concept/SKILL.md) | **构思**。玩法方向、核心选择、可比较的原型和优先建议 |
| [sakurai-plan-feature](locales/zh-CN/skills/user-invoked/sakurai-plan-feature/SKILL.md) | **策划**。功能规则、可调参数、最小交付范围和验收场景 |
| [sakurai-build-feature](locales/zh-CN/skills/user-invoked/sakurai-build-feature/SKILL.md) | **开发**。实际实现、可玩入口、参数和验证结果 |
| [sakurai-review-build](locales/zh-CN/skills/user-invoked/sakurai-review-build/SKILL.md) | **评审**。有证据的版本问题、修复优先级和复验条件 |
| [sakurai-plan-playtest](locales/zh-CN/skills/user-invoked/sakurai-plan-playtest/SKILL.md) | **试玩**。测试条件、玩家行为记录和版本取舍标准 |

## Agent 可自动调用

| 方向 | 技能 | 负责 |
| --- | --- | --- |
| 玩法设计 | [sakurai-core-loop](locales/zh-CN/skills/model-invoked/sakurai-core-loop/SKILL.md) | 核心循环、风险回报、策略选择 |
| 系统策划 | [sakurai-mechanic-spec](locales/zh-CN/skills/model-invoked/sakurai-mechanic-spec/SKILL.md) | 行为规则、结算优先级、参数和验收 |
| 关卡设计 | [sakurai-level-design](locales/zh-CN/skills/model-invoked/sakurai-level-design/SKILL.md) | 路线布局、遭遇、节奏和重试点 |
| 教学与平衡 | [sakurai-difficulty](locales/zh-CN/skills/model-invoked/sakurai-difficulty/SKILL.md) | 教学、难度曲线与失败成本 |
| 游戏程序 | [sakurai-implementation](locales/zh-CN/skills/model-invoked/sakurai-implementation/SKILL.md) | 接入实际场景、做通可玩流程、查回归 |
| 运行与调试 | [sakurai-runtime](locales/zh-CN/skills/model-invoked/sakurai-runtime/SKILL.md) | 帧时间、输入延迟、调参与复现 |
| 动作与反馈 | [sakurai-game-feel](locales/zh-CN/skills/model-invoked/sakurai-game-feel/SKILL.md) | 输入响应、动画、命中停顿和特效 |
| 美术与界面 | [sakurai-player-clarity](locales/zh-CN/skills/model-invoked/sakurai-player-clarity/SKILL.md) | 画面层级、菜单、HUD 和可读性 |
| 音频 | [sakurai-audio](locales/zh-CN/skills/model-invoked/sakurai-audio/SKILL.md) | 音效、提示、环境声和混音 |
| 制作管理 | [sakurai-production](locales/zh-CN/skills/model-invoked/sakurai-production/SKILL.md) | 范围取舍、交接、风险和导演反馈 |
| 营销与发行 | [sakurai-market-positioning](locales/zh-CN/skills/model-invoked/sakurai-market-positioning/SKILL.md) | 受众、卖点、预告片、商店页和 Demo |

## 示例 · 双人搬运原型

```text
$sakurai-concept 构思一个双人同屏搬运游戏。只有一间房和两个手柄，比较三种合作机制。
$sakurai-plan-feature 把双人平衡搬箱做成一关规格。写清双人抓取、掉落、回到起点和结算。
$sakurai-build-feature 在当前项目接入关卡入口，让两人能抬箱过窄桥、掉落并重开。
$sakurai-review-build 检查一人松手与另一人抓取同时发生时，箱子如何结算，重开后是否残留抓取状态。
$sakurai-plan-playtest 验证玩家失败是因为配合时机没对上，还是看不懂箱子已经倾斜。
```

## 在 Codex 项目中加载

在目标项目根目录运行下面的命令。把 `sakurai_bundle` 换成本技能组所在目录。两个技能目录已包含运行工作流所需的方法。开启新的 Codex 会话后，用 `$` 搜索技能名。 [Codex 技能加载规则](https://learn.chatgpt.com/docs/build-skills)

```sh
sakurai_bundle='/absolute/path/to/sakurai-skills'
mkdir -p .agents/skills
cp -R "$sakurai_bundle/locales/zh-CN/skills/user-invoked" "$sakurai_bundle/locales/zh-CN/skills/model-invoked" .agents/skills/
```

每个项目选择一种语言安装。英文安装说明见 [English README](README.md)。

## 课程依据

资料目录收录 260 集详解和 1 支导览，记录原片案例、方法依据、适用边界和开发验证。课程链接用于追溯技能的设计依据。 [逐集详解](docs/course-notes/index.md) · [第一性原理](docs/course-notes/first-principles.md) · [课程范围与取材](docs/course-notes/index.md#课程范围与取材)
