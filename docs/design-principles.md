# Design principles

These principles connect Sakurai's game development examples to decisions you can test in your own project. Each skill applies the relevant methods directly.

## 1. Choices need consequences that change with the situation

For a strategy to matter, players must see a relevant cue, be able to choose, and feel the consequences. Pick two situations in which different actions should win. Specify what players know before they act, what each action costs, and what it gains. If players still pick the same action, check whether it always wins, whether they missed the cue, or whether the other action is too hard to execute. For games built around expression, exploration, or movement, test what players voluntarily repeat or discover before adding penalties. [Risk and reward](course-notes/b-game-essence.md#006) · [Fun beyond risk and reward](course-notes/b-game-essence.md#026)

## 2. Feedback helps players predict what will happen

For an important event, identify what players need to know before deciding, what actually happened, and what they can do next. Use the scene for position, the HUD for persistent status, and audio for cues players may miss when looking elsewhere. Test the busiest normal scene and change one cue at a time. Check whether players react to the correct target before the deadline. [Sound effects](course-notes/i-audio.md#032) · [Hit marks](course-notes/h-effects.md#131) · [HUDs](course-notes/j-ui.md#254)

## 3. Align presentation and rule timing

Track input, anticipation, the active window, recovery, and cancellation on one timeline. When changing presentation, hold behavior fixed and compare damage, hit geometry, and the next legal input. If root motion, physics, or hit stop affects gameplay, specify that dependency and test it as a rule. [Attack animation](course-notes/g-animation.md#036) · [Hit stop](course-notes/d-design-specifics.md#047)

## 4. Challenge depends on time, failure cost, and room to improve

Measure how long players have to notice a threat, choose a response, enter it, and complete it. After a failure, measure how long it takes to regain control and reach the point they want to try again. If players quit, compare shortening dead time with making the challenge easier. A longer retry can serve a purpose when the return trip lets players practice or make meaningful choices. [Quick retries](course-notes/b-game-essence.md#117) · [Starting over](course-notes/b-game-essence.md#128) · [Player time](course-notes/c-planning.md#250)

## 5. A first attempt separates understanding, execution, and willingness to retry

Observe the first action, hesitation, requests for help, and what players do after a failure. To compare onboarding variants, give each new player one version. Test whether they can use the mechanic in a new situation without a prompt. Developer self-tests can expose mechanical friction. Observe actual newcomers to learn what information they lack, and experienced players to test competitive balance. [Natural tutorials](course-notes/c-planning.md#085) · [First-time playtesting](course-notes/e-team-management.md#248) · [Developer skill](course-notes/b-game-essence.md#256)

## 6. Tuning works when you can reproduce the change

Use a repeatable situation, a baseline, and one change at a time. Record a parameter's unit, default, and where it takes effect. Time how long it takes to change the value and observe the result, then confirm that restoring the value also restores the baseline. When a value has no effect, trace it from configuration to rule evaluation. [Fast tuning](course-notes/k-programming.md#046) · [Debug controls](course-notes/k-programming.md#195)

## 7. Test the boundaries where multiple systems control the same state

Write who owns the state, what clock applies, and what gets canceled or carried forward. Decide whether events in the same update are combined before evaluation or applied in a defined order. Reproduce a normal path and a real conflict. Swap event order, test the cutoff, and check that pending events from the old run cannot act after a restart. For example, compare single and repeated attack orders while holding the target, position, and timing fixed. If repeated orders are meant to be equivalent, both runs should have the same shot count and cadence. [Ledge behavior](course-notes/d-design-specifics.md#102) · [Interactions and exceptions](course-notes/e-team-management.md#136) · [Bug testing](course-notes/e-team-management.md#208)

## 8. Work backward from what blocks the playable milestone

Start from a player action the milestone must demonstrate. Find the delivery, dependency, or decision that could block it. Specify who decides and by when. Use a reversible trial when the cost is low. When cutting scope, check that the same player action is still possible in the smaller build. [Review bottlenecks](course-notes/e-team-management.md#177) · [Decision timing](course-notes/e-team-management.md#191) · [Scope cuts](course-notes/e-team-management.md#258)

## 9. The game should deliver the expectation set by its marketing

Tie each promise to something a player can repeat in the actual build. Ask target players to describe what they expect after seeing the trailer, then compare with what they did in the demo. Track understanding, successful launch, the first core action, and willingness to continue so you can fix the earliest break. [Communicating the game](course-notes/l-marketing.md#101) · [Demos](course-notes/l-marketing.md#122) · [Actual gameplay](course-notes/l-marketing.md#186)
