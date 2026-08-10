# DSB Streaming Tool — Streamer Manual

Welcome to the **DSB Streaming Tool Streamer Manual**.

This manual is for streamers, OBS operators, broadcast operators, and production staff using the DSB Streaming Tool for live Splatoon broadcasts.

> [!IMPORTANT]
> The Control Panel controls broadcast information. OBS controls what the audience ultimately sees.

## Chapters

1. [Getting Started](Manual_Getting-Started.md)
2. [OBS Setup](Manual_OBS-Setup.md)
3. [Control Panel](Manual_Control-Panel.md)
4. [Overlay Guide](Manual_Overlay-Guide.md)
5. [Broadcast Workflow](Manual_Broadcast-Workflow.md)
6. [Match Operations](Manual_Match-Operations.md)
7. [Audio and Video](Manual_Audio-and-Video.md)
8. [Troubleshooting](Manual_Troubleshooting.md)
9. [Emergency Procedures](Manual_Emergency-Procedures.md)
10. [Production Roles](Manual_Production-Roles.md)
11. [Quick Reference](Manual_Quick-Reference.md)
12. [Technical Reference](Manual_Technical-Reference.md)

## The Basic Workflow

```text
DSB Streaming Tool
        │
        ├── Control Panel
        │       │
        │       └── Operator enters match information
        │
        └── Overlay System
                │
                └── OBS Browser Sources
                        │
                        └── Livestream
```

## Before Every Broadcast

Make sure:

- The Streaming Tool is running.
- The Control Panel is accessible.
- OBS is running.
- The capture device is working.
- Game audio is working.
- Commentary audio is working.
- All required overlays are working.
- The correct OBS scene collection is loaded.
- The stream output is configured correctly.

> [!WARNING]
> Never assume that an overlay or score is correct just because the application is running. Verify the information in OBS before putting it on air.

## Quick Reference

### Control Panel

```text
http://localhost:4200/
```

### Overlays

```text
http://localhost:4200/overlay/score-box
http://localhost:4200/overlay/map-screen
http://localhost:4200/overlay/commentator-box
http://localhost:4200/overlay/info-box
http://localhost:4200/overlay/start-screen
http://localhost:4200/overlay/end-screen
```

## Golden Rules

1. Verify information before displaying it.
2. Use the Control Panel to change broadcast information.
3. Do not unnecessarily edit OBS Browser Sources during a match.
4. OBS is the final authority for what the audience sees.
5. Hide broken overlays rather than leaving them over gameplay.
6. Monitor audio throughout the broadcast.
7. Keep the backend running while the overlays are in use.

> [!TIP]
> Keep `Manual_Quick-Reference.md` open on a second monitor or production laptop during a live broadcast.

---

[🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Getting-Started.md)