# PROPOSAL P-SESSION-LIFECYCLE: the server owns the session lifecycle, types it, and pushes it

**Status:** accepted as **amendment 108** (accreleus/quasar-protocol#87, owner sign-off given
2026-12-08, delegated to the coordinator). The normative text is in `control-api.md`
§Session lifecycle fields and §`GET /v1/sessions/{id}/events`, `agent-api.md`
§`session_lifecycle`, `schema.md` §0122 and `openapi.yaml`. This file keeps the reasoning and the
answers to the review questions; where it and the contract files differ, the contract files win.
Companion to Photon ADR-0006 (session lifecycle ownership).

**Shape:** additive. The session state machine (`pending → … → stopped | failed`) does not change,
no state is added, and every existing field keeps its meaning. A client that ignores the new fields
behaves exactly as today. `stop_reason` is deprecated but kept and still served.

## Why

Every client works out the session's progress from free text and its own clocks, and the clients
disagree:

- **Free-text branching.** `state_detail` is advisory and "clients must not branch on it for
  correctness", yet the web client and Photon both branch on it, by exact or substring match, for
  boot (`app booting`), reveal (`app presented`), host loss (`host_lost`), game exit
  (`game exited`) and swap progress. Each client re-implements the same matching, and they drift.
- **"Presented" is overloaded.** The agent emits `app presented` when the game draws, but also when
  Steam needs the user (sign-in, Guard, EULA…), when its reveal cap fires, and when there is no
  launch helper. A client cannot tell "the game is up" from "the user must act inside the stream".
- **Client fail-opens.** The web client treats any `running` detail other than `app booting` as
  presented and caps the wait at 180 s; Photon copies it. On a swap a later generation reports
  `running` before `app booting`, so the fail-open misfires.
- **Invented timers.** The clients invent stall timers and watchdogs; the agent and the control
  plane run their own. Every client runs a second, divergent clock.
- **Endings.** Only `stop_reason: entitlement_revoked` is machine-readable.
- **Reconnectability** is learned by attempting a token mint.
- **Polling.** `GET /v1/sessions/{id}/events` (SSE) was specified on 2026-08-02 and reverted
  (`x-unimplemented`). Clients poll, so a game exit can take 5 s to show.

## The session envelope

`GET /v1/sessions/{id}`, the session lists, and every SSE event gain these read-only fields. All
are produced by one control-plane derive function used by GET and SSE alike. Every enum is closed
and includes `other`; a client reads an unrecognised value as `other` (or `null` where the field is
nullable).

