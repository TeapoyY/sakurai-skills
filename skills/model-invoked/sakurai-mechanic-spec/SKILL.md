---
name: sakurai-mechanic-spec
description: Specify implementable, testable rules for a chosen game mechanic. Use for states, triggers, timing windows, cancellation, competing events, and edge cases, or to fill gaps in an existing mechanic.
---

# Specify a Game Mechanic

Walk through a representative player scenario. Define when the mechanic is available, what the player can expect, and how they can tell what happened. If it already exists, check the current rules, configuration, or playable build. Record what the user wants to change and what other gameplay depends on the current behavior.

1. Describe the normal case using the current state, trigger, conditions for acceptance, next state, and perceptible outcome. For timed mechanics, put input acknowledgment, startup, active window, return of control, and cancel window on one timeline. Specify what owns the state, which clock runs the rule, when timing starts, and whether boundary frames count. Set startup time according to the decision the player has to make. Specify how the initiator gets immediate confirmation and how opponents can read the move when either matters.
2. Start with conflicts that cost resources or change the outcome. When two events enter the same resolution step, specify whether to combine state changes before evaluating the result or apply them in priority order. Say which events take effect, wait, or get dropped, and whether they spend resources. For repeated inputs or action changes, define the lifetimes of the command, action, and cooldown separately. On interruption, scene changes, or restart, specify which pending events expire. For example, switching from dodge to standby changes the action. The cooldown rule determines whether the timer continues.
3. Keep the outcome consistent with what players see and hear in time and space. Before widening hit tolerance, check whether the near miss looks like it should connect. For each parameter, record the rule phase, config key, unit, default, and other values it depends on. Expose controls for values that will be tuned repeatedly.
4. For each acceptance case, record the starting state, trigger order, resolved outcome, and visible result. For time windows, check before, at, and after the boundary. When changing conflict rules, reverse the order of arrival and check simultaneous events. For state that crosses round boundaries, trigger the mechanic again after restart and check whether old events can affect the new round. Choose cases according to risk.

Deliver the rules, conflict priorities, key parameters, and acceptance cases. Label provisional values and confirmed rules. When implementation is in scope, integrate the rules into the normal player path and run the acceptance cases.

Course sources include [036 · Breaking Down Attack Animations](https://www.youtube.com/watch?v=LewXWM7HDd8&t=14s), [068 · Put Parameters in Brackets](https://www.youtube.com/watch?v=v6ozfbqNa54&t=154s), [102 · Behavior at Ledges](https://www.youtube.com/watch?v=rcuihq0j7VM&t=36s), and [225 · Always Keep Attack Collision in Mind](https://www.youtube.com/watch?v=rwwF_4blK-o&t=63s).
