# Chapter 13 - API

The Streaming Tool exposes a REST API so external programs - for example an Elgato Stream Deck,
a script, or another tournament tool - can read and change the broadcast data without using the
Control Panel. Every change made through the API is pushed to all overlays and Control Panels in
real time, exactly like a change made in the Control Panel itself.

> [!NOTE]
> Base URL: `http://localhost:7000`
> The API is served by the backend on the same machine that runs the Streaming Tool.

## What you can do with the API

- Read the current broadcast state, socials, and commentator-box timing.
- Overwrite the broadcast state (teams, maps, commentators, visibility, ...).
- Set the winner of a single map (the score is derived from map winners).
- Show or hide individual overlay elements.
- Manage authentication and API keys (from the Control Panel).

## Authentication

By default the API is **open**: any program on the machine can call it without a key. This is fine
for the normal case, where the tool only listens on `localhost` (this computer).

The tool can, however, be bound to a network address or exposed to the internet via port-forwarding.
In that case anyone who can reach it could change your broadcast. For those situations you can
**require an API key**.

> [!IMPORTANT]
> Enable authentication whenever the tool is reachable from outside this computer (LAN or the
> internet)!

How it works when authentication is enabled:

- External programs must send a valid key in the HTTP header `X-Api-Key`.
- The **Control Panel always keeps working**, it is recognised automatically and never needs a key.
- Requests without a valid key are rejected (`401 Unauthorized`).

You toggle this in the Control Panel: sidebar → **API-Einstellungen** → "API-Key erzwingen".

    Is the tool reachable from another device?
        │
        ├── No  (localhost only)      → authentication optional (default: off)
        │
        └── Yes (LAN / port-forward)  → turn ON "API-Key erzwingen" and issue keys

<img width="547" height="623" alt="grafik" src="https://github.com/user-attachments/assets/0a2ffb27-325e-4ca1-bf90-7833e14ffd60" />

## API Keys

API keys are created and managed in the Control Panel: sidebar → **API-Einstellungen** → "API-Keys".

Each key has:

- A **name** you choose (e.g. "Stream Deck").
- An **access level**:
    - **Read only** - may only read data (GET). Any change is rejected with `403 Forbidden`.
    - **Read & write** - may read and change data.
- A prefix `stt_` so keys are recognisable (e.g. `stt_3250c04c8028…`).

> [!IMPORTANT]
> The full key is shown **only once**, right after you create it. Copy it immediately and store it
> in a safe place - it cannot be displayed again! If you lose it, revoke it and create a new one.

To use a key, send it in the `X-Api-Key` header of every request. To revoke a key, click
"Widerrufen" next to it in the list; it stops working immediately.

> [!TIP]
> Give each integration its own key with the lowest access level it needs. A display-only tool
> should get a read-only key. This way you can revoke one integration without affecting the others.

## The API Log

The **API-Einstellungen** dialog shows a live log of the API requests in the current session:
time, method, path, response status, and who made the request (Control Panel, a key name, or
"Anonym"). Rejected requests are marked.

Use it to confirm that an integration (e.g. your Stream Deck) is actually reaching the tool and to
spot unexpected access.

> [!NOTE]
> The log is kept in memory only and is cleared when the backend restarts. It is not a permanent
> audit trail.

## Endpoints

### Reading and writing data

| Method | Path                          | Purpose                          |
| ------ | ----------------------------- | -------------------------------- |
| GET    | `/api/broadcast/state`        | Get the current broadcast state. |
| POST   | `/api/broadcast/state`        | Overwrite the broadcast state.   |
| GET    | `/api/socials/socials`        | Get the socials.                 |
| POST   | `/api/socials/socials`        | Overwrite the socials.           |

### Convenience endpoints (Stream Deck friendly)

These let a single button trigger one change, instead of reading, editing and re-sending the whole
state.

| Method | Path                                          | Purpose                                     |
| ------ | --------------------------------------------- | ------------------------------------------- |
| POST   | `/api/broadcast/maps/{mapId}/winner?winner=…` | Set a map's winner: `alpha`, `bravo`, `none`|
| POST   | `/api/broadcast/visibility/{element}/toggle`  | Show/hide an overlay element                |

- `{element}` is one of `map-screen`, `score-box`, `commentator-box`, `info-box`.
- `winner` is `alpha`, `bravo`, or `none` (also `null`/empty) to clear the result.
- Get the `mapId` values from `GET /api/broadcast/state` (each map has an `id`).

> [!NOTE]
> The team score is **derived from the map winners** — there is no endpoint to set the score
> directly. Setting a map's winner automatically recomputes both team scores, exactly like the
> Control Panel does.

### Management (Control Panel)

| Method   | Path                  | Purpose                                  |
| -------- | --------------------- | ---------------------------------------- |
| GET/POST | `/api/api-settings`   | Read/update the API authentication setting |
| GET/POST | `/api/api-keys`       | List / create API keys                   |
| DELETE   | `/api/api-keys/{id}`  | Revoke an API key                        |
| GET/DEL  | `/api/api-log`        | Read / clear the session log             |

While authentication is enforced, these management endpoints are reserved for the Control Panel.

## Examples

Get the current state (and find your map ids):

    curl http://localhost:7000/api/broadcast/state

Mark a map as won by Alpha (the score updates automatically):

    curl -X POST "http://localhost:7000/api/broadcast/maps/<mapId>/winner?winner=alpha"

Clear a map's result:

    curl -X POST "http://localhost:7000/api/broadcast/maps/<mapId>/winner?winner=none"

Hide the score box:

    curl -X POST "http://localhost:7000/api/broadcast/visibility/score-box/toggle"

The same call when authentication is enabled — add your key:

    curl -X POST "http://localhost:7000/api/broadcast/maps/<mapId>/winner?winner=alpha" \
         -H "X-Api-Key: stt_3250c04c8028..."

## Stream Deck

To bind an action to a Stream Deck button, use a plugin that can send an HTTP request (for example a
"Web Requests" / "API Ninja" style plugin) and configure:

- Method: `POST`
- URL: the endpoint, e.g. `http://localhost:7000/api/broadcast/visibility/score-box/toggle`
- Header (only if authentication is enabled): `X-Api-Key: stt_…`

> [!TIP]
> Set up one button per map result (Alpha / Bravo / clear) and one per overlay you toggle often.
> During a live match a single press is faster and less error-prone than editing the Control Panel.

## Security recommendations

> [!IMPORTANT]
> - Keep the tool on `localhost` unless you truly need remote access.
> - If you expose it, turn on "API-Key erzwingen" **before** making it reachable.
> - Use read-only keys for anything that only needs to display data.
> - Treat keys like passwords: never commit them, revoke unused ones.
