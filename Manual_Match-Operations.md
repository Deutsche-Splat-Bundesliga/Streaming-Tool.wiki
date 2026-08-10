# Chapter 6 — Match Operations

This chapter covers operating the stream during a match or tournament series.

## Before a Series

Confirm:

- Team names.
- Match/series information.
- Commentators.
- Starting score.
- First map.
- Capture feed.
- Audio.
- Stream status.

> [!IMPORTANT]
> Match information should be confirmed before the series begins. Do not rely on assumptions from previous matches or broadcasts.

## Before Each Game

Use this checklist:

```text
[ ] Correct teams
[ ] Correct score
[ ] Correct map
[ ] Correct commentator information
[ ] Game capture working
[ ] Game audio working
[ ] Commentary working
[ ] Appropriate OBS scene selected
```

## During the Game

The OBS operator should primarily monitor:

- Gameplay.
- Audio.
- Stream health.
- Overlay positioning.
- Unexpected source failures.

The Control Panel operator should primarily monitor:

- Score.
- Map.
- Team information.
- Commentator information.
- Match information.

## After a Game

Do not immediately assume the result.

Use:

```text
Game ends
   ↓
Confirm result
   ↓
Update score
   ↓
Verify score in OBS
   ↓
Prepare next game
```

> [!CAUTION]
> The result should be explicitly confirmed before the score is changed.

## Between Games

Between games is the ideal time to:

- Update the score.
- Update the map.
- Display information.
- Show a countdown.
- Allow commentators to discuss the previous game.
- Check the capture feed.
- Check audio.

## Correcting an Error

If incorrect information is displayed:

1. Correct it in the Control Panel.
2. Verify the correction in OBS.
3. Continue the broadcast.

Do not repeatedly reload or recreate Browser Sources unless necessary.

## Match Discipline

Always prioritize accuracy.

A wrong score can remain visible to thousands of viewers, so verify results before updating the broadcast.

> [!WARNING]
> If there is disagreement about a game result, do not update the public score until the result has been resolved.

## Recommended Division of Responsibilities

If multiple operators are available:

```text
OBS Operator
    ├── Scenes
    ├── Transitions
    ├── Audio
    ├── Capture
    └── Stream

Control Panel Operator
    ├── Scores
    ├── Maps
    ├── Teams
    ├── Commentators
    └── Information
```

---

[← Previous Chapter](Manual_Broadcast-Workflow.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Audio-and-Video.md)