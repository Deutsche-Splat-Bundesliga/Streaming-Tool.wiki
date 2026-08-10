# Chapter 2 — OBS Setup

The DSB Streaming Tool is designed to work with OBS Studio using browser-based overlays.

## Supplied Scene Collection

The repository contains:

```text
OBS/DSB.json
```

The supplied scene collection contains scenes including:

- `Starting`
- `Mapscreen`
- `Match`
- `Info Box`
- `Ending`

The configuration is designed around a 1920×1080 production canvas.

> [!IMPORTANT]
> The supplied OBS configuration contains machine-specific references and should be checked before use on another computer.

## Machine-Specific Configuration

The supplied OBS configuration may contain:

- Capture devices.
- Discord windows.
- Local graphics files.
- Stinger transition files.
- Absolute filesystem paths.

Do **not** assume that importing `DSB.json` will make every source work on your computer.

After importing the scene collection:

1. Check the capture source.
2. Select your own capture device.
3. Check all image and media sources.
4. Check Discord/commentary sources.
5. Check the stinger transition.
6. Resolve any missing-file warnings.
7. Preview every major scene.

> [!WARNING]
> Never go live immediately after importing the scene collection. Resolve missing sources and machine-specific paths first.

## Browser Sources

The DSB overlays are displayed in OBS using Browser Sources.

If an overlay is missing:

1. Open OBS.
2. Select the appropriate scene.
3. Click `+` under **Sources**.
4. Select **Browser**.
5. Give the source a descriptive name.
6. Enter the overlay URL.
7. Set the resolution.
8. Confirm the source.
9. Position the source.
10. Lock it once correctly positioned.

## Browser Source Resolution

For a standard 1080p broadcast:

```text
Width: 1920
Height: 1080
```

The Browser Source resolution should normally match the OBS canvas.

> [!TIP]
> Lock correctly positioned Browser Sources once they have been configured. This prevents accidental movement during production.

## Do Not Edit Browser Sources During Normal Operation

The Browser Source URL normally stays unchanged.

For example:

```text
http://localhost:4200/overlay/score-box
```

If the score changes, change the score through the Control Panel.

Do not replace the Browser Source.

> [!IMPORTANT]
> Broadcast data should normally be changed through the Control Panel, not by rebuilding or replacing OBS Browser Sources.

## OBS Verification

Before going live, verify:

- [ ] Correct scene collection
- [ ] Correct capture device
- [ ] Correct video resolution
- [ ] Game video visible
- [ ] Game audio audible
- [ ] Commentary audio audible
- [ ] Browser Sources loading
- [ ] No missing files
- [ ] Transitions working
- [ ] Stream output configured

---

[← Previous Chapter](Manual_Getting-Started.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Control-Panel.md)