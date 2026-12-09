---
name: sakurai-game-feel
description: Tune controls, movement, jumps, attack animation, hit stop, and audiovisual feedback. Use on a specific action in a playable build or frame-by-frame recording.
---

# Tune Actions and Feedback

Pick a repeatable action. State the decision the player is trying to make and the problem they encounter. Mark input acknowledgment, the phases of the action, the first valid hit or other outcome, audiovisual feedback, and return of control. If presentation and resolution diverge, go frame by frame to find where the outcome falls outside the timing or space the player would expect. Use `$sakurai-runtime` to isolate the input path if you suspect systemic latency.

Change one variable at a time. Choose it based on the observed mistake.

- If a jump consistently fails to clear a hazard before it arrives, test takeoff speed first. If the player can see the landing spot but cannot adjust in time, test air control or descent duration. If the jump tests route planning, limit air control so the initial choice still has consequences. Fix the obstacle and input sequence, then compare takeoff timing, apex, landing position, and whether the player clears the hazard.
- If the moment of impact is hard to read, use a short hit stop to create a contrast in movement before and after contact. If the target or direction is unclear, try a hit pose or local shake on the struck character. Let the shake decay after contact and keep grounded feet aligned with the floor. If light and heavy hits feel alike, make them perceptibly distinct, then see whether rapid attacks or simultaneous hits obscure the next cue. Keep visual offsets in the presentation layer and preserve hitbox and hurtbox behavior. If hit stop affects the gameplay rules by design, specify what it changes about hit detection, cancels, or input buffering, then retest those rules.

Save a baseline recording. Fix the input, target, and camera. Compare at normal speed to check whether players can read the action, then check resolution and recovery frame by frame. For hit feedback, compare light hits, heavy hits, and misses. Where relevant, also test rapid combos, simultaneous hits, and near and distant camera views. For presentation-only changes, confirm that damage, hitbox positions, active windows, and the timing of the next valid input match the baseline.

Deliver the action, current timeline, variable changed, comparison method, and acceptance result. Cite timestamps for existing footage. If no playable build is available, state the effect as a hypothesis to test.

Course sources include [037 · Jump Physics](https://www.youtube.com/watch?v=noKsDZ-UPq8&t=91s), [047 · Eight Hit Stop Techniques](https://www.youtube.com/watch?v=tycbMSjDDLg), [036 · Breaking Down Attack Animations](https://www.youtube.com/watch?v=LewXWM7HDd8), and [225 · Always Keep Attack Collision in Mind](https://www.youtube.com/watch?v=rwwF_4blK-o).
