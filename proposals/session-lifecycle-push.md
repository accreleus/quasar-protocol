# PROPOSAL P-SESSION-LIFECYCLE: the server says what the session is doing, and pushes it

**Status:** proposal for review and explicit owner sign-off. Not the published contract; nothing
in `openapi.yaml`, `control-api.md`, `agent-api.md` or `schema.md` changes until it is signed and
numbered. Companion to Photon ADR-0006 (session lifecycle ownership).

**Shape:** additive only. The session state machine (`pending → … → stopped | failed`) does not
change, no state is added, and every existing field keeps its meaning. A client that ignores the
new fields behaves exactly as today.

## Why

Every client works out the session's progress from free text and its own clocks, and the clients
disagree:

- **Free-text branching.** `state_detail` is advisory and "clients must not branch on it for
  correctness", yet the web client and Photon both branch on it, by exact or substring match, for
  boot (`app booting`), reveal (`app presented`), host loss (`host_lost`), game exit
  (`game exited`) and swap progress. Each client re-implements the same matching, and they drift:
  Photon checks `failure_code == "host_lost"`, a value the server never writes (host loss is only
  `state_detail` text set by the reaper; `failure_code` is only written on a `failed` row).
- **"Presented" is overloaded.** The agent emits `app presented` when the game draws, but also when
  Steam needs the user (sign-in, Guard, EULA…), when its reveal cap fires, and when there is no
  launch helper. A client cannot tell "the game is up" from "the user must act inside the stream".
- **Client fail-opens.** On top of that, the web client treats any `running` detail other than
  `app booting` as presented and caps the wait at 180 s; Photon copies it. On a swap or reboot a
  later generation reports `running` before `app booting`, so the fail-open misfires.
- **Invented timers.** The web client invents stall timers (host 30 s, game 120 s, stream 45 s,
  transport 12 s); Photon a four-stage watchdog (150 / 30 / 20 / 5 s, plus 90 s boot grace). The
  agent fails the session on its own per-host boot timeout (`QUASAR_APP_BOOT_TIMEOUT_SECS`, default
  300 s, 0 = off) and governs the post-draw phase by its reveal cap
  (`QUASAR_STEAM_REVEAL_CAP_SECS`, paused while shader progress rises). The control plane never
  learns either, so every client runs a second, divergent clock.
- **Endings.** Only `stop_reason: entitlement_revoked` is machine-readable. Game exit, idle reap,
  host loss, start timeout and agent restart reach the control plane as free text; the agent's only
  machine code is `app_exited_early`.
- **Reconnectability** is learned by attempting a token mint (409 terminal, 503 while the host
  agent reconnects, 409 `transport_unavailable` on the transport-token route).
- **Polling.** `GET /v1/sessions/{id}/events` (SSE) was specified on 2026-08-02, implemented, and
  reverted on 2026-08-07 when the Steam game-exit arc was parked (`x-unimplemented`). Clients poll
  (web: 1 s during launch, 5 s afterwards), so a game exit can take 5 s to show.

## Proposed additions to the session body (`GET /v1/sessions/{id}`, and the SSE event)

Read-only. Enums follow the existing rule: a client treats an unrecognised value as `null`, so each
closed set includes `other`.