| Field | Type | Meaning |
|---|---|---|
| `revision` | integer | Every distinct serialized envelope of a session has a unique, increasing value. A client applies a payload only if its `revision` is `>=` the one it holds. Served on GET from the first release. |
| `generation` | integer | Control-plane owned. `1` at launch, bumped when a swap commits. |
| `last_swap` | object or null | `{swap_id, target_app_id, outcome, generation}`; `outcome` ∈ `in_progress`, `completed`, `rolled_back`, `rejected`, `other`. Null before the first swap. |
| `launch_phase` | enum or null | `queued`, `assigned`, `preparing`, `booting`, `ready`, `other`. `ready` is the last phase: the server grants permission to show the stream (it does not observe presentation). Null once the session is `stopping` or terminal, and on a parked session. A committed swap starts its generation at `booting`. |
| `ready_to_reveal` | boolean | The client may show the stream. Renamed from the draft's `reveal_ready`. `true` exactly when `launch_phase` is `ready`. |
| `reveal_reason` | enum or null | Why reveal opened: `app_drawn`, `needs_user`, `reveal_cap`, `swap_budget`, `no_launch_helper` (from the agent), `deadline`, `legacy` (from the control plane), `other`. Null while `ready_to_reveal` is false. |
| `needs_user` | object or null | `{reason}`, `reason` ∈ `sign_in`, `steam_guard`, `cloud_conflict`, `eula`, `install`, `other`: the launch waits on the user inside the stream. From the agent snapshot; null when there is no valid snapshot. A flag beside the phase, not a phase. |
| `app_launch_state` | (existing enum, omitted when unknown) | Now served. Its storage supersedes the 2026-08-02 text: from the agent snapshot, else from the last `session_metrics` value. |
| `end_reason` | enum or null | Set from `stopping` (or the terminal transition when there is no `stopping`), first writer wins. `user_stopped`, `admin_stopped`, `entitlement_revoked`, `host_draining`, `host_lost`, `start_timed_out`, `launch_failed`, `signaling_failed`, `stream_unsustainable`, `game_exited`, `app_exited`, `idle_timeout`, `client_disconnected`, `agent_restarted`, `session_lost`, `other`. Null while live. *(Erratum to amendment 117, accreleus/quasar#1795, DRAFT, not signed)* `idle_timeout` rides on a terminal `failed` with no `stopping` before it when no client's media transport ever connected: that session is stored `failed` with `failure_code: client_never_connected`, and one that streamed is stored `stopped` as before (`control-api.md` §Session lifecycle fields, "`idle_timeout` on a session no client attached to"). The draft's `runtime_released` is dropped. `stop_reason` is deprecated, kept and still served. |
| `failure_code` | (existing open string) | Written in the same transaction as the terminal transition. Documented values: `app_exited_early`, `app_never_presented`, `answer_rejected` (the draft's `codec_unsupported`: codec incompatibility is one possible cause). |
| `reconnectable` | object | `{signaling, transport}`: whether `POST …/signaling-token` and `POST …/transport-token` would currently succeed, each defined by its own route's rules. |
| `budgets` | object | `{start_timeout_s, swap_ready_timeout_s, app_boot_timeout_s, reveal_cap_s}`. The first two are the control plane's (its start watchdog and its limit on an unresolved swap); the last two come from the agent snapshot and are null when unknown or off. |

## Agent protocol

- **Capability** `session_lifecycle_v1: true` in `register`, echoed in `registered` by a control
  plane that implements the amendment. Bound to the connection, like every capability.
- **`session_lifecycle`** (agent → control plane, no ack): a **full snapshot**, never a delta, of
  one session: `swap_id` (the last swap the agent received; null before any), `revealed`,
  `reveal_reason`, `needs_user`, `app_launch_state`, `app_boot_timeout_s`, `reveal_cap_s`. Sent on
  every change, after each (re)registration for every session held, and after a swap completes
  (stamped with that swap). On rollback or rejection the agent reverts the stamp to the last
  committed `swap_id` and resends.
- **`session_state` carries `end_reason`** on the report that ends a session (the agent's subset of
  the enum).
- **`swap_id`** is minted by the control plane when it accepts `POST /v1/sessions/{id}/swap`. It
  rides on `session_swap_app` and on every `session_state` that reports progress or a resolution of
  that swap.

## SSE: `GET /v1/sessions/{id}/events`

- Level-triggered: each `session` event is a full envelope; heartbeat every 25 s.
- Authorization is re-checked on each heartbeat (the GET handler's check plus the client-version
  floor). Failure closes the stream with a stream/auth error event, never a terminal session event.
- The terminal event is published only after the failure detail and log-tail write attempt
  completes. The client then does one GET and tolerates `404`.
- The 2026-08-02 paragraph ("one event type; the terminal event is final") is rewritten: two event
  types (`session`, `stream_error`), and the terminal `session` event is the last session event but
  not the authority; the follow-up GET is.
- A per-user cap on open streams.
- Stays `x-unimplemented` until the control plane registers the route (it may slip a release).

## Contract-visible control-plane rules

1. One derive function serves GET and SSE.
2. Storage split by owner: the agent path writes only `agent_lifecycle` (the snapshot with its stamp);
   the control plane writes `generation`, `swap_id`, `last_swap`, `end_reason`, `revision`,
   `reveal_deadline_at` and the reveal latch. No jsonb column has two writers.
3. A snapshot is accepted by `swap_id` only, never by a counter: its stamp must be the committed
   `swap_id`. A snapshot stamped with an in-flight swap is dropped, so it cannot become valid when
   that swap commits (review finding). A stored snapshot whose stamp is not the committed `swap_id`,
   or whose writing connection is no longer current, derives as absent (it reveals nothing,
   `needs_user` null). Dropped snapshots are counted. Snapshot writes are fenced to the current
   authenticated agent connection of the session's host.
4. A control-plane restart mid-swap keeps today's behaviour: the sweep stops the unresolved swap.
   `swap_id` is for fencing and read-back, not recovery.
5. Reveal backstop: `reveal_deadline_at` (180 s) is set on launch and on every committed swap, for
   every agent. Without `session_lifecycle_v1`, reveal opens on the first of: `app presented`; a
   container-swap commit; on the initial launch only, `running` with a detail other than
   `app booting`; the deadline. A latched reveal stays latched across client reconnects. Rows
   already running at migration are latched open.
6. `revision` is bumped by a `BEFORE UPDATE` trigger; changes with no row write (agent
   connect/disconnect, external display state, capability, deadline passing) bump it with a
   one-column write.
7. Timers that produce an authoritative `end_reason` (the start watchdog first) go through the
   transition path with an expected-state guard; the teardown command is sent only if the transition
   won. No contract change; lands before this amendment is implemented.
8. One control-plane instance, held by a Postgres advisory lock for the process lifetime. Not
   contract-visible; recorded for the implementers.
9. SSE writes: a per-write deadline set before each event or heartbeat and cleared after the flush,
   no compression for `text/event-stream`, a padded first write (in `control-api.md`).

## Clients and order (from #87)

- Web: read the typed fields on the existing poll first and delete the string matching and the
  stall, reveal and swap timers (signaling, decode and presentation timers stay client-owned); then
  the SSE reader (fetch streaming, poll until the first event within about 5 s and an on-time
  heartbeat, back to polling after 55 s of silence, polling only after two stream failures in a
  session).
- Native client: the typed fields on its existing 500 ms poll; no SSE reader in this pass.
- Order: start-watchdog fix and `failure_code` in the transition (no contract change); this
  amendment; control plane typed fields and agent snapshot; clients on poll; SSE hub and web
  reader (may slip a release). Nothing that implements the amendment merges before it lands.

## Mixed versions

Old agents and old clients keep working for one release in each direction.

- **New control plane, old agent:** no snapshot. Reveal follows rule 5's legacy path
  (`reveal_reason: legacy` or `deadline`), `needs_user` null, the agent budgets null, `end_reason`
  from the control plane's own knowledge or `other`, and `swap_id` is still minted and served (the
  old agent ignores it on `session_swap_app`; its resolutions resolve the in-flight swap as today).
- **Old control plane, new agent:** `registered` carries no echo, so the agent sends no
  `session_lifecycle`, no `end_reason` and expects no `swap_id`.
- **New server, old client:** ignores the new fields.
- **Old server, new client:** the fields are absent; the client keeps its current logic for one
  release, then requires them.

## Review questions, answered

1. **Swaps:** a control-plane `generation` plus a `last_swap` object (`swap_id`, target, outcome with
   `in_progress`, committed generation). RH05's `state_detail='swapping'` stays as text.
2. **`needs_user` delivery:** in the dedicated `session_lifecycle` snapshot, not `session_metrics`.
3. **Budgets:** yes, the control plane's `start_timeout_s` and `swap_ready_timeout_s` join the
   agent's two.
4. **`stop_reason`:** deprecated, kept, still served beside `end_reason`.
