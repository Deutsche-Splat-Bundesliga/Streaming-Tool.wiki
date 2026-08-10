# Chapter 3 — Control Panel

The Control Panel is the primary interface for managing broadcast information.

## Opening the Control Panel

The default address is:

```text
http://localhost:4200/
```

## What the Control Panel Does

Use the Control Panel to manage broadcast information such as:

- Team information.
- Scores.
- Maps.
- Commentator names.
- General information.
- Start-screen information.
- End-screen information.

The overlays receive this information and display it in OBS.

> [!IMPORTANT]
> Use the Control Panel as the primary method of changing live broadcast information.

## Basic Workflow

```text
Operator changes information
          ↓
Control Panel
          ↓
Backend
          ↓
SignalR / live state
          ↓
OBS Browser Source
          ↓
Audience
```

## Updating Information

When information needs to change:

1. Open the Control Panel.
2. Locate the relevant control.
3. Enter the new information.
4. Verify the entry.
5. Apply/save the change as appropriate.
6. Check the OBS preview.

> [!WARNING]
> Verify scores, team names, maps, and other match-critical information before displaying them to the audience.

## Score Updates

Use the following procedure:

```text
Game ends
   ↓
Confirm winner
   ↓
Update score
   ↓
Check OBS
   ↓
Continue broadcast
```

Do not update the score based solely on an assumption or an unclear verbal call.

> [!CAUTION]
> An incorrect score can remain visible to the entire audience. Always confirm the game result before updating it.

## Commentator Information

Before the broadcast:

1. Confirm the commentator lineup.
2. Enter the correct names.
3. Check spelling.
4. Check capitalization.
5. Verify the overlay in OBS.

## General Information

Keep information displayed to viewers:

- Short.
- Clear.
- Accurate.
- Easy to read.

Proofread information before displaying it.

## If the Control Panel Stops Working

Check:

1. Is the frontend running?
2. Is the backend running?
3. Is `http://localhost:4200/` accessible?
4. Are the overlays also affected?
5. Can the Streaming Tool be restarted?

See [Troubleshooting](Manual_Troubleshooting.md) for more information.

> [!TIP]
> If the Control Panel is unavailable during a live broadcast, prioritize keeping gameplay and commentary on air. The overlay can be corrected later.

---

[← Previous Chapter](Manual_OBS-Setup.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Overlay-Guide.md)