---
name: sakurai-build-feature
description: Implement a game feature on request. Connect the chosen mechanic or feature to the existing game's normal entry point, complete a playable flow, and document the verification results.
---

# Build a Game Feature

Identify the engine, scene entry point, build process, and test procedure in the existing repository or authorized prototype. Work backward from the player's action and the acceptance criteria to the smallest implementation. Start from an existing specification when available. If a gap in the rules would change the player experience, use `$sakurai-mechanic-spec` to fill that gap and resolve decisions that affect implementation first.

1. Use `$sakurai-implementation` to reuse the project's input, state, scenes, and data. Connect the actual player path from trigger to execution, outcome, and continued play.
2. Confirm that the rules hold in the smallest playable scene. For changes to movement or combat, difficulty, visuals, or sound, use `$sakurai-game-feel`, `$sakurai-difficulty`, `$sakurai-player-clarity`, or `$sakurai-audio` as appropriate. Expose frequently adjusted values through the project's existing tuning controls.
3. Use the repository's existing verification procedures to cover a successful path and a relevant boundary case. If the feature can be restarted, canceled, or entered again, repeat the steps that set up the original state and check what happens on the next action. When several events can take control of the same state, vary their order and test them in the same frame when relevant. For input delay, abnormal frame times, or inconsistent reproduction, use `$sakurai-runtime` to isolate the cause.

Deliver the implementation, playable entry point, tunable values, and verification results. For each acceptance check, record the version, environment, input, expected result, and observed result. For features that span devices or services, check actual input, receipt, processing, outcome, and feedback. Record the stages verified and those still pending. Report the actual coverage of rule tests, target builds, on-device operation, or player playtests. State what each pending check still needs.

Course sources. [046 · Making Your Game Easy to Tune](https://www.youtube.com/watch?v=nGaajB8m5Q0&t=32s) · [195 · Debug Mode](https://www.youtube.com/watch?v=AdBcCQtuATc&t=96s) · [208 · Bug Testing Systems](https://www.youtube.com/watch?v=mQJEWMmZutA&t=54s)