| Field | Type | Meaning | Source / work |
|---|---|---|---|
| `launch_phase` | enum or null, always serialized | `queued` (pending, no host), `assigned`, `preparing` (pipeline building), `booting` (container up, app not drawn), `running` (revealed), `ending`, `ended`, `failed`, `other`. Null for parked sessions. Computed per **generation** (a swap or reboot starts a new one). | Derived from `state` + agent reports; one shared function serves the GET and the SSE path. |
| `reveal_ready` | boolean, always serialized | The client may reveal the stream. True when the agent reports a reveal for the current generation. False while booting. | Agent reveal report + **an agent capability bit** ("reports reveal reasons"); for an agent without it, the server applies today's fail-open once, server-side, per generation. |
| `reveal_reason` | enum or null | Why the reveal happened: `game_drawn`, `needs_user`, `reveal_cap`, `no_launch_helper`, `other`. | Agent field on the existing reveal report. |
| `needs_user` | object or null | `{ "reason": "sign_in" \| "steam_guard" \| "cloud_conflict" \| "eula" \| "install" \| "other" }` while the launch is blocked on the user inside the stream. A **flag beside the phase**, not a phase: `reveal_ready` is true while it is set. Cleared when `app_launch_state` reaches `game_running` (the agent wire has no explicit "cleared" today). | New agent → control-plane field; one column. |
| `app_launch_state` | (existing spec, **still omitted when unknown**) | Actually served. | Control-plane ingest of `session_metrics.app_launch_state` (today counted only as telemetry) plus storage. |
| `end_reason` | enum or null, always serialized | On a terminal session: `user_stopped`, `game_exited`, `idle_timeout`, `host_lost`, `start_timed_out`, `launch_failed`, `entitlement_revoked`, `admin_stopped`, `runtime_released`, `signaling_failed`, `other`. Null while live. `stop_reason` stays for compatibility. | **New agent-api end-reason field** (the agent records idle reap, game exit, start timeout and restart only as text today) plus a column; the reaper writes `host_lost`, the control plane writes `user_stopped` / `entitlement_revoked` / `admin_stopped`. Attachment takeover (WS 4410) ends an attachment, not the session, so it is not an end reason. |
| `reconnectable` | object, always serialized | `{ "signaling": bool, "transport": bool }`: whether a signaling-token / transport-token mint would currently succeed. Defined as *not terminal and host agent connected*, per transport (amendment 105 makes WebTransport the default, and it reconnects via `transport-token`). | Derived from state + the agent connection registry. The agent's idle reap (`QUASAR_IDLE_TIMEOUT_SECS`) stays the authority on how long a session survives without a viewer; it is not a grace window the control plane knows. |
| `failure_code` | (existing, open string) | Documents `app_never_presented` (already emitted) and adds `codec_unsupported` **for a `failed` row only**: the video m-line refusal happens in signaling today (clients match `cannot decode the negotiated codec`), so this needs the agent to fail the session with the code. | Agent change. |
| `budgets` | object or null | `{ "app_boot_timeout_s": int \| null, "reveal_cap_s": int \| null }`: the agent's budgets for the current generation (null = off/unknown), so a client's stall copy uses the server's clock. | **Agent-reported** (the values are per-host config the control plane never sees); stored per session. |

## Serve the SSE endpoint

Register `GET /v1/sessions/{id}/events` as already specified (one `session` event carrying the same
envelope, a snapshot on subscribe, an event on every change to any lifecycle field, a final event on
a terminal state, 25 s keep-alives, polling kept as fallback). Remove `x-unimplemented` in the same
change.

## What clients then stop doing

- Branching on `state_detail` text (boot, reveal, host loss, game exit, swap progress).
- Their own reveal fail-opens and caps, and their own failure clocks (stall copy may still time
  itself against `budgets`).
- Probing reconnectability with a mint.
- Polling for lifecycle when the stream is up.

## Compatibility

- Older control plane: fields absent → clients keep today's logic as the fallback path for one
  release.
- Older agent (no capability bit): `launch_phase` derives from `state` alone; `reveal_ready` uses the
  server-side fail-open per generation; `reveal_reason`, `needs_user`, `budgets` are null;
  `end_reason` is `other` unless the control plane or reaper wrote it.
- Storage: `launch_phase`, `reveal_ready` and `reconnectable` are derived; `needs_user`,
  `end_reason`, `reveal_reason`, `budgets` and served `app_launch_state` need columns (one
  migration).
- RH05 (managed-home hold) may delay terminal reports until cleanup is proven, so `end_reason` and
  the terminal SSE event can lag the user's action; clients show "ending" meanwhile.

## Open questions for review

1. **Swaps.** Model a swap as a new generation of `launch_phase` (as above) or a separate `swap`
   object (target app, started_at, outcome)? Must not duplicate RH05's `state_detail='swapping'`
   and in-memory swap target; resolve before numbering.
2. `needs_user` delivery: on the existing `session_metrics` message or a dedicated agent event.
3. Whether `budgets` should also carry the control plane's admission timeout.
4. Whether `end_reason` replaces `stop_reason` in a later major, or both live on.
