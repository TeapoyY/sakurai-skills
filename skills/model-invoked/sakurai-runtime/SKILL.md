---
name: sakurai-runtime
description: Investigate frame rate, frame times, input latency, tuning tools, or reproduction conditions in a game. Use for stutter, delayed feedback, or gameplay that is difficult to debug or verify reliably.
---

# Verify Runtime Behavior and Debugging Conditions

Fix the device, graphics settings, input method, version, and scene. Record a path that reliably reproduces the issue. For stutter, inspect consecutive frame times and spikes. Compare the same action under light and busy conditions. For slow feedback, mark device input, input receipt in the game, rule resolution, and the first perceptible response. Find where the time goes, including display or audio output when relevant. Engine logs cover the intervals they instrument. To measure end-to-end latency, time a real device input through the first visible or audible response.

When reproducing an issue or tuning a value takes too long, time the steps from preparing the scene through changing the value, applying it, and observing the result. Improve the slowest step that repeats. When implementation is in scope, extend existing debug entry points with editable parameters, state displays, or scene jumps as needed. Record units, defaults, and when values take effect. Replay the same input with the change and after restoring the value. If a change appears to have no effect, trace config loading, the value the rule reads, and the on-screen outcome.

If a debug shortcut jumps straight to the target state, compare how that state and the state reached through normal play resolve the same input. When the issue depends on repeated input, re-entry, or scene changes, keep the full normal path in the test. After adding a debug command, verify build availability and permissions against the project's conventions.

Deliver the version, reproduction path, start and end points for each measurement, before-and-after results, and remaining test conditions. Report the frame-rate target and actual result, with the device and scene they apply to.

Course sources include [005 · Frame Rates](https://www.youtube.com/watch?v=Rjdmi7628GM), [008 · Down with Lag!](https://www.youtube.com/watch?v=gjoKKyskco4), [046 · Making Your Game Easy to Tune](https://www.youtube.com/watch?v=nGaajB8m5Q0), and [195 · Debug Mode](https://www.youtube.com/watch?v=AdBcCQtuATc).
