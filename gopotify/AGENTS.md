# gopotify — Godot 3 Spotify Web API plugin

## Stack

- **Godot 3.x** GDScript editor plugin. Uses `EditorPlugin`, `tool`, `File` (not `FileAccess`), `PoolStringArray`/`PoolByteArray`, `TCP_Server`, `yield` (not `await`). Not compatible with Godot 4.x.
- No package manager, no build tooling, no tests, no CI — a drop-in `addons/` folder.

## Entry points

| File | Role |
|---|---|
| `plugin.cfg` | Plugin manifest; `script="plugin.gd"` |
| `plugin.gd` | Registers custom node `Gopotify` (extends `HTTPRequest`) via `add_custom_type` |
| `client.gd` | Main node class (`GopotifyClient`). All Spotify API calls go through `_spotify_request()` which handles OAuth re-auth with recursive retries. Methods use `yield` (Godot 3 coroutines). |
| `auth_server.gd` | Local `TCP_Server` on port 8889 to catch OAuth callback at `/callback`. |
| `credentials.gd` | Stores `access_token`, `refresh_token`, `expires_in`, `issued_at`. Persisted to `user://gopotify_credentials.json`. `is_expired()` checks `OS.get_unix_time() > issued_at + expires_in`. |
| `data-models/` | Partial model stubs — `track.gd` and `album.gd` are skeletons. `player.gd` wraps `is_playing: bool`. |

## Setup (for users)

1. Create Spotify app at https://developer.spotify.com/dashboard/applications
2. Add `http://localhost:{port}/callback` to Redirect URIs (default port `8889`, set via `port` export var on the `Gopotify` node)
3. Paste `client_id` and `client_secret` in the node's inspector
4. Call `request_user_authorization()` to trigger the OAuth flow (opens browser)

## API

`play()`, `pause()`, `next()`, `previous()` — all `yield` to `completed` and return `GopotifyResponse` (status, headers, body).
`get_player_state()` returns a `GopotifyPlayer` (NOT raw JSON as older README claims).

## Gotchas

- `_spotify_request` in `client.gd:140` is recursive with `retries` for re-auth on 401 or expired token.
- Auth server binds to `*` — port conflicts print a notice but do not retry.
- Spotify track/album models in `data-models/` are essentially empty and unused by the client.
