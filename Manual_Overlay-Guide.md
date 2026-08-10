# Chapter 4 — Overlay Guide

The DSB Streaming Tool provides browser-based overlays for OBS.

> [!NOTE]
> The URLs below assume the default frontend address of `http://localhost:4200/`.

## Overlay URLs

| Overlay | URL | Purpose |
|---|---|---|
| Score Box | `/overlay/score-box` | Team scores |
| Map Screen | `/overlay/map-screen` | Map and match information |
| Commentator Box | `/overlay/commentator-box` | Commentator names |
| Info Box | `/overlay/info-box` | General information |
| Start Screen | `/overlay/start-screen` | Teams and countdown |
| End Screen | `/overlay/end-screen` | End-of-broadcast information |

Full URLs:

```text
http://localhost:4200/overlay/score-box
http://localhost:4200/overlay/map-screen
http://localhost:4200/overlay/commentator-box
http://localhost:4200/overlay/info-box
http://localhost:4200/overlay/start-screen
http://localhost:4200/overlay/end-screen
```

## Score Box

Use the Score Box to display the current team scores.

The score should be updated through the Control Panel.

Recommended procedure:

```text
Game ends
   ↓
Confirm result
   ↓
Update score
   ↓
Check OBS
```

> [!WARNING]
> Never change a live score until the game result has been confirmed.

## Map Screen

Use the Map Screen for:

- Map introductions.
- Map selection.
- Counterpick information.
- Between-game presentation.
- Next-game preparation.

Update the information through the Control Panel before displaying it.

## Commentator Box

Use the Commentator Box to display commentator names.

Verify:

- Names are correct.
- Spelling is correct.
- Capitalization is correct.
- The correct commentators are displayed.

## Info Box

Use the Info Box for short pieces of general broadcast information.

Examples include:

- Match information.
- Announcements.
- Between-game information.
- Production information.

Avoid displaying unnecessarily long text.

> [!TIP]
> Keep Info Box text short enough to be read quickly while viewers are watching gameplay.

## Start Screen

The Start Screen is intended for the period before a match begins.

It can be used while:

- Waiting for players.
- Introducing teams.
- Introducing the match.
- Waiting for the lobby.
- Preparing commentators.
- Preparing the capture feed.

## End Screen

The End Screen is intended for the end of the broadcast.

Use it after:

1. The final result has been confirmed.
2. The final score has been updated.
3. Commentators have finished.
4. The production is ready to conclude.

## Testing an Overlay

If an overlay is not working:

1. Open its URL in a normal browser.
2. Check whether the page loads.
3. Check the Control Panel.
4. Check that the backend is running.
5. Refresh the OBS Browser Source.

Example:

```text
http://localhost:4200/overlay/score-box
```

> [!IMPORTANT]
> If an overlay works in a normal browser but not in OBS, investigate the OBS Browser Source configuration before changing the application itself.

---

[← Previous Chapter](Manual_Control-Panel.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Broadcast-Workflow.md)