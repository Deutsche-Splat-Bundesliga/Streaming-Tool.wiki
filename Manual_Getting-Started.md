# Chapter 1 — Getting Started

This chapter covers starting the DSB Streaming Tool and preparing it for a broadcast.

## Requirements

Before starting, make sure you have:

- OBS Studio installed.
- The DSB Streaming Tool installed.
- Node.js and the required .NET SDK available.
- A working capture device.
- A working microphone.
- Commentary/Discord audio configured if required.
- A configured streaming destination.
- A stable internet connection.

> [!NOTE]
> Streamer requirements may differ from developer requirements. Normal stream operation should not require modifying the source code.

## Starting the Tool

### Windows

From the repository directory, run:

```text
start.exe
```

or:

```text
start.bat
```

### Linux / macOS

Run:

```bash
./start.sh
```

The launcher is intended to check for required dependencies and start the required components.

> [!WARNING]
> Do not close the Streaming Tool while OBS Browser Sources are actively being used. The overlays depend on the application being available.

## Control Panel

Once the application is running, open:

```text
http://localhost:4200/
```

This is the main Control Panel.

Keep the application running for the entire broadcast.

## Startup Order

The recommended startup order is:

1. Start the DSB Streaming Tool.
2. Open the Control Panel.
3. Start OBS.
4. Load the DSB scene collection.
5. Check the capture device.
6. Check game audio.
7. Check microphone and commentary audio.
8. Check the overlays.
9. Perform a test update through the Control Panel.
10. Confirm the change appears in OBS.

> [!TIP]
> Perform a test update before going live. It is much easier to discover a broken connection before the stream starts than during a live match.

## Pre-Stream Checklist

- [ ] Streaming Tool running
- [ ] Control Panel accessible
- [ ] Backend running
- [ ] OBS running
- [ ] Correct scene collection loaded
- [ ] Capture device working
- [ ] Game video visible
- [ ] Game audio working
- [ ] Microphone working
- [ ] Commentary audio working
- [ ] Score Box working
- [ ] Map Screen working
- [ ] Commentator Box working
- [ ] Info Box working
- [ ] Start Screen working
- [ ] End Screen working
- [ ] No missing media sources
- [ ] Streaming destination correct
- [ ] Internet connection checked

---

[← Previous Chapter](Manual_Home.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_OBS-Setup.md)