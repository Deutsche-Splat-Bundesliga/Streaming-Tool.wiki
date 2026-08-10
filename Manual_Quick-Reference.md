# Chapter 11 — Quick Reference

This page is intended to be kept open during a live broadcast.

> [!IMPORTANT]
> If you only have time to check one page during a broadcast, use this chapter.

## Control Panel

```text
http://localhost:4200/
```

## Overlay URLs

### Score Box

```text
http://localhost:4200/overlay/score-box
```

### Map Screen

```text
http://localhost:4200/overlay/map-screen
```

### Commentator Box

```text
http://localhost:4200/overlay/commentator-box
```

### Info Box

```text
http://localhost:4200/overlay/info-box
```

### Start Screen

```text
http://localhost:4200/overlay/start-screen
```

### End Screen

```text
http://localhost:4200/overlay/end-screen
```

# Start Broadcast

```text
[ ] Start Streaming Tool
[ ] Open Control Panel
[ ] Start OBS
[ ] Load DSB scene collection
[ ] Check capture
[ ] Check game audio
[ ] Check commentary
[ ] Check microphone
[ ] Check overlays
[ ] Switch to Starting
[ ] Start stream
[ ] Confirm stream is live
```

> [!WARNING]
> Do not start the public stream until the critical video, audio, and overlay checks have passed.

# Before Each Game

```text
[ ] Teams correct
[ ] Score correct
[ ] Map correct
[ ] Commentators correct
[ ] Capture working
[ ] Game audio working
[ ] Commentary working
[ ] Correct OBS scene
```

# After Each Game

```text
[ ] Confirm winner
[ ] Update score
[ ] Verify score in OBS
[ ] Update map if required
[ ] Prepare next game
```

> [!CAUTION]
> Always confirm the winner before updating the score.

# End Broadcast

```text
[ ] Confirm final result
[ ] Update final score
[ ] Switch to Ending
[ ] Allow commentators to finish
[ ] Stop stream
[ ] Stop OBS if appropriate
[ ] Stop Streaming Tool
```

# Emergency

```text
Overlay broken?
→ Hide it.

Game feed broken?
→ Switch to a safe scene.

Commentary broken?
→ Use safe audio.

Streaming Tool broken?
→ Keep OBS running and restart the tool.

Wrong score?
→ Confirm result, correct Control Panel, verify OBS.
```

> [!IMPORTANT]
> During an emergency, keep the broadcast stable first. Troubleshoot the underlying problem after the audience has a usable picture and sound.

# Golden Rules

1. Verify before displaying.
2. Use the Control Panel for broadcast data.
3. Do not unnecessarily edit Browser Sources.
4. OBS is the final authority.
5. Hide broken overlays.
6. Monitor audio.
7. Keep the backend running.

---

[← Previous Chapter](Manual_Production-Roles.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Technical-Reference.md)