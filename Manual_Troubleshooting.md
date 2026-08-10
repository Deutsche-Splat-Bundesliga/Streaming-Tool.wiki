# Chapter 8 — Troubleshooting

Use this chapter when something does not work as expected.

> [!TIP]
> When troubleshooting during a live broadcast, change one thing at a time and verify the result before making another change.

## Overlay Is Blank

### Step 1 — Check the Control Panel

Open:

```text
http://localhost:4200/
```

If the Control Panel does not load, the frontend may not be running correctly.

### Step 2 — Check the Backend

The overlays depend on the backend for API communication and real-time updates.

Make sure the backend is running.

### Step 3 — Check the Browser Source

In OBS:

1. Right-click the Browser Source.
2. Select **Properties**.
3. Check the URL.
4. Check the width and height.
5. Refresh the Browser Source.

### Step 4 — Test the Overlay Directly

Open the overlay in a normal browser.

For example:

```text
http://localhost:4200/overlay/score-box
```

If the page does not work there, the problem is likely with the Streaming Tool rather than OBS.

> [!IMPORTANT]
> Testing the overlay directly in a browser helps determine whether the problem is with the application or with OBS.

## Overlay Shows Old Information

If the overlay is visible but does not update:

1. Check the Control Panel.
2. Check that the backend is running.
3. Confirm the information in the Control Panel.
4. Refresh the Browser Source.
5. Restart the Streaming Tool if necessary.

## Control Panel Does Not Load

Check:

```text
http://localhost:4200/
```

Then verify:

- Frontend is running.
- Backend is running.
- No application process has stopped.
- The launcher completed successfully.

Restart the Streaming Tool if necessary.

> [!WARNING]
> Avoid restarting working production components unnecessarily during a live broadcast. If OBS is still functioning, keep it running while repairing the Streaming Tool.

## Windows Launcher Problems

If the Windows launcher fails, check the PowerShell execution policy:

```powershell
Get-ExecutionPolicy
```

If necessary:

```powershell
Set-ExecutionPolicy -Policy RemoteSigned
```

> [!WARNING]
> Only change system security settings if you understand the implications and have permission to do so.

## Capture Card Not Working

Check:

- HDMI cables.
- Console power.
- Capture device connection.
- OBS source device.
- Capture device software/driver.
- Console video output.

Try disabling and re-enabling the OBS source.

## Browser Source Missing

If an overlay has disappeared:

1. Check that the source is enabled.
2. Check the source URL.
3. Check the source dimensions.
4. Refresh the source.
5. Check the overlay directly in a browser.

## Missing Graphics

If OBS reports missing files:

1. Open the affected source.
2. Check the file path.
3. Replace the path with the correct production-machine path.
4. Confirm the file exists.
5. Preview the scene.

The supplied OBS configuration contains machine-specific filesystem paths.

## Streaming Tool Stops During a Broadcast

If the existing OBS broadcast is still usable:

1. Keep OBS running.
2. Restart the Streaming Tool.
3. Re-open the Control Panel.
4. Check the affected overlays.
5. Refresh Browser Sources if necessary.
6. Verify the displayed information.

> [!CAUTION]
> Do not restart OBS during a live broadcast unless OBS itself is the source of the problem.

## General Troubleshooting Order

When something fails, troubleshoot from the bottom up:

```text
Is OBS working?
      ↓
Is the Browser Source working?
      ↓
Is the overlay page working?
      ↓
Is the Control Panel working?
      ↓
Is the backend working?
      ↓
Is the Streaming Tool running?
```

---

[← Previous Chapter](Manual_Audio-and-Video.md) | [🏠 Start](Manual_Home.md) | [Next Chapter →](Manual_Emergency-Procedures.md)