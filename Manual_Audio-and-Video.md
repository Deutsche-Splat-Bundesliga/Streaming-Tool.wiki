# Chapter 7 — Audio and Video

A successful broadcast requires both a stable video feed and a clean audio mix.

> [!IMPORTANT]
> Gameplay and commentary are the highest-priority production feeds. An overlay can be removed temporarily if it interferes with the broadcast.

## Video Checklist

Before going live:

- [ ] Game video visible
- [ ] Capture device selected
- [ ] Correct resolution
- [ ] No black screen
- [ ] No unexpected cropping
- [ ] Overlays positioned correctly
- [ ] No missing graphics

## Audio Checklist

Before going live:

- [ ] Game audio audible
- [ ] Game audio not clipping
- [ ] Commentary audible
- [ ] Microphones working
- [ ] Microphones not clipping
- [ ] Background music at an appropriate level
- [ ] Discord audio routed correctly
- [ ] No unintended desktop audio

## Monitor the Actual Broadcast

Whenever possible, monitor the actual stream output rather than relying only on local monitoring.

Something that sounds correct locally may still be incorrectly routed in the final broadcast.

> [!WARNING]
> Do not assume that an OBS audio meter means the audience can hear the source correctly. Verify the actual broadcast mix when possible.

## Capture Card

The supplied OBS configuration references an Elgato HD60 X.

Your production computer may use a different device.

If the game feed is missing:

1. Check HDMI connections.
2. Check that the console is powered on.
3. Check that the capture device is connected.
4. Open the OBS capture source.
5. Verify the correct device is selected.
6. Disable/re-enable the source.
7. Re-select the device.
8. Restart OBS if necessary.

> [!NOTE]
> Capture hardware may differ between production machines. Always verify that the OBS source points to the device actually connected to the computer.

## Black Capture Feed

If the capture source is black:

```text
Check physical connections
        ↓
Check capture device
        ↓
Check OBS source
        ↓
Check console output
        ↓
Restart capture/OBS if necessary
```

## Audio Problems

If commentary is missing:

1. Check the microphone/device.
2. Check OBS audio meters.
3. Check the source routing.
4. Check Discord if applicable.
5. Confirm the correct scene/source is active.

If game audio is missing:

1. Check the capture source.
2. Check the OBS audio mixer.
3. Check the console output.
4. Check the capture device audio configuration.

## Production Priority

If forced to choose between a perfect overlay and working gameplay/audio:

> [!IMPORTANT]
> **Prioritize gameplay, commentary, and a stable broadcast.**

A clean broadcast without an overlay is better than a broken overlay covering the game.

---

[← Previous Chapter](Manual_Match-Operations.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Troubleshooting.md)