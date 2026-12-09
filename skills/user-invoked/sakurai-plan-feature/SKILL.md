---
name: sakurai-plan-feature
description: Plan a game feature on request. Turn the chosen gameplay into an actionable specification for engineering, art, and QA, with a scope for the first deliverable.
---

# Plan a Game Feature

Review the relevant design material and playable build. Describe the situation the target player is in, what they do, and what they should see change. Walk through one gameplay sequence from trigger to finish. Use the project's vocabulary. For unresolved decisions that change scope or rules, recommend an option and explain the trade-off for the player so the user can decide.

1. Use `$sakurai-mechanic-spec` to define availability, input, outcome, exit conditions, and relevant parameters. If the feature spans levels, use `$sakurai-level-design` to specify concrete scenarios and layouts.
2. For a new interaction or move, specify what players need to know before deciding, when the action takes effect, and how they learn the result. Give engineering the activation rules and assign the cues and outcomes to the appropriate feedback channels. Use one key scene to align engineering, art, and QA. Use `$sakurai-player-clarity` or `$sakurai-game-feel` when readability or feedback is hard to get right.
3. Use `$sakurai-production` to scope the smallest playable deliverable. Name critical dependencies, work that can wait, and what engineering, art, and QA each need to start.
4. Specify the acceptance checks with the actual entry point, starting state, input order, game outcome, and player-visible result. Cover the most common successful path and at least one relevant failure, cancellation, or retry. If the order of overlapping states affects the outcome, specify the expected result in both orders. Give temporary parameters a unit, the player behavior to improve, and the rules that must still hold.

Deliver the feature specification, first-release scope, dependencies, and acceptance scenarios. Use the project's existing specification template when available.

Course sources. [038 · Writing Game Proposals](https://www.youtube.com/watch?v=2Iiu1k16Ukc&t=33s) · [068 · Put Parameters in Brackets](https://www.youtube.com/watch?v=v6ozfbqNa54&t=154s) · [258 · A Director’s Job is to Trim](https://www.youtube.com/watch?v=MS2Tf3nXhZE&t=32s)
