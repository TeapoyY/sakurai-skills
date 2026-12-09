---
name: sakurai-implementation
description: Implement or adjust a playable game feature through the actual game flow. Connect player input, state changes, feedback, and continued play, then run acceptance checks for the mechanic or prototype.
---

# Implement a Playable Game Feature

Work in the project's engine and from its actual entry point. Trace that path to the target scene, input bindings, state owner, and feedback components. Run the existing path and record the behavior to preserve. If the user requested a standalone prototype, use the specified engine and target input and provide a direct launch path. For existing stutter, input lag, or a failure that is hard to reproduce, use `$sakurai-runtime` to control conditions and investigate.

Connect the shortest complete player path first. The player should enter through the actual entry point, provide input, see the rules resolve and receive feedback, then continue or retry. Use the project's input, state, and asset conventions. Let the state owner apply the rules, with visuals and sound reflecting the outcome. For failure, cancellation, or repeated presses, use the same entry point to check how often the action resolves and when the next valid input works. For features that span scenes or involve deferred callbacks, exit and re-enter through the normal flow to check that stale events, subscriptions, and feedback clear. Preserve data according to the existing session or save rules.

Put frequently tuned values where the project normally configures them. Record the rule phase, unit, default, and dependencies. Change one value, follow the normal player path, and check that the outcome changes as expected. Restore the default and verify that the baseline is reproducible. If manual setup gets in the way of repeated trials, use `$sakurai-runtime` to improve the existing debug entry point.

Run the feature and affected existing paths from the player entry point. Record the evidence for each conclusion. In rule checks, record trigger order and the actual outcome. For playable builds, record the version, entry point, player action, and visible result. With real input devices, record the device, whether input reached the game, whether the rule accepted it, and whether the player can issue the next command. Mark what passed and what still needs testing.

Course sources include [046 · Making Your Game Easy to Tune](https://www.youtube.com/watch?v=nGaajB8m5Q0&t=32s), [068 · Put Parameters in Brackets](https://www.youtube.com/watch?v=v6ozfbqNa54&t=154s), and [195 · Debug Mode](https://www.youtube.com/watch?v=AdBcCQtuATc&t=96s).
