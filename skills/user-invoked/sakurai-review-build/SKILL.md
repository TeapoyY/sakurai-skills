---
name: sakurai-review-build
description: Review a game build, level, demo, or gameplay recording on request. Identify the issues with the greatest impact on players and specify how to verify fixes.
---

# Review a Playable Build

Confirm the version, target audience, and review scope. If you can run the game, play through a critical path and record the environment, actions, and reliably reproducible scenario. Cite timestamps for a recording or specific rules for a document. Tie conclusions about the player experience to the available evidence.

Start with something the player is trying to do and locate the earliest point at which the experience diverges from expectations. Choose a specialist skill based on what you observe.

- For repetitive choices or meaningless rewards, use `$sakurai-core-loop`.
- For problems with routes, encounter layout, or pacing, use `$sakurai-level-design`.
- When players struggle to learn, get stuck, or give up after failure, use `$sakurai-difficulty`.
- When repeated input changes a cooldown, switching commands leaves stale state, or old events take effect after a restart, use `$sakurai-mechanic-spec` to check the rules, event order, and cleanup conditions.
- When inputs, movement, or hits feel off, use `$sakurai-game-feel`. If performance or the input pipeline may be involved, also use `$sakurai-runtime`.
- When the scene, menus, HUD, status, or attack cues are hard to read, use `$sakurai-player-clarity`. If the main issue is audio layering or masked cues, use `$sakurai-audio`.
- To check whether a demo communicates the game's selling point, use `$sakurai-market-positioning`.

Prioritize by how much an issue blocks play, how widely it occurs, and the conditions needed to reproduce it. For each finding, record the player's goal, what you observed, the visible consequence, the smallest fix, and how to verify it. In the fixed build, use the original entry point, starting state, and input sequence. Add a comparison when it can isolate the cause. State whether your evidence comes from rule tests, recordings, on-device operation, or player playtests, and scope each conclusion accordingly. For behavior that spans devices or services, state the last step verified. If the cause remains uncertain, propose a test that distinguishes the plausible explanations. When the user asks for a review, deliver the report.

Course sources. [021 · Try Telling That to the Player](https://www.youtube.com/watch?v=Ik3deWOVCHI&t=89s) · [208 · Bug Testing Systems](https://www.youtube.com/watch?v=mQJEWMmZutA&t=54s)
