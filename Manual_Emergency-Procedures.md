# Chapter 9 — Emergency Procedures

When something fails during a live broadcast, prioritize broadcast stability.

## Golden Rule

> [!IMPORTANT]
> **A clean broadcast with fewer overlays is better than a broken broadcast with every overlay enabled.**

## Overlay Failure

If an overlay breaks:

1. Hide the broken overlay.
2. Keep gameplay visible.
3. Continue the broadcast.
4. Diagnose the overlay when practical.
5. Restore it only after testing.

> [!WARNING]
> Do not leave a broken browser source covering gameplay.

## Audio Failure

If commentary fails:

1. Switch to a safe audio configuration.
2. Keep game audio if available.
3. Inform the production team.
4. Diagnose the commentary source.
5. Restore commentary when stable.

## Video Failure

If the game feed fails:

1. Switch to a safe scene.
2. Use an appropriate information or intermission screen.
3. Check the capture device.
4. Check the HDMI connections.
5. Check the OBS capture source.
6. Restore gameplay only after confirming the feed is stable.

> [!IMPORTANT]
> Do not return to the gameplay scene until the game feed has been confirmed as stable.

## Streaming Tool Failure

If the Streaming Tool crashes:

1. Keep OBS running if possible.
2. Avoid unnecessary scene changes.
3. Restart the Streaming Tool.
4. Open the Control Panel.
5. Check the overlays.
6. Refresh affected Browser Sources.
7. Re-enter or verify any information that may have been lost.

> [!TIP]
> If OBS is still broadcasting correctly, treat OBS as the priority and repair the Streaming Tool separately.

## Wrong Score

If an incorrect score is displayed:

1. Confirm the actual result.
2. Correct the score in the Control Panel.
3. Verify the correction in OBS.
4. Continue the broadcast.

> [!CAUTION]
> Never "correct" a disputed result based on a guess. Confirm the official result first.

## Wrong Map

If the wrong map is displayed:

1. Correct it through the Control Panel.
2. Verify the overlay.
3. Continue the broadcast.

## Emergency Scene

Maintain a safe OBS scene that can be used when a live source fails.

A safe scene should ideally contain:

- Appropriate background.
- Basic broadcast branding.
- No broken sources.
- Working audio.
- Information that remains valid during an interruption.

## One-Minute Emergency Checklist

```text
1. Keep the broadcast stable.
2. Switch to a safe scene if necessary.
3. Do not make multiple changes at once.
4. Check OBS preview/program.
5. Check the Control Panel.
6. Check the backend.
7. Refresh the affected Browser Source.
8. Restore the overlay only after verifying it.
9. Continue without the overlay if necessary.
10. Fix the underlying problem after the broadcast.
```

> [!WARNING]
> During an emergency, avoid making unrelated configuration changes. Restore the broadcast first; investigate the root cause afterward.

---

[← Previous Chapter](Manual_Troubleshooting.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Production-Roles.md)