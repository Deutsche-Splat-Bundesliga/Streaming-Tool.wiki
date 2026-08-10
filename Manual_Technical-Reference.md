# Chapter 12 — Technical Reference

This page contains technical information that is useful to advanced operators and production staff.

> [!NOTE]
> This chapter is primarily intended for advanced operators and technical staff. Normal stream operation should not require modifying these components.

## Architecture

The DSB Streaming Tool consists primarily of:

- Angular frontend.
- ASP.NET Core 9 backend.
- SignalR real-time communication.
- SQLite storage.
- OBS Browser Sources.

## Data Flow

```text
Control Panel
     │
     ▼
Frontend
     │
     ▼
Backend API
     │
     ├──────────────► SQLite
     │
     ▼
SignalR
     │
     ▼
Overlay
     │
     ▼
OBS Browser Source
     │
     ▼
Livestream
```

## Frontend

The frontend provides:

- Control Panel.
- Overlay pages.
- Broadcast-state management.
- Real-time communication with the backend.

The documented development environment uses Node.js 18+ and npm 9+.

## Backend

The backend is built with ASP.NET Core 9.

It provides:

- API functionality.
- Broadcast state.
- Persistence.
- SignalR communication.

## Database

The project uses SQLite for backend storage.

Streamers should not normally need to interact directly with the database.

> [!WARNING]
> Do not modify the production database unless you understand the application's data model and have a suitable backup.

## SignalR

SignalR is used to synchronize broadcast state with connected overlays.

This means an overlay can update without the operator manually reloading or recreating the OBS Browser Source.

## OBS Integration

The overlays are exposed as web pages and loaded into OBS using Browser Sources.

Default frontend address:

```text
http://localhost:4200/
```

## Overlay Routes

```text
/overlay/score-box
/overlay/map-screen
/overlay/commentator-box
/overlay/info-box
/overlay/start-screen
/overlay/end-screen
```

## OBS Configuration

The supplied scene collection is:

```text
OBS/DSB.json
```

The configuration is intended for a 1920×1080 broadcast.

## Machine-Specific Configuration

The supplied OBS configuration may contain:

- Absolute file paths.
- Specific capture devices.
- Specific application/window sources.
- Local transition files.

These must be adjusted for each production machine.

> [!IMPORTANT]
> Do not distribute or blindly reuse machine-specific OBS paths between production computers. Verify each source after importing the scene collection.

## Production Advice

Streamers normally do not need to interact with:

- Source code.
- Database files.
- API configuration.
- SignalR configuration.
- Frontend build configuration.

These are primarily developer/production-engineering concerns.

> [!NOTE]
> If a streamer encounters a problem requiring changes to these components, escalate it to the technical/development team unless they are specifically responsible for maintaining the application.

## Repository Documentation

Additional technical information can be found in:

```text
docs/
Frontend/
Backend/
OBS/
```

See the repository's current documentation for developer-specific setup and implementation details.

---

[← Previous Chapter](Manual_Quick-Reference.md) | [🏠 Start](Manual_Home.md)