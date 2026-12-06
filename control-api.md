# P1-B — Control-plane public/control API (FROZEN)

The HTTP/JSON API the **web client** (and later native clients) talk to: auth, library,
launch, session lifecycle. This is the public face of the control plane; the node agent is
never contacted directly by a client (architecture invariant #1). The launch endpoint is the
hinge between this contract and `signaling.md` (P1-D): it returns the single-use signaling
coordinates the client then connects with.

**Frozen** (see `CLAUDE.md`): P1-2 (auth), P1-3 (CRUD), P1-9/P1-10 (web client) implement
against this freely; changes need Opus + human sign-off. Co-defined with `schema.md` (response
bodies mirror its rows and **session states**) and `signaling.md` (the launch response).

> **Amendment — P2-01 (resource-governance + admission-control), requires sign-off.** Adds the
> §Admission control section below and three error codes — `no_host_available` (503),
> `capacity_exhausted` (503), `session_quota_exceeded` (409) — to the enumerated set. These are
> **additive** (new codes, a new behavioural rule for a launch path that at N=1 never actually
> rejected). **One refinement is not purely additive and is the item this sign-off covers:** the
> launch capacity-rejection moves from `409 capacity_unavailable` to the two new **503** codes,
> because the host being up-but-full (or no host being up) is a *server/transient* condition, not
> a 4xx client error. `capacity_unavailable` is **retained** in the enum (it is frozen — not
> removed) but is **no longer emitted** by the launch path; it is superseded by the two 503 codes.
> No request body, response body, or existing status-code-for-an-existing-code changes. See
> `docs/phase2/P2-01-contract-resource-governance.md`. **Stops at the contract — the governor
> that emits these codes is P2-03.**

> **Amendment — P2-02 (launcher↔game swap), additive, requires sign-off.** Adds the
> `POST /v1/sessions/{id}/swap` endpoint (§Sessions), two error codes — `session_not_swappable`
> (409), `swap_exceeds_reservation` (409) — and one Authorization-table row (owner-or-admin, same
> rule as `DELETE`). **Purely additive:** a new endpoint + new codes, no change to any existing
> shape; signaling is explicitly **unchanged** (the swap keeps the same WebRTC transport — see
> `signaling.md`). The swapped app must **fit within the session's held reservation** in Phase 2
> (no reservation resize — deferred). See `docs/phase2/P2-02-contract-app-swap.md`. **Stops at the
> contract — the interpipe implementation is P2-07.**

> **Amendment — session-display-update (live render resolution / UI scale), additive, pre-approved
> 2026-08-15.** Adds the `PATCH /v1/sessions/{id}/display` endpoint (§Sessions), one error code —
> `display_update_rejected` (409) — and one Authorization-table row (owner-or-admin, same rule as
> `DELETE`/`swap`). **Purely additive:** a new endpoint + new code, no change to any existing shape.
> Modelled directly on `session_swap_app` (P2-02): a best-effort relay to the assigned host's agent
> (`agent-api.md` `session_display_update`) that never transitions session state and whose rejection
> is always a no-op. **Render resolution and UI scale are EPHEMERAL** — agent-held only, never
> written to the `sessions` table and never present on the `Session` resource *(amendment 84: the
> resource now carries the last-known values, `stream.render_width` / `render_height` /
> `ui_scale`, from an in-memory cache, §Sessions)*; the encoded stream
> `WxH` is unaffected (§Sessions `stream` block is unchanged by this endpoint). Clients read the
> live values back via `session_metrics` (`agent-api.md`), or keep their own last-acked value. See
> `agent-api.md` §`session_display_update`. **Stops at the contract.**

> **Amendment — session-display-stream (live external/encoded resolution), additive, approved 2026-08-16 (PR #15)
> 2026-08-16, approved 2026-08-16 (PR #15).** Sibling of `session-display-update` (2026-08-15), for the
> **other** half of the resolution vocabulary this repo now needs two words for:
> - **INTERNAL resolution** — the app-facing `wl_output` logical mode `session-display-update`
>   already controls (`render_width`/`render_height`). What the composited scene is *produced* at.
> - **EXTERNAL resolution** — what is actually **encoded and streamed** to the client: the new
>   `stream_width`/`stream_height` this amendment adds. What the composited scene is *upscaled
>   into* before it reaches the encoder.
> Both are independent, live, ephemeral knobs, and both stay `≤` the session's **launch** size
> (the `stream` block as `session_assign` first set it — `session-display-update` never moved it
> and still doesn't). **(2026-08-16 amendment) INTERNAL and EXTERNAL are independent axes, full
> stop** — INTERNAL is bounded ONLY by the launch size, never by the current or any past EXTERNAL
> size. EXTERNAL may sit below the current INTERNAL size; the encoder downsamples the (unchanged)
> render framebuffer, and the app never sees a mode change. This supersedes an earlier draft of
> this amendment that also clamped INTERNAL to the current EXTERNAL size. Extends
> `PATCH /v1/sessions/{id}/display`
> (§Sessions) with `stream_width`/`stream_height` (both-or-neither, must resolve to one of the
> session's `stream.rungs` — see §Sessions §`GET /v1/sessions/{id}`) and one error code,
> `external_resize_unsupported` (409). **Purely additive:** new request/response fields and a new
> code on an already-additive endpoint; no existing field, status code, or shape changes. Unlike
> `session-display-update`, this changes what the **encoder** actually produces — the coded size
> moves at the **next IDR**, with **no WebRTC renegotiation** (`signaling.md` unchanged; the
> client `<video>` element follows the new coded size on its own) — so it is gated on the
> assigned host's encoder supporting a live resize (readback: `stream.external_resize_supported`,
> below). **The in-session ABR governor does not drive this yet** — it is a manual/API lever
> only; a later amendment may add automatic external-size stepping, and this message shape is
> what it would reuse. See `agent-api.md` §`session_display_update` / §`session_metrics`.
> **APPROVED (Michael, 2026-08-16); merged PR #15.**

> **Amendment — P3-01 (host-lifecycle + multi-host scheduling), additive, requires sign-off.**
> Adds the host drain/cordon admin operations `POST /v1/hosts/{id}/drain` and
> `POST /v1/hosts/{id}/uncordon` (§Hosts), two Authorization rows (both **admin**), and the
> `host_lost` session `state_detail` convention (`schema.md`) the offline reaper stamps. **Purely
> additive:** new admin endpoints + a free-text `state_detail` value; **no new error code** (reuses
> `not_found`/`conflict`/`forbidden`), **no DDL** (the `hosts.status` value `draining` already
> exists, `schema.md`), and **no change to signaling or agent-api** (a force-drain reuses the
> existing `session_stop` `reason:"host_draining"`). The host drain/cordon state machine is defined
> in `schema.md` §"Host status state machine". See `docs/completed/phase3/P3-01-contract-host-lifecycle.md`.

> **Amendment — admin delete (app + host), additive, requires sign-off.** Adds two
> admin-gated terminal operations: `DELETE /v1/apps/{id}` (§Library) and `DELETE /v1/hosts/{id}`
> (§Hosts), plus their two Authorization rows (both **admin**). **Purely additive:** new admin
> endpoints; **no change to any existing shape**; **no new error code** (reuses `not_found` /
> `conflict`). Both are *refuse-if-in-use*: a `409 conflict` while the target is live (an app
> with a non-terminal session; a host that is online or still hosting a non-terminal session),
> else a `204` hard delete that **cascades the target's terminal session history** and tombstones
> its managed homes for GC. The cascade + the FK policy changes are defined in `schema.md`
> (`sessions.app_id`/`sessions.host_id` → `ON DELETE CASCADE`, `user_homes.host_id` → `ON DELETE
> SET NULL`, migration `0014`). No change to signaling or agent-api. See
> `docs/ui-polish/2026-06-24-ui-polish.md` (Thread 1).
> **Stops at the contract — P3-03 implements the lifecycle, P3-04 the failover.**

> **Amendment — P5-01 (storage & state foundation), additive, requires sign-off.** Adds the
> §Storage section (admin home oversight + the caller's own usage read), one error code —
> `home_in_use` (409) — emitted by the launch path, two optional **request** fields on the
> existing admin app create/PATCH (`apps.managed_home` / `apps.home_container_path` —
> additive JSON fields, absent = unchanged), and the matching Authorization rows. **Usage is
> visibility-only in this amendment — no quota column, no quota enforcement** (operator
> decision at sign-off; a quota is a clean later additive amendment if wanted).
> **Purely additive:** new endpoints + new codes + new optional fields; no existing shape,
> status code, or endpoint changes. **`agent-api.md` is explicitly unchanged** — the
> session_assign/swap `app.mounts` array already carries arbitrary mount strings, and the
> per-user home rides in it; this was a considered decision, not an omission. Backing DDL in
> `schema.md` (`user_homes`, two `apps` columns — migration 0008). See
> `docs/phase5/P5-01-contract-storage.md`. **Stops at the contract — P5-02 implements the
> provider, P5-04/P5-05 the guards.**

> **Amendment — #175 (agent backing-store reaping), additive, signed off 2026-06-12 (operator approval, PR #180).** Adds the
> §Agent storage GC section: two **agent-authenticated** HTTP endpoints
> (`GET /v1/agent/storage/gc-pending`, `POST /v1/agent/storage/gc-confirm`) by which a
> node-agent pulls the tombstoned homes on its own host that are past the 24h GC grace period,
> reaps each backing store host-side (docker volume / directory — the control plane has no
> host access, invariant #1), and confirms the reaped ids so the row is hard-deleted. **No new
> user/admin endpoint, no new error code, no change to any existing shape.** Auth is the
> existing per-node `node_secret` (the agent reconnect credential), not a user bearer token —
> see the section for the scheme. **`agent-api.md` is byte-identical** — this is a *new
> additive HTTP surface*, not a WebSocket-message change; the pull deliberately avoids touching
> the frozen agent WS contract. Backing semantics note in `schema.md` (`user_homes` GC
> lifecycle — janitor now row-deletes only host-unpinned tombstones; pinned ones go via the
> agent confirm). See issue #175.

> **Amendment — P9-01 (native-client prelude), additive, requires sign-off.** Supports the
> first-party native client (Phase 9, issue #234). Two additions: **(1)** an optional
> **client version handshake** on `POST /v1/auth/login` — request `client_version` /
> `contract_version` (optional; web/legacy clients omit them), response `min_client_version`
> / `latest_client_version` (advisory; absent = no floor advertised). This amendment defines
> the **fields and their semantics only — the enforcement rule (hard-gate below the floor,
> soft-warn below latest) is P9-08 (#236)**, not here. **(2)** a third telemetry **source**,
> `native`: an optional `client` discriminator on `POST /v1/sessions/{id}/stats`
> (`"browser"` default | `"native"`) that sets the persisted `session_metrics.source`, and
> `native` becomes a valid value of the existing `?source=` filter on the admin metrics
> read. The discriminator is a **label, not access control** — ownership is still the bearer
> identity, never a body field (the P4-01 rule is unchanged). **Purely additive:** new
> optional request fields, new optional response fields, one new enum value; no existing
> shape, status code, or endpoint changes. The capability-report ingest (AS10-08/AS10-12) is
> **unchanged** — native rides the existing `user_devices.capabilities` JSONB.
> **`agent-api.md`, `signaling.md`, `input.md`, `native-client.md` are unchanged** (gamepad
> input + HEVC/AV1 are deferred, not in this prelude). Backing change in `schema.md`: the
> `session_metrics.source` `CHECK` widens to include `'native'` (**migration 0014**). See
> `docs/phase9/P9-01-contract-prelude.md`. **Stops at the contract — P9-07 implements the
> native producer + migration 0014, P9-08 the handshake enforcement.**

> **Amendment — ST-01 (Observability v2 — session trace), additive, requires sign-off.** Adds the
> §Session trace (Observability v2) section: seven endpoints — five **admin-only** reads
> (`GET .../trace`, `.../trace/window`, `.../trace/metrics`, `.../trace/events`,
> `.../diagnostic-bundle`), one **admin-only** write (`POST .../trace/annotations`), and two
> **owner-or-admin** client ingest endpoints (`POST /v1/sessions/{id}/trace/events`,
> `POST /v1/sessions/{id}/trace/clock`) — plus their Authorization-table rows. **No existing
> request/response shape, status code, or endpoint changes.** Reads return a **bounded window**
> (default 5 min, clamp `[2,10]` min — "recent history", never the full series). The diagnostic
> bundle assembles the existing `session_metrics` JSONB (normalized to a read-time taxonomy) joined
> with the new `session_trace_events`/`session_trace_clock` tables (`schema.md`, migration `0016`)
> plus a v0 **observational** classifier verdict (no automatic action). Backing DDL in `schema.md`.
> **`agent-api.md`** gains one additive upstream message, `session_trace_event` (fire-and-forget,
> no session-state authority). `signaling.md`, `input.md`, `native-client.md` are unchanged. See
> `docs/session-trace/contract-amendment.md` and `docs/session-trace/trace-format.md`.

> **Amendment — ST-09 (Verdict value: falsifiers, window, clock, tier), additive, approved by
> Michael 2026-08-23.** Turns the diagnostic bundle's `classifier` object into the **Verdict** —
> one value that carries not only the state and its prose `evidence` (both **unchanged**) but the
> numbers that would overturn it: `reason`, `window` (with per-source sample counts), `clock`
> (quality + offset/uncertainty), `evidence_tier`, a `falsifiers` array, and
> `thresholds_version`. Adds **two** observability-only reads that return that value alone:
> `GET /v1/admin/sessions/{id}/verdict` (**admin**) and `GET /v1/sessions/{id}/verdict`
> (**owner-or-admin**, the same ownership check as `DELETE /v1/sessions/{id}`), both reusing the
> bundle's window query parameters and clamps. **Purely additive:** every existing key, status
> code, and endpoint is unchanged; a consumer that reads only `classifier.verdict` +
> `classifier.evidence` is unaffected. The verdict carries **no session authority** — it is
> observational, exactly as the ST-01 classifier was. A **falsifier** is a named, estimator-
> qualified number (`name`, `estimator`, `value`, `op`, `threshold`, `unit`, `n`, `holds`) that
> the verdict relies on; `holds=false` means the data does not satisfy the condition, and a
> series with `n=0` reports `value: null`, `holds: false` and a `note`. `evidence_tier` states
> which sides of the measurement were actually present. **An unknown `verdict` string is DATA to
> a consumer** — the control plane owns that vocabulary and grows it; a client must report an
> unrecognised value verbatim, never fail on it. Shape and thresholds:
> `docs/session-trace/trace-format.md` §8 and `docs/session-trace/thresholds.json` (the single
> golden threshold file, versioned by `thresholds_version`).

> **Amendment — clock-aligned series + ingest validation, additive, approved by Michael
> 2026-08-23 (additive, admin-only read).** Makes the measured clock offset **load-bearing**
> rather than merely reported. (1) `Verdict.clock` gains `applied` (whether the offset was
> applied to the client-clock series before the rules ran) and `age_ms` (now minus
> `measured_at`), and `Verdict.window` gains `warmup_excluded_ms`. (2) `Falsifier.estimator`
> gains the value `count_ge_threshold` — a count of samples at or above a threshold, alongside
> the existing `max` row, so one outlier sample can no longer carry a verdict. (3) The
> diagnostic bundle gains an optional **`ingest`** object (`rejected_ts`,
> `last_rejected_ts_unix_ms`, `last_rejected_reason`): a client sample or trace event whose
> `ts_unix_ms` is outside ±24 h of server now is **dropped** at ingest — it would otherwise be
> stored where every read window silently excludes it — counted per session in memory, and
> logged at most once per session per minute naming the offending value and its likely domain
> ("looks like seconds" / "looks like performance.now" / "looks like nanoseconds"). The batch
> still returns `202`; a rejection is never a client-visible error. **Purely additive:** no
> existing key, status code, or endpoint changes, and every new field is optional to read. The
> agent's own ingest is unvalidated (it is the trusted host reporter) and `agent-api.md` is
> unchanged. Sign convention and the tolerance rule live in
> `docs/session-trace/trace-format.md` §4.

> **Amendment — SPT-05 (Stream Perf Tuning Phase C), additive, requires sign-off.** Three pieces.
> **(1)** Adds the §Host encoder certification section: six **admin-only** endpoints (a
> script-orchestrated run lifecycle — open a run, launch/finalize one bench cell, poll/complete the
> run — plus a read of the latest verdicts) and their Authorization-table rows, backed by the new
> `host_encoder_certification` table (`schema.md`, migration `0018`). **(2)** A **behavioral**
> scheduler decision rule (no wire-shape change): at launch, resolving the **default** profile on a
> target host consults the latest certification row and will not default-start a profile whose
> `encode_ms_p95 > 0.70 × budget_ms` (`verdict='unsafe'`) — capping to the next sustainable rung of
> the same resolution family; an **explicit** profile/override request always bypasses the cap.
> `POST /v1/sessions` and `GET /v1/me/profiles` are unchanged on the wire. **(3)** Adds one
> **optional** request field to `POST /v1/sessions`: `client_type ∈ {"native","browser"}` (absent ⇒
> `"browser"`, lenient parse — an unexpected value coerces to `"browser"`, never a `400`). Its only
> effect is gating the Path-B H.264 profile lift (main/high) to a launch that **itself** declares
> `client_type:"native"` **and** whose account's latest stored device probe is native-capable — this
> fixes a bug where a stored native probe could otherwise poison a subsequent **browser** launch on
> the same account with a profile Chrome cannot decode. The web SPA does not send the field (floor
> by default); the native client (quasar-client, PB-3) must send it to receive the lift.
> **Purely additive** — new endpoints + one new optional request field; no existing shape, status
> code, or endpoint changes. SPT-07's probe-envelope consumption reads the **existing**
> `user_devices.capabilities` JSONB — no schema/API change. `abr_mode` (`QUASAR_ABR_MODE`) is
> node-agent config, not a contract change. **`agent-api.md` is unchanged** — certification composes
> entirely from the existing session lifecycle + `session_metrics` upstream message. See
> `docs/stream-perf/contract-amendment.md`.

> **Amendment — multi-codec (HEVC/AV1), additive, requires sign-off (signed off 2026-07-25).** Adds a
> codec dimension to the session API, all ship-dark (h264 behaviour is byte-identical until an admin
> flips a profile's codec status to launchable). Four pieces, no existing shape or status code
> changes. **(1)** Every session body (`POST /v1/sessions`, `GET /v1/sessions/{id}`,
> `GET /v1/sessions`) gains **`stream.codec`** (`"h264" | "h265" | "av1"`), the resolved session
> codec, alongside `stream.h264_profile`. Additive; `"h264"` for every pre-multi-codec session.
> **(2)** `POST /v1/sessions` accepts an optional **`stream.codec`** override (admin/diagnostic). It is
> validated against the wire codec set (`h264|h265|av1`; a bad value ⇒ `400 validation_failed`) and,
> unlike the other `stream.*` overrides, is orthogonal to the eligibility envelope: a codec-only
> override does not bypass the profile eligibility gate. It bypasses the device-decode and
> decode-failure-history clamps (this is the forced re-test path for a fixed encoder) but **not** the
> host-encoder clamp: forcing a codec the placed host cannot encode returns **`409 conflict`** (no
> session persists), because host encoder capability is physics, not overridable *(the 409 arm was
> retired from the launch path by amendment 12, #296: the explicit codec is now a placement gate)*. **(3)** The admin
> `/v1/admin/stream-profiles` write path may set a profile's **`codecs[].status`** (the rollout
> switch). **(4)** Codec resolution is **server-side** (see §Authorization note). Reason codes:
> `validation_failed` (400) and `conflict` (409) are reused *(409's codec arm retired by amendment 12)*; no new code. `agent-api.md`
> (`session_assign.stream.codec`, `capacity.codecs`) and `schema.md` (`sessions.codec`,
> `stream_profiles.codecs`, `hosts.codecs`, `user_device_profile_history.codec`) carry the wire and
> storage halves. See `docs/design/plans/2026-07-22-multi-codec-hevc-av1-spec.md` §3.

> **Amendment — UI-P1 (app classification + per-user favourites), signed off 2026-07-27.** Five
> pieces for the library redesign. Four are additive; **piece (5) is breaking and is a security
> fix, not a feature** — it gets its own block below. **(1)** The app read shape gains **`kind`**
> (`"game" | "desktop"` — **widened to add `"launcher"` by the Steam library discovery Phase 3
> amendment below; the presentation-only promise in this sentence is unchanged and is what that
> amendment leans on**, backed by `apps.kind`, `schema.md`), a **presentation-only** library
> classification: nothing in scheduling, admission, profile/codec resolution, or the agent wire
> reads it. It is added to **`AppListItem`**, so **`App` and `AdminApp` inherit it** — both are
> `allOf` compositions over `AppListItem` (`openapi.yaml`), so there is no separate admin variant
> to add it to and no read shape that omits it. **(2)** The app **write** shape (`AppWrite` —
> `POST /v1/apps`, `PATCH /v1/apps/{id}`) gains an **optional** `kind`. **Absent means "server
> default on create, unchanged on patch" — absence is NEVER a zero value.** An explicit
> `kind: ""` is **not** "use the default"; it is `400 validation_failed`, as is any value outside
> the enum. The DB `CHECK` is the backstop, not the primary gate. **(3)** `AppListItem` gains
> **`favourite`** (boolean, **always serialized**): whether **the calling user** has favourited
> this app. Resolved per request from the bearer identity — never a stored property of the app,
> never settable via `AppWrite`, never assertable by a client. **(4)** Two new **`RequireAuth`**
> routes, `PUT /v1/me/favourites/{app_id}` and `DELETE /v1/me/favourites/{app_id}` (§Library —
> favourites), plus their two Authorization rows: **any authenticated account, explicitly not
> admin**. Backed by the new `user_app_favourites` join table (`schema.md`, **migration 0034**,
> which also adds `apps.kind`). **(5)** **`GET /v1/apps` changes from public to `RequireAuth`
> (breaking — next block).** No new error code: `validation_failed` (400), `unauthorized` (401)
> and `not_found` (404) are reused throughout. **`agent-api.md`, `signaling.md`, `input.md`,
> `native-client.md` are unchanged** — a library classification and a per-user favourite never
> reach a node agent. See `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 1".

> **Amendment — UI-P3 (runtime presets), additive, signed off 2026-07-27.** A **runtime preset**
> is a reusable container configuration — image, launch arguments, environment, mounts, and the
> managed-home storage defaults — that many apps inherit instead of repeating.
> **(0) The name is load-bearing.** The operator asked for an "App Launch Profile"; that name
> **collides with UI-P4's launch profiles**, which are the quality/encode chain, an entirely
> unrelated object one admin page away. **Runtime preset**, **stream profile** and **launch
> profile** are three distinct nouns and stay distinct in the table, the API, the docs and the UI
> copy. "Preset" also says *inherit-and-override* without implying an ordered chain, which is
> exactly what this is and exactly what a launch profile is not.
> **(1)** A new **admin-only resource**, `runtime_presets`, with five routes under
> `/v1/admin/runtime-presets` (§Runtime presets) and their Authorization rows. Every one is
> `RequireAuth → RequireAdmin`, server-enforced. **(2)** `AdminApp` gains **`runtime_preset_id`**
> (nullable uuid) and `AppWrite` gains the same field, **optional and tri-state on patch**
> (absent = unchanged, explicit `null` = clear, uuid = set). It sits on **`AdminApp`, not
> `AppListItem`** — a preset is container configuration like `runtime_spec`, not library
> presentation, so it is not part of the public read shape. **(3) `NULL` means the app carries
> everything itself, which is exactly today's behaviour**, so every existing app is unchanged and
> this is purely additive (`schema.md`, **migration 0035**).
> **(4) The merge is server-side and happens AT LAUNCH, never in the admin UI on save.** This is
> the load-bearing decision of the feature: if the UI flattened a preset into the app on save,
> editing the preset later would not reach apps already using it and the object would be a
> template, not a shared configuration. The control plane merges on the existing per-launch
> `runtime_spec` assembly path, so **editing a preset changes the next launch of every app using
> it, with no app edit**. **(5) Merge rules** (`schema.md` carries the same list):
> **env** — preset first, app second, **a key set on both takes the app's value**;
> **mounts** — appended, preset first, **no dedupe** (two mounts on one container path is a real
> misconfiguration and must surface, not be silently resolved);
> **args** — appended, preset first;
> **image** — the app overrides when set, blank inherits;
> **managed_home / home_container_path** — the preset provides the default, the app may override.
> **(6) Delete-in-use is `409 conflict`, enforced server-side.** The admin UI disables its Delete
> button when "Used by" is non-empty; that is a UX affordance and **never** the enforcement (the
> same posture as `DELETE /v1/apps/{id}`'s refuse-if-in-use). No new error code:
> `validation_failed` (400), `unauthorized` (401), `forbidden` (403), `not_found` (404) and
> `conflict` (409) are all reused.
> **`agent-api.md` is UNCHANGED, and deliberately so.** The agent still receives exactly one
> opaque, already-flattened `app` object in `session_assign` / `session_swap_app` — a preset is
> invisible from the agent side by construction, and there is no new wire field on that contract.
> `signaling.md`, `input.md` and `native-client.md` are likewise unchanged. Rollout order, as for
> UI-P1: **control plane before client** — `crud.decodeJSON` sets `DisallowUnknownFields()`, so a
> client sending `runtime_preset_id` to a control plane without this amendment is a hard `400`,
> not a silent ignore. See
> `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 3" and
> `docs/design/plans/2026-07-27-admin-mockup-implementation-notes.md` §12.

> **Amendment — UI-P1 (5): `GET /v1/apps` now requires authentication. BREAKING, non-additive,
> signed off 2026-07-27.** Recorded honestly rather than dressed up as additive.
> **What was wrong.** `GET /v1/apps` was the one `/v1` route registered without the auth
> middleware (`control-plane/internal/crud/handler.go:73` — a bare `mux.HandleFunc`, no
> `requireAuth` wrapper) and it declared `security: []` (`openapi.yaml:242`). Any unauthenticated
> caller who could reach the control plane received the **full app catalogue** — every app's
> name, description, cover-art URL and stream defaults. On a self-hosted deployment that is an
> information-disclosure defect, not a feature: this product has no anonymous browsing surface,
> and the sibling read `GET /v1/apps/{id}` has always required a bearer.
> **What changes.** The route is now `RequireAuth` (`security: [bearerAuth]`, `401` added to its
> responses). An unauthenticated caller goes from `200` + the catalogue to `401`. Nothing else
> about the endpoint changes — same path, same pagination parameters, same `200` body (plus the
> additive `kind` / `favourite` keys from (1) and (3)).
> **Blast radius — verified, not assumed.** Both known consumers already send the bearer: the web
> SPA (`web/src/api/library.ts:28` — `listApps(token)` through the shared `apiFetch({ token })`)
> and `quasar-client` (`core/src/control/mod.rs:259` — `self.send(HttpMethod::Get, "/v1/apps",
> true, None)`, whose third argument is `auth`). **No known consumer breaks.** What does break is
> an unauthenticated third-party scrape of the catalogue — which is the point.
> **It also unblocks (3):** `favourite` becomes resolvable without inventing an optional-auth
> middleware, because a caller now always has an identity and the per-user join is always
> well-defined.
> **The rest of the unauthenticated surface was audited in the same pass and is correct as-is:**
> `POST /v1/auth/register`, `POST /v1/auth/login`, `POST /v1/auth/logout` (it revokes the
> presented token, so it must accept an already-invalid one), `GET /agent/ws` and `GET /v1/signal`
> (both authenticate **in-handler** — the per-node `node_secret` and the single-use signaling
> token respectively, neither of which is a bearer header), and `GET /health`. **`GET /v1/apps`
> was the only offender.** A future reader should know the sweep happened and need not repeat it.

> **Amendment — UI-P4 (stream profiles + launch profiles). NOT PURELY ADDITIVE. Requires Opus +
> explicit human sign-off.** This changes what a "profile" *means* across the whole API, so the
> non-additive parts are stated first and are not buried.
>
> **What is breaking.**
> **(B1)** `GET /v1/me/profiles` **changes what it returns**. It returned the stream-profile
> catalogue, where every entry carried a single `width`/`height`/`fps`/`nominal_bitrate_kbps`.
> It now returns **launch profiles**, which have no single resolution: each carries an ordered
> `rungs[]` of stream profiles, any one of which may be the one a session actually resolves to.
> A convenience `nominal` block echoes the **top rung's** numbers so a picker has something to
> render, but it is **advertised, not resolved** — the truth for a running session is that
> session's own `stream` block. A client that reads `profiles[].width` breaks.
> **(B2)** `profile_policy` **loses the value `custom`**. The enum becomes
> `inherit | prefer | force` on **both** the read shape (`AppListItem`, therefore `App` and
> `AdminApp`) and the write shape (`AppWrite`), and `profile_policy: "custom"` is
> `400 validation_failed`. Under the two-object model every app points at a launch profile;
> `custom` existed only so an app could opt out of profiles entirely, and it was also the one
> mode that could not express a codec.
> **(B3)** The stream-profile object **loses `codecs[]` and gains `codec`** (a single catalog
> codec, `h264 | hevc | av1`). The `launchable | future | unsupported` **status enum disappears**:
> a rung is one codec, so there is nothing left for a status to describe. A codec is offered
> because a rung using it exists in a launch profile, and withdrawn by removing that rung. The
> multi-codec amendment's "flip `codecs[].status` to `launchable`" rollout switch is therefore
> retired and replaced by "add or remove a rung".
>
> **What is additive.**
> **(A1)** A new admin resource, **launch profiles**, with five routes under
> `/v1/admin/launch-profiles`, all `RequireAuth → RequireAdmin`.
> **(A2)** The existing admin stream-profile surface gains `POST` and `DELETE`
> (`/v1/admin/stream-profiles`, `/v1/admin/stream-profiles/{id}`); rungs are now created and
> deleted, not only edited. Both were already implemented for `GET`/`PATCH` but had never been
> written into this prose — they are documented here for the first time, along with
> `GET`/`PATCH /v1/admin/profile-policy`.
> **(A3)** Every session body gains **`stream_profile_id`** (nullable): the **rung** the launch
> resolved to. `profile_id` is unchanged and still carries the **user's pick**, which is now a
> launch profile. Two different questions, two different fields.
> **(A4)** Write responses on both admin objects may carry a **`warnings[]`** array. A warning is
> never a failure; see the h264-floor rule below.
> **(A5)** `openapi.yaml` gains `profile_policy` on **`AppWrite`**. This is a **drift fix, not a
> new field**: the Go handler has always validated `req.ProfilePolicy` on create and patch
> (`crud/handler.go:347,418`) while the schema omitted the property entirely.
>
> **Object ids.** Existing ids are preserved as **launch profile** ids (`1080p60` stays
> `1080p60` and is now a launch profile); rungs get new ids of the form
> `<launch-profile-id>-<codec>` (`1080p60-h264`). This keeps `sessions.profile_id`,
> `user_device_profile_history.profile_id` and `host_encoder_certification.profile_id` (all
> un-FK'd `TEXT`) pointing at something that still exists and still means what it meant.
>
> **The H.264 floor.** A launch profile **must** contain at least one rung whose codec is `h264`
> (`400 validation_failed` otherwise, on create and on patch). "And it must be **last**" is a
> **warning**, not a rejection: rejecting would make a migrated launch profile whose stored codec
> order puts h264 first permanently uneditable, and it would add no safety, because the actual
> guarantee is the resolve-time backstop — if no rung survives the clamp chain, the **last h264
> rung dispatches unconditionally**, bypassing every clamp including its own
> `hardware_encoder_required`. What "h264 not last" actually costs is that rungs after it are
> unreachable, which is exactly what a warning is for.
>
> **Eligibility semantics invert, deliberately.** A launch profile is eligible if **any** rung is.
> A 4K launch profile therefore no longer disappears for a client that cannot decode 4K: it is
> offered and resolves to its H.264 1080p floor rung. This **is** a user-visible behaviour change
> and is recorded as a decision, not discovered later. Mitigation: a launch profile whose **top**
> rung is ineligible while a lower one is not is classified **`risky`**, not `eligible`, so it can
> never become `recommended_id`.
>
> Backed by `schema.md` (`launch_profiles`, `launch_profile_rungs`, `stream_profiles.codec`,
> `sessions.stream_profile_id`, three repointed foreign keys, **migration 0036**). **`agent-api.md`
> is unchanged**: the agent still receives one resolved `stream` block and one `codec`; it has
> never known what a profile is. `signaling.md`, `input.md`, `native-client.md` are unchanged.
> **`quasar-client` is affected by (B1)** and its protocol pin is already five tags stale; the
> re-pin is deliberately deferred to its own piece of work rather than done blind. No new error
> code: `validation_failed` (400), `unauthorized` (401), `forbidden` (403), `not_found` (404) and
> `conflict` (409) are reused throughout. See
> `docs/design/plans/2026-07-28-phase4-profile-restructure-respec.md`.

> **Amendment — UI-P5 (per-app launchable launch profiles), additive, requires sign-off.** An app
> may constrain **which launch profiles a user can pick** from the menu beside Play.
> **(1)** `AdminApp` gains **`launchable_profile_ids`** (array of launch-profile ids, **always
> serialized**, `[]` for every pre-UI-P5 app) and `AppWrite` gains the same field, **optional**.
> **`[]` = unrestricted = today's behaviour**, so the feature ships inert: nothing changes for any
> existing app until an operator configures one. **Non-empty = INTERSECT with eligibility** — the
> allow-list can only ever *narrow* what eligibility already permits, never widen it.
> It sits on **`AdminApp`, not `AppListItem`**, for the same reason as `runtime_preset_id`: it is
> operator configuration, and a client is served the already-filtered menu by (2) rather than being
> asked to intersect anything itself.
> **(2)** `GET /v1/me/profiles` gains an **optional `app_id` query parameter**. With it the
> response is narrowed to what that app offers; without it the response is unchanged. An `app_id`
> that does not resolve is **`404 not_found`**, under the same visibility rule as
> `GET /v1/apps/{id}` — never a silent fall-back to the full catalogue, which would widen the menu
> on a typo.
> **(3) THE APP'S OWN DEFAULT IS IMPLICITLY ALWAYS INCLUDED** (`default_profile_id` under
> `profile_policy: prefer`) and cannot be removed. It is deliberately **not** stored in the
> allow-list — it is one field away, and a second copy would need keeping in sync with the column
> on every default change.
> **(4) Only meaningful for `inherit` and `prefer`.** `force` pins the app's launch profile
> outright, so no allow-list can ever apply. That is **mirrored server-side**: setting one on a
> `force` app is `400 validation_failed`, and switching an app *to* `force` **clears** any stored
> list even when the patch says nothing about it. Storing a list that can never apply would leave a
> rule that does nothing today and silently takes effect the moment the policy changes back.
>
> **(5) THE NEW FAILURE MODE, stated precisely.** `POST /v1/sessions` **rejects a `profile_id`
> outside the app's allow-list with `409 profile_not_launchable_for_app`, and no session row
> persists.** This is a new *behaviour* on an existing endpoint, so it is worth being exact about
> what is and is not additive: **no request shape, response shape or status code changes** — `409`
> was already emitted by this endpoint (profile overrides disabled, codec unsupported by the host)
> and is already in its declared set. What is new is a condition under which it fires — a condition
> unreachable for an app nobody has restricted — plus **one new error code**, which is additive
> because `Error.code` is an open string with no enum: a client that does not know the code falls
> through to its generic-409 branch exactly as it does today. **We consider it additive**, on the
> same reading that made P2-01's new admission rejections additive: a new rule on a launch path
> that, at the shipped configuration, never triggers.
> **Why `409` and not `400` or `403`.** The id is valid, exists, and is user-visible — `400
> validation_failed` is already this endpoint's answer for an **unknown** `profile_id`, and reusing
> it would make "no such profile" and "this app does not offer it" indistinguishable to a client.
> `403 forbidden` in this contract is the **role** gate ("valid token, insufficient role", raised
> before any resource lookup); this refusal says nothing about the caller's identity and every
> caller gets the same answer. `409` puts it with its two neighbours: `profile_ineligible` (409 —
> the *device* refuses a valid profile) and `conflict` (409 — the app's `force` policy refuses an
> override).
> **Why its OWN code and not the generic `conflict`.** On this endpoint `conflict` already carried
> two unrelated conditions — profile overrides are disabled, and the placed host cannot encode the
> requested codec (that one retired by amendment 12, #296) — and a client cannot tell them apart except by message string, which is not part
> of this contract. The three want different responses, and this one is the only **recoverable**
> member: it means the caller's menu is *stale* (an operator narrowed the allow-list after it was
> rendered), so the remedy is to re-read `GET /v1/me/profiles?app_id=…` and re-pick. That is the
> same reasoning that gave `profile_ineligible` its own code, and it matches the house style of
> every other distinct 409 on this API (`session_quota_exceeded`, `home_in_use`,
> `session_not_swappable`, `swap_exceeds_reservation`).
>
> **The rule that must not be got wrong.** **Filtering the list in the UI is NOT enforcement.**
> (2) exists so a client renders the right menu; (5) is the gate, and it is checked server-side
> regardless of which client called — exactly as admin endpoints are gated regardless of client
> (CLAUDE.md invariant #6). A client-side-only allow-list is the same class of defect as a
> client-side admin flag. The implicit path is closed too: a launch with **no** `profile_id`
> resolves through the user preference / global default / recommendation chain, none of which knows
> about the app, so a source outside the allow-list is **skipped** rather than used — otherwise the
> implicit path would grant what the explicit path is rejected for. **And the `stream` override
> path is closed:** `stream` is available to every authenticated caller (no role gate), so it
> bypasses the *eligibility* gate but never this one — otherwise one extra field would defeat the
> feature outright. Only `role=admin` bypasses it.
>
> **What this rule does NOT cover: `POST /v1/sessions/{id}/swap`.** It is a launch-time rule. A swap
> re-checks only reservation fit, so a session launched on an unrestricted app keeps its wider
> stream when swapped into a restricted one. That is forced by P2-07's no-resize / no-renegotiate
> contract (issue #68) and is recorded in §Sessions rather than quietly left to be found.
>
> Backed by `schema.md` (`app_launch_profiles`, **migration 0037**). **Deleting a launch profile
> CASCADES** its allow-list rows rather than being refused: an allow-list entry is a *restriction*
> naming a catalogue object, not a reference that would be left pointing at nothing, so it is not
> added to `DELETE /v1/admin/launch-profiles/{id}`'s three refuse-if-referenced dimensions. The
> cost — a cascade that empties a list turns it back into "unrestricted" — is recorded in the
> migration header and the affected apps are written into the admin activity log, so the widening is
> never silent. **`agent-api.md` is unchanged**: the agent receives one resolved `stream` block and
> has never known what a profile is. `signaling.md`, `input.md`, `native-client.md` are unchanged.
> No new error code: `validation_failed` (400), `unauthorized` (401), `forbidden` (403),
> `not_found` (404) and `conflict` (409) are reused. Rollout order, as for UI-P1/UI-P3: **control
> plane before client** — `crud.decodeJSON` sets `DisallowUnknownFields()`, so a client sending
> `launchable_profile_ids` to a control plane without this amendment is a hard `400`. See
> `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 5" and
> `docs/design/plans/2026-07-27-admin-mockup-implementation-notes.md` §3.

> **Amendment — Steam library discovery, Phase 1 (`external_source` / `external_id`), additive,
> requires sign-off.** The app object gains **two fields** that say *"this app **is** provider X's
> title Y"* — today only `("steam", <appid>)`. `AppListItem` gains both on read (so `App` and
> `AdminApp` inherit them, exactly as they inherit `kind`), **always serialized**; `AppWrite` gains
> both as **optional** request fields on `POST /v1/apps` and `PATCH /v1/apps/{id}`. **Purely
> additive:** two new fields on one read shape and one write shape, **no existing shape, status
> code, endpoint or behaviour changes**, and no new error code (`400 validation_failed` is reused).
>
> **`""` is a value, not an absence, and that distinction is the whole design.** `external_source:
> ""` / `external_id: ""` means *"this app is not a provider title"* — the state of every app that
> exists today — so both fields are serialized on every read (never `omitempty`: a client must be
> able to tell `""` from absent) and an explicit `""` on the write path is a deliberate **clear**,
> **not** `400`. That is the one place this differs from `kind`, where `""` is a hard `400`. What
> the two share is the presence rule: **absent = the schema default on create, UNCHANGED on patch**
> (the `cb97bfb` trap — an omitted field decoding to `""` and being written clobbers the stored
> value; here it would silently un-tag an app's appid on any unrelated `PATCH` and send its artwork
> back to the fuzzy matcher).
>
> **The appid grammar is argument-injection containment, not tidiness.** `external_id` is `""` or
> `^[1-9][0-9]{0,9}$` — a bare positive integer, no leading zero, no sign, no whitespace, no
> separators. The value is destined for `STEAM_STARTUP_FLAGS`, which the `quasar-steam` entrypoint
> **word-splits** with `read -r -a`, so a stored `"480 -foo"` would arrive at the Steam client as
> two extra arguments. **The handler is the primary gate; the DB `CHECK` is the backstop** — the
> same division of labour as `kind`, and here the `CHECK` is additionally the only one of the two
> that survives an admin editing the value directly later.
>
> **The two fields are validated INDEPENDENTLY.** No pairing rule ("a source requires an id", or
> the reverse) is imposed: none is needed, an admin setting one field in one request and the other
> in the next would be rejected by a rule nothing asked for, and a half-set pair is **inert** — the
> only reader requires *both* before it does anything different.
>
> **The only reader in Phase 1 is artwork resolution** (§Cover artwork). An app carrying
> `("steam", <appid>)` resolves its two crops **by id** and never enters the fuzzy title matcher;
> an exact id beats a fuzzy title match by construction. The `app_artwork` provenance shape is
> **unchanged** — `provider_ref` simply now carries the appid for these apps. **Nothing in
> scheduling, admission, profile/codec resolution, or the agent wire reads either field.**
>
> Backed by `schema.md` (`apps.external_source`, `apps.external_id`, two `CHECK`s and the partial
> index `apps_external_ref_idx`, **migration 0042**). **`agent-api.md` is byte-identical** — the
> whole Steam library discovery spec deliberately avoids touching the agent contract (spec §14:
> `agent-api.md` appears in no phase's contract row). `signaling.md`, `input.md`,
> `native-client.md` are unchanged. Rollout order, as for UI-P1/UI-P3/UI-P5: **control plane before
> client** — `crud.decodeJSON` sets `DisallowUnknownFields()`, so a client sending either field to
> a control plane without this amendment is a hard `400`. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §4.1, §10, §12 and §13 "Phase 1".

> **Amendment — Steam library discovery, Phase 2 (entitlements). NOT ADDITIVE. Requires Opus +
> explicit human sign-off.** Recorded honestly rather than dressed up as additive, in the same
> idiom as UI-P1 (5) and UI-P4.
>
> **Read the blast radius before the shape.** This introduces an **authorization object** —
> *"which subjects may see and launch which apps"* — and then makes **five existing endpoints
> obey it**. Nothing about that is a new field on a new route:
>
> | endpoint | before | after |
> |---|---|---|
> | `GET /v1/apps` | every enabled app, for every caller | **only apps the caller is entitled to**, for **every role including admin** |
> | `GET /v1/apps/{id}` | `404` iff absent or disabled | non-admin: **`404` also when not entitled**. The pre-existing admin branch is **unchanged** (see below) |
> | `PUT /v1/me/favourites/{app_id}` | `204` / `404` | **`403 forbidden`** when the caller is not entitled |
> | `POST /v1/sessions` | `409`/`503` refusals | **new terminal `403 forbidden`** when the caller is not entitled to `app_id` |
> | `POST /v1/sessions/{id}/swap` | `404`/`409` refusals | **new terminal `403 forbidden`** when the **session owner** is not entitled to the target app |
>
> **A client that reads `GET /v1/apps` and shows what it gets keeps working and needs no change.**
> What changes for a client is that the list can now be *shorter than the catalogue*, and that
> two writes it previously only had to defend against `404`/`409` can now answer `403`. `403` on
> `POST /v1/sessions` and on the swap is a **new terminal status on an existing endpoint** — the
> reason this amendment is not additive, and the reason it is signed off rather than glanced at.
>
> **`GET /v1/admin/apps` is untouched and stays the unfiltered god view.** That is what makes
> filtering `GET /v1/apps` for admins acceptable: nothing becomes unreachable, it moves to the
> route that already means "the whole fleet's catalogue".
>
> **Day one, nothing changes for anybody.** Migration 0043 creates the table **and backfills an
> `('all', granted_by='migration')` row for every existing app in the same transaction**, so the
> filter's first evaluation returns exactly what the unfiltered query returned. That is not a
> convenience: turning filtering on against an empty table blanks **every** user's library on
> **every** deployment simultaneously, and it would ship — the migration applies, the service
> boots, `go-test-db` passes (tests create their own entitlements) and the web build passes.
> **The backfill is the only gate between those two outcomes.** See `schema.md`.
>
> **Four new admin routes**, `RequireAuth → RequireAdmin` like every other admin route, and they
> are the **only** way to widen visibility — which is precisely what lets the list and the launch
> stay filtered for admins too. `GET`/`POST /v1/admin/apps/{id}/entitlements`,
> `DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}`, and
> `GET /v1/admin/users/{id}/entitlements`.
>
> **One new optional request field**, `entitle` on `POST /v1/apps` (`"all" | "none"`, default
> `"all"`). It is the mirror of the backfill: without a default grant, *"I made an app and nobody
> can see it"* becomes the new default experience.
>
> **There is no role bypass anywhere in the enforcement path, and there must never be one.** An
> admin who cannot see something **grants themselves the entitlement**, which is one audited call.
> An `if isAdmin { skip }` arm in the filter or the launch check is the exact shape of the
> client-side-admin-flag defect class `CLAUDE.md` invariant #6 exists to forbid, and it is the one
> code path nobody tests.
>
> **The filtered list is UX. `POST /v1/sessions` is the authorization boundary** — the check runs
> **inside the scheduling transaction, before placement**, so a client that ignores the list and
> posts an app id directly is refused there, and nothing is reserved for a launch that will fail.
>
> Backed by `schema.md` (the `entitlements` table, its two **partial** unique indexes, its shape
> `CHECK`, and the 0043 backfill) and `openapi.yaml` (four paths + the `Entitlement` shapes +
> `AppWrite.entitle`). **`agent-api.md` is byte-identical** — the whole Steam library discovery
> spec deliberately avoids touching the agent contract (spec §14: `agent-api.md` appears in no
> phase's contract row). `signaling.md`, `input.md`, `native-client.md` are unchanged. **Rollout
> order: control plane before client**, and the client re-pin is scheduled **with** this phase
> rather than batched to the end, because the client's library listing narrows here. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §6 and §13 "Phase 2".

> **Amendment — Steam library discovery, Phase 3 (derived tiles + the `launcher` kind).
> Additive, but requires Opus + explicit human sign-off on TWO counts** — it widens a **frozen
> enum** and it adds an app shape whose rules are enforced by a database `CHECK` rather than by
> anything a later reader can renegotiate. No existing field changes meaning, no existing status
> code is removed, and no route is added or removed. **Migration 0044.**
>
> **(1) `AppKind` gains `launcher`: `("game" | "desktop" | "launcher")`.** The Steam provider app
> stays in the user's library once its games are discovered, filed under a Launcher category,
> rather than being hidden (operator decision). Widening an enum is additive **for writers and
> not for readers** — every consumer holds a *closed* set — which is why this needs sign-off
> despite adding nothing.
>
> > **The forward-compatibility consequence, stated plainly.** A client pinned to a protocol
> > **before** this amendment has `AppKind` as a closed two-value union and **will receive
> > `kind: "launcher"`** from a newer server. Nothing crashes: a TypeScript union is erased at
> > runtime, and the library filter's predicate (`kind !== "all" && a.kind !== kind`) simply never
> > matches — so the Launcher tile appears under **All** and under **no segment**. **That is a
> > benign degradation, but it is a degradation**, and it is why the `quasar-client` pin bump is
> > scheduled **with this phase** rather than batched to the end.
>
> **`kind` STAYS PRESENTATION-ONLY, AND THAT PROMISE IS NOW LOAD-BEARING.** A third value invites
> `AND kind = 'launcher'` in a scan query or a launch path. **No server path may branch on
> `apps.kind`.** Discovery is triggered by `library_provider = 'steam'` **and nothing else**;
> gating it on `kind` would turn an additive enum widening into a **semantics change on an
> existing field** — a materially larger sign-off — and would create a failure mode where an
> operator flips a presentation dropdown and a background job silently stops. An admin editor may
> *suggest* `launcher` when `library_provider` is set; it must not enforce it.
>
> **The one exception is the artwork short-circuit, and it stays exactly as narrow as it is.**
> `launcher` joins `desktop` in it (§Cover artwork): a games database has no entry for the Steam
> client, and the evidence is direct — the fuzzy matcher's 7-for-7 failure list on the live
> catalogue is **headed by "Steam (Dev)" matching "Steam Dev Days"**. This is presentation
> deciding presentation, not `kind` acquiring teeth.
>
> **(2) The derived-tile app shape.** `AppListItem` gains **`parent_app_id`** (uuid or null, always
> serialized) and `AdminApp` gains **`origin`** (`"manual" | "discovered"`, read-only) and
> **`library_provider`** (`"" | "steam"`). `AppWrite` accepts `parent_app_id` (tri-state on patch,
> like `runtime_preset_id`) and `library_provider` (explicit `""` valid, like `external_source`) —
> **but never `origin`**, which is provenance the server sets and the Phase 4 reconciler reads.
> Sending it is `400` — enforced by `DisallowUnknownFields()` rather than a field-specific branch,
> so the message is the generic malformed-body one (§Derived tiles).
>
> **`DELETE /v1/apps/{id}` gains a second refusal**, reusing the generic `conflict` code:
> deleting an app that has derived tiles is `409` with the tiles **listed** in
> `error.derived_tiles`, unless the caller sends `?delete_derived=true`. The FK cascade is the
> integrity backstop under that confirmation, not the UX. And **the new constraints answer `4xx`,
> never `500`** — `apps_derived_shape_ck` is `400 validation_failed`,
> `apps_parent_external_uk` is `409 conflict`.
>
> **A derived tile carries identity and presentation only and borrows everything executable from
> its parent at launch.** Its shape is a database `CHECK` (`apps_derived_shape_ck`):
> `runtime_spec = '{}'`, `managed_home = false`, `runtime_preset_id IS NULL`,
> `library_provider = ''`, and a non-empty `external_source` + `external_id`.
>
> > **Why the tile stores no runtime of its own.** Merging at launch rather than flattening at
> > save is what makes an edit to the Steam app — an image bump, a new GPU flag, a new mount —
> > propagate to **every** derived tile with no re-sync and no stale copies. It is the same
> > decision UI-P3 made for runtime presets, for the same reason. It is a `CHECK` and not a
> > convention because **a validated lab-host experiment hardcoded a host path into a tile's
> > `runtime_spec.mounts`**; the constraint exists so that cannot ship, and so it survives an
> > admin editing the row directly.
>
> The tile's contribution to execution is exactly one thing: an env override,
> `STEAM_STARTUP_FLAGS = "-bigpicture -applaunch <external_id>"`, merged over the parent's
> `runtime_spec.env` at dispatch (parent first, tile second, **tile wins** — the same order
> UI-P3 established). **The tile's own resource columns are never read**: admission resolves
> `default_vram_mb` / `default_encode_slots` from the **parent**, because `cb97bfb` is a live
> incident of exactly the opposite and a derived tile is precisely the shape that took.
> `apps_parent_external_uk` makes one tile per `(parent_app_id, external_source, external_id)`
> **fleet-wide**, which is what keeps the catalogue bounded regardless of user count.
>
> **(3) Three `409`s on the launch paths — one widened, two new.** `home_in_use` is **not** a new
> code (P5-01 has emitted it since managed homes shipped); what changes is that it now keys on the
> **home-owning** app rather than on the tile, and that its body carries **`session_id`**.
> `home_not_provisioned` and `parent_app_disabled` **are** new. All three are `409` and all three
> are additive (`409` is already declared on both endpoints and `Error.code` is an open string),
> and §Derived tiles below carries the rules and the client requirement.
>
> **Both new codes reach `POST /v1/sessions/{id}/swap` as well as `POST /v1/sessions`**, and for
> `home_not_provisioned` the swap's constraint is the **narrower** one: a swap is pinned to the
> live session's host and has no placement step, so the parent's home must exist **on that host**
> specifically. A launch can pin to whichever host holds the home; a swap cannot move.
>
> **`parent_app_disabled` is a behaviour change ruled in at review, not a shape the spec asked
> for**, and it is recorded as such rather than as a footnote. **A tile's own `enabled` and its
> parent's `enabled` are ANDed at launch.** The implementation spec's field table lists `enabled`
> under *"lives on the tile"* and genuinely reads the other way — **the contract is the durable
> artifact here, and it is this**. That table says which *row* a field is read **from**; it does
> not say the parent's `enabled` is irrelevant. See §Derived tiles for the reasoning and for what
> a reviewer observed before it was fixed.
>
> Backed by `schema.md` (migration 0044: the five `apps` columns, the widened `apps_kind_check`,
> `apps_derived_shape_ck`, `apps_parent_external_uk`, `apps_external_ref_idx`) and `openapi.yaml`
> (`AppKind`, the new `AppOrigin` / `LibraryProvider`, `AppListItem.parent_app_id`,
> `AdminApp.origin` / `.library_provider`, `AppWrite.parent_app_id` / `.library_provider`,
> `Error.session_id`). **`agent-api.md` is byte-identical** — a derived tile is invisible from the
> agent side by construction, exactly as a runtime preset is: the agent still receives one opaque,
> already-merged `app` object in `session_assign` / `session_swap_app`. `signaling.md`, `input.md`,
> `native-client.md` are unchanged. **Rollout order: control plane before client**
> (`crud.decodeJSON` sets `DisallowUnknownFields()`, so a client sending `parent_app_id` to a
> control plane without this amendment is a hard `400`, not a silent ignore), and the client
> re-pin is scheduled **with this phase** because of the `AppKind` widening above. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §1–§5, §4.5 and §13 "Phase 3".

> **Amendment — Steam library discovery, Phase 4 (discovery, the denylist, and the operator
> setting). Additive, requires sign-off. Migration 0045.** Adds the §Library discovery section:
> **seven new routes** — two **agent-authenticated** (`GET /v1/agent/library/scan-pending`,
> `POST /v1/agent/library/scan-report`) and five **admin** (`GET /v1/admin/library/status`,
> `GET /v1/admin/apps/{id}/library/unpublished`, `GET`/`PUT`/`DELETE` on
> `/v1/admin/apps/{id}/library/rules`) — plus **one field**, `library_discovery_enabled`, on
> `GET`/`PATCH /v1/admin/settings`. **No existing shape, status code, endpoint or behaviour
> changes, and no new error code** (`validation_failed` 400, `unauthorized` 401, `not_found` 404
> and `conflict` 409 are all reused).
>
> **`{id}` on the four `/v1/admin/apps/{id}/library/*` routes must be a library provider, and the
> refusal is `400`, not `404` and never `200`** (§Library discovery). These routes are keyed on
> `(parent_app_id, external_source, external_id)` and the reconciler only reads rules whose parent
> carries `library_provider='steam'`, so a rule written against an ordinary app would store, be
> acknowledged, and be **permanently inert** — a success response for a request that can never have
> an effect, handed to the one operator already hunting for why a rule "isn't working". `400`
> rather than `404` because the app is **real**: those are two different mistakes with two
> different fixes, and collapsing them sends someone looking for a missing app that is sitting
> right there. The check reads **`library_provider`, never `kind`** — §Derived tiles' promise that
> no server path branches on `kind` cuts both ways here, so an app *styled* as a Launcher without a
> provider set must fail it.
>
> **This one really is additive, and the contrast with Phase 2 is the point.** Phase 2 introduced
> an authorization object and then made five existing endpoints obey it; that is why it was
> recorded as breaking and signed off as such. Phase 4 adds a surface and changes nothing that
> already existed. What it *does* is start **writing** the `granted_by='provider'` entitlement
> rows Phase 2 put in the `CHECK` and left unwritten — a value the contract already permitted,
> arriving through a new route, with no shape change anywhere.
>
> **`agent-api.md` IS BYTE-IDENTICAL, and that is the headline architectural result of the whole
> phase rather than an absence worth skipping.** Discovery has to run agent-side — the control
> plane never touches a host filesystem (invariant #1) — so the obvious design is a new WebSocket
> message on the frozen agent contract. It reuses the existing **`/v1/agent/storage/*` pull
> channel** instead, exactly as the #175 GC amendment did, and §7.2 of the spec weighed both
> before choosing:
>
> | | new `agent-api.md` WS message | HTTP pull, here |
> |---|---|---|
> | contract | frozen interface, Opus + sign-off, pin bumps here **and** in `quasar-client` | additive HTTP surface; #175 is the precedent that records `agent-api.md` byte-identical |
> | push vs pull | the control plane must know the agent is connected and hold the correlation | the agent asks when it is ready; **nothing to correlate across a reconnect** |
> | restart | an in-flight scan dies with the socket | a claim is a **database row**; a stale one is reaped by timeout |
> | prior art | none for a long-running batch job | `spawn_gc_reaper` does exactly this shape today |
> | does the agent learn a user | it would have to, or carry an opaque token that amounts to one | **never**, by construction |
>
> The whole feature — a filesystem walk on every user's home on every host, a fleet-wide
> suppression ladder, and per-user entitlement grants and revokes — is implementable with the
> agent contract untouched. `signaling.md`, `input.md`, `native-client.md` are likewise unchanged.
>
> **The agent never learns a user, and that is a guarantee of the interface rather than a property
> of the current implementation.** Neither direction of the pull channel carries a user id, a
> username, or any user-derived field: the job payload is a scan id, an opaque home path, two
> relative roots and two bounds, and the report is a scan id, an `ok` flag and a list of installed
> titles. The control plane holds the `scan_id → (user, app, host)` mapping in `library_scans`
> and resolves it on receipt. `agent-api.md` records the **P2-01 verdict that per-user concerns
> never reach the agent**; this honours it literally, and a change to this surface that put a user
> on the wire would be the wrong change even though the JSON would validate.
>
> **PII: the report shape is closed, and the reason it is closed is `LastOwner`.** Every
> `appmanifest_*.acf` carries a **SteamID64** — a persistent, globally unique, externally
> resolvable identifier for a real person's Steam account. The agent parses with a **key
> allow-list** (`appid`, `name`, `installdir`, `SizeOnDisk`, `StateFlags`) and **never a
> denylist**, because Steam adds keys over time and a denylist leaks every future key by default;
> and the report entry has exactly those five fields, so **there is no field for a sixth value to
> travel in** even if the parser were wrong. Widening either of those two things is the change
> this paragraph exists to make someone stop and think about.
>
> **Two of the five report fields have no consumer, and a reader should not assume otherwise.**
> `install_dir` and `size_on_disk` are **collected, not used**. `install_dir` existed to feed
> launch verification, which operator decision 3 dropped (spec §16.1); `size_on_disk` was never
> consumed by anything. They stay because narrowing a PII containment allow-list buys nothing
> while widening it later means re-touching the one piece of code whose job is to touch as little
> of the manifest as possible. `state_flags` is likewise unread — on the live capture it was `4`
> for all five Valve tools *and* for three of the four real games, so it distinguishes nothing.
>
> **The second-order PII, said out loud.** `library_observations` and the provider-written
> `entitlements` rows are, together, **a per-user record of which games a person has installed**.
> That is inherent to the feature the operator asked for, admins can see it by design (the
> entitlement UI and the "Seen, not published" read both expose it), and it is **new** — nothing
> in Quasar recorded a per-user game inventory before this phase. It is only appids and titles,
> and it cascades away with the user (`ON DELETE CASCADE` on `user_id` throughout), but it is
> worth naming rather than discovering.
>
> **Suppression is a hide, never a delete** (§Library discovery). An `ignore` rule writes the rule
> row, disables the tile, and revokes that tile's `granted_by='provider'` entitlements — three
> things, none of them a `DELETE`, because `apps` cascades to `user_app_favourites` and
> `app_artwork`, so deleting a junk tile destroys **every user's favourite of it and its artwork
> row, irreversibly** — and the next scan re-creates a bare row anyway, because the appid is still
> on disk.
>
> **`library_discovery_enabled` is the master switch and the only switch.** Under operator
> decision 1, auto-publish is the **behaviour**, not a mode: there is no review queue, so a second
> "publish" toggle would only select between publishing and a path that was never built. Two env
> knobs sit beside it and neither is a second switch: **`QUASAR_LIBRARY_SCAN_INTERVAL`** (default
> `6h`; `0` forces discovery dark regardless of the database) and the opt-in, **default-off**
> `QUASAR_STEAM_APPDETAILS_LOOKUP`, which discloses this instance's installed appids to a third
> party — the same trade the artwork work rejected for hotlinking, which is why it is an
> operator's decision and never a default.
>
> **P5 side effect (image management):** flipping `library_discovery_enabled` `false→true`
> **auto-installs** every catalog image with a non-null `library_provider` (the canonical Steam
> image) that is not already installed — idempotent, via the P3 install path (adopt + runtime-preset materialization), then creates the provider app. The flip promises the adoption and the preset, not a pulled image: hosts prepare the image later, through the requirement reconcile, once an enabled app uses it. *(Amendment 45, #690, signed off 2026-10-23.)* A provider image
> that cannot resolve its digest (private registry) stays `digest_unresolved` and is surfaced in
> `GET /v1/admin/images`, never fatal to the setting flip. Disabling discovery does **not**
> uninstall (destructive; an admin uninstalls explicitly). See the image-management P5 spec.
> `GET /v1/admin/images` per-image gains `runtime_preset_id` — the managed preset materialized
> from the manifest `runtime` block at install (`schema.md` migration 0058), null until installed.
>
> **Amendment — admin-libraries (2026-08-01), additive, signed off.** The two env knobs above
> gain **database-settable counterparts** so the admin UI's Steam library page can configure
> them: `instance_settings.library_discovery_interval_minutes` (integer, 15–10080, default 360;
> out-of-bounds `PATCH` is 400 `validation_failed`) and
> `instance_settings.library_discovery_appdetails_enabled` (boolean, default false). Both appear
> on `GET /v1/admin/settings` (always) and are accepted by `PATCH /v1/admin/settings` (absent =
> unchanged, the same pointer-decode rule as `library_discovery_enabled`). **The env vars are
> overrides, not defaults**: when set, `QUASAR_LIBRARY_SCAN_INTERVAL` wins — its `0` = dark
> regardless-of-the-database semantics unchanged — and `QUASAR_STEAM_APPDETAILS_LOOKUP` wins,
> so a privacy-hardened deployment can pin the lookup off in the environment.
> `LibraryStatus.scan_interval_secs` and `.appdetails_lookup` stay the **resolved** values, and
> `LibraryStatus` additionally reports `interval_overridden_by_env`,
> `appdetails_overridden_by_env` (so a UI greys a control the environment pinned) and
> `last_scan_completed_at` (nullable; when the most recent scan finished, the one-glance
> companion to the counters). **No route, status code, or error code changes; `agent-api.md`
> untouched.**
>
> **Amendment — scan observability + backfill (2026-08-01, same-day follow-on), additive,
> signed off.** Two things one idea: make a scan's work **visible** and make it **complete-able**.
> (1) Per-scan outcome counts (`observed, suppressed, created, disabled, granted, revoked,
> rejected, backfilled`) are **stored on the scan row** at reconcile (migration 0048 — rows from
> before it read zero, which a UI presents as "not recorded") and surfaced as
> `LibraryStatus.recent_scans` (last 20 terminal scans, newest first, with `user`/`host` names
> and the failure `error`). Under auto-publish, "nothing appeared" and "nothing ran" were
> indistinguishable to an operator whose library was already fully published; this closes that
> at the per-scan grain, the same failure `inert_reason` closes at the instance grain.
> (2) Reconcile gains a **backfill** step: existing tiles of the scanned parent whose enrichable
> fields are **empty** (`description`, initially) are filled from the same appdetails source the
> suppression rung uses — gated by the **same** appdetails switch (off ⇒ no backfill, no
> third-party call), bounded per scan, and **fill-blanks-only** (a non-empty field is never
> overwritten; operator edits survive every scan). "Scan now" thereby also becomes "fetch
> newly-supported data for tiles I already have" as enrichment grows — no delete-and-rediscover.
> **No route, status code, or error code changes; `agent-api.md` untouched** (the agent's report
> body is unchanged; backfill is server-side reconciliation behaviour).
>
> Backed by `schema.md` (migration 0045: `library_scans`, `library_observations`,
> `library_appid_rules`, and `instance_settings.library_discovery_enabled`) and `openapi.yaml`
> (the seven paths, the `Library*` shapes, and the settings field). **Migration numbering:** the
> spec says 0044 for this phase throughout; Phase 3 shipped first and took 0044, so Phase 4's
> tables land at **0045**. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §7, §8, §9, §10, §11 and §13
> "Phase 4".

> **Amendment — Steam library discovery, the force scan (Phase 4 follow-on). Additive,
> admin-gated, requires sign-off. No migration.** Adds **one route** to §Library discovery —
> `POST /v1/admin/library/scan` — and documents one **behaviour** on an endpoint whose shape does
> not move: a `PATCH /v1/admin/settings` that flips `library_discovery_enabled` **false→true** now
> causes a janitor pass promptly rather than at the next six-hourly tick. **No existing shape,
> status code, endpoint or error code changes** (`validation_failed` 400, `unauthorized` 401,
> `forbidden` 403 and `not_found` 404 are all reused), no new table and no new column. **`agent-api.md` is
> byte-identical**, verified by blob hash against the published Phase 4 contract.
>
> **What this closes is two timers that were never one idea.** Discovery shipped paced by two
> independent six-hour clocks, and **each is anchored to its own process's boot rather than to the
> moment an operator enables the feature**: the control-plane janitor decides when a scan is
> *enqueued*, and the node-agent's poll decides when a queued scan is *claimed*. Enabling discovery
> could therefore take **up to twelve hours** to produce a single tile. And because this is a
> **pull** channel by deliberate design (§Library discovery, "Where it runs, and why it is not a
> WebSocket message"), **the control plane cannot push a scan to an agent** to shorten it — the
> property that bought `agent-api.md` byte-identical is the same property that makes latency the
> operator's problem. Half a day of an unchanged library is indistinguishable from the feature being
> broken, which is precisely the failure `inert_reason` exists to close, arriving through **timing**
> rather than configuration.
>
> **Two changes fix it, and they are one idea rather than two.** First, **the agent's poll drops
> from 6h to 60s**. **Poll cadence is not scan cadence, and conflating them was the defect**: a poll
> is one indexed query against `library_scans` scoped to the calling host, returning an empty list
> almost always, while the expensive half — a filesystem walk over every user's home on every host —
> stays paced by `QUASAR_LIBRARY_SCAN_INTERVAL` exactly as before. That is **agent behaviour, not
> wire shape**: the two payloads, the claim semantics, the bounds and the node-secret auth are all
> untouched, which is why `agent-api.md` does not move and no `quasar-client` pin does either.
> Second, the route below — which is only *worth* having because of the first. A "scan now" button
> in front of a 6h poll would have made an operator wait six hours for their own button.
>
> **`POST /v1/admin/library/scan` bypasses pacing, and never a gate.** It enqueues `pending` scans
> immediately, dropping the janitor's *"no successful scan inside the interval"* recency check —
> **that bypass is the entire point**, because an operator pressing this has a reason the recency
> rule cannot know about (they just installed a game, or just fixed a home mount). Everything the
> janitor *gates* on it still respects **and reports**: the `library_discovery_enabled` switch, the
> `volume` storage provider (§Storage-driver limitation), `QUASAR_LIBRARY_SCAN_INTERVAL=0` as the
> hard kill switch, and the per-home `local` driver filter. A force scan overrides how *often*
> discovery runs, never *whether* an operator allowed it to.
>
> **Inert is a `200` carrying `inert_reason`, not a 4xx**, mirroring `GET /v1/admin/library/status`
> — whose `inert_reason` exists for exactly this — so a client renders one code path for "here is
> what happened" and "here is why nothing did". The server extracts a **shared helper** for the
> reason strings, so the two surfaces cannot drift in wording; an operator reading `queued 0` on the
> button and the sentence on the status panel must not be reading two different stories.
>
> **`eligible` is the non-obvious field and it is contractual.** `queued: 0` with `eligible > 0`
> means *everything is already queued — wait*; `queued: 0` with `eligible: 0` means *your scope
> matched nothing — fix the scope*. **Two zeros with opposite remedies**, and without `eligible` a
> client cannot tell them apart. This is the same class of problem §Storage-driver limitation exists
> for: under auto-publish, silence is ambiguous, so every path through this endpoint says something.
>
> Scoping by `app_id` and/or `user_id` is optional and **an empty body is valid**, meaning
> "everything, now" — the common case and what the admin button sends. A non-provider `app_id` is
> `400`, reusing the rule the four `/v1/admin/apps/{id}/library/*` routes already apply rather than
> inventing a second vocabulary for the same mistake. Double-press is **idempotent**: the open-scan
> unique index is partial on `pending`/`claimed`, so a second press inserts nothing, reports it as
> `skipped`, and is not an error. **Audited as `library.scan.force`**, identifiers and counts only:
> this makes the whole fleet walk every user's home directory on demand, which is exactly the kind
> of action someone later asks *"who did that"* about.
>
> **The on-enable nudge is documented because a client author would otherwise assume the opposite.**
> `PATCH /v1/admin/settings` does not change shape, but flipping `library_discovery_enabled`
> false→true now runs a janitor pass promptly instead of at the next 6h tick; true→true and
> false→false do not, so re-saving a settings form does not re-walk the fleet. The **transition** is
> detected by reading the previous value `FOR UPDATE` in the same transaction as the write, so two
> admins saving concurrently cannot both observe false→true. Left undocumented, a client author
> reasonably assumes enabling is inert until the next tick — which is the wrong expectation, and the
> one this amendment exists to fix.
>
> Backed by `openapi.yaml` (the one new path and the `LibraryForceScan*` shapes). No `schema.md`
> change: the force path writes `library_scans` rows the Phase 4 DDL already defines.

> **Amendment — a fourth `inert_reason`: no app is marked as a library provider. Additive,
> admin-gated, requires sign-off. No migration, no new route, no new field, no new error code and
> no shape change of any kind** — the only thing that moves is the **set of values** the existing
> `inert_reason` string on `GET /v1/admin/library/status` and `POST /v1/admin/library/scan` may
> take, which this document previously enumerated as exactly three. **`agent-api.md` is
> byte-identical**, verified by blob hash.
>
> **This is the first-run state, and it produced total silence on a real deployment.** An operator
> switched `library_discovery_enabled` on and *nothing happened* — no scan rows, no observations,
> no log line beyond the janitor's startup message. The cause was that no app carried
> `library_provider='steam'`, so the janitor's enqueue joined against nothing and matched zero
> rows. That is the **single most likely first-run state**, because an operator naturally flips the
> settings toggle first and only afterwards wonders what else was needed — and §Storage-driver
> limitation's principle already covers exactly this: under auto-publish, *"nothing appeared"* and
> *"nothing ran"* are indistinguishable to an operator, so **the reason has to be surfaced**. Three
> inert causes already were. This fourth one is the one that actually bit.
>
> **It is a REASON, not a gate, and the distinction is contractual.** The three existing causes mean
> no work *may* be done; this one only predicts that the eligibility query will match nothing, which
> stays a **normal, non-error outcome**. Enqueue behaviour does not change, a force scan against
> such an instance is still a `200`, and **zero eligible triples is still not an error**. The
> control-plane janitor likewise *reports* it and carries on with its pass rather than returning
> early — the case where an operator **un**marks their last provider app is precisely the case that
> needs the stranded-scan expiry an early return would skip.
>
> **Ordering is observable and therefore contractual: it is reported LAST of the four.** With the
> switch off *and* no provider app, the reported reason is **the switch**. The three above it are
> instance-level facts that make the provider question moot, and telling someone who has the feature
> switched off that they also have no provider app would send them configuring an app on a control
> plane that would have ignored it anyway. Same rule, same reason, as *"inertness is answered before
> the scope"* above.
>
> **The message names the remedy**, as the non-provider-`app_id` `400` already does: *set Library
> provider to Steam on your Steam app (Identity section of the app editor)*. An operator told only
> that discovery is inert has been moved from silence to a sentence, which is barely an improvement.
> The usual rule still holds — **clients must not parse `inert_reason`**; it is human-readable prose
> rendered verbatim, and only its presence is contractual.
>
> Both admin surfaces answer with the **identical string**, computed by the one shared server-side
> helper the force-scan amendment introduced, and the janitor logs the same reason **once** rather
> than every six hours. Backed by `openapi.yaml` (two description updates; no schema, path, method
> or required-field change, so `TestOpenAPIDrift` sees nothing move — which is correct, and is the
> known limit of that gate rather than a gap in this amendment).

> **Amendment 12 — per-GPU codec sets and codec-aware placement (#296), additive, requires
> sign-off (pre-authorised by the operator 2026-09-22).** The agent now reports a codec set per
> GPU (`agent-api.md` `capacity.gpus[].codecs`), and placement uses it, so a session is only ever
> placed on a GPU that can encode the codec it gets: **`sessions.codec` is always in the placed
> GPU's codec set.** **Additive in shape** — one nullable field on `GPUAvailability`
> (`GET /v1/hosts/{id}/gpus`); `LaunchRequest`, `Session` and `Error` are unchanged, no route is
> added, and no error code is introduced. **The meaning changes are called out where they live:**
> "Rung resolution" drops *"placement is deliberately codec-blind"* — an explicit `stream.codec`
> is now a **codec constraint** applied at placement as a candidacy gate, an Auto launch carries a
> **codec preference** that orders candidate GPUs, and the rung resolves after placement against
> the **placed GPU's** codec set; an explicit codec no free capable GPU can take is
> `503 capacity_exhausted`, one no online capable GPU can take is `503 no_host_available`, and the
> `409 conflict` arm leaves the launch path. "Admission control" and "Codec resolution" are
> reworded to match, and `GET /v1/me/profiles` computes `host_encoder_not_supported` over GPU
> sets. **Backward compatible:** a GPU whose agent reports no per-GPU set inherits the host's
> `codecs`, so a fleet of older agents places and resolves exactly as before; an older control
> plane ignores the per-GPU field and keeps reading the host-level `capacity.codecs`, which is now
> the union over usable GPUs. Persisted by migration **0086** (`schema.md` `gpus.codecs`).

## Conventions
- Base path **`/v1`**. JSON request and response bodies; `Content-Type: application/json`.
- TLS in deployment (architecture: control plane is the public ingress). The web client derives
  the API origin from `location.origin`, mirroring the `signaling.md` rule for the WS URL.
- **Auth:** all endpoints except `/v1/auth/register`, `/v1/auth/login` and *(amendment 102)*
  `/v1/auth/device/start` and `/v1/auth/device/token`, and *(amendment 103)* `/v1/auth/device/redeem`, require
  `Authorization: Bearer <access_token>` (the opaque token from `auth_tokens`, see `schema.md`).
  Missing/invalid/expired/revoked ⇒ `401`.
- **Tokens, never passwords, on the wire** beyond the two auth endpoints (P1-2). The password is
  sent only to register/login over TLS; everything else is bearer-token.
- **Client version (#380, additive):** a bearer-authenticated request MAY carry
  `X-Quasar-Client-Version: <MAJOR.MINOR.PATCH>`. Absent ⇒ no gate (web/legacy behaviour,
  exactly as an omitted `client_version` at login). Present and below the operator floor ⇒
  `426 client_too_old`, enforced in the shared auth middleware. See
  §Client version gate on bearer-authenticated endpoints.
- **IDs** are UUID strings. **Timestamps** are RFC3339/ISO-8601 UTC strings. Enumerations
  (session `state`, `h264_profile`, host `status`, user `role`) use the exact `schema.md` values.
- **Errors** use a uniform body and conventional status codes:
  ```json
  { "error": { "code": "invalid_credentials", "message": "human readable" } }
  ```
  Codes: `validation_failed` (400), `unauthorized` (401), `forbidden` (403), `not_found` (404),
  `conflict` (409, e.g. duplicate email), `session_quota_exceeded` (409, *P2-01* — caller is at
  their per-user concurrent-session limit), `session_not_swappable` (409, *P2-02* — session is not
  in a state that can be app-swapped), `swap_exceeds_reservation` (409, *P2-02* — the new app needs
  more than the session's held reservation), `home_in_use` (409, *P5-01* —
  the caller already has a live session of this managed-home app; the per-(user, app) home is
  single-writer. *Steam library discovery Phase 3:* the key is the **home-owning** app, so a
  derived tile collides with its parent and with its siblings, and the body carries `session_id`,
  the conflicting session — see §Derived tiles), `home_not_provisioned` (409, *Steam library
  discovery Phase 3* — a derived tile was launched by a user who has no home for the **parent**
  app on any host; the tile provisions nothing, so no home is created and no `user_homes` row is
  written. **Also emitted by `POST /v1/sessions/{id}/swap`**, where the constraint is narrower:
  the swap is pinned to the *live session's* host and has no placement step, so the parent's home
  must exist **on that host**), `parent_app_disabled` (409, *Steam library discovery Phase 3* —
  a derived tile was launched or swapped into while the **parent** app it borrows its runtime and
  home from is disabled; the message names the parent, and the caller cannot act on it), 
  `profile_ineligible` (409, *AS10-03* — a user-facing launch selected a stream
  profile that is `ineligible` for the caller's device, or a non-user-facing profile without an
  admin/explicit-override bypass), `profile_not_launchable_for_app` (409, *UI-P5* — the selected
  launch profile is valid and eligible but is not in the app's `launchable_profile_ids` allow-list;
  the caller's menu is stale, so re-read `GET /v1/me/profiles?app_id=…` and re-pick),
  `restart_required` (409, *host-runtime-settings* — a `PATCH` to
  `/v1/admin/hosts/{id}/settings` changed a restart-class knob while the host has live sessions
  but `restart_confirm` was not `true`; includes `{ "live_sessions": N }` in the error body),
  `authorization_pending`, `slow_down`, `access_denied`, `expired_token` (400, *amendment 102* —
  the four answers of the device sign-in poll that are not a token, named and statused as in
  RFC 8628; `slow_down` carries `interval` as a top-level sibling of `error`, §Device sign-in),
  `reauthentication_required` (403, *amendment 102* — device sign-in look-up, approve or deny
  with a bearer token older than 15 minutes or minted by a device sign-in; the remedy is a
  password sign-in, §Device sign-in),
  `match_code_mismatch` (409, *amendment 103* — a pairing approve carried a match code that is
  not the one the redeemed phone shows; the body carries `attempts_left` as a top-level sibling
  of `error`, and the third wrong code denies the pairing, §Reverse QR sign-in),
  `rate_limited` (429), `client_too_old` (426, *P9-08 / #380* — the presented client version is
  below the operator-configured floor; the body carries `min_client_version` (+
  `latest_client_version` when configured) as top-level siblings of the `error` envelope),
  `no_host_available` (503,
  *P2-01* — no online host/GPU can serve the request), `capacity_exhausted` (503, *P2-01* — a
  matching GPU is online but its free encode slots / VRAM cannot satisfy the request right now),
  `host_not_ready` (503, *amendment 11, #260* — a host/GPU that could otherwise serve the request
  is online, and the **only** reason none qualified is a failing evidence-based readiness check;
  the remedy is the host's admin, not the caller),
  `internal` (500). **Retryable:** `no_host_available` *(not one with `reason: home_host_unavailable`, amendment 40, and not one a swap answers, amendment 71)*, `capacity_exhausted`, `host_not_ready`, `rate_limited`
  (and `session_quota_exceeded` / `home_in_use` once one of the caller's sessions ends).
  **`home_not_provisioned` is NOT retryable** — retrying reproduces it forever. It is resolved by
  a user *action* (launch the parent app once, so its home exists), which is why the message names
  the parent rather than saying "try again". **`parent_app_disabled` is not retryable either, and
  is not even resolvable by the caller** — it takes an *operator* re-enabling a different app.
  These two are the only refusals on the API whose remedy lies outside the caller's reach, which
  is exactly why neither is folded into the generic `conflict`.
  *Superseded:* `capacity_unavailable` (409) — the original Phase-1 launch capacity-rejection;
  retained for compatibility but **no longer emitted** (the launch path now returns the more
  specific 503 `no_host_available` / `capacity_exhausted`, see §Admission control). At N=1 it
  never actually fired, since one GPU's generous slots always satisfied the request.
- **Pagination** (list endpoints) is `?limit=&cursor=`; responses carry `{ "items": [...],
  "next_cursor": "<opaque|null>" }`. Generous defaults at N=1; the shape is real.

---

## Authorization — roles & the admin surface

> *Additive, admin-gated amendment (P1-Auth-Enforce). This does not change any
> request/response shape, status code, or endpoint already frozen above — it makes
> explicit the role gate the admin surface always implied (it is "no frozen-interface
> change — additive, admin-gated", as the Library section already notes). Implemented
> in the control plane as `RequireAuth → RequireAdmin` middleware.*

Two roles exist, from `schema.md` `users.role` (`CHECK (role IN ('user','admin'))`):
`user` (default for every `/v1/auth/register` account) and `admin`.

**Normative rule (server-enforced, never UI-gated).** An admin endpoint **MUST**
reject a valid **non-admin** bearer token with `403 forbidden`, independent of which
client made the call. Hiding the admin UI is **never** the access control — the gate
is this server check. Order of checks: missing/invalid token ⇒ `401`; valid token but
insufficient role ⇒ `403`. The `403` precedes any resource lookup, so an admin
endpoint never leaks existence (e.g. a non-admin `PATCH` of any app id is `403`, not
`404`). *(Amendment 102)* A token minted by a device sign-in (`auth_tokens.via_device_sign_in = true`)
has **effective role `user` for every authorization decision**, whatever the account's role. It
is set once, where `RequireAuth` builds the request identity, so every check that reads the role
sees `user`: `RequireAdmin` answers `403 forbidden`, the owner-or-admin checks inside handlers
(`GET`/`DELETE /v1/sessions/{id}`, swap, display, verdict, and every other `canAccess`) grant
only the owner's access, and `GET /v1/apps` serves the user shape. Served shapes keep the real
role: `user.role` in the token response and in `GET /v1/me` (§Device sign-in). *(#380)* The client-version gate sits **between** those two checks — `401`, then
`426 client_too_old`, then `403` — for the same reason the `403` precedes the lookup: each
refusal is decided by the cheapest fact that settles it, and neither tells an unauthenticated
caller anything. See §Client version gate on bearer-authenticated endpoints.

| endpoint | required role | notes |
|---|---|---|
| `POST /v1/apps` | **admin** | create an app — *(UI-P5)* including its `launchable_profile_ids` allow-list |
| `PATCH /v1/apps/{id}` | **admin** | edit an app — *(UI-P5)* including its `launchable_profile_ids` allow-list. **UI-P5 adds no new route**: the allow-list rides these two, which are already `RequireAuth → RequireAdmin`, so a non-admin bearer is `403` before the field is ever looked at |
| `DELETE /v1/apps/{id}` | **admin** | *(admin-delete)* remove an app from the catalog — refuse-if-in-use |
| `GET /v1/admin/apps/{id}/entitlements` | **admin** | *(Steam library discovery Phase 2)* who may see and launch this app — the `all` row first, then the personal grants |
| `POST /v1/admin/apps/{id}/entitlements` | **admin** | *(Phase 2)* grant — `{subject_type, subject_id}`; `409 conflict` if that subject already holds one |
| `DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}` | **admin** | *(Phase 2)* revoke — **scoped to the app in the path**, so an entitlement id belonging to another app is `404`, not a cross-app delete. *(Amendment 23: also ends the sessions it left unentitled.)* |
| `GET /v1/admin/users/{id}/entitlements` | **admin** | *(Phase 2)* **this user's personal grants only** — deliberately *not* the `all` rows they also benefit from; see §Entitlements for why |
| `GET /v1/admin/library/status` | **admin** | *(Steam library discovery Phase 4)* is discovery actually doing anything, **and if not, why** — the switch, the interval, the storage provider, the opt-in lookup, an `inert_reason` and the per-state scan census |
| `POST /v1/admin/library/scan` | **admin** | *(Steam library discovery, force scan)* **"Scan now"** — enqueue `pending` scans immediately, **bypassing the janitor's recency pacing and nothing else**. Optional `app_id` / `user_id` scope; an **empty body is valid** and means everything. Reports `queued` / `skipped` / `eligible` / `inert_reason`; an inert instance is a `200` with the reason, not a 4xx, mirroring `GET /v1/admin/library/status`. A non-provider `app_id` is `400` and a non-existent one `404`, same rule as the four routes below; **inertness is answered before the scope**, so a bad `app_id` on a switched-off instance is that `200`. Idempotent. Audited as `library.scan.force` |
| `GET /v1/admin/apps/{id}/library/unpublished` | **admin** | *(Phase 4)* **"Seen, not published"** — every appid observed under this provider app that has no enabled tile, and which layer suppressed it. A read of one table and a button, not a review queue: nothing waits on it. **`{id}` must be a library provider: `400` for a real app that is not one, `404` only for one that does not exist** |
| `GET /v1/admin/apps/{id}/library/rules` | **admin** | *(Phase 4)* the operator-written layer-2 rules on this provider app. Same `{id}` rule: `400` for a real non-provider app, `404` for a missing one |
| `PUT /v1/admin/apps/{id}/library/rules/{external_id}` | **admin** | *(Phase 4)* **Ignore and un-ignore, one route, two directions** — `rule:"ignore"` suppresses fleet-wide (rule row + disable the tile + revoke its provider entitlements, in one transaction), `rule:"allow"` outranks the built-in denylist. The primary key is the idempotency key, so a repeat is a replace. Audited as `app.library.rule.set` |
| `DELETE /v1/admin/apps/{id}/library/rules/{external_id}` | **admin** | *(Phase 4)* drop a rule, returning the appid to whatever the built-in denylist says about it. Re-enables and disables nothing by itself — the next scan applies the ladder afresh. Audited as `app.library.rule.delete` |
| `GET` / `POST /v1/admin/compat-tools` | **admin** | *(Amendment 56, accreleus/quasar#1066)* the compatibility-tool catalogue with the fleet default / add a GE-Proton release by tag, pinned to its release checksum (§Compatibility tools) |
| `PATCH /v1/admin/compat-tools/{id}` | **admin** | *(Amendment 56)* enable (install on every host) or disable (remove from every host) a tool — refuse-if-in-use (`409 compat_tool_in_use`) |
| `DELETE /v1/admin/compat-tools/{id}` | **admin** | *(Amendment 56)* delete a never-enabled tag row |
| `POST /v1/admin/compat-tools/{id}/force-remove` | **admin** | *(Amendment 56)* emergency pull: clear its mappings and default, disable it, and stop the sessions that mount it |
| `PUT /v1/admin/compat-tools/default` | **admin** | *(Amendment 56)* set or clear the fleet default tool |
| `GET /v1/admin/compat-tools/mappings`, `PUT` / `DELETE /v1/admin/compat-tools/mappings/steam/{external_id}` | **admin** | *(Amendment 56)* the per-game tool mappings, keyed by Steam appid, with `forced` |
| `GET /v1/admin/hosts/{id}/compat-tools` | **admin** | *(Amendment 56)* the tools installed, installing or failed on one host, and its free space |
| `GET /v1/admin/compat-tools/available` | **admin** | *(Amendment 57, accreleus/quasar#1067)* the GE-Proton releases available to install: the shipped recommended list plus the latest releases on github.com, each with its catalogue state; read-only, not audited |
| `GET /v1/admin/runtime-presets`, `GET /v1/admin/runtime-presets/{id}` | **admin** | *(UI-P3)* read the shared runtime presets, each with its `used_by` app list |
| `POST /v1/admin/runtime-presets` | **admin** | *(UI-P3)* create a runtime preset |
| `PATCH /v1/admin/runtime-presets/{id}` | **admin** | *(UI-P3)* edit a runtime preset — takes effect on the **next launch** of every app using it, with no app edit |
| `DELETE /v1/admin/runtime-presets/{id}` | **admin** | *(UI-P3)* delete a runtime preset — **refuse-if-in-use (`409`)**. The admin UI's disabled Delete button is a UX affordance, never the enforcement |
| `GET /v1/admin/stream-profiles` | **admin** | *(AS10-01; prose added UI-P4)* list the encode rungs |
| `POST /v1/admin/stream-profiles` | **admin** | *(UI-P4)* create an encode rung |
| `PATCH /v1/admin/stream-profiles/{id}` | **admin** | *(AS10-01; prose added UI-P4)* edit an encode rung |
| `DELETE /v1/admin/stream-profiles/{id}` | **admin** | *(UI-P4)* delete an encode rung — **refuse-if-listed-by-any-launch-profile (`409`)** |
| `GET /v1/admin/launch-profiles`, `GET /v1/admin/launch-profiles/{id}` | **admin** | *(UI-P4)* read the launch profiles, each with its ordered rungs and its `used_by` list |
| `POST /v1/admin/launch-profiles` | **admin** | *(UI-P4)* create a launch profile — must contain an h264 rung |
| `PATCH /v1/admin/launch-profiles/{id}` | **admin** | *(UI-P4)* edit a launch profile, including reordering its rungs (order **is** preference) |
| `DELETE /v1/admin/launch-profiles/{id}` | **admin** | *(UI-P4)* delete a launch profile — **refuse-if-referenced (`409`)** by any app, the global policy, or any user preference |
| `GET /v1/admin/profile-policy`, `PATCH /v1/admin/profile-policy` | **admin** | *(AS10-03; prose added UI-P4)* read/update the global default launch profile and whether users may override |
| `GET /v1/admin/images` | **admin** | *(image management P1)* the app-image catalog with per-instance install + per-host presence state |
| `POST /v1/admin/images/sync` | **admin** | *(image management P1; P3 adds digest resolution + policy application)* re-fetch the manifest and refresh the cached catalog |
| `POST /v1/admin/images/{id}/install` | **admin** | *(image management P3)* adopt a catalog image; unless `lazy`, it is prepared on each host an enabled app using it is placed on — `409` already-installed / digest-unresolved *(Amendment 36, #658, signed off 2026-10-15.)* |
| `DELETE /v1/admin/images/{id}/install` | **admin** | *(image management P3)* uninstall — drops the adoption; each host keeps the image until the RH05 host image cleanup removes it *(Amendment 36, #658, signed off 2026-10-15.)* |
| `POST` / `DELETE /v1/admin/images/{id}/pin` | **admin** | *(image management P3)* freeze/unfreeze the installed version against every update path — idempotent `204` |
| `POST /v1/admin/images/{id}/update` | **admin** | *(image management P3)* explicit update-now — `200` applied or no-op, `409` if pinned |
| `GET /v1/hosts`, `GET /v1/hosts/{id}` | **admin** | host/capacity oversight |
| `POST /v1/hosts/{id}/drain`, `POST /v1/hosts/{id}/uncordon` | **admin** | *(P3-01)* host lifecycle — cordon a host out of service / return it |
| `DELETE /v1/hosts/{id}` | **admin** | *(admin-delete)* forget an offline host — refuse-if-online-or-in-use |
| `PUT` / `DELETE /v1/admin/hosts/{id}/readiness-overrides/{check_id}` | **admin** | *(amendment 11, #260)* launch on this host despite one named failing readiness check / withdraw that decision — idempotent; `409` when the check is not an overridable block right now |
| `GET /v1/apps`, `GET /v1/apps/{id}` | user | the library — **both reads require auth** *(UI-P1: the list was public until 2026-07-27; see the breaking-change amendment. `favourite` is resolved from the bearer identity, so an anonymous read could not answer it anyway)*. **(Phase 2: both are now entitlement-scoped — the list for every role including admin, the single read for non-admins as a `404`. This is not a role gate and produces no `403`; an entitlement is a per-subject grant, not a role. The unfiltered catalogue is `GET /v1/admin/apps`.)** |
| `GET /v1/sessions/{id}`, `GET /v1/sessions`, `DELETE /v1/sessions/{id}` | **owner or admin** | resource-ownership check (`403` otherwise), not a blanket admin gate |
| `POST /v1/sessions/{id}/swap` | **owner or admin** | *(P2-02)* same ownership check as `DELETE`. **(Phase 2: additionally `403 forbidden` when the **session owner** is not entitled to the target app — keyed on the owner, never on the caller, so an admin swapping someone else's session cannot launder their own entitlements into it)** |
| `PATCH /v1/sessions/{id}/display` | **owner or admin** | *(session-display-update; session-display-stream (approved 2026-08-16) adds external/stream resolution)* live render resolution / UI scale (and, DRAFT, external/encoded resolution) change — same ownership check as `DELETE`/`swap`; best-effort relay to the host agent, no session-state transition |
| `POST /v1/sessions/{id}/stats` | **owner or admin** | *(P4-01)* the client posts its own session's browser telemetry — same ownership check as `DELETE` |
| `GET /v1/admin/sessions/{id}/metrics` | **admin** | *(P4-01)* per-session telemetry read (oversight) |
| `POST /v1/me/devices` | user (self) | *(P4-01)* upsert the caller's own device capability; owner is the bearer identity, never a body field |
| `GET /v1/me/devices` | user (self) | *(AS10-08; **LP-SEC-01**)* read the caller's own devices — **now the full list** (was AS10-08 latest-only); owner is the bearer identity |
| `GET /v1/me/profiles` | user (self) | *(AS10-02; **UI-P4**: now evaluates **launch profiles**, each with its per-rung verdicts; **UI-P5**: optional `?app_id=` narrows the result to that app's allow-list — a convenience, **never the gate**, which is `POST /v1/sessions`)* eligibility + recommendation for the caller's device; owner is the bearer identity |
| `PATCH /v1/me/profile-preferences` | user (self) | *(AS10-03; prose added UI-P4)* the caller's preferred **launch profile**; honoured only while the global policy allows user overrides |
| `GET` / `PATCH /v1/me/ui-preferences` | user (self only) | client UI presentation preferences, synced across the caller's devices. No admin variant exists: these are keyed on the authenticated caller and there is no `{id}` form, so one user's preferences are unreadable by anyone else. |
| `GET /v1/me/highlights` | user (self only) | *(home-rail amendment, 2026-08-05)* the caller's server-ranked home rail, derived from their own session history. No `user_id` parameter and no admin variant. **Entitlement-filtered**, and that filter is load-bearing rather than cosmetic — see below. |
| `GET /v1/me/play-history` | user (self only) | *(Amendment 38, #720)* the caller's own play time, session count and last played per app, derived from their own sessions. No `user_id` parameter and no admin variant. **Entitlement-filtered** like `GET /v1/me/highlights`. |
| `GET` / `PUT` / `DELETE /v1/me/home` | user (self only) | *(Amendment 101, accreleus/quasar#1701)* the caller's effective Home layout, and their own override of it. No `user_id` parameter and no admin variant: an admin sets the default at `/v1/admin/home`, never another user's override. §Home layout |
| `PUT /v1/me/steam-warm` | user (self only) | *(Amendment 39, #759)* the library heartbeat: keeps the caller's warm Steam (a parked session) alive, or starts one when every rule allows. Always `204`, no body. No admin variant. §Warm Steam |
| `GET` / `PATCH /v1/me/region-input` | user (self only) | *(Amendment 49, #845)* the caller's own Region and Input settings, with the install defaults read-only. No admin variant. §Region and Input settings |
| `GET /v1/admin/storage/homes` | **admin** | *(P5-01)* list managed homes (storage oversight) |
| `DELETE /v1/admin/storage/homes/{id}` | **admin** | *(P5-01)* tombstone a home for GC |
| `POST /v1/admin/storage/home-claims/release` | **admin** | *(amendment 15, #379/#347)* release a conflicting managed-home claim whose owner host is gone and which records no location on a host that still exists. Bookkeeping only: no file is moved or deleted. `204`; `400 validation_failed`; `404 not_found`; `409 conflict` (the claim changed since it was read); `409 home_in_use`; `409 claim_not_releasable`. Audited as `storage.home_claim.release` |
| `GET /v1/me/storage` | user (self) | *(P5-01)* the caller's own per-app storage usage |
| `PUT /v1/me/favourites/{app_id}` | user (self) | *(UI-P1)* favourite an app; owner is the bearer identity — no endpoint takes a `user_id`. Idempotent `204`; `404` under the same visibility rule as `GET /v1/apps/{id}`. **(Phase 2: `403 forbidden` when the caller is not entitled — checked *after* the `404`, and applied to every role including admin, because `/v1/me/*` is the user surface by definition)** |
| `DELETE /v1/me/favourites/{app_id}` | user (self) | *(UI-P1)* unfavourite; idempotent **and unconditional** `204` for a well-formed UUID — deliberately never `404` |
| `POST /v1/me/password` | user (self) | *(CP-01)* change the caller's own password; subject is the bearer identity, never a body field. Revokes all active tokens on success — client must re-authenticate |
| `POST /v1/auth/device/start`, `POST /v1/auth/device/token` | **none — public** | *(Amendment 102)* device sign-in start and poll, called by a device that has no token yet; the second deliberate unauthenticated pair after register/login. Start answers only codes; the poll answers a token only for a `device_code` a signed-in user approved. Rate-limited per source address and per `device_code`. §Device sign-in |
| `POST /v1/auth/device/lookup`, `POST /v1/auth/device/approve`, `POST /v1/auth/device/deny` | user (self), **fresh** | *(Amendment 102)* read, approve or deny a pending device sign-in by its `user_code`. The approved device is signed into the caller's own account; no field names another user and there is no admin variant. Needs a bearer token minted in the last 15 minutes and not by a device sign-in, else `403 reauthentication_required`. A device-sign-in token has effective role `user` for every authorization decision, so it is `403 forbidden` on every **admin** route and gets only owner access on owner-or-admin routes (§Authorization). §Device sign-in |
| `POST /v1/auth/device/redeem` | **none — public** | *(Amendment 103)* the phone redeems a pairing's QR secret. It binds the device to the pending pairing and never yields a token by itself; the owner must approve on the screen that started it. The phone then polls `POST /v1/auth/device/token`. §Reverse QR sign-in |
| `POST /v1/auth/device/pairings`, `GET /v1/auth/device/pairings/{id}`, `POST /v1/auth/device/pairings/{id}/refresh`, `POST /v1/auth/device/pairings/{id}/approve`, `POST /v1/auth/device/pairings/{id}/deny` | user (self), **fresh** to start | *(Amendment 103)* start a pairing for the caller's own account, then read, refresh, approve or deny it. Start needs a bearer token minted in the last 15 minutes and not by a device sign-in (else `403 reauthentication_required`). The other four accept only the token that started the pairing; any other token, the same user's included, gets `404`. No field names another user, and there is no admin variant. §Reverse QR sign-in |
| `GET` / `PUT` / `DELETE /v1/admin/home` | **admin** | *(Amendment 101, accreleus/quasar#1701)* the instance's default Home layout, which every user without an override sees. §Home layout |
| `GET /v1/admin/settings` | **admin** | *(LP-SEC-01)* read instance settings (`registration_mode`, `storage_provider`, **`library_discovery_enabled`** *(Phase 4)*, …) |
| `PATCH /v1/admin/settings` | **admin** | *(LP-SEC-01)* update instance settings — how invites are enabled/disabled from the UI. *(Phase 4: also the discovery master switch. Every field is an **optional pointer**, so a `PATCH` that omits one leaves it alone — a plain bool would decode an absent `library_discovery_enabled` to `false` and silently switch discovery off every time an admin changed the registration mode)* |
| `GET /v1/admin/secrets` | **admin** | *(secrets facility)* list the declared secrets + configured/readable/origin + a **masked** hint — never a value |
| `PUT /v1/admin/secrets/{name}` | **admin** | *(secrets facility)* set/replace a secret's value; write-only on the wire, response is the status shape |
| `DELETE /v1/admin/secrets/{name}` | **admin** | *(secrets facility)* clear a stored secret; any declared env-var fallback takes effect again |
| `GET /v1/admin/access-check` | **admin** | *(wizard v2 §S6b)* diagnose **this request's** reachability — cert SAN coverage, fingerprint, days-to-expiry, secure-context state, and whether the origin would pass `/v1/signal`. Reflected `Host`/`Origin` are **length-capped**; `X-Forwarded-Proto`/`Forwarded` are read to detect an upstream-terminating proxy and **may only soften advice, never authorise** |
| `GET /v1/tls/certificate.pem` | **none — public** | *(wizard v2 §S6a)* **the one deliberate exception in this table.** A client that does not yet trust the certificate frequently cannot log in *in order to* fetch it, so auth would make the route useless exactly when it is needed. It serves the **public** half every TLS handshake already transmits, and it is structurally incapable of emitting the key (the response is re-encoded from the parsed leaf's DER) |
| `POST /v1/admin/invites` | **admin** | *(LP-SEC-01)* mint an invite; plaintext code + magic link returned once |
| `GET /v1/admin/invites` | **admin** | *(LP-SEC-01)* list minted invites (never plaintext) |
| `DELETE /v1/admin/invites/{id}` | **admin** | *(LP-SEC-01)* revoke an invite |
| `POST /v1/admin/hosts/enrollments` | **admin** | *(#12/#96)* mint a per-host enrollment token; plaintext returned once |
| `GET /v1/admin/hosts/enrollments` | **admin** | *(#12/#96)* list minted enrollment tokens (never plaintext) |
| `DELETE /v1/admin/hosts/enrollments/{id}` | **admin** | *(#12/#96)* revoke an enrollment token |
| `PATCH /v1/me/devices/{id}` | user (self) | *(LP-SEC-01)* rename / set trust; owner-scoped, `403` on others' |
| `DELETE /v1/me/devices/{id}` | user (self) | *(LP-SEC-01)* revoke — expires that device's tokens; owner-scoped |
| `GET /v1/admin/config/catalog` | **admin** | *(host-runtime-settings)* read the knob catalog |
| `GET /v1/admin/hosts/{id}/settings` | **admin** | *(host-runtime-settings)* read a host's resolved settings + overrides |
| `PATCH /v1/admin/hosts/{id}/settings` | **admin** | *(host-runtime-settings)* update per-host overrides |
| `POST /v1/admin/hosts/{id}/restart` | **admin** | *(host-observability-2)* restart the host's agent (apply pending restart-class config) |
| `GET /v1/admin/hosts/{id}/webtransport` | **admin** | *(amendment 54, accreleus/quasar#1026)* read a host's reported WebTransport endpoint, its override and the resolved endpoint |
| `PATCH /v1/admin/hosts/{id}/webtransport` | **admin** | *(amendment 54)* set or clear the host's public WebTransport URL (edge proxy) |
| `GET /v1/admin/hosts/{id}/console-config` | **admin** | *(CM-01)* read a host's console-mode config + reported capabilities |
| `PATCH /v1/admin/hosts/{id}/console-config` | **admin** | *(CM-01)* update a host's console-mode config |
| `GET /v1/admin/sessions/{id}/trace`, `.../trace/window`, `.../trace/metrics`, `.../trace/events` | **admin** | *(ST-01)* the bounded recent session trace (samples + events + clock) |
| `GET /v1/admin/sessions/{id}/diagnostic-bundle` | **admin** | *(ST-01/ST-06)* the assembled bundle — metadata + clock + aligned series + events + derived windows + classifier verdict + `ingest` rejection counters |
| `GET /v1/admin/sessions/{id}/verdict` | **admin** | *(ST-09)* the **Verdict** alone — state + evidence + reason + window + clock + tier + falsifiers. Observability only; no session authority. Same window parameters and clamps as the bundle |
| `GET /v1/sessions/{id}/verdict` | **owner or admin** | *(ST-09)* the same Verdict for the caller's **own** session — resource-ownership check (`403` otherwise), the same one `DELETE /v1/sessions/{id}` applies; rate-limited per session like the other owner-scoped telemetry routes |
| `POST /v1/admin/sessions/{id}/trace/annotations` | **admin** | *(ST-01)* an operator annotation marker on the trace timeline |
| `POST /v1/admin/sessions/{id}/capture` | **admin** | *(session-capture)* arm ONE bounded observation of a live session — `202` with the `capture_id`. Admin-only and **observability-only**: it moves no session state, and `403` precedes the lookup as everywhere else in this table. `409` busy / not running, `422` unknown or unsupported kind, `501` the host's agent predates captures, `503` its agent is not connected |
| `GET /v1/admin/sessions/{id}/captures/{capture_id}` | **admin** | *(session-capture)* read that capture's stored result — `404` until it arrives, which is the poll signal, not an error |
| `POST /v1/sessions/{id}/trace/events` | **owner or admin** | *(ST-01)* the client posts its own session's browser trace events — same ownership check as `POST .../stats`; `202` on accept |
| `POST /v1/sessions/{id}/trace/clock` | **owner or admin** | *(ST-01/ST-05)* the client posts its own session's client↔host clock-offset estimate — same ownership check as `POST .../stats`; `202` on accept |
| `GET /v1/admin/hosts/{id}/encoder-certification` | **admin** | *(SPT-05)* read a host's encoder-certification verdicts (latest per configuration) |
| `POST /v1/admin/hosts/{id}/encoder-certification/runs` | **admin** | *(SPT-05)* open a certification run (reserve the per-host lock, return the cell plan) |
| `POST /v1/admin/hosts/{id}/encoder-certification/cells` | **admin** | *(SPT-06)* launch one pinned bench cell |
| `POST /v1/admin/hosts/{id}/encoder-certification/cells/{sid}/finalize` | **admin** | *(SPT-06)* derive the verdict from real agent metrics, upsert + teardown |
| `POST /v1/admin/hosts/{id}/encoder-certification/runs/{run_id}/complete` | **admin** | *(SPT-06)* close the run (release the per-host lock) |
| `GET /v1/admin/hosts/{id}/encoder-certification/runs/{run_id}` | **admin** | *(SPT-05)* poll a run's status/progress |
| `GET /v1/admin/jobs` | **admin** | *(jobs framework)* every registered background job with its resolved schedule and run state — **including `managed: false` rows**, work that exists in code but is not adopted, so the page cannot hide what it exists to show |
| `GET /v1/admin/jobs/{job_id}` | **admin** | *(jobs framework)* one job. `{job_id}` is the code-owned dotted id (`artwork.sweep`), **not a uuid** |
| `PATCH /v1/admin/jobs/{job_id}` | **admin** | *(jobs framework)* edit the **admin-owned** half of the schedule (`enabled`, interval, window, timezone, history limit) — code-owned identity is never writable here. **`409 job_unmanaged`** for an unadopted job, **`409 schedule_locked`** when an env override is authoritative, or, for `library.discovery`'s `interval_secs`, whenever a value of 60 or more differs from the reported period *(amendment 28)*, `422 validation_failed` for a value the schedule model refuses, `400 validation_failed` for an **unknown key**. Audited as `job.update` |
| `POST /v1/admin/jobs/{job_id}/run` | **admin** | *(jobs framework)* queue a manual run (`202`) — **bypasses the window, never the job's own gates**. `409 job_already_running` / `409 job_disabled` / `409 job_unmanaged`. `host_id` required for a host-scoped job, refused for an instance-scoped one. Audited as `job.run` |
| `GET /v1/admin/jobs/{job_id}/runs` | **admin** | *(jobs framework)* that job's bounded run history, newest first; optional `host_id` narrows to one target |
| `GET /v1/admin/platform/identity` | **admin** | *(platform-release amendment 1, #104/#106)* what **this** control plane is — stamped version, source commit, build time, and the highest migration version its own binary embeds (`schema_version`, the ADR 0002 ordering key). A read of the running binary; it touches no row |
| `GET /v1/admin/platform/releases` | **admin** | *(platform-release amendment 1, #104/#106)* the release view — installed identities (control plane + every host), available releases newest first with their notes, per-target eligibility carrying a **stable reason identifier**, and faults. Read-only: it applies nothing and **never triggers detection** ("Check now" is `POST /v1/admin/jobs/{job_id}/run`) |
| `POST /v1/admin/platform/apply` | **admin** | *(platform-release apply, amendment 2, #104/#114)* **fleet apply** of one release — the control plane first, then every eligible host in sequence (ADR 0002). `202` with the run. `404 not_found` (no such release); `422 release_below_schema_version`; `409 release_not_offered` / `409 run_active`. Audited as `platform.apply.run` |
| `GET /v1/admin/platform/apply/runs` | **admin** | *(amendment 2)* fleet runs, newest first, with a summary of each run's per-target attempts |
| `GET /v1/admin/platform/apply/runs/{id}` | **admin** | *(amendment 2)* one run with its full per-target attempts. `404 not_found` |
| `POST /v1/admin/platform/apply/runs/{id}/cancel` | **admin** | *(amendment 2)* stop the run **before its next target**; it **never interrupts an in-flight attempt**. Idempotent; `409 run_not_active` on a terminal run; `404 not_found`. Audited as `platform.apply.cancel` |
| `POST /v1/admin/platform/hosts/{id}/apply` | **admin** | *(amendment 2)* **per-host apply** of one release. Body: `release_id`, optional `force` (skip the zero-sessions wait and kill the N sessions running). `202` with the attempt. `404 not_found`; `422 release_below_schema_version`; `409 release_not_offered` / `409 host_not_eligible` (carrying the amendment-1 `EligibilityReason`) / `409 attempt_in_flight` / `409 run_active`; `501 apply_unsupported` when the agent never acks. Audited as `platform.apply.host` |
| `POST /v1/admin/platform/hosts/{id}/revert` | **admin** | *(amendment 2)* **per-host revert** to the previous digests recorded on that host's last succeeded attempt — an apply with an older digest set, not a new wire message, and bounded by ADR 0002 (never above the control plane's release). Optional `force`. `202` with the attempt. `409 nothing_to_revert` / `409 host_not_eligible` / `409 attempt_in_flight` / `409 run_active`; `404 not_found`. Audited as `platform.revert.host` |
| `POST /v1/admin/platform/hosts/{id}/remove` | **admin** | *(amendment 14, #353)* **remove an owned GPU host's** node agent and recovery actor, by `agent-api.md` `host_remove`. Optional `force` (stop the host's sessions rather than refuse). `202` with the host once its recovery actor accepts. `404 not_found`; `409 run_active` / `409 attempt_in_flight` / `409 host_not_eligible` (`host_offline`, `updater_absent`) / `409 host_not_removable` / `409 conflict` (sessions remain without `force`); `501 apply_unsupported`. Does not forget the host: that stays `DELETE /v1/hosts/{id}` once offline. Audited as `platform.remove.host` |
| `POST /v1/admin/platform/developer-apply` | **admin** | *(amendment 14, owner addition on #353)* **developer apply**: an arbitrary digest set to one **owned** target (the control plane or one host), under the namespace allowlist (ADR 0001) and ADR 0002's ordering, recorded as a `kind: developer_apply` attempt. Never offered as a release, never unattended; refused `signature_missing` under `require`. `202` with the attempt. `400 validation_failed`; `404 not_found`; `409 run_active` / `409 attempt_in_flight` / `409 host_not_eligible` / `409 preflight_blocked` / `409 target_not_owned` / `409 image_unresolvable` / `409 namespace_rejected`; `422 release_below_schema_version`; `501 apply_unsupported`. Audited as `platform.apply.developer` |
| `GET /v1/admin/platform/attempts` | **admin** | *(amendment 2)* apply history, newest first — **including control-plane attempts and reverts**. Optional `host_id` narrows to one host; `limit` 1–200, default 50 |
| `POST /v1/admin/platform/release-webhook/test` | **admin** | *(release notifications, amendment 4, #123)* send **one** test notification to the configured webhook. Ignores `release_webhook_enabled` and **records nothing**, so it can never suppress a real notification. A refused delivery is `200` with `ok: false`; only a test with nowhere to send is `400 webhook_not_configured`. Where the notification goes is `PATCH /v1/admin/settings`; the optional signing secret is `PUT /v1/admin/secrets/platform.release_webhook.secret`. Audited as `platform.release_webhook.tested` — outcome only, never the URL |
| everything else (`/v1/me`, `POST /v1/sessions`, …) | user | any authenticated account. *(UI-P5: `POST /v1/sessions` additionally refuses a `profile_id` outside the app's allow-list with `409 profile_not_launchable_for_app` — a per-app configuration rule, not a role check, which is why it is `409` and not the `403` this table's admin rows produce. It is refused for **every** non-admin caller, including one supplying an explicit `stream` override, which carries no role gate here.* ***Phase 2:** `POST /v1/sessions` additionally refuses an app the caller holds no entitlement for with `403 forbidden`. That one **is** `403` and not `409`, because unlike the allow-list it is a statement about the **caller** rather than about the request — and unlike this table's admin rows it is refused for **every** role, admin included)* |

> *(Platform-release amendment 1 adds **no rows** for the release channel or the edge branch. `release_channel` and `release_edge_branch` are instance settings and ride the existing `GET`/`PATCH /v1/admin/settings` rows above — the same reasoning that kept `allowed_origins` off a route of its own. The admin gate they inherit is those rows', not a new one.)*

> *(Platform-release apply, amendment 2 (#104/#114), adds the seven rows above and **nothing
> outside this table**: every apply, revert, cancel and history read is **admin-only and
> server-enforced** by the same `auth.RequireAuth → RequireAdmin` middleware wired per-endpoint at
> route registration that every other admin row here uses. `403` precedes any lookup, so a
> non-admin cannot learn whether a host, a run or a release exists. There is deliberately **no**
> non-admin view of any of it — applying a platform release is an operator action, and the `/admin`
> route gating in the SPA is UX, never the access control.)*

### First-admin bootstrap (decision)
A fresh database has no admin, and `/v1/auth/register` deliberately mints **only**
`role=user` (so the role can never be claimed from the wire). The first admin is
therefore **operator-provisioned**, not "whoever registers first" — on a publicly
reachable fresh instance the latter would let an attacker who races to `register`
seize admin. The control plane, at startup, reads:

- `BOOTSTRAP_ADMIN_EMAIL`, `BOOTSTRAP_ADMIN_USERNAME`, `BOOTSTRAP_ADMIN_PASSWORD`

and, **only when no admin yet exists**, provisions that admin (creating the account,
or promoting an already-registered account with that email). It is idempotent and a
no-op once any admin exists — safe to run on every boot, and serialized by an advisory
lock so concurrently-booting instances cannot create two. Operators rotate/extend admins
thereafter through the admin surface. Leaving the variables unset is valid (no admin is
seeded); a partial set is an operator error.

---

## Auth

> **Amendment 50 — sign-in, registration and password change are refused over plain HTTP (#604), signed off by the operator 2026-10-30. It changes behaviour; `POST /v1/auth/login` and `POST /v1/me/password` gain a documented `403 forbidden`, and the `403` of `POST /v1/auth/register` gains a second code.**

**Transport.** `POST /v1/auth/login`, `POST /v1/auth/register` and `POST /v1/me/password` carry a password, and *(amendment 102)* `POST /v1/auth/device/start` and `POST /v1/auth/device/token` hand out a device secret and a bearer token, and *(amendment 103)* `POST /v1/auth/device/redeem` hands out a device secret, so each is served only under the rule of `POST /v1/setup/claim` (§First-run setup, "Transport", steps 1 and 2): the direct peer is named in `QUASAR_TRUSTED_PROXIES` and every `X-Forwarded-Proto` value it sent is `https`, or, with no such header from a named peer, the request arrived on the control plane's HTTPS listener. There is no loopback exception.

Any other request gets `403 forbidden` before its body is read: no password is compared, no invite is consumed, and nothing is charged to the login rate limit. On `POST /v1/me/password` the bearer middleware runs first, as on every authenticated route (`401`, then `426 client_too_old`, §Client version gate), so a request with no valid token gets `401`, not this `403`. The `message` is written for the person at the form: that the server accepts these only over HTTPS, how to reach it, and that a password or invite code sent this way may have crossed the network in clear and should be changed once the user can sign in over HTTPS. A client shows the `message`. The status is `403`, not `401`, because the session is valid and only the transport is refused: a client that ends its session on a `401` to a bearer request must not end it here. A refusal is logged at `WARN` (`credential-route-plaintext`) with the route and source address, bounded per source as the claim's refusals are; neither the email nor the body is logged.

With `QUASAR_TLS=off` these routes are served only through a proxy named in `QUASAR_TRUSTED_PROXIES`. `BOOTSTRAP_ADMIN_*` does not change that: it creates an admin, who signs in under this rule. `QUASAR_HTTP_REDIRECT=off` does not lift it.

**Not gated.** Other bearer-authenticated routes. A browser signs in only over a secure transport and then calls the origin it signed in on.

**Unchanged by design.** The agent-facing routes (`/agent/ws`, `/v1/agent/*`) and `/health` stay on the plaintext listener. A node agent is not a browser: its encrypted path is the `wss://` URL in the enrollment string (§`POST /v1/admin/hosts/enrollments`), and an operator who gives an agent a `ws://` URL has chosen plain HTTP for that host.

### `POST /v1/auth/register`
*(Amendment 50, #604.)* Served over TLS only; see §Auth, "Transport".

```json
// request — invite_code REQUIRED when registration_mode = invite_only (LP-SEC-01)
{ "email": "a@b.com", "username": "ada", "password": "<plaintext, TLS only>",
  "invite_code": "<opaque, from the magic link>" }
// 201 — role always comes from the invite (or 'user'), never a request field
{ "user": { "id": "<uuid>", "email": "a@b.com", "username": "ada", "role": "user", "created_at": "..." } }
```
Password hashed with **argon2id** (P1-2). `409 conflict` on duplicate email/username. No token is
returned — the client logs in next (keeps register/login flows independent).

> *(LP-SEC-01, additive) The endpoint is gated by the persisted `instance_settings.registration_mode`
> (`schema.md`; set via `PATCH /v1/admin/settings`):*
> - *`closed` **(default on a fresh install)** — register is refused (`403 registration_closed`); the
>   invitation system is off until an admin turns it on.*
> - *`invite_only` — `invite_code` is **required**; it is validated + atomically consumed against
>   `invites` (`schema.md`, single-use `UPDATE … RETURNING`). The created account's `role` is the
>   invite's `role` — **never claimable from the register wire**. The `used_count` bump is rolled back
>   on a `409` duplicate so a `409` never burns a single-use invite.*
> - *`open` — today's behaviour; `invite_code` ignored if present.*
>
> *Errors: generic **`400 invalid_invite`** for all of missing/unknown/expired/exhausted/revoked (no
> oracle); `403 registration_closed` when `closed`. Redemption is **rate-limited** (reuse the login
> limiter). The web form reads the code from the magic link's `?invite=<code>` query param — a user
> never types it. The bootstrap-admin path is unaffected by `registration_mode`.*

### `POST /v1/auth/login`
*(Amendment 50, #604.)* Served over TLS only; see §Auth, "Transport".

```json
// request
{ "email": "a@b.com", "password": "<plaintext, TLS only>",
  // optional, native client only (P9-01); web/legacy clients omit them:
  "client_version": "1.2.0", "contract_version": "p9-01",
  // optional (LP-SEC-01); when present, binds the minted token to this device:
  "device_key": "<client-generated localStorage UUID>" }
// 200
{
  "access_token": "<opaque bearer>",
  "token_type": "Bearer",
  "expires_at": "2026-06-02T12:00:00Z",
  "user": { "id": "<uuid>", "email": "a@b.com", "username": "ada", "role": "user" },
  // optional version advisory (P9-01); both absent ⇒ no floor advertised:
  "min_client_version": "1.0.0", "latest_client_version": "1.3.0"
}
```
The opaque token is stored **hashed** in `auth_tokens` and returned in plaintext exactly once
here. `401 invalid_credentials` on bad password / unknown email / disabled account (no
distinction, to avoid user enumeration).

> *(P9-01, additive) `client_version` / `contract_version` are **optional** request fields a
> native client sends to identify itself; a request without them (every web / Phase-1 client)
> behaves exactly as before. `min_client_version` / `latest_client_version` are **optional**
> response advisories. A client below `min_client_version` SHOULD be hard-gated and one below
> `latest_client_version` soft-warned — but the **enforcement rule is defined in P9-08
> (#236)**; this amendment only specifies the fields. `client_version` is a semver string the
> client owns; `contract_version` is the `protocol/` version tag the client built against.
> **#380 extends the hard gate past login onto every bearer-authenticated endpoint, carried by
> the optional `X-Quasar-Client-Version` header — see §Client version gate on
> bearer-authenticated endpoints. The login shape above is unchanged.***

> *(LP-SEC-01, additive) `device_key` is an **optional** request field. When present, the server
> upserts the `(user_id, device_key)` `user_devices` row and **stamps the minted
> `auth_tokens.device_id`** so the token is revocable per-device (`schema.md`). When absent
> (legacy/native clients), behaviour is exactly as today: the token is minted with `device_id =
> NULL` and is not device-revocable until a device-declaring re-login. The response shape is
> unchanged.*

### Client version gate on bearer-authenticated endpoints

> **Amendment — #380 (P9-08 follow-up), additive, requires sign-off.** P9-08 gates only
> `POST /v1/auth/login`, so a client holding a cached token is never re-checked: raising the
> floor has no effect on it until the token expires. This amendment gives the version a
> carrier on non-login requests so the floor is enforced *server-side* on every
> authenticated call, per the server-enforced-authorization rule in §Authorization.
> **Purely additive: one new OPTIONAL request header, no new endpoint, no new error code
> (`client_too_old` already exists from P9-08), and no change to any existing request body,
> response body, or status code.** `agent-api.md`, `signaling.md`, `input.md` and `schema.md`
> are byte-identical — the header carries no state and nothing is persisted.

**The header.** A client MAY send, on any endpoint that requires
`Authorization: Bearer <access_token>`:

```
X-Quasar-Client-Version: 1.2.0
```

The value is a strict `MAJOR.MINOR.PATCH` semver string the client owns — the same grammar and
the same meaning as `client_version` in the login body (pre-release / build metadata is not
part of the grammar). There is no header twin of `contract_version`; that field stays a
login-only handshake value.

**Normative rule (server-enforced, uniform).** The gate is applied **in the shared auth
middleware** — the same `RequireAuth` layer every bearer endpoint is wired through, exactly as
`RequireAdmin` is the one place the admin role is checked. It is **never** re-implemented per
handler, and no endpoint is exempt. Evaluation order on a bearer request is:

1. missing / invalid / expired / revoked token ⇒ `401 unauthorized` (unchanged);
2. **version gate** ⇒ `426 client_too_old` (this amendment);
3. role gate ⇒ `403 forbidden` (unchanged, §Authorization);
4. handler.

The version gate runs **after** authentication and **before** the role check, so an
unauthenticated caller can never probe the configured floor, and a too-old client gets the
actionable `426` rather than a `403` it cannot act on.

**Gate decision** — identical to login's, given the operator floor `min_client_version`:

| header | floor configured? | outcome |
|---|---|---|
| absent | either | **proceed** — legacy / web client, no gate (same as an omitted `client_version` at login) |
| present, ≥ floor | yes | proceed |
| present, < floor | yes | **`426 client_too_old`** |
| present, any value | no floor | proceed |
| present, **not valid semver** | yes | **proceed** (treated as absent); the server SHOULD log a warning |

> *The malformed case deliberately diverges from login, where an unparseable `client_version`
> is gated. At login the client presents itself once, at a credential boundary, and a refusal
> costs it one retry. On the bearer path the header rides **every** request, so gating a
> malformed value would take a client that is already signed in and, on a single typo or an
> unexpected suffix in its version string, brick every call it makes — including the ones it
> would use to update itself. It also buys nothing: the gate is cooperative, and a client that
> wants to evade it can simply omit the header. So a malformed header is treated as absent and
> logged, not gated.*

**`426` body** — byte-identical to login's `426`, so a client parses it from one place
regardless of which call produced it:

```json
{
  "error": { "code": "client_too_old",
             "message": "client version is below the minimum supported version; please update" },
  "min_client_version": "1.0.0",
  "latest_client_version": "1.3.0"
}
```

`min_client_version` is always present on a `426` (the gate only fires when a floor is
configured); `latest_client_version` appears only when the operator configured one. Both are
top-level siblings of the `error` envelope, matching the login `426` and the login `200`
advisory.

**Client obligation.** A native client SHOULD send the header on every authenticated request
once it knows its own version, and SHOULD treat a `426` from any endpoint the way it treats a
`426` from login: stop, surface the update prompt, and do not retry — the refusal is not
retryable and no other endpoint will answer differently. The web client sends nothing and is
unaffected.

### `POST /v1/auth/logout`
Revokes the presented bearer token (`auth_tokens.revoked_at = now()`). `204`. Idempotent.

### `GET /v1/me`
```json
// 200
{ "user": { "id": "<uuid>", "email": "...", "username": "...", "role": "user", "created_at": "..." } }
```

> Token refresh and "list my active tokens/sessions" are deliberate Phase-2 additions; the
> `auth_tokens` table already supports them. Not in the frozen Phase-1 surface.

### `POST /v1/me/password`
*(Amendment 50, #604.)* Served over TLS only; see §Auth, "Transport".

```json
// request — RequireAuth; the subject is the bearer identity, never a body field
{ "current_password": "<plaintext, TLS only>", "new_password": "<plaintext, TLS only>" }
// 204 — no body
```
*(CP-01, additive)* Self-service change-password. The caller proves possession of the account by
supplying `current_password`, verified against the stored argon2id hash exactly as login does. On
success the password hash is rotated, **all** of the user's active bearer tokens are revoked (log
out everywhere), and **`204`** is returned with no body — the client **must** re-authenticate with
the new password (the bearer used for this call is invalid immediately after the `204`). Errors:
`401 invalid_credentials` if `current_password` is wrong; `400 validation_failed` if `new_password`
fails the password-strength rule (the same length bounds as `/v1/auth/register`). No new field on
any existing shape; reuses the login password-verify path, the registration strength rule, and the
existing token-revocation path. Gated by `RequireAuth` like the other `/v1/me` routes.
*(Amendment 102)* The same success also moves every `approved` device sign-in of the caller to
`expired`, so an approval given before the change cannot be collected after it (§Device sign-in).
*(Amendment 103)* It also moves every live pairing of the caller (`pending`, `redeemed`, `approved`)
to `expired` (§Reverse QR sign-in).

---

## Device sign-in *(Amendment 102, accreleus/quasar-protocol#78, accreleus/quasar#1720; signed off 2026-11-29)*

> **Amendment 102 — device sign-in by QR code, additive, signed off 2026-11-29.** Adds five routes
> under `/v1/auth/device/`, five error codes (`authorization_pending`, `slow_down`,
> `access_denied`, `expired_token`, all `400`, and `reauthentication_required`, `403`), the
> `device_sign_ins` table and the `auth_tokens.via_device_sign_in` column (`schema.md`,
> migration 0120 or the next free number at landing), three audit actions, and one rule in
> §Authorization: a token minted by a device sign-in has effective role `user`. No existing
> request, response or status code changes. `agent-api.md`, `signaling.md` and `input.md` are
> unchanged.

A client with no usable keyboard (a TV) signs in without typing a password. It asks the control
plane for a pair of codes, shows the short one and a QR code, and polls. The user opens the QR
link on a phone where they are signed in (or signs in there first), checks which device is
asking, and approves it. The next poll returns a bearer token for the approving user. The flow is
the OAuth 2.0 Device Authorization Grant (RFC 8628) in this API's conventions: the house error
envelope instead of RFC 8628's flat `{"error": …}`, JSON bodies instead of form encoding, and no
`client_id` or `grant_type`.

Any signed-in user may approve a device, whatever their role, and the device is always signed
into the approver's own account. No request names another account, so no one, an admin included,
can approve a device onto someone else's account.

### The two codes

- **`device_code`** — the device's secret. 32 random bytes from a CSPRNG, base64url without
  padding (43 characters). Returned once, by start, to the device. The control plane stores only
  its SHA-256 (hex), `device_sign_ins.device_code_hash`, the custody model of
  `auth_tokens.token_hash`. It is **never shown to a user, never put in a URL, and never written
  to a log line, an audit record or an error message**. It travels only in the bodies of start's
  response and poll's request.
- **`user_code`** — what the user checks against the screen. **8 characters from the 20-letter
  alphabet `BCDFGHJKLMNPQRSTVWXZ`** (RFC 8628 §6.1: consonants only, so no digit/letter
  confusion such as `0`/`O` or `1`/`I`, and no vowels to spell words), about 34.5 bits. Served
  as two groups of four joined by a hyphen, `BCDF-GHJK`. On input (at most 32 characters) the
  server upper-cases the value and drops hyphens and whitespace; what remains must be exactly 8
  characters from the alphabet, or the request is `400 validation_failed`. Unique over every
  retained row (`schema.md`). Start inserts with `INSERT … ON CONFLICT (user_code) DO NOTHING`
  and draws a new code when no row was inserted, because a unique violation would abort the
  transaction.

### Lifetimes and defaults

| value | default | rule |
|---|---|---|
| `expires_in` | **600 s** (10 minutes) | from start. Both codes die at `expires_at`; an approved sign-in that the device has not collected by then dies too. |
| `interval` | **5 s** | the least time between two polls of one `device_code`, less 1 s of tolerance. Each `slow_down` adds 5 s for that `device_code`, for the rest of its life, up to 60 s. |
| fresh session | **15 minutes** | look-up, approve and deny need a bearer token minted no more than 15 minutes ago, and not by a device sign-in (§Approval needs a fresh normal session). |
| issued token | the login token's lifetime | the token the poll mints expires when a password login's token minted at the same moment would. |
| retention | **1 hour** after `expires_at` | a janitor deletes the row. The audit record outlives it. |

None of these is configurable in this amendment.

### Rate limits

The in-memory limits below are per control-plane instance, as the login limiter is. The source
address is the one the login limiter keys on (`QUASAR_TRUSTED_PROXIES`, `X-Forwarded-For`).

| route | limit | answer when exceeded |
|---|---|---|
| start | **5 per source, then 1 per minute** (token bucket, burst 5, refill 60 s), in memory. The source is the IPv4 address, or **the /64** of an IPv6 address. And **at most 1000 live pending sign-ins** across the instance: rows with `state = 'pending' AND expires_at > now()`. That cap is a soft count (counted, then inserted, not serialised), so concurrent starts may pass it by a few. | `429 rate_limited` with `Retry-After` (delta-seconds). No row is written. |
| poll, by `device_code` | at most one poll per `interval`, less 1 s, counted on the row (`last_polled_at`) against the database's `now()`, so it holds across instances. | `400 slow_down`. |
| poll, unknown `device_code` | **10 per source address, then 1 per 6 s**, in memory. Charged only by a `device_code` that matches no row. | `429 rate_limited` with `Retry-After`. |
| look-up, approve, deny | **5 failed attempts per user per 10 minutes**, in memory. A failure is a well-formed `user_code` that matches no `pending` row. | `429 rate_limited` with `Retry-After`. |

### States

`device_sign_ins.state` is one of `pending`, `approved`, `denied`, `expired`, `issued`:

```
pending ──approve──▶ approved ──poll──▶ issued
   │                    │
   ├──deny────▶ denied  ├──poll, account disabled──▶ denied
   │                    └──expires_at, or the user's password changed──▶ expired
   └──expires_at──▶ (expired, derived)
```

- **The `user_code` makes exactly one transition**: out of `pending`, to `approved`, `denied` or
  `expired`, once. Each written transition is one conditional write (`UPDATE … WHERE user_code =
  $1 AND state = 'pending' AND expires_at > now() RETURNING …`); zero rows means the code is not
  pending, and the request is answered as for an unknown code. Two approvers, or an approve
  racing a deny, cannot both win.
- **The `device_code` yields at most one token**: the poll mints only after its conditional
  write `approved` → `issued` (`WHERE state = 'approved' AND expires_at > now()`) took one row.
  Two concurrent polls cannot both mint.
- **`expired` is derived, not written**, for a row that reaches it from `pending` or by time: a
  `pending` or `approved` row past `expires_at` **is** `expired` for every read and write. The
  only writer of `state = 'expired'` is the password-change sweep (§What it does not do).
- No state leads back to `pending`. A device whose sign-in ended starts again.

### `POST /v1/auth/device/start` — start (unauthenticated, called by the device)
Served over TLS only; see §Auth, "Transport". No bearer token.

```json
// request
{ "device_key": "<client-generated UUID, as login's>",   // REQUIRED
  "device_name": "Living-room TV",                       // REQUIRED, as the device states it
  "platform": "tvos",                                    // REQUIRED, as the device states it
  // optional, as at login (P9-01):
  "client_version": "1.4.0", "contract_version": "p9-01" }
// 200 — Cache-Control: no-store
{ "device_code": "<43-char opaque secret>",
  "user_code": "BCDF-GHJK",
  "verification_uri": "https://quasar.example.com/app/device",
  "verification_uri_complete": "https://quasar.example.com/app/device#code=BCDF-GHJK",
  "expires_in": 600,
  "interval": 5 }
```

- **Validation** (`400 validation_failed`):
  - `device_key`: 1–128 characters.
  - `device_name`: 1–64 characters after trimming, with no character of Unicode category `Cc`,
    `Cf`, `Zl`, `Zp`, `Co` or `Cn` (control, format including bidi overrides, line and
    paragraph separators, private use, unassigned).
  - `platform`: 1–32 characters from `[a-z0-9._-]`.
  - `client_version`, when present: strict `MAJOR.MINOR.PATCH`, each part 1–9 digits
    (`^[0-9]{1,9}\.[0-9]{1,9}\.[0-9]{1,9}$`). Login gates a malformed value; here it is refused,
    because it is stored and shown to the approver.

  The control plane does not check that the name or the platform is true; it cannot.
- **Client version gate**: the same as login. `client_version` below the operator floor is
  `426 client_too_old` with login's body, and no row is written. Absent means no gate.
- **`verification_uri`** is `<base>/app/device`, and **`verification_uri_complete`** is
  `<base>/app/device#code=<user_code>` with the hyphenated `user_code`. The code rides in the
  **fragment**, which a browser never sends, so it reaches no server or proxy log. `<base>` is
  `PUBLIC_BASE_URL` as configured, when it is set (the base `invite_url` uses); otherwise
  `https://` followed by the first `X-Forwarded-Host` value when the direct peer is named in
  `QUASAR_TRUSTED_PROXIES`, else by the request's `Host`. This order differs from the signaling URL's on purpose: the signaling URL
  keeps `Host` on a direct request so LAN access works and believes `X-Forwarded-Host` from any
  peer, because it answers only its own caller. This link is opened on another device, maybe
  outside the LAN, so the configured public base wins even on a direct request, and a forwarded
  host counts only from a named proxy. The device draws the QR code from
  `verification_uri_complete` and shows `verification_uri` and `user_code` as text beside it.
- The row records `requested_ip` (the full source address), `requested_at`, the stated name,
  platform and `client_version`, and `device_key`.
- `429 rate_limited` per §Rate limits. `403 forbidden` per the transport rule.

### `POST /v1/auth/device/token` — poll (unauthenticated, by `device_code`)
Served over TLS only; see §Auth, "Transport". No bearer token. *(Amendment 103)* It also accepts
the `device_code` a pairing redeem returns; how a pairing's states map to these answers is in
§Reverse QR sign-in, "The phone's poll".

```json
// request
{ "device_code": "<the opaque secret from start>" }
// 200 — the sign-in was approved; Cache-Control: no-store; the shape POST /v1/auth/login returns
{ "access_token": "<opaque bearer>", "token_type": "Bearer",
  "expires_at": "2026-12-01T12:00:00Z",
  "user": { "id": "<uuid>", "email": "ada@example.com", "username": "ada", "role": "user" },
  "min_client_version": "1.0.0", "latest_client_version": "1.3.0" }
// 400 — not yet, or never
{ "error": { "code": "authorization_pending", "message": "waiting for the user to approve this device" } }
{ "error": { "code": "slow_down", "message": "polling too fast" }, "interval": 10 }
```

| `error.code` | status | when | the device |
|---|---|---|---|
| `authorization_pending` | 400 | the row is `pending` | polls again after `interval` |
| `slow_down` | 400 | the last poll of this `device_code` was less than `interval` − 1 s ago, whatever the state. The body carries the `interval` now in force (seconds) as a top-level sibling of `error`. | waits that `interval`, and uses it from then on |
| `access_denied` | 400 | the row is `denied`, or it was `approved` and the approving account is disabled (the poll then writes `denied`) | stops; tells the user the request was refused |
| `expired_token` | 400 | the row is `expired` or `issued`, or no row has this `device_code` | stops; offers to start again |
| `validation_failed` | 400 | the body has no `device_code` string | — |
| `rate_limited` | 429 | §Rate limits, unknown `device_code` | waits `Retry-After` |
| `forbidden` | 403 | the transport rule | shows the `message` |

- The four RFC 8628 codes keep RFC 8628's status, `400`, so a device branches on `error.code`
  alone. A device treats any other `4xx` or `5xx` as a failure of this poll, not of the sign-in,
  and polls again after `interval`, except `403`, which ends it.
- An unknown `device_code` is `expired_token`, the same answer as an expired or used one; the
  device's remedy is the same in every case.
- **The throttle comes first, as one conditional write against the database clock, committed on
  its own** (it is not part of the approval transaction below):
  `UPDATE device_sign_ins SET last_polled_at = now() WHERE device_code_hash = $1 AND
  (last_polled_at IS NULL OR last_polled_at <= now() - make_interval(secs => interval_secs - 1))
  RETURNING …`. When it takes no row but a row with that hash exists, the poll is `slow_down`:
  it raises `interval_secs` by 5, or writes nothing when `interval_secs` is already 60, and
  reads nothing else, so a device that polls too fast learns nothing more from that poll,
  approval included.
- **On `approved`** (the throttle write returned the row and its `user_id`), in one transaction,
  in this order:
  1. `SELECT disabled_at FROM users WHERE id = $user_id FOR SHARE`. A disabled account: write
     `approved` → `denied` conditionally, answer `access_denied`, mint nothing;
  2. the conditional write `approved` → `issued`; no row taken ⇒ `expired_token`;
  3. mint the token for the approving user exactly as `POST /v1/auth/login` mints one (opaque,
     stored hashed, returned in plaintext once), with `auth_tokens.via_device_sign_in = true`
     and `user_agent` the poll request's `User-Agent`; upsert the `(user_id, device_key)`
     `user_devices` row and stamp it on `auth_tokens.device_id`, as login does with a declared
     `device_key`.

  **Lock order: the user row, then the sign-in row**, everywhere. The poll's approval
  transaction, approve, and `POST /v1/me/password` all take the user row first. The password
  change takes its user-row lock (`FOR UPDATE`, or the `UPDATE users` that rotates the hash)
  before it revokes tokens and runs the sweep, all in one transaction. So no two of them wait on
  each other in opposite order (no `40P01`). Either the password change commits first, and
  step 2 finds the row `expired`; or the poll commits first, and the password change revokes the
  token it minted.
- **Device row.** A new `user_devices` row has `trusted = false` and takes the stated
  `device_name` as its `name` (the user read it when approving and can rename it). An existing
  row keeps its `name` and its `trusted`.
- `user.role` in the response is the account's real role, as `GET /v1/me` serves it. For every
  authorization decision the token has effective role `user` (§Authorization); the served role is
  not falsified to say so.
- The plaintext token exists only in this response. It is never stored, so an approved sign-in
  whose poll response is lost cannot be collected again: the next poll is `expired_token`, and
  the device starts over.

### `POST /v1/auth/device/lookup` — look-up (authenticated, by `user_code`)
`RequireAuth`, plus a fresh normal session (below).

```json
// request
{ "user_code": "bcdf ghjk" }        // normalised as §The two codes says
// 200
{ "device_sign_in": {
    "user_code": "BCDF-GHJK",
    "account_username": "ada",            // the caller, who would be signing the device in
    "stated_device_name": "Living-room TV",
    "stated_platform": "tvos",
    "stated_client_version": "1.4.0",     // null when the device sent none
    "requested_ip": "203.0.113.7",
    "requested_at": "2026-11-29T09:14:03Z",
    "expires_at": "2026-11-29T09:24:03Z" } }
```

- Answers only for a row that is `pending`. Any other `user_code` (unknown, approved, denied,
  expired, issued) is the same `404 not_found`, and is charged to the caller's failure budget.
- Reading it changes nothing.
- **Order of refusals** on look-up, approve and deny: `401`, then `426` (bearer middleware);
  `403 reauthentication_required`; `429 rate_limited` when the caller's budget is spent; `400
  validation_failed` for a malformed `user_code` (not charged); then the code is looked up and a
  miss is `404`, charged.
- **What a client must show** before it offers Approve: the account it is signed in as
  (`account_username`), for a shared phone; the stated device name and platform, each
  **labelled as stated by the device** (it is not verified) and rendered as isolated plain text
  (`<bdi>`, never as markup); the requesting IP address; the time of the request; and the
  `user_code` with an instruction to check that it matches the code on the device's screen. The
  page says that approving signs that device into this account, and that a user who did not
  start a sign-in on a device in front of them should deny it.
- The look-up does not say whether the device's `device_key` matches one of the caller's
  existing devices. The key is stated by the device, and naming an existing device would lend
  that claim the user's trust.

### `POST /v1/auth/device/approve` · `POST /v1/auth/device/deny` (authenticated, by `user_code`)
`RequireAuth`, plus a fresh normal session (below).

```json
// request (both)
{ "user_code": "BCDF-GHJK" }
// 204 — no body
```

- `approve` moves a `pending` row to `approved` and records the caller as `user_id`; `deny`
  moves it to `denied` and records the caller too. Either is the code's one transition.
- `approve` runs in one transaction: `SELECT … FROM users WHERE id = $caller FOR SHARE`, then a
  re-check that the presented token is still unrevoked (else `401`), then the conditional write.
  A password change that commits first has revoked the token; one that commits after finds the
  row `approved` and expires it.
- A `user_code` that is not `pending` (including one this caller has just approved or denied)
  is `404 not_found`, charged to the failure budget, exactly as look-up. Order of refusals as
  look-up.
- Approving signs the device into **the caller's own account**; no request field names another
  user, and an admin has no variant that signs a device into someone else's account.

### Approval needs a fresh normal session

Look-up, approve and deny each require that the presented bearer token:

1. was **not** minted by a device sign-in (`auth_tokens.via_device_sign_in = false`), so a
   device that was signed in this way cannot sign in further devices; and
2. was minted **no more than 15 minutes ago** (`auth_tokens.created_at`).

Otherwise the answer is **`403 reauthentication_required`**, decided after the `401` and `426`
of the bearer middleware and before the `user_code` is read (so it charges nothing). The web
page then sends the user through the normal sign-in, keeping the code, and comes back to it.

Any token minted on the strength of a device-sign-in token, by a refresh or an exchange should
one ever exist, carries `via_device_sign_in = true` too.

### What it does not do, and how it meets account security

- **It never creates an account.** A device sign-in signs a device into an account that exists,
  the approving user's. It is unaffected by `registration_mode`: it works on a `closed`
  instance, it consumes no invite, and no request field can choose a role or a user.
- **No admin power.** A token with `via_device_sign_in = true` has effective role `user` for
  every authorization decision, set once where the request identity is built (§Authorization):
  admin routes answer `403 forbidden`, and owner-or-admin routes grant only owner access. An admin who approves a TV gets
  a TV that streams, not one that can mint invites, enrollment tokens or secrets, or open
  registration: credentials that would outlive revoking the TV.
- **Device binding** (LP-SEC-01) is exactly as for a password login that declares a
  `device_key`; that is why `device_key` is required here. The device appears in
  `GET /v1/me/devices` like any other.
- **Revocation.** The token is an ordinary `auth_tokens` row. `DELETE /v1/me/devices/{id}`
  revokes it, `POST /v1/auth/logout` from the device revokes it, and `POST /v1/me/password`
  revokes it with every other token. **`POST /v1/me/password` also moves every `approved` row
  of the caller to `expired`**, in the transaction that first locks the user row and then
  revokes the tokens, so an approval given before a password change cannot be collected after it (lock
  order: §poll, "On `approved`").
- **A disabled account** cannot look up or approve (its tokens are refused). An approval whose
  account is disabled before the poll moves to `denied`, and the poll answers `access_denied`
  with no token.
- **Deleting the user** deletes their rows (`ON DELETE CASCADE`); the device's next poll is
  `expired_token`.

### Audit

Three `admin_activity` actions, all severity `info`, `target_type = "device_sign_in"`,
`target_id` the row's `id`:

| action | written when | `actor_user_id` |
|---|---|---|
| `device_sign_in.approved` | approve succeeds | the approving user |
| `device_sign_in.denied` | deny succeeds | the denying user |
| `device_sign_in.issued` | the poll mints the token | the approving user |

`details` is `{ "stated_device_name", "stated_platform", "requested_ip" }`, and on `issued` also
`"device_id"` (the `user_devices` row). **Neither code and no token is ever recorded.** Expiry,
unknown codes, refused polls and a denial by a disabled account write no audit row.

### The web page `/app/device`

The user area serves the approval page at `/app/device`. It reads `code` from the fragment
(`#code=…`), or lets the user type it, and then removes it from the address bar
(`history.replaceState`). It signs the user in first when they are not, and again on
`403 reauthentication_required`, keeping the code across the sign-in. It calls look-up, shows
what §look-up requires, and offers Approve and Deny. It calls nothing else.

### Security notes

- **Remote phishing** (RFC 8628 §5.4). Anyone can start a sign-in and send someone the link.
  The defences are the ones above: the user must check the code against a screen in front of
  them, the page shows the account, the requesting IP and the stated device, approval needs a
  fresh session, a phished token has no admin power, and every approval is audited and
  revocable from device management.
- **Guessing a `user_code`** gains an attacker, who must hold a fresh session of their own,
  the chance to sign a stranger's device into the attacker's account. With at most 1000 pending
  codes in a space of 20⁸ ≈ 2.6 × 10¹⁰ and 5 failures per account per 10 minutes, the chance per
  account per day is about 3 × 10⁻⁵. The budget is in memory, **per instance and per account**:
  N control-plane instances multiply it by N, and on an instance with open registration an
  attacker who makes many accounts multiplies it by their number.
- **The `user_code` in the QR link** rides in the fragment, so no server or proxy log sees it,
  and the page clears it from the address bar. It is short-lived, single-use and useless without
  a fresh session; it is never a credential for the device. The `device_code` never appears in a
  URL.

## Reverse QR sign-in *(Amendment 103, accreleus/quasar-protocol#80, accreleus/quasar#1727; signed off 2026-11-29)*

> **Amendment 103 — reverse QR sign-in for phones and tablets, additive, signed off 2026-11-29.**
> Adds six routes: five under `/v1/auth/device/pairings` for the signed-in screen and
> `POST /v1/auth/device/redeem` for the phone. The phone polls on amendment 102's
> `POST /v1/auth/device/token`, which now also accepts the `device_code` a redeem returns. Also
> adds the `device_pairings` table (`schema.md`, migration 0121 or the next free number at
> landing), four audit actions, the web page `/app/device-pair`, and one error code,
> `match_code_mismatch` (409). No existing request, response or status code changes. `agent-api.md`, `signaling.md` and
> `input.md` are unchanged.

Amendment 102 runs one way: the device with no keyboard shows the code, and a signed-in device
approves it. A phone or tablet has a camera, so it runs the other way. A signed-in web client or
desktop app starts a **pairing** for its own account and shows a QR code. The phone scans it in
Photon and **redeems** it, sending its `device_key`, name, platform and `client_version`. The
phone shows a 4-digit match code. The screen that showed the QR code shows the phone and asks
the user to type that match code, then approve or deny. The phone polls, and on approval it gets
the same token as amendment 102.

Everything this section does not restate is amendment 102's (§Device sign-in): the token mint,
`auth_tokens.via_device_sign_in`, effective role `user` for every authorization decision, device
binding, revocation, the input validation, `Cache-Control: no-store`, the fragment-carried code,
the lock order (the user row, then the sign-in row), and the poll's throttle and answers. Any
signed-in user may pair a device, whatever their role. The device is always signed into the
account that started the pairing. No request names another account, so no one, an admin
included, can pair a device onto someone else's account.

### Confirmation is mandatory

**A redeem never yields a token.** It only binds one device to the pending pairing. The token
needs the owner's Approve, sent from the screen that showed the code (the bearer token that
started the pairing), **carrying the match code that the redeemed phone shows**. The server
compares it; the screen is never told the code. So a screenshot, a photo or a shoulder-surfed QR
code yields at most a bound pairing: the copier's phone shows the match code, and the owner,
holding a different phone, has no code to type.

### The two secrets

- **`pairing_secret`**, the QR secret: 32 random bytes from a CSPRNG, base64url without padding
  (43 characters, 256 bits). It is scanned, not typed, so it is long. It is returned only to the
  screen, in the start and refresh responses, and travels only inside the QR URL's fragment and
  the redeem request's body. The control plane stores only its SHA-256 (hex),
  `device_pairings.qr_secret_hash`. It is **never written to a log line, an audit record or an
  error message**.
  - **It lives 60 s** (`qr_expires_at`), and never past the pairing's `expires_at`. While the
    pairing is `pending`, the screen refreshes it (`…/refresh`). A refresh replaces the hash, so
    the previous secret is dead at once.
  - **It is redeemed once.** The hash stays on the row after the redeem, so a later redeem with
    the same secret is recognised: it fails, and the screen is told (§One redeem).
- **`device_code`**, the phone's secret: exactly amendment 102's `device_code` (32 bytes, stored
  as `device_code_hash`, never shown or logged). The redeem response returns it once, to the
  phone, which polls with it.

### The QR payload

The QR code holds one `https` URL:

```
https://quasar.example.com/app/device-pair#pair=<pairing_secret>
```

`<base>` is an `https` origin with no path: scheme, host and optional port. When
`PUBLIC_BASE_URL` is set, it is that URL's scheme, host and port, and any path is dropped; if its
scheme is not `https`, start refuses with `409 conflict` and a message for the admin saying that
phone pairing needs `PUBLIC_BASE_URL` to be an `https` URL (a phone could not redeem against
plain HTTP, §Auth "Transport"). Otherwise `<base>` is `https://` followed by the first
`X-Forwarded-Host` from a peer named in `QUASAR_TRUSTED_PROXIES`, else by the start request's
`Host`. The secret rides in the **fragment**, which a browser never sends, so it reaches no
server or proxy log.

- **Photon recognises** a URL whose scheme is `https`, whose path is exactly `/app/device-pair`,
  and whose fragment is exactly `pair=` followed by 43 base64url characters. The URL's origin is
  the instance it redeems against, at `<origin>/v1/auth/device/redeem`. Before the first redeem
  against an origin it has not used before, Photon shows the host and asks the user to confirm
  it, because a QR code can name any server. Photon treats any other URL as not a pairing code.
- **A camera app that is not Photon** opens the URL in the browser. The browser requests
  `/app/device-pair`, without the fragment. That page is static: it says to open Photon on this
  phone, choose "Scan a code" and scan the code on the screen again, and it links to where to get
  Photon. It clears the fragment from the address bar (`history.replaceState`) and never reads,
  stores or sends the secret. A browser on the phone never redeems.

### Lifetimes and defaults

| value | default | rule |
|---|---|---|
| pairing `expires_at` | **600 s** after start | never moved. At it, a pairing in any live state dies; an approved pairing the phone has not collected dies too. |
| `pairing_secret` | **60 s** | from start or the last refresh, capped at `expires_at`. |
| screen poll interval | **2 s** | the `interval` in the pairing. The screen shows a redeem within about 2 s. |
| phone poll interval | **5 s** | amendment 102's `interval` and `slow_down` rules, on the pairing row. |
| fresh session | **15 minutes** | start needs a bearer token minted no more than 15 minutes ago, and not by a device sign-in (amendment 102's rule). |
| issued token | the login token's lifetime | as amendment 102. |
| retention | **1 hour** after `expires_at` | a janitor deletes the row. It writes no state. The audit record outlives the row. |

None of these is configurable in this amendment.

### Rate limits

The in-memory limits are per control-plane instance, as amendment 102's are. A source is an IPv4
address or the /64 of an IPv6 address.

| route | limit | answer when exceeded |
|---|---|---|
| start | **5 per user, then 1 per minute** (token bucket, in memory), and **at most 3 live pairings per user** (the *live* predicate, §States). That cap is a soft count. | `429 rate_limited` with `Retry-After`. |
| refresh | **one per 10 s per pairing**, counted on the row (`qr_issued_at`) against the database's `now()`. Checked after the state: a pairing that is not `pending` is `409` first. | `429 rate_limited` with `Retry-After`. |
| screen poll | **120 per user per minute**, in memory. | `429 rate_limited` with `Retry-After`. |
| redeem, failures | **10 per source, then 1 per 6 s**, in memory. **The redeem looks the secret up first**: one that binds a live `pending` pairing, or contests a `redeemed` or `approved` one, is never refused by this limit and is not charged, so many phones behind one carrier-grade NAT can still pair. Every other redeem (no row, an expired secret, an ended pairing) is charged, and once the source's budget is spent it is answered `429` instead of `400 expired_token`. | `429 rate_limited` with `Retry-After`. |
| approve, wrong match code | **3 per pairing**, counted on the row (`match_attempts`). The third wrong code denies the pairing. | `409 match_code_mismatch`, then `denied`. |
| phone poll | amendment 102's: `slow_down` per `device_code` on the row, and its limit on unknown codes. | as amendment 102. |

### States

`device_pairings.state` is one of `pending`, `redeemed`, `approved`, `denied`, `expired`,
`issued`:

```
pending ──redeem──▶ redeemed ──approve──▶ approved ──poll──▶ issued
   │                   │                     │
   ├──deny (cancel)─▶ denied ◀──deny────────┤
   │                   ├──second redeem────▶ denied (contested)
   │                   ├──3rd wrong match code──▶ denied (match_failed)
   │                   │                     ├──second redeem──▶ denied (contested)
   │                   │                     └──poll, account disabled──▶ denied
   └── expires_at, the starting token ending, or the owner's password changed,
       from any live state ──▶ expired
```

- **Live.** A pairing is *live* when all of these hold, and only then:
  ```sql
  p.state IN ('pending','redeemed','approved')
  AND p.expires_at > now()
  AND EXISTS (SELECT 1 FROM auth_tokens t
              WHERE t.id = p.started_by_token_id
                AND t.revoked_at IS NULL AND t.expires_at > now())
  ```
  Every read, every conditional write and the per-user cap use this one predicate.
- Every transition out of a live state is one conditional write: `UPDATE device_pairings p SET …
  WHERE p.id = $1 AND p.state = <from> AND <live> RETURNING …` (for a redeem, `WHERE
  p.qr_secret_hash = $1 AND p.state = 'pending' AND p.qr_expires_at > now() AND <live>`). Zero
  rows means the move lost.
- **The `pairing_secret` makes exactly one successful redeem**: `pending` → `redeemed`, once.
- **The `device_code` yields at most one token**: `approved` → `issued`, once, as amendment 102.
- A row in `pending`, `redeemed` or `approved` that is not live **is** `expired` for every read
  and write: past `expires_at`, or its starting token revoked (logout, device revocation, a
  password change) or past its own `expires_at`. That `expired` is derived and never written, so
  no revocation path needs a hook here. The only writer of `'expired'` is the password-change
  sweep. A disabled account is not in this list: its tokens are refused, so it cannot approve,
  and the phone's poll denies its pairing (`account_disabled`).
- `denied` records why, in `denied_reason`: `owner` (Deny on the screen, also a cancel of a
  pending pairing), `contested` (a second redeem), `match_failed` (the third wrong match code),
  or `account_disabled` (at the phone's poll).
- No state leads back to `pending`. A screen whose pairing ended starts a new one.

### One redeem

A redeem whose secret matches a row (`qr_secret_hash`), but whose row is not a `pending` row
with a live secret, fails with `400 expired_token`. **Only a row that was redeemed
(`redeemed_at IS NOT NULL`) can be contested**:

- **`redeemed` or `approved`** (live): the redeem also **contests** it, in one conditional
  write. The row moves to `denied` with `denied_reason = 'contested'`, and the contest
  (`contested_at`, plus the second device's stated name, platform and source address) is
  recorded. Neither device gets a token. Not charged to the redeem limit.
- **`denied`, `expired` or `issued`, and redeemed before**: no state changes. The contest is
  recorded and audited only if the row has none yet. Charged to the redeem limit. On an `issued`
  row this is the case where a token already went to the first phone: the screen warns and
  offers to revoke that device (§poll from the screen).
- **Never redeemed** (`redeemed_at IS NULL`: a pending row whose secret expired, a cancelled or
  password-swept pending row): a plain `expired_token`, charged, recording nothing.

A secret that matches no row (never issued, or replaced by a refresh) is `expired_token` too,
charged, and contests nothing.

The rule fails closed. When two devices hold the same code, the control plane cannot tell which
one is the owner's, so neither is signed in.

### `POST /v1/auth/device/pairings` — start (signed-in screen)
`RequireAuth`, plus a fresh normal session (amendment 102's rule, else
`403 reauthentication_required`).

```json
// request: no body; any body is ignored
// 201 — Cache-Control: no-store
{ "pairing": { "id": "<uuid>", "state": "pending", "account_username": "ada",
               "expires_at": "2026-11-29T09:24:03Z", "interval": 2,
               "device": null, "match_attempts_left": 3, "contest": null,
               "issued_device_id": null, "denied_reason": null },
  "qr": { "url": "https://quasar.example.com/app/device-pair#pair=<43-char secret>",
          "expires_at": "2026-11-29T09:15:03Z" } }
```

- The pairing belongs to the caller (`user_id`) and to **the bearer token that started it**
  (`started_by_token_id`). Only that token can read, refresh, approve or deny it. Any other
  token, the same user's included, gets `404 not_found`, the answer for a pairing id that does
  not exist. That makes "the screen that showed the code" exact.
- **Client rule.** The web client keeps one token for all its tabs, and a sign-in in another tab
  replaces it. So the pairing screen copies its bearer token into memory at start and uses that
  copy for every call on the pairing, for the pairing's whole life. On `404` it says the pairing
  is no longer available (it may have expired and been cleaned up, or been started in another
  session) and offers to start a new one. *(Amendment 107, accreleus/quasar#1753: a `404` also
  follows the pairing sweep, so "started in another session" alone was wrong.)*
- `409 conflict` when `PUBLIC_BASE_URL` is set and not `https` (§The QR payload).
- `qr` is the only place the secret appears. The screen draws the QR code from `qr.url` and
  keeps it client-side. No later read returns it.
- `429 rate_limited` per §Rate limits.

### `GET /v1/auth/device/pairings/{id}` — poll from the screen
`RequireAuth`; the starting token only.

```json
// 200 — after a redeem
{ "pairing": {
    "id": "<uuid>", "state": "redeemed", "account_username": "ada",
    "expires_at": "2026-11-29T09:24:03Z", "interval": 2,
    "device": {
      "stated_device_name": "Ada's iPhone",
      "stated_platform": "ios",
      "stated_client_version": "1.4.0",     // null when the phone sent none
      "requested_ip": "198.51.100.23",
      "redeemed_at": "2026-11-29T09:14:41Z" },
    "match_attempts_left": 3,
    "contest": null,                        // or { stated_device_name, stated_platform, requested_ip, contested_at }
    "issued_device_id": null,               // the user_devices id once issued
    "denied_reason": null } }
```

- `state` is the effective state: a live row past `expires_at` reads `expired`.
- `device` is `null` until the redeem. **It never carries the match code**: the owner reads that
  from the phone. `contest` is `null` unless a second redeem happened. `issued_device_id` is the
  `user_devices` row the token was bound to, once `issued`.
- **What the screen must show** while `redeemed`: "<stated name> wants to sign in to
  <account_username>"; the stated name and platform, **labelled as stated by the device** and
  rendered as isolated plain text (`<bdi>`); the source address; the redeem time; a field for
  the 4-digit code shown on the phone, with the instruction that a user who has no such code on
  the phone in their hand should deny; Approve and Deny.
- On `denied`: for `contested`, it says a second device scanned the code, shows the contest's
  stated name and address, and offers to start again; for `match_failed`, it says the code was
  wrong three times.
- On `issued` with a `contest`, it says: "Another device scanned the code after you signed in
  the phone whose code you typed; that device got nothing. Revoke only if you typed a code from a
  device that isn't yours." It offers Revoke for `issued_device_id`
  (`DELETE /v1/me/devices/{id}`), with a link to device management.
- Reading it changes nothing.

### `POST /v1/auth/device/pairings/{id}/refresh` — a new QR secret (screen)
`RequireAuth`; the starting token only.

```json
// 200 — Cache-Control: no-store
{ "qr": { "url": "https://quasar.example.com/app/device-pair#pair=<new secret>",
          "expires_at": "2026-11-29T09:16:05Z" } }
```

Only while the pairing is `pending` and not expired, else `409 conflict`; then, if the last
secret was issued less than 10 s ago, `429 rate_limited` with `Retry-After`. It replaces
`qr_secret_hash`, `qr_issued_at` and `qr_expires_at` in one conditional write, so the previous
secret no longer redeems. The screen refreshes about 10 s before `qr.expires_at`. A refresh that
would end after `expires_at` is capped at it, and the screen offers a new pairing once it passes.

### `POST /v1/auth/device/pairings/{id}/approve` · `…/deny` (screen)
`RequireAuth`; the starting token only.

```json
// approve request
{ "match_code": "4721" }                 // REQUIRED, exactly 4 digits, as the phone shows it
// deny request: no body; any body is ignored
// 204 — no body (both)
// 409 — approve with a wrong code; the pairing stays redeemed while attempts remain
{ "error": { "code": "match_code_mismatch", "message": "that code does not match the phone" },
  "attempts_left": 2 }
```

- `approve` runs in one transaction, in amendment 102's lock order:
  1. `SELECT … FROM users WHERE id = $caller FOR SHARE`, then a re-check that the presented
     token is still unrevoked (else `401`);
  2. `SELECT … FROM device_pairings WHERE id = $1 AND started_by_token_id = $token FOR UPDATE`
     (no row ⇒ `404`); a row that is not live and `redeemed` ⇒ `409 conflict`;
  3. compare `match_code` with the row's in constant time, and write under that lock:
     - **match**: the conditional write `redeemed` → `approved`, `204`;
     - **mismatch**: the conditional write `match_attempts = match_attempts + 1`, and in the
       same write `state = 'denied'`, `denied_reason = 'match_failed'` when that makes it 3.
       It answers `409 match_code_mismatch` with `attempts_left = 3 − match_attempts`, taken
       from the write's `RETURNING`, as a top-level sibling of `error` (`0` when the pairing is
       now denied).

     Either conditional write is `WHERE id = $1 AND state = 'redeemed' AND <live>`. If it takes
     no row, the approve re-reads the row and answers `409 conflict`.

  A malformed `match_code` (not 4 digits) is `400 validation_failed` and is not counted. Approve
  needs no fresh session beyond start's: the pairing lives 10 minutes and only its starting
  token can approve it.
- `deny` moves `pending`, `redeemed` or `approved` → `denied` with `denied_reason = 'owner'`. On
  `pending` it is the screen's cancel. On `approved` it withdraws an approval the phone has not
  collected yet.
- A pairing not in a state the move accepts, or expired, is `409 conflict`.

### `POST /v1/auth/device/redeem` — redeem (unauthenticated, called by the phone)
Served over TLS only; see §Auth, "Transport". No bearer token.

```json
// request
{ "pairing_secret": "<43 chars from the QR fragment>",
  "device_key": "<client-generated UUID, as login's>",   // REQUIRED
  "device_name": "Ada's iPhone",                         // REQUIRED, as the device states it
  "platform": "ios",                                     // REQUIRED, as the device states it
  "client_version": "1.4.0",                             // optional, as amendment 102's start
  "contract_version": "p9-01" }                          // optional
// 200 — Cache-Control: no-store
{ "device_code": "<43-char opaque secret>",
  "match_code": "4721",
  "expires_in": 540,
  "interval": 5 }
```

- **Order**: validation, the client version gate, then the secret is looked up; the redeem
  limit applies only to a redeem that did not bind or contest (§Rate limits).
- **Validation** (`400 validation_failed`): `pairing_secret` exactly 43 base64url characters;
  `device_key`, `device_name`, `platform` and `client_version` exactly as amendment 102's start.
- **Client version gate**: as amendment 102's start (`426 client_too_old`, nothing written).
- **On a live `pending` pairing with a live secret**: the conditional write moves it to
  `redeemed` and records the device (`device_key`, stated name, platform and `client_version`,
  `requested_ip`, `redeemed_at`), a new `device_code_hash`, and a `match_code` of 4 digits from a
  CSPRNG. `expires_in` is the seconds left until the pairing's `expires_at`.
- **The phone shows `match_code`** and tells the user to type it on the screen that showed the QR
  code. It then polls.
- **Otherwise** `400 expired_token`, with the contest rule of §One redeem when the secret matches
  a row. The answer is the same whether the secret was never issued, replaced, expired or already
  used.
- `429 rate_limited` per §Rate limits. `403 forbidden` per the transport rule.

### The phone's poll: `POST /v1/auth/device/token`

Amendment 102's poll, unchanged in shape. It looks a `device_code` up among device sign-ins and
then among pairings. For a pairing:

| pairing state | answer |
|---|---|
| `redeemed` | `400 authorization_pending` |
| `approved` | `200`, the token (below) |
| `denied` (any reason) | `400 access_denied` |
| `expired`, `issued`, or no row | `400 expired_token` |

The throttle (`slow_down`), its conditional write committed on its own, the lock order (user row
`FOR SHARE`, then the conditional `approved` → `issued` write, then the mint) and the mint are
amendment 102's, on the pairing row. The throttle and the approval transaction are two steps, so
a deny, a contest or the starting token ending can land between them. When the conditional
`approved` → `issued` write takes no row, the poll re-reads the row in the same transaction and
answers for the state it finds (`denied` → `access_denied`, otherwise `expired_token`). A disabled
owner at this point moves the row to `denied` with `account_disabled`. The mint records
`issued_device_id`, the `user_devices` row the token was bound to. The minted token has `via_device_sign_in = true` and effective role
`user` for every authorization decision, is bound to the phone's `device_key` (a new device row
has `trusted = false` and the stated name; an existing row keeps its name and trust), and
appears in `GET /v1/me/devices`. `user.role` in the response is the account's real role.

### Account security

- **It never creates an account**, consumes no invite, and is unaffected by
  `registration_mode`.
- **No chaining.** Start needs a token not minted by a device sign-in, so a phone signed in this
  way cannot pair another device.
- **Password change.** `POST /v1/me/password`, in the transaction that first locks the user row
  and then revokes the tokens, also moves every live pairing of the user (`pending`, `redeemed`,
  `approved`) to `expired`. The starting token is revoked by the same change, so nothing could
  approve those pairings anyway.
- **The starting token ends.** If it is revoked or expires (logout, device revocation), every
  live pairing it started is `expired` from then on (§States, derived): a redeem answers
  `expired_token`, and a redeemed phone's next poll is `expired_token`.
- **A disabled account** cannot start or approve (its tokens are refused). An approved pairing
  whose owner is disabled before the poll moves to `denied`, and no token is minted.
- **Deleting the user** deletes their pairings (`ON DELETE CASCADE`).

### Audit

Four `admin_activity` actions, severity `info` (none matches a `warn` rule),
`target_type = "device_pairing"`, `target_id` the row's `id`, `actor_user_id` the pairing's
owner:

| action | written when |
|---|---|
| `device_pairing.approved` | approve succeeds |
| `device_pairing.denied` | the owner denies a redeemed or approved pairing, or the third wrong match code denies it (a cancel of a `pending` one writes nothing) |
| `device_pairing.contested` | the first redeem of a used secret, whatever the row's state |
| `device_pairing.issued` | the poll mints the token |

`details` is `{ "stated_device_name", "stated_platform", "requested_ip" }` of the redeemed
device, plus `"denied_reason"` on `denied`, `"contest"` (the second device's stated name,
platform and address) on `contested`, and `"device_id"` on `issued`. **No secret and no token is ever recorded.**

### The web pages

- **The pairing screen.** The account area's "Sign in a phone or tablet" (web client and desktop
  app) calls start, draws the QR code from `qr.url`, refreshes the secret, polls every
  `interval`, and shows what §poll from the screen requires, including the field for the phone's
  match code. It holds its starting token in memory (§start, "Client rule"). It calls start,
  read, refresh, approve and deny, and `DELETE /v1/me/devices/{id}` for the Revoke on an `issued`
  pairing with a contest.
- **`/app/device-pair`**, the fallback page a non-Photon camera opens (§The QR payload). It needs
  no sign-in and makes no API call.

### Security notes

- **A copied code** (screenshot, photo, a shared or streamed screen) is useless alone. Approve
  needs the match code, which only the redeeming phone shows; a copier who redeems first, even
  under a spoofed name such as "Ada's iPhone", leaves the owner with no code to type. The screen
  is never told the code, so it cannot be read off the screen either. Three wrong codes deny the
  pairing (a 3 in 10⁴ chance to guess). If the owner's phone redeems too, the pairing is
  contested and denied. The remaining risk is an owner who is talked into reading the copier's
  code off the copier's device.
- **Guessing a `pairing_secret`** is hopeless at 256 bits. The redeem limit bounds failed
  redeems per source, not look-ups: every redeem looks its secret up first (one hash lookup on a
  unique index), and only a redeem that neither binds nor contests is charged or refused.
- **A hostile QR code** can name any server. Photon shows the host before its first redeem
  against a new origin. A pairing never moves a credential from the phone to the server.
- **The secret in the URL** rides in the fragment, which no request carries, and the fallback page
  clears it. It is short-lived and redeems once.

---

## Dev-only agent auth (amendment #399, additive, dev-gated — signed off 2026-08-07)

> **Never part of the production surface.** The route below is registered ONLY when
> `QUASAR_DEV_AGENT_AUTH=1`; absent the flag it does not exist (404 from the mux, not a 403
> guard). The control plane **refuses to boot** (`fatal`) with the flag set while
> `QUASAR_ENV=production`. Every boot with the flag on emits a `WARN` banner naming the flag.
> In `openapi.yaml` the path carries `x-dev-only: true` and is excluded from the route-coverage
> drift test; its registration semantics (absent when off, present when on) are asserted by
> dedicated control-plane tests instead.

### `POST /v1/dev/agent-session`
```json
// request — header X-Quasar-Dev-Key: <per-boot secret>; body optional
{ "role": "user", "ttl_seconds": 1800 }
// 200 — login-shape + storage_keys
{
  "access_token": "<opaque>",
  "token_type": "Bearer",
  "expires_at": "<RFC3339 — token AND identity expiry>",
  "user": { "id": "<uuid>", "email": "agent-<uuid>@dev.invalid", "username": "...", "role": "user", "created_at": "..." },
  "storage_keys": {
    "quasar.auth.token": "...",
    "quasar.auth.expires_at": "...",
    "quasar.auth.user": "{...}"
  }
}
```

Mints a **throwaway, auto-reaped** identity for automated UI validation (unattended test
agents), so no shared long-lived credential exists and no real operator password is ever
handed to tooling. Semantics:

- **Auth** is the per-boot random secret (generated at startup, never persisted across
  boots, written to the container log and to `/run/quasar/dev-agent-key`). Wrong or missing
  key → `401` with no message or timing distinction (constant-time compare).
- *(Amendment 33, #594.)* **Transport.** The request carries the dev key, so it is served only
  (a) under the rule of `POST /v1/setup/claim` (the HTTPS listener, or a proxy named in
  `QUASAR_TRUSTED_PROXIES` whose `X-Forwarded-Proto` values are all `https`), or (b) to a
  loopback peer, that is a caller inside the control plane's own network namespace. A named
  proxy's header outranks (b). Any other request gets `401 unauthorized` before the key is
  compared or the body read, identical for a right, a wrong and a missing key, and is not
  logged. `QUASAR_DEV_AGENT_INSECURE_HTTP=1` lifts this check and serves the route over plain
  HTTP to every peer. It is for a development stack whose HTTP port is published on the
  machine's loopback only, does nothing without `QUASAR_DEV_AGENT_AUTH=1`, and the boot log
  reports it.
- **The identity is real.** A real `users` row (random email `agent-<uuid>@dev.invalid`,
  random username, random password that is **never returned** — the token is the only
  credential) and a real bearer token minted through the normal issuance path.
  `role=admin` mints a real admin via the same enforcement path as everything else
  (`RequireAuth → RequireAdmin` is untouched); every admin mint is logged at `WARN` with
  the request's source address. This endpoint is provisioning, not a bypass.
  **Durable side effects are the operator's to weigh:** because the minted admin is real,
  admin writes it performs (e.g. flipping `instance_settings.registration_mode`, granting
  entitlements) persist after the identity is reaped, with `updated_by`/`granted_by`
  nulled rather than attributed. Point automated admin-surface tests at throwaway stacks,
  not production instances.
- **TTL**: `ttl_seconds` default 1800 (30 min), hard cap 28800 (8 h), minimum 60. The token
  TTL is clamped to the identity TTL — a token cannot outlive its user. `expires_at` in the
  response is both.
- **Reaping**: `users.ephemeral_expires_at` (nullable; non-null = throwaway) marks the row;
  a reaper deletes expired ephemeral users at boot and on an interval, and the existing
  user-delete cascade removes their sessions and device bindings. A reaped identity's token
  stops working immediately. RH05 keeps an expired identity with a durable pending-home
  hold for audited repair: the reaper skips that user individually and continues its batch.
  An expired token is unusable while its held identity remains. A crashed test run that
  created a managed home can therefore leave an identity until the hold is resolved.
- **Response shape** is compatible with `POST /v1/auth/login`, plus `storage_keys` — the
  three web-SPA localStorage entries ready for injection by browser-automation tooling.

---

## First-run setup (amendment — first-run wizard, additive — signed off 2026-08-07)

> Two additive routes let a fresh instance be claimed through the UI instead of the
> `BOOTSTRAP_ADMIN_*` env dance (which is retained for unattended provisioning). Both are
> always registered; `claim` self-disables once an admin exists. Server-enforced, never
> UI-gated. Full design: `docs/design/plans/2026-08-07-first-run-wizard-spec.md`.

### `GET /v1/setup/status`
```json
// 200 — unauthenticated; only routing booleans, nothing an attacker can use
{ "admin_exists": false, "setup_completed": false }
```
Lets the SPA route a virgin instance to `/setup` rather than an unsatisfiable login screen.

### `POST /v1/setup/claim`
```json
// request — header X-Quasar-Setup-Token: <per-boot token>
// device_key is OPTIONAL and absent is accepted (unchanged behaviour)
{ "email": "...", "username": "...", "password": "<plaintext, TLS only>", "device_key": "<opaque>" }
// 201 — login-shaped; the caller is now authenticated as the new admin
{ "access_token": "...", "token_type": "Bearer", "expires_at": "...", "user": { "...": "role=admin" } }
```
Creates the **first** admin. Auth is the per-boot **setup token** (minted at boot when no admin
exists; written to the CP log at `WARN` and to `/run/quasar/setup-token`, 0600; not persisted
across boots). Gating, fail-closed: (1) `409 setup_already_complete` if any admin exists —
checked in the insert transaction under the **same advisory lock** as `BOOTSTRAP_ADMIN_*`, so
the two paths can never both create an admin; (2) wrong/missing token → `401`, constant-time,
no missing-vs-wrong distinction; (3) password obeys the `/v1/auth/register` strength rule; (4)
every attempt logged at `WARN` with source address. The token is never returned by any endpoint, and (amended 2026-08-07) is **never written to the log** either — only its file path is, because log aggregators routinely expose logs to principals who have no host access and any of them could otherwise claim a fresh instance. A failed token-file write fails the boot rather than degrading to log-only.

> **Amendment 33 — the first-run claim and the dev-only agent route are refused over plain
> HTTP (#593, #594), signed off by the operator 2026-10-14. It changes behaviour; no shape, status
> or error code changes.**

**Transport.** The claim carries the setup token and a password, so it is served only when the
client's hop was encrypted. The control plane decides in this order:

1. The direct peer is named in `QUASAR_TRUSTED_PROXIES` and sent `X-Forwarded-Proto`: the claim
   is served only if every value on every such header line is `https` (case-insensitive). What
   a named proxy says outranks the control plane's own transport, so a named proxy that reports
   `http` is refused even when it reached the control plane over TLS.
2. Otherwise the request must have arrived on the control plane's HTTPS listener. From a peer
   that is not named, `X-Forwarded-Proto` is ignored. RFC 7239 `Forwarded` is never read. There
   is no loopback exception.

Any other request gets `401 unauthorized` before gates (1) to (4): the token is not compared,
the body is not read, and the answer is byte-identical for a right, a wrong and a missing
token. Its `message` says how to reach the route, and that a token sent this way crossed the
network in clear and stays valid until the control plane restarts. A refused claim is logged at
`WARN` with its source address, bounded per source (about ten a minute); refusals past the
bound are not logged, which is the one exception to gate (4). A proxy that forwards to the
HTTPS listener needs no configuration, and `BOOTSTRAP_ADMIN_*` is unaffected. With
`QUASAR_TLS=off` and no named proxy the claim cannot be served: the first admin then comes from
`BOOTSTRAP_ADMIN_*`, and the boot log says so.

`device_key` (optional, additive) binds the founding admin's token to a device exactly as `POST /v1/auth/login` does, so that token is revocable from Account > Devices like any other; omitted, the token carries no `device_id` and behaves exactly as before.

### `POST /v1/setup/complete`
```json
// 200 — RequireAuth → RequireAdmin; idempotent
{ "admin_exists": true, "setup_completed": true }
```
Marks the wizard finished **or skipped** by setting `instance_settings.setup_completed_at`
when it is null; a second call is a no-op returning the same body. Completion is **instance
state**, not a per-browser marker: a skip must be permanent for every admin on every device,
which is exactly what `GET /v1/setup/status.setup_completed` advertises. The wizard's
furthest-step position deliberately stays client-side — it is per-operator convenience, not
instance truth — so `instance_settings.setup_state` remains reserved for a later cross-device
resume rather than being written here.

---

## App-image catalog + management (amendment — image management, additive — signed off 2026-08-07)

> The catalog mirrors the `accreleus/quasar-images` **manifest** (Quasar-owned, versioned;
> Quasar refuses an unknown `manifest_version`). Installing an image also lands its **runtime
> preset** (the `runtime_presets` object, `schema.md`). This section documents the **P1 surface
> only** — read + sync; install/update/remove/pin land in later phases with their own routes.
> Full design: `docs/design/plans/2026-08-07-image-management-spec.md`. All routes
> `RequireAuth → RequireAdmin`.

### `GET /v1/admin/images`
Returns the cached catalog: each image's manifest metadata (`id`, `display_name`, `kind`,
`version`, `registry_ref`, `artwork`, `library_provider`), its per-instance install state
(`installed`, `installed_version`, `pinned`, `update_available`), and its per-host presence
(`hosts[]`: `state ∈ {absent,pulling,building,ready,failed}`, `version`, `error`, `bytes`).

### `POST /v1/admin/images/sync`
Re-fetches the manifest at `instance_settings.image_catalog_ref`, validates `manifest_version`,
upserts the cached catalog, and returns it. **A fetch failure never affects launches** — the
cached catalog keeps serving and the error is reported as `sync_error` in the envelope.
*(P3, additive)* Sync also resolves each entry's digest (§Digest pinning below) and applies
the instance's update policy (§Update-policy semantics below); `fetched_at` / `sync_error` are
now backed by `instance_settings` (§Sync-state persistence below) rather than an in-process
variable — the wire shape is unchanged.

## App-image management P3 — install / uninstall / pin / update (amendment, additive)

> **Amendment — additive, admin-gated route family per §Authorization's documented
> exception; delegated sign-off 2026-08-08 overnight campaign, flagged for review.** Adds
> five admin routes closing the P1 catalog surface's placeholder ("install/update/remove/
> pin land in later phases") plus the update-policy application and digest pinning (#440)
> described below. All five are `RequireAuth → RequireAdmin`, same as the P1 catalog
> routes. No existing shape changes: `GET /v1/admin/images`'s `pinned` field (declared in
> P1, always `false` until now) is real, and each catalog entry gains `lazy` and
> `registry_digest`. Full design: `docs/design/plans/2026-08-08-image-management-p3-spec.md`.

### `POST /v1/admin/images/{id}/install`
```json
// request — lazy optional, default false
{ "lazy": false }
// 201 — the now-installed catalog entry
{ "id": "steam", "display_name": "Steam", "kind": "prebuilt", "version": "1.4.0",
  "registry_ref": "ghcr.io/accreleus/quasar-steam:1.4.0",
  "registry_digest": "ghcr.io/accreleus/quasar-steam@sha256:<64hex>",
  "installed": true, "installed_version": "1.4.0", "pinned": false, "lazy": false,
  "update_available": false, "hosts": [] }
```
Seeds `installed_images` with the catalog's **current** `(version, registry_ref)` — captured
at adoption per the P2 amendment (`schema.md`), where the adopted `registry_ref` is the
**resolved digest form** (`name@sha256:...`, see §Digest pinning below), never the floating
tag. *(Amendment 36, #658, signed off 2026-10-15.)*
Unless `lazy:true`, the image is prepared (pulled or built) on each host that an enabled app using this exact adopted image is placed on (§"RH05 #343 selected managed-image preparation"). An install with no such app prepares nothing until one exists. A lazy
install seeds the adoption row and dispatches nothing — hosts pull on first launch
placement instead.
- **Errors:** `404 not_found` (no such catalog id); `409 already_installed` (an
  `installed_images` row already exists for this id — use `POST .../update` to move it to a
  newer version, not a re-install); `409 digest_unresolved` (the catalog's
  `registry_digest` is empty because the last sync could not resolve it — re-sync and
  retry).

### `DELETE /v1/admin/images/{id}/install`
```json
// 204 No Content
```
*(Amendment 36, #658, signed off 2026-10-15.)*
Uninstalls: deletes the `installed_images` row and that image's `host_images` rows. No host removes the image: each host keeps it in its local cache until an admin removes it with the RH05 host image cleanup (`POST /v1/admin/hosts/{id}/images/cleanup`). After the commit the control plane sends `image_inventory_reconcile` to each capable connected host (`agent-api.md`). That command only refreshes inventory and never removes anything. *(Amendment 45, #690, signed off 2026-10-23.)* `host_images` rows are **not** FK-cascaded from `installed_images` (they FK `image_catalog`, not the adoption row), so the control plane deletes them itself. A late `image_state` report for an id no longer installed re-upserts
`host_images` if the id is still in the catalog — harmless, reconciled at the host's next
register.
- **Errors:** `404 not_installed` — no `installed_images` row for this id (this includes an
  id absent from the catalog entirely: either way there is nothing to uninstall).

### `POST /v1/admin/images/{id}/pin`
```json
// 204 No Content
```
Freezes the installed `(version, registry_ref)` against every update path, including the
`auto` policy and an explicit `.../update` call (both then answer `409 conflict`).
**Idempotent** — pinning an already-pinned image is a `204` no-op.
- **Errors:** `404 not_installed`.

### `DELETE /v1/admin/images/{id}/pin`
```json
// 204 No Content
```
Unpins. **Idempotent** — unpinning an already-unpinned image is a `204` no-op. Does **not**
itself trigger an update; the next `auto`-policy sync or an explicit `.../update` call does.
- **Errors:** `404 not_installed`.

### `POST /v1/admin/images/{id}/update`
```json
// 200 — applied distinguishes an actual re-adopt from a no-op; same 200 either way
{ "applied": true, "image": { "id": "steam", "installed_version": "1.4.0", "...": "..." } }
```
The `notify` policy's action and `manual`'s escape hatch (§Update-policy semantics below):
re-adopts the catalog's current `(version, registry_digest)` and prepares it exactly as a fresh install does: on each host that an enabled app using it is placed on, and on no host when the adoption is `lazy`. *(Amendment 45, #690, signed off 2026-10-23.)* `applied:false` (still `200`) when
`installed_version` already equals the catalog `version` — a no-op, not an error, so a UI
button click never has to branch on status code to tell "worked" from "was already
current".
- **Errors:** `404 not_installed`; `409 conflict` when the image is pinned (unpin first).

### Update-policy semantics (`instance_settings.image_update_policy`)
*(DDL default is `notify` — migration 0054; an earlier draft of this section said `manual`.
The settings envelope carries the field from P3, optional for pre-P3 conformance.)*
`POST /v1/admin/images/sync` applies the instance-wide policy after refreshing the catalog:
- **`manual`** — sync only refreshes the catalog; `update_available` is
  recomputed per image; nothing installs or re-adopts on its own.
- **`notify`** — identical effect to `manual`. The distinction is UI-only today (the badge
  is surfaced more prominently); a notification channel is a documented future hook, not
  part of this contract. `POST .../update` is how an admin acts on it.
- **`auto`** — after the catalog refresh, every installed **and unpinned** image whose
  catalog `version` now differs from `installed_version` is re-adopted and re-ensured, the
  same as an explicit `.../update` on each. A **running session is never affected** — it
  keeps whatever image its host already pulled; the new image applies from that app's
  **next launch** (operator decision 2026-08-07). Pinned images are skipped regardless of
  policy.

Policy is read/written through the existing `GET` / `PATCH /v1/admin/settings`
(`image_update_policy: "manual"|"notify"|"auto"`, LP-SEC-01 surface) — no new settings
route.

### Digest pinning (#440)

At **sync**, the control plane resolves each manifest image's `registry_ref` **tag** to its
content digest via the registry's HTTP API (GHCR: an anonymous, token-less pull token for
public repos; `HEAD /v2/<name>/manifests/<tag>` with the Docker/OCI manifest `Accept`
headers → `Docker-Content-Digest`). The catalog stores **both**: `registry_ref` (the
human-readable tag, display only) and a new `registry_digest` (`name@sha256:<64hex>`, the
form used for every dispatch). **Install and update adopt the digest form** —
`installed_images`'s `registry_ref` column (P2, `schema.md`) holds `registry_digest` at the
moment of adoption, not the mutable tag, closing the standing critical (#440) that adopting
straight from the live catalog could otherwise silently split the fleet across builds
sharing one version label.

Resolution failure at sync **never fails the sync**: `registry_digest` is left empty and the
per-image note is carried the same way `sync_error` already is (below); installing an
unresolved image is refused (`409 digest_unresolved`) until a later sync resolves it. No CI
change is required — `quasar-manifest.json` keeps publishing the human-readable tag; digest
resolution is a control-plane-side, sync-time lookup, not a build-time one.

**SSRF containment.** Because the registry host derives from remote catalog data (and a
registry's `WWW-Authenticate` realm from the registry's own response), the resolver is
constrained: HTTPS only; the registry host and any token realm must match an allowlist
(`QUASAR_IMAGE_REGISTRY_HOSTS`, default `ghcr.io`); HTTP redirects are not followed; and the
dialer refuses connections to loopback/private/link-local/multicast/unspecified addresses
(DNS-rebind guard). A ref or realm failing these checks resolves to an empty digest (the
image is then un-installable until the catalog names an allowed registry), never an outbound
request to an internal address. **Private/credentialed registries are out of scope for P3**
(anonymous pull tokens only) — tracked separately; a private image simply stays
`digest_unresolved`.

### Sync-state persistence

`GET /v1/admin/images`'s `fetched_at` / `sync_error` fields (P1) are now backed by
`instance_settings.image_synced_at` / `image_sync_error` (`schema.md`, migration `0056`)
instead of an in-process variable — the wire shape is **unchanged**, only the storage moved,
so a control-plane restart no longer forgets the last sync's outcome. Closes the P1
"in-memory sync-state" note (invariant #5 cleanup deferred from P1/P2).

### Manifest provenance

> **Amendment — #548, additive, admin-gated, operator-approved.** Adds one property to
> `ImageCatalogEnvelope`; changes no existing shape.

`GET /v1/admin/images` / `POST /v1/admin/images/sync` carry `manifest_provenance`: where the
served catalog came from. The manifest is fetched unauthenticated over HTTPS at a **mutable**
ref, so a force-push upstream silently changes what every host installs. This does not prevent
that; it makes it impossible to miss. Backed by `instance_settings.image_manifest_*`
(`schema.md`, migration `0070`).

`null` until the first successful sync has recorded one. Otherwise:

- `sha256` — SHA-256 of the **fetched manifest bytes** the served catalog was parsed from. Never
  empty; the envelope carries `null` instead when there is nothing to report.
- `previous_sha256` — the digest recorded before `sha256`; `null` until a change has ever been
  observed.
- `commit_sha` — the **resolved upstream commit** the manifest was fetched at; `null` when ref
  resolution failed and the fetch fell back to the mutable ref.
- `ref` / `url` — the configured `instance_settings.image_catalog_ref` and the URL the bytes came
  from.
- `changed` / `changed_at` — together they express *the digest moved at the last sync*. `changed`
  is about the LAST sync only and self-clears on the next unchanged one; `changed_at` and
  `previous_sha256` are the durable record. A first-ever sync is **not** a change: there is
  nothing it could have changed from.

Provenance is recorded only on a **successful** sync, in the same transaction as the catalog rows
it describes, so it can never name a manifest other than the one whose rows are stored. Change
detection is done in SQL against the existing row, so a concurrent sync from another replica
cannot straddle the compare and the write.

---

## Account security — invites + device management (LP-SEC-01)

> **Amendment — LP-SEC-01 (W1 security wave), additive, requires sign-off.** Adds the admin
> **instance-settings** surface (`GET/PATCH /v1/admin/settings`) exposing `registration_mode` and *(storage-config amendment, additive)* `storage_provider` (`auto`|`local`|`volume`, managed-home backing store — see `schema.md §instance_settings`)
> (`closed` **default** | `invite_only` | `open`) so the invitation system is **off by default
> and turned on by an admin in the UI** (persisted in `schema.md` `instance_settings`; the
> `REGISTRATION_MODE` env only seeds first boot); the admin **invite** surface
> (`POST/GET /v1/admin/invites`, `DELETE /v1/admin/invites/{id}`) whose mint returns a **magic
> one-time link**; the register redemption gate + login `device_key` binding (documented inline
> at `POST /v1/auth/register` / `POST /v1/auth/login`); and the owner-self **device
> management** surface (`GET /v1/me/devices` now a **list**, `PATCH`/`DELETE
> /v1/me/devices/{id}`). Enforcement is server-side (role gate + token binding + persisted
> mode), **never UI-gated**. The bootstrap-admin path is unaffected — an admin always exists to
> turn the system on. See `docs/w1-security/LP-SEC-01-contract.md`.

### `GET` / `PATCH /v1/admin/settings` — the enable/disable control (admin)
`RequireAuth → RequireAdmin`. The UI toggle that turns the invitation system on/off.
```json
// GET /v1/admin/settings — 200
{ "settings": { "registration_mode": "closed", "updated_by": "<uuid|null>", "updated_at": "..." } }
// PATCH /v1/admin/settings — request (partial)
{ "registration_mode": "invite_only" }
// 200 — same shape as GET, with updated_by stamped to the acting admin
```
`registration_mode` validated against `{closed, invite_only, open}` (`400 validation_failed`
otherwise); persisted to the `instance_settings` singleton (`schema.md`). Takes effect
immediately — no redeploy. `403` for non-admin (precedes any lookup).

*(This envelope and PATCH body have since grown, additively, beyond the invitation switch this section was written for: `storage_provider`, the discovery switches, `mic_capture_enabled`, `image_update_policy`, `allowed_origins`, and — platform-release amendment 1 — `release_channel` / `release_edge_branch` (§Platform releases). Every one of them is an **optional pointer** on PATCH: absent means unchanged.)* *(Amendment 39, #759: also `steam_warm_enabled`, `steam_warm_rewarm` and `steam_warm_idle_minutes`, §Warm Steam, "Admin settings".)*

## Encrypted secrets — the reusable operator-credential facility (2026-07-28)

> **Amendment — additive, admin-gated, requires sign-off.** Adds `GET /v1/admin/secrets`,
> `PUT /v1/admin/secrets/{name}` and `DELETE /v1/admin/secrets/{name}`. No existing shape
> changes. Cover artwork's SteamGridDB key is consumer #1; the facility is general, because
> more operator credentials are coming and each one must not reinvent the crypto.

Operator credentials (API keys, passwords, tokens) live **encrypted** in the
`instance_secrets` table (`schema.md`) and are decrypted **only at the point of use**. The
master key is `QUASAR_SECRET_KEY` in the environment and is never in the database, so a
database dump is not enough to read a stored credential.

### The wire is write-only

**No response on any of these routes ever contains a secret value.** There is deliberately no
"reveal" endpoint: a stored credential is for the server to use, and an admin who needs the
value again re-issues it at the provider. A `GET` returns, per declared secret:

| field | meaning |
|---|---|
| `configured` | a value is stored — **whether or not** this control plane can decrypt it |
| `readable` | `false` when a value is stored but the master key is missing or wrong |
| `hint` | the **last 4 characters** of the stored value, and **empty** when the value is short enough that 4 characters would be a meaningful fraction of it |
| `env_set` | whether the declared fallback env var is **present** — presence only, never its value |
| `origin` | which source is actually in effect: `database`, `environment` or `none` |
| `key_version` | which master-key version wrote the row |
| `problem` | why `readable` is `false`, in operator-facing words; never any part of a value |

### Precedence: the database wins, the environment is the fallback

`origin: "database"` outranks `origin: "environment"`. An admin who types a key into the UI must
not be silently overridden by a stale env var — a control that appears to save and then does
nothing is the worst outcome available. Because the env var remains the fallback, an existing
deployment upgrades with **no change** (nothing is stored yet, so the env var is used), and
clearing the stored secret falls **back** to the env var rather than off a cliff. Both facts are
visible: `origin` says which one is live, and `env_set` says the other exists.

A **stored-but-unreadable** secret reports `origin: "none"` and does *not* fall through to the
environment. Silently using a different credential than the one an admin configured is precisely
the surprise this facility exists to prevent.

### Key management, and the two failures that must not look alike

- **Unset master key.** `master_key_configured: false`. This is a **supported state and the
  default**: the control plane boots normally, everything unrelated works, and secret-backed
  features report themselves unavailable. A key is *never* generated and persisted on first
  boot — a generated key would diverge across a multi-node deployment and make a database
  backup unrestorable without the node that invented it.
- **Wrong master key.** `configured: true, readable: false`, with a `problem` naming the master
  key specifically. `PUT` answers `409 conflict` with a *recovery* message ("restore the
  original `QUASAR_SECRET_KEY`, or set this secret again"), which is a different message from
  the *setup* one returned when no key is configured at all. Collapsing these two into "not
  configured" is the exact confusion the facility is written against.
- **Rotation** is not implemented, but is not designed out: every row records the
  `key_version` that wrote it, and `QUASAR_SECRET_KEY_PREVIOUS` supplies decrypt-only
  predecessors, so a rotated deployment keeps reading old rows and a re-encrypt sweep can be
  added with no schema or wire change.
- **Losing the master key means the stored values are unrecoverable** and must be re-entered.
  That is the design, not a defect: see `docs/configuration.md`.

### The routes

```json
// GET /v1/admin/secrets — 200
{ "secrets": [ { "name": "artwork.steamgriddb.api_key", "label": "SteamGridDB API key",
                 "env_var": "QUASAR_STEAMGRIDDB_API_KEY", "configured": true, "readable": true,
                 "hint": "9f2c", "env_set": false, "origin": "database", "key_version": 1,
                 "updated_by": "<uuid|null>", "updated_at": "..." } ],
  "master_key_configured": true, "key_versions": [1] }

// PUT /v1/admin/secrets/{name} — request
{ "value": "<the credential>" }
// 200 — the SAME status shape as GET. The value is not echoed.
{ "secret": { "...": "..." }, "master_key_configured": true }

// DELETE /v1/admin/secrets/{name} — 204
```

An **undeclared** name is `404`, not a new row: this is a registry of secrets the build knows
how to use, not an arbitrary admin-writable key/value store. An empty `value` is `400` — `""`
is indistinguishable from unset at every later read, so storing it would be a silent way to
break a feature; `DELETE` is how you clear one.

`RequireAuth → RequireAdmin` on all three, enforced by the middleware at route registration
(invariant #6). A valid non-admin token is `403` on every one.

### `POST /v1/admin/invites` — mint a magic one-time link (admin)
`RequireAuth → RequireAdmin`.
```json
// request — all fields optional; a bare {} mints a single-use user invite
{ "role": "user", "max_uses": 1, "expires_at": "2026-08-01T00:00:00Z", "note": "for Bob" }
// 201 — plaintext code + ready-to-send link, returned EXACTLY ONCE (never retrievable again)
{ "invite": { "id": "<uuid>", "code": "<opaque ≥128-bit>",
              "invite_url": "https://<instance>/register?invite=<code>",
              "role": "user", "max_uses": 1, "used_count": 0,
              "expires_at": "...", "created_at": "..." } }
```
- `code` generated server-side (≥128-bit), returned plaintext **once**, stored **hashed**
  (`invites.code_hash`). `role` defaults `'user'`; `role:"admin"` mints an admin-provisioning
  invite (admin-only — the only path a wire-redeemed account becomes admin).
- **Magic link:** mint → copy link → send to recipient → they open it → the register form is
  pre-filled from `?invite=<code>` → they set email/username/password. Default `max_uses:1` ⇒
  one-time. `invite_url` is composed server-side if a public base URL is configured, else
  omitted and the admin UI composes it from `code` + `window.location.origin`. The link carries
  only the opaque code — no PII, no role in the URL.
- `403` for non-admin.

### `GET /v1/admin/invites` · `DELETE /v1/admin/invites/{id}` (admin)
- `GET` — list minted invites; **never** the plaintext code (show `id`, `role`, `max_uses`,
  `used_count`, `expires_at`, `revoked_at`, `note`, `created_at`).
- `DELETE {id}` — revoke (`revoked_at = now()`), `204`, idempotent; stops redeeming immediately.

## Host enrollment tokens (#12/#96)

> **Amendment — host-enrollment-tokens (2026-09-03), additive, admin-gated, signed off.** Adds
> `POST/GET /v1/admin/hosts/enrollments` and `DELETE /v1/admin/hosts/enrollments/{id}` and the
> `host_enrollments` table (`schema.md`). **The `register` wire shape is unchanged**
> (`agent-api.md`): `auth.enrollment_token` stays a string; what changes is server-side
> matching — a minted token (hash lookup) is tried first, then the static `ENROLLMENT_TOKEN`
> (constant-time compare), so an existing deployment upgrades untouched.

> **Amendment 20 (#487, under #484), signed off 2026-10-09.** An unbound token (no
> `node_name`) enrolls **new** node names only. Re-enrolling onto an existing host row takes a
> token bound to that `node_name`; an unbound one is refused `auth_failed`, rolled back, and
> not consumed. Before this, any holder of an unbound token, shared up to 100 uses and 30
> days, could become any host whose agent was offline. No wire shape changes.

> **Amendment 32 (#596), signed off 2026-10-14.** For the re-enrollment refusal, a host row is
> "live" when it is not `offline` and has no recorded disconnect. Before this only `online`
> counted, so a drained host, and after a control-plane restart every host until its agent had
> reconnected, was refused only by the replica holding its websocket: a token bound to that
> name replaced the running agent's `node_secret`. The bound-token loser of a concurrent first
> enrollment is refused too. A host whose agent never returns after a restart keeps its name
> until it is forgotten (`DELETE /v1/hosts/{id}`). No wire shape changes.

> **RH06 contract step (amendment 14, #353; in force since RH06-15, #367):** the static
> `ENROLLMENT_TOKEN` is **retired**. The control plane no longer reads it, and redemption matches
> a minted token or a machine's single-use local enrollment token only (§"RH06 — Quasar-owned
> installation", "Enrollment"); anything else fails `auth_failed`.

Why: a static token would be shared by the whole fleet, never expire, and — because enrollment
upserts on `node_name` — carry the authority to **become** an already-enrolled host, not merely
to add one (#96).
A minted token is per-host, hashed at rest, single-use by default, expiring, and optionally
bound to one `node_name`. Same custody model as invites (LP-SEC-01).

### `POST /v1/admin/hosts/enrollments` — mint (admin)
`RequireAuth → RequireAdmin`.
```json
// request — all fields optional; a bare {} mints a single-use, one-hour, any-node token
{ "node_name": "gpu-host-01", "max_uses": 1, "expires_at": "2026-09-03T13:00:00Z", "note": "rack 2" }
// 201 — plaintext token, returned EXACTLY ONCE (never retrievable again)
{ "enrollment": { "id": "<uuid>", "token": "<opaque, 256-bit>", "node_name": "gpu-host-01",
                  "max_uses": 1, "used_count": 0, "expires_at": "...", "created_at": "..." } }
```
- `token` is generated server-side (32 random bytes, base64url), returned plaintext **once**,
  stored **hashed** (`host_enrollments.token_hash`).
- `node_name` binds the token: it redeems only for that `node_name`. Absent = any **new**
  `node_name`; re-enrolling an existing host needs its name here (amendment 20). **`""` is
  `400 validation_failed`**, because an empty string would silently mint an any-node token —
  the opposite of what a caller sending the field asked for.
- `expires_at` defaults to one hour. An enrollment token is used within minutes of minting —
  the operator is at the machine — so a short default is the honest one. It must be in the
  future and **at most 30 days out**; `max_uses` is **at most 100**. Both are `400
  validation_failed` past the cap: the two ways to make a fleet-join credential dangerous are
  "usable by many machines" and "usable for a long time".
- **The one-paste enrollment string is composed by the admin UI, not this endpoint:**
  `qenr1.<FINGERPRINT>.<base64url-nopad(wss-url)>.<token>` — fingerprint first and verbatim
  (uppercase colon-separated SHA-256, exactly as the control plane logs it) so the operator
  can compare it by eye; the URL from the page origin (scheme swapped `https → wss`); the
  fingerprint from `GET /v1/admin/access-check`. The server does not know its own reachable
  address (`tlsx.GatherSANs` documents why), so composing server-side would only launder the
  UI's input through an endpoint. A UI on a plain-`http` origin must refuse to compose one:
  it would encode `ws://`, recreating the cleartext exposure this exists to close.
- `403` for non-admin.

### `GET /v1/admin/hosts/enrollments` · `DELETE /v1/admin/hosts/enrollments/{id}` (admin)
- `GET` — `?state=all|pending`; **never** the plaintext (`token_prefix` is the handle).
  `used_by_node_name` names the machine that most recently redeemed the token (null until
  first redeemed) — `last_used_at` alone says a redemption happened without saying by whom.
- `DELETE {id}` — revoke (`revoked_at = COALESCE(revoked_at, now())`, so re-revoking keeps the
  first timestamp), `204`, idempotent.

### Redemption (agent side, `agent-api.md` §Auth / enrollment)
Atomic single-use consume inside the enrollment transaction, so a failed enrollment gives
the use back. Zero rows ⇒ `auth_failed`, identical for unknown / expired / exhausted /
revoked / wrong-node — no oracle on the pre-auth `/agent/ws` surface.

**The credential is validated first, before anything about the presented `node_name` is
checked.** An invalid credential is a plain `auth_failed` whether or not that `node_name`
exists and whether or not it has a live agent — otherwise the refusal below would be an
existence oracle on a pre-auth surface. Only once the credential is good is **re-enrollment
onto a `node_name` whose agent is live refused** (#96), with `auth_failed` and a message
naming the live agent: the credential was fine, the request was not. That refusal rolls the
transaction back, so it never consumes the token's use.
*(Amendment 32, #596.)* "Live" means the host row's `status` is not `offline` and it has no
recorded disconnect, or the node holds an agent websocket on the receiving replica — the second
alone would miss a host connected to a sibling replica, and every host between a control-plane
restart and its agent's reconnect. A drained host is `draining` and still connected, so it is
live on the same terms. A control-plane restart records no disconnect, so every host that was
connected when it stopped stays live until its agent reconnects; that agent's own reconnect
with its `node_secret` is never refused by this rule. A host whose agent never returns stays
live: nothing sweeps it, and an uncordon is not a way out, because the hold the boot places on
a host that negotiated typed settings is cleared only by that host's connected agent. Re-enroll
it under a different `node_name`, or forget the host first (`DELETE /v1/hosts/{id}`, which
tombstones its managed homes).

*(Amendment 20.)* **Re-enrollment onto an existing host row also needs a token bound to its
`node_name`.** An unbound token that would land on an existing row (offline, or created by a
concurrent first enrollment of the same name) is refused `auth_failed` with a message saying
so, and the transaction rolls back: the host keeps its `node_secret` and the token keeps its
use. *(Amendment 32.)* A **bound** token that loses a concurrent first enrollment of its name
lands on the winner's row, which is live, and is refused as above: the winner keeps its
`node_secret` and the token keeps its use.
The check follows the credential and the live-agent checks, so it adds no oracle for a
caller without a good token. A forgotten host (`DELETE /v1/hosts/{id}`) has no row, so any
valid token enrolls it as new.

### Device management — owner-self surface
`RequireAuth`; owner is the **bearer identity**, never a body field. `403` (not `404`) if the
device id belongs to another user (no existence leak).

**`GET /v1/me/devices` — the full list** *(LP-SEC-01 supersedes the AS10-08 latest-only shape)*:
```json
// 200 — newest-first by last_seen_at
{ "devices": [
    { "id": "<uuid>", "device_key": "<opaque id>", "name": "Living-room PC", "trusted": false,
      "first_seen_at": "...", "last_seen_at": "...",
      "current": true,                    // the device the bearer token is bound to
      "active_session_id": "<uuid|null>", // from sessions.device_id, if any live session
      "capabilities": { "...": "sanitized blob, verbatim" } }
  ] }
```
> *The AS10-08 single-latest consumer moves to `devices[0]` / the `current` device. This is the
> one non-additive shape change in LP-SEC-01 (signed off). `POST /v1/me/devices` (P4-01 upsert)
> is unchanged.*

**`PATCH /v1/me/devices/{id}`** — rename / set trust:
```json
// request (either/both)
{ "name": "Living-room PC", "trusted": true }
// 200 — updated device (same item shape as the list)
```

**`DELETE /v1/me/devices/{id}` — revoke** (the load-bearing endpoint):
```json
// 204 — device revoked
```
- **Real revocation, not a row delete.** The server **expires every `auth_tokens` row where
  `device_id = {id}`** (`revoked_at = now()`) → that device's next request `401`s. Optionally
  (policy) it also ends that device's live session via the existing `DELETE /v1/sessions/{id}`
  teardown if `sessions.device_id = {id}` — **no agent-wire change**.
- Because `auth_tokens.device_id`/`sessions.device_id` are `ON DELETE SET NULL`, deleting the
  device row never cascades a token/session away — revocation is the explicit token-expire
  above, done **before** any row delete.
- **Re-register defense:** a revoked `device_key` that logs in again gets a *fresh* device row +
  fresh token; it does not silently reclaim the revoked token. Access is regained only by a full
  authenticated login (owner-scope + credentials).

---

## Remote access, TLS certificate, and signaling origins (first-run wizard v2 §S6, 2026-08-09)

> **Amendment — additive; Opus + operator sign-off granted 2026-08-09 for exactly this
> surface.** Adds `GET /v1/tls/certificate.pem` (public), `GET /v1/admin/access-check`, and an
> `allowed_origins` field on the existing `GET`/`PATCH /v1/admin/settings`. **No existing shape
> changes.** The fourth route in the original amendment,
> `POST /v1/admin/tls/certificate`, was withdrawn before shipping — see below.

### The failure chain this closes

An operator reaches the instance by a name the certificate does not cover → the browser
refuses or warns → the page is **not a secure context** → the **microphone is unavailable**,
with a message that correctly says "needs HTTPS" but cannot say *why theirs is not trusted*.
Separately, the signaling origin allow-list returns a `403` that is **structurally invisible
to browser JS**, so a `Host`-rewriting reverse proxy reaches the user as "signaling
connection failed" with no cause. Nothing in the product explained either.

### Three supported TLS topologies — none of them mandatory

| topology | TLS terminated by | operator does | the panel must **not** say |
|---|---|---|---|
| **A** self-signed (default, LAN) | Quasar's own listener | download the cert, trust it, **verify the fingerprint** | — |
| **B** own certificate | Quasar's own listener | mount cert + key at `QUASAR_TLS_CERT`/`QUASAR_TLS_KEY` | — |
| **C** external reverse proxy (e.g. their own Caddy + Let's Encrypt) | the proxy | set allowed origins; name the proxy in `QUASAR_TRUSTED_PROXIES` when it forwards to the plaintext listener *(amendments 33 and 50: first-run setup, sign-in, registration and password change through it are refused until then; a proxy that forwards to the HTTPS listener needs nothing)*; Quasar keeps its self-signed cert internally and **that is correct** | must **not** report the cert as a problem — its SANs are irrelevant when the browser never sees it |

**Normative:** A, B and C all complete setup, and a client MUST NOT present any of them as a
required step.
*(Amendment 33: in C, a proxy on the plaintext listener completes first-run setup once it is
named. Until then the claim is made on the control plane's own HTTPS port where that port is
published, or the first admin is provisioned with `BOOTSTRAP_ADMIN_*`.)*
*(Amendment 50: the same holds for sign-in, registration and password change, which have no `BOOTSTRAP_ADMIN_*` way round. Until the proxy is named they work only on the control plane's own HTTPS port.)*

**Topology detection.** When a request arrives carrying `X-Forwarded-Proto` or RFC 7239
`Forwarded`, a proxy is in front of the control plane, so its certificate is an internal
detail: `certificate.in_use` is `false` with a reason saying the setup is supported and
complete. **Forwarded headers may only SOFTEN advice — they authorise nothing.** They are
trivially spoofable; the worst a hostile client achieves is making an admin-gated diagnostics
page tell *them* that their own certificate is not in use.
*(Amendments 33 and 50: one named exception, on five routes. On `POST /v1/setup/claim`, the dev-only `POST /v1/dev/agent-session`, `POST /v1/auth/login`, `POST /v1/auth/register` and `POST /v1/me/password`, `X-Forwarded-Proto` is believed from a peer named in `QUASAR_TRUSTED_PROXIES`, and from no other peer; see §First-run setup and §Auth. It still authorises nothing alone: the credential in the request does.)*

### `GET /v1/tls/certificate.pem` — public

Returns the **leaf certificate currently being served**, PEM, as an attachment with
`Cache-Control: no-store` and an `X-Quasar-Certificate-Fingerprint` header.

**Unauthenticated, and that is correct rather than lax:** a client that does not yet trust the
certificate frequently cannot complete a login *in order to* fetch it. It discloses SANs
(internal hostnames, LAN IPs) to anyone who can reach the port — **so does the TLS handshake**.
Equivalent exposure, not new exposure.

**Never the private key.** The server re-encodes PEM from the **parsed leaf's DER** with a
compile-time `CERTIFICATE` block type: it does not read the key path and no key bytes exist in
scope on this path. This is covered by an explicit test asserting no `PRIVATE KEY` block can
appear in the response — **not by a comment**.

**The honest caveat.** Downloading a certificate over the connection you do not yet trust is
trust-on-first-use; a MITM can serve their own. The mitigation is the fingerprint, and **it
only works out of band** — the control plane logs the SHA-256 at startup. A client **MUST**
tell the operator to compare the two. Without that instruction the download button is security
theatre; with it, it is a real verification step.

### `GET /v1/admin/access-check` — admin

Reports, **for the request that called it**: the `Host` and `Origin` seen, whether that host is
covered by the served certificate's SANs, the fingerprint and days-to-expiry, whether the
origin would pass the `/v1/signal` allow-list, and whether that allow-list is configured at
all. Shape: `AccessCheck` in `openapi.yaml`.

*Amendment (#100, additive):* `certificate.info.spki_sha256` carries the same key as
`fingerprint_sha256` in curl's `--pinnedpubkey` form (base64 SHA-256 of the DER
SubjectPublicKeyInfo). The admin console composes the second-host installer command with it:
`curl -k --pinnedpubkey 'sha256//<spki_sha256>' https://<this origin>/enroll-host.sh`, so a
self-signed control plane is trusted by its key, never by `-k` alone; a real-CA certificate gets
neither flag. `/enroll-host.sh` is the web root's copy of `deploy/enroll-host.sh` (the SPA build
copies it there), served with the seed and node-agent image digests this control plane's Add host
command installs written into its two pinned-image lines (RH-06). Each control plane therefore
serves its own rendering. It is not an API route, and not part of this contract beyond this note.

Admin-gated by the existing `RequireAuth → RequireAdmin`. It reflects `Host` and `Origin`, so
both are **length-capped at 256 characters** and are only ever rendered as JSON string values —
a client **MUST NOT** put them through `dangerouslySetInnerHTML`. It discloses configuration an
admin can already read.

`secure_context` is the field that links this panel to the microphone: it is the precondition for
`getUserMedia`. **A forwarded protocol, when present, is authoritative for the browser-facing hop
and overrides this control plane's own transport** — a proxy speaking HTTPS to us while serving
the browser in the clear is not a secure context, however encrypted our own hop was. The loopback
exception is taken from the browser's `Origin`, never from a `Host` a proxy may have rewritten to
a loopback backend authority.

### `POST /v1/admin/tls/certificate` — **specified, deliberately not shipped**

§S6d specified an admin upload for the operator's own certificate. **It is not on this
contract**, and no server implements it. It is the only surface that would accept a private
key, and protecting that key requires knowing whether the browser's hop was encrypted — a
property that cannot be reconstructed from request headers on a router shared with the
plaintext listener. Five review rounds produced five distinct holes in successive attempts,
each fix correct and each followed by a new gap in the same inference. The route returns when
there is a listener-level answer (a dedicated management listener, mTLS, or similar), not a
sixth iteration of the gate. Implementation and full review history live on
`feat/tls-certificate-upload`.

**Topology B is meanwhile served by mounting the certificate** at `QUASAR_TLS_CERT` /
`QUASAR_TLS_KEY`, which is unchanged and fully supported.

### Allowed origins — on `/v1/admin/settings`, not a route of its own

The allow-list is an **instance-wide singleton setting**, exactly like `registration_mode`,
`mic_capture_enabled` and `storage_provider`. It rides the existing settings envelope and PATCH
body as `allowed_origins` rather than earning its own endpoint: a separate route would fork the
admin settings surface, duplicate its auth and audit wiring, and force a client to make two
calls to render one form. Nothing about the value's semantics differs from its neighbours.

- **Absent = unchanged; an explicitly-sent `[]` clears the list.** Those are different requests
  and the server distinguishes them.
- Entries are validated as **scheme + host only** (http/https, no path, query, credentials or
  trailing slash), and the **normalized** form is stored — so what is saved is exactly what
  `/v1/signal` compares against.
- **`*` is rejected outright** (`400`). A wildcard is indistinguishable from having no
  allow-list at all, and would discard the defense-in-depth layer entirely.
- **`QUASAR_ALLOWED_ORIGINS` remains an OVERRIDE.** When the variable is **set** — including to
  the empty string, which is how a hardened deployment pins the list off — it wins and the
  column is not consulted. This is what makes the change a behavioural **no-op on upgrade** for
  every existing deployment. `access-check` reports which source won so a UI can grey out an
  editor the environment has pinned.
- **An empty list is not "deny all".** `/v1/signal` still admits a same-origin request and a
  request carrying no `Origin` header at all.

**Why "always seed the IP as an allowed origin" is deliberately NOT implemented.** The
same-origin check already ends with `Origin.Host == Host`, so browsing to `https://<ip>:8443`
passes with **no configuration**. Seeding it would be a no-op that looks load-bearing. The case
that genuinely breaks is a reverse proxy that rewrites `Host`: the browser sends the public
origin, the proxy presents an internal `Host`, the exemption misses, and the operator meets the
invisible 403. `same_origin_exemption` on `AccessCheck` is what makes that visible *before* it
bites.

**Why admin-editability is safe.** `/v1/signal` authenticates with a single-use `token` **query
parameter**, not a cookie. A malicious page cannot obtain that token, so it cannot open a
signaling socket whatever origin it claims. The allow-list is defense-in-depth, **not the
primary CSRF control**.

---

## Library

### `GET /v1/apps`
Lists enabled apps (the library the user can launch). **`RequireAuth`** — `401` without a valid
bearer. *(UI-P1, breaking: this list was unauthenticated until 2026-07-27; see the amendment
block at the top of this document for what was exposed and why it changed.)*
**(Steam library discovery Phase 2, non-additive: the list is now `enabled = true` **AND**
entitled — see "Entitlement scope" below.)**
```json
// 200
{ "items": [
    { "id": "<uuid>", "name": "Foo", "description": "...", "cover_url": "https://...",
      "kind": "game", "external_source": "steam", "external_id": "570", "favourite": true,
      "default_width": 1920, "default_height": 1080, "default_fps": 60, "default_bitrate_kbps": 15000,
      "default_profile_id": "1440p60", "profile_policy": "prefer",
      "display_stream": { "width": 2560, "height": 1440, "fps": 60, "bitrate_kbps": 20000 } }
  ], "next_cursor": null }
```
`display_stream` is the user-facing stream advertised in the library: it resolves the
app/global profile policy when available, and otherwise falls back to the legacy
`default_*` stream fields. `runtime_spec` and resource defaults are **not** exposed to
clients (agent-internal / scheduler-internal). Disabled apps are omitted.

**Entitlement scope *(Steam library discovery Phase 2 — this is the non-additive part)*.** An app
appears here only if it is `enabled` **and** the caller holds an entitlement for it: either an
`all` row (the app is visible to everyone) **or** a `('user', caller)` row. On day one every app
carries an `all` row from the 0043 backfill, so the list is byte-identical to the pre-Phase-2 one;
it narrows only as an admin deliberately narrows it.

- **The filter applies to every role, admins included, and there is deliberately no bypass.** An
  admin browsing the library is a user browsing *their own* library — a fleet-wide god view here
  would be actively wrong once library discovery is on, since it would show every other user's
  games. **The god view is `GET /v1/admin/apps`**, which is unfiltered and unchanged, so nothing
  becomes unreachable; it moves to the route that already means "the whole catalogue". An admin
  who wants an app in their *own* library grants themselves the entitlement — one call, and it
  leaves an audit row, which `if isAdmin { skip }` does not.
- **A caller holding both an `all` and a personal entitlement for one app sees it exactly once.**
  The two are independent facts and the schema deliberately permits both to exist (revoking one
  must not revoke the other), so this endpoint matches on **existence**, never by joining the
  entitlement rows in. A join would emit the app twice, and because this list pages by offset with
  a `limit + 1` overfetch, a duplicated row does not merely look untidy — it consumes a slot,
  shifts the page boundary, and silently drops an app off the far end. It is stated here because
  it is the kind of defect every single-user test passes.
- **This is UX, not the authorization boundary.** The boundary is `POST /v1/sessions`. A client
  that ignores this list and launches an app id directly is refused there, not here.
- **A library-ordering consequence, stated because it is visible.** `apps` has no `sort_order` and
  this list is `ORDER BY created_at DESC`, so newly entitled apps arrive at the top of an entitled
  user's library all at once. Phase 2 alone cannot produce a batch (an admin grants one at a
  time); Phase 4's discovery can. No ordering column is added here — that is a library-UX change
  with its own design.

*(UI-P4)* `default_profile_id` now names a **launch profile**, and `profile_policy` is
`inherit | prefer | force` — **`custom` is gone** (see the UI-P4 amendment block). `display_stream`
resolves through the launch profile's **top rung** (`position = 1`), which is the advertised
setting; a launch may fall through to a lower rung and stream at a different resolution, and the
session's own `stream` block is the truth for that. The **`default_*` columns stay**: they remain
the COALESCE fallback here when no launch profile resolves (an `inherit` app while the global
default is unset), they are what `LaunchConsoleSession` uses unconditionally, and they are the
ceiling on the documented `POST /v1/sessions` stream-override escape hatch, which is reachable for
**any** app and not only a formerly-`custom` one.

*(UI-P1; widened by Steam library discovery Phase 3)* `kind`
(`"game" | "desktop" | "launcher"`) is the library classification, **presentation only** —
it exists so the client can split and filter the library. Nothing in scheduling, admission,
profile/codec resolution, or the agent wire reads it. It is defined on `AppListItem`, so the
single-app read (`App`) and the admin read (`AdminApp`) inherit it — they are `allOf`
compositions over the same shape. `"launcher"` (Phase 3, migration 0044) is the category the
Steam **provider app** is filed under once it has derived children; it does **not** mean
"launchable" and it is **not** the discovery trigger — that is `AdminApp.library_provider`, and
nothing server-side branches on `kind`. A pre-Phase-3 client holding a closed two-value union
receives `"launcher"` harmlessly: the tile shows under "All" and under no segment.

*(Steam library discovery, Phase 3)* `parent_app_id` (uuid or `null`, **always serialized**) is
the app this tile is **derived** from — `null` for a normal app, which is every app predating
migration 0044. It is on the public read shape, unlike `origin` and `library_provider`, for one
concrete reason: the single-writer lock belongs to the **parent's** home, so while any tile in a
family is live every sibling answers `409 home_in_use`. The client needs this field to mark those
siblings blocked rather than let the user find out by clicking. **That is presentation; the
enforcement is the server's `409`** (§Derived tiles).

*(Steam library discovery, Phase 1)* `external_source` (`"" | "steam"`) and `external_id` say
**which provider title this app is** — "this app *is* Steam appid 570". Both are **always
serialized**, and **`""` on both is the meaningful default**, not a missing value: it means "this
app is not a provider title", which is the state of every app that predates migration 0042. They
sit on `AppListItem`, so `App` and `AdminApp` inherit them the same way they inherit `kind`; they
are **identity**, not operator configuration, which is why they are not admin-only like
`runtime_preset_id`. **Phase 1's only reader is artwork resolution** (§Cover artwork): an app
carrying an appid resolves its two crops by that id and never enters the fuzzy title matcher.
Nothing in scheduling, admission, profile/codec resolution, or the agent wire reads them.

*(UI-P1)* `favourite` is **whether the calling user has favourited this app**, always
serialized. It is resolved per request from the **bearer identity** — it is never a stored
property of the app, never settable on the write shape, and never assertable by a client.
Cross-user isolation is structural rather than a check: every favourite read and write is
scoped to the bearer's `user_id`, and **no endpoint takes a `user_id`**, so there is no shape
in which one user can read or set another's favourites. Because `favourite` sits on
`AppListItem`, it is **required on every read shape that composes it** — including `AdminApp`
(`GET /v1/admin/apps`), which must therefore join the acting admin's own favourites rather than
serialize a placeholder. There is deliberately **no server-side `?kind=` filter** on this endpoint — the client filters the single page it already
holds; a filter parameter would be a second way to express the same view for no gain. That is
a decision, not an oversight.

**Per-title facts and two more art URLs.** *(Amendment 38, #720, signed off 2026-10-16.)*
Eight read-only fields on `AppListItem`, so `App` and `AdminApp` carry them too. They are facts
about the title and the same for every caller. A control plane with this amendment always
serializes them; `openapi.yaml` lists them as optional so a client also reads an older control
plane, which sends none.
```json
{ "added_at": "2026-08-01T12:00:00Z",
  "genres": ["Action", "Free To Play"], "developer": "Valve", "publisher": "Valve",
  "release_date": "9 Jul, 2013", "controller_support": "full",
  "logo_url": "/v1/artwork/<sha256>.png", "icon_url": "/v1/artwork/<sha256>.png" }
```
- `added_at` is `apps.created_at`: when an admin created the app or, for a discovered tile, when
  the first library scan to find the title on any user's host created it. It is the value this
  list is ordered by and the one `GET /v1/me/highlights` ranks `recently_added` by. It is not
  when the caller was entitled.
- `genres` (strings, `[]` when unknown), `developer`, `publisher`, `release_date` and
  `controller_support` (each a string or `null`) come from the Steam store's appdetails answer,
  the same response the opt-in appdetails lookup already reads (§Library discovery,
  `library_discovery_appdetails_enabled` / `QUASAR_STEAM_APPDETAILS_LOOKUP`, default off). With
  the lookup off they stay empty and nothing is sent to Valve. A Steam title's tile gets them on
  the scan that creates it; an existing tile gets them on a later scan that observes it, through
  the same bounded backfill that fills `description`. They are written once and not refreshed.
  An app no scan observes, which is every manual app, keeps them empty.
  - `genres`: the store's genre names, in English and store order, without duplicates.
  - `developer` / `publisher`: the store's developers / publishers joined with `", "`, in store
    order.
  - `release_date`: the store's release-date text as given (`"9 Jul, 2013"`), for display. Its
    format is Valve's; a client must not parse it as a date.
  - `controller_support`: `"full"` or `"partial"` as the store reports it, `null` otherwise.
- `logo_url` (the title's logo on a transparent background) and `icon_url` (a small square icon)
  are two more crops beside `cover_url` and `hero_url` (§Cover artwork, "Logo and icon"): local
  `/v1/artwork/` paths, written only by the artwork service, `null` when there is none.
- None of the eight is accepted on `AppWrite`. Like `hero_url`, a create or patch naming one is
  `400 validation_failed` (`DisallowUnknownFields`).

### `GET /v1/apps/{id}`
Single app, same fields as a list item — including `kind`, `external_source`/`external_id`, and
the caller-resolved `favourite`. `404` if absent or disabled.

**Entitlement scope *(Steam library discovery Phase 2)*: for a non-admin caller this is `404`
when the caller is not entitled**, folded into the existing no-such-app answer rather than given
its own status. This endpoint is already an existence check for a non-admin — a disabled app is
`404` too — so collapsing "not entitled" into it leaks nothing and is the correct posture for a
per-user library: the caller cannot tell "no such app" from "not yours". `403` is reserved for the
two *writes* that follow (`PUT /v1/me/favourites/{app_id}`, `POST /v1/sessions`), where the caller
has deliberately named a specific app and needs an actionable answer.

> **The admin branch of this route is NOT entitlement-filtered, and that is deliberate. Do not
> "fix" it.** This route has always had two behaviours: for a non-admin it is the library read
> above; **for an admin it returns the full admin shape** — disabled apps included, `runtime_spec`
> included. **It is the admin app-editor's loader** (`web/src/api/admin.ts:160`), and **there is no
> `GET /v1/admin/apps/{id}` route** to move that load onto. Filtering it would make an app
> **un-editable the instant an admin restricted it** — an operator lockout with no recovery inside
> the product, reachable by using the feature exactly as intended.
>
> **The asymmetry, stated plainly so a future reader does not read it as a bug:** an admin can read
> one app's detail here while that same app is **absent from their own `GET /v1/apps`**. That is
> consistent, not contradictory — §Authorization's admin surface is "the whole fleet's
> configuration", the library is "what *I* may launch", and this route serves both. Nothing an
> admin can read here is anything `GET /v1/admin/apps` would not already hand them, so the
> asymmetry concedes no information. **What it does not do is grant a launch:** `POST /v1/sessions`
> and the swap are entitlement-checked for every role, so an admin who can *read* an app they have
> restricted still cannot *run* it without granting themselves the entitlement.

> Creating/editing apps and managing hosts (`GET/POST/PATCH /v1/apps`, `GET /v1/hosts`) is the
> **admin** surface (`role=admin`), built in P1-3 against the same `schema.md`. The read shapes
> above are the public subset; admin write shapes are P1-3's to define within this contract's
> conventions (no frozen-interface change — they're additive, admin-gated).

**The app write shape and `kind` (UI-P1).** `kind` is **optional** on create and patch.
**Absent = the schema default on create, unchanged on patch. Absence is never a zero value.**
This is the `cb97bfb` trap made explicit: an omitted field that decodes to `""` / `0` and is
then written **clobbers the column default** — that is how four lab-host apps reached
`default_encode_slots = 0` and silently bypassed admission. So `kind` must decode through a
pointer (or an equivalent presence-aware decode), exactly like the numeric `default_*` fields.
An explicit `kind: ""` is **not** "use the default": it is `400 validation_failed`, as is any
value outside `('game','desktop','launcher')` *(Steam library discovery Phase 3 widened the enum;
`'launcher'` is accepted on create and patch and round-trips on every read shape)*. The DB `CHECK`
is the backstop, never the primary gate.

> **Rollout order: control plane before client.** `crud.decodeJSON` sets
> `DisallowUnknownFields()` (`control-plane/internal/crud/handler.go:540`), so a client that
> sends `kind` to a control plane **without** this amendment gets a hard `400 validation_failed`
> — not a silent ignore. Deploy the control plane first; a new client against an old control
> plane fails loudly on every app create/edit.

**The app write shape and `external_source` / `external_id` (Steam library discovery, Phase 1).**
Both are **optional** on create and patch, both admin-gated like every other `AppWrite` field, and
both carry the same presence rule as `kind`: **absent = the schema default (`""`) on create,
unchanged on patch.** An absent field must never be written as a zero value — that is the
`cb97bfb` trap again, and on this pair it has a specific cost: an unrelated `PATCH` that says
nothing about them would silently **un-tag** an app's Steam appid and send its artwork back to the
fuzzy title matcher on the next sweep.

- **An explicit `""` IS valid here, and this is the one place the rule differs from `kind`.**
  `""` is the real domain value for "this app is not a provider title", so `{"external_id": ""}`
  is a deliberate **clear** — a real operation an admin needs — and not `400`. For `kind`, by
  contrast, `""` is outside the enum and is a hard `400`. Absent and `""` therefore mean different
  things and must stay distinguishable on the wire, which is why they decode through a
  presence-aware pointer.
- **`external_source` must be `""` or `"steam"`** (`400 validation_failed` otherwise).
- **`external_id` must be `""` or `^[1-9][0-9]{0,9}$`** — a bare positive integer, no leading zero,
  no sign, no whitespace, no separators. `"0"`, `"007"`, `"1 2"`, `"1;rm -rf /"` and
  `"-applaunch 480 -foo"` are all `400 validation_failed`.
- **Why the id is regex-constrained: argument-injection containment** (spec §10), not a format
  preference. The stored appid is eventually rendered into `STEAM_STARTUP_FLAGS`, whose value the
  `quasar-steam` entrypoint **word-splits** with `read -r -a`. A stored `"480 -foo"` would
  therefore arrive at the Steam client as *two extra arguments*. The flags are built from a fixed
  template with the validated integer interpolated, never by concatenating stored free text.
- **The handler is the primary gate; the DB `CHECK` is the backstop** — `apps_external_source_ck`
  and `apps_external_id_ck` carry the same value set and the same regex (`schema.md`, migration
  0042). Same division of labour as `kind`, with one addition worth stating: because the value is
  written by an automated job and read by a shell-adjacent consumer, the `CHECK` is also the only
  one of the two layers that survives an admin editing the column directly later.
- **The two fields are validated independently.** There is deliberately **no pairing rule** — no
  "a source requires an id", and no reverse. None is needed: an admin who sets one field in one
  request and the other in the next would be rejected by a rule nothing asked for, and a half-set
  pair is **inert**, because the only reader (artwork resolution) requires *both* before it takes
  the by-id path. That is a decision, not an oversight.

> **Rollout order: control plane before client**, for the same reason as `kind` — `crud.decodeJSON`
> sets `DisallowUnknownFields()`, so a client that sends either field to a control plane **without**
> this amendment gets a hard `400 validation_failed`, not a silent ignore.

**The app write shape and `entitle` (Steam library discovery, Phase 2).** `POST /v1/apps` gains one
**optional** request field, `entitle`: `"all" | "none"`, **default `"all"`**.

- **`"all"` (the default, and what an absent field means)** creates the app with an
  `('all', granted_by='admin')` entitlement, so it is immediately visible to everyone — i.e.
  **exactly the pre-entitlements behaviour of creating an app**. `"none"` creates it entitled to
  nobody, for an admin who wants to configure access before anyone sees it.
- **The default is the whole point and is not negotiable.** Once `GET /v1/apps` is
  entitlement-filtered, a newly created app is invisible until something entitles it — so without
  a default grant, *"I made an app and nobody can see it"* becomes the **default** experience. It
  is the same failure as an un-backfilled migration (`schema.md`), one app at a time.
- *(Amendment 21)* With `library_provider` set and `entitle` absent, a mode stored for that
  provider before its app existed replaces the default `all` (§Provider entitlement mode). An
  explicit `entitle` wins and drops the stored mode.
- **CREATE-ONLY.** `entitle` is not accepted on `PATCH /v1/apps/{id}`; sending it there is
  `400 validation_failed` (`crud.decodeJSON` sets `DisallowUnknownFields()`). It describes how an
  app is *born*, not a property it carries — after creation, access is edited through the
  entitlement routes above, which is the surface that produces an audit row and can express a
  per-user grant. A patchable `entitle` would be a second, lossy way to say the same thing.
- **`entitle` is not a stored column and is never returned on any read shape.** It is an
  instruction to the create path; the resulting entitlement row is what persists, and
  `GET /v1/admin/apps/{id}/entitlements` is where it is visible.
- Any value other than `"all"`, `"none"` or absent is `400 validation_failed` — **rejected rather
  than treated as "none"**, because a typo (`"nome"`, `"None"`) that quietly created an invisible
  app would be diagnosed as "the catalogue is broken".
- **The default grant is part of the create, and a failure to write it removes the app.** An app
  that exists with no entitlement is not a security problem but an undiagnosable one — the admin
  sees a created app, every user sees nothing, and no field in the editor explains it. The create
  therefore fails whole (`500`, no app), rather than succeeding into that state.

> **Rollout order: control plane before client**, same reason again — a client sending `entitle`
> to a control plane without this amendment gets a hard `400`, not a silent ignore. Note the
> asymmetry with the *read* path: a client that never sends `entitle` is unaffected by this field,
> but **every** client is affected by the filtered `GET /v1/apps`, which is why this phase's
> client re-pin is scheduled with it.

### Per-app launchable launch profiles *(UI-P5, admin)*

An app may constrain **which launch profiles a user can pick** from the menu beside Play. The
allow-list lives on the **admin** app shapes only — `AdminApp.launchable_profile_ids` on read,
`AppWrite.launchable_profile_ids` on write — because a client is served the already-filtered menu
by `GET /v1/me/profiles?app_id=…` and never needs to intersect anything itself.

```json
// GET /v1/admin/apps → 200 (excerpt)
{ "id": "<uuid>", "name": "Steam", "profile_policy": "prefer", "default_profile_id": "high",
  "launchable_profile_ids": ["balanced", "low-bandwidth"] }
```

- **`[]` = unrestricted** — any launch profile the device is eligible for. This is every pre-UI-P5
  app, so the feature is inert until an operator configures one.
- **Non-empty = INTERSECT with eligibility.** It can only ever *narrow* what eligibility already
  permits. A profile in the list that the device is ineligible for is still not offered.
- **The app's own default is implicitly always included and cannot be removed.** That is
  `default_profile_id` under `profile_policy: prefer`, and it is deliberately **absent from the
  array**: it is one field away, and storing a second copy would need syncing on every default
  change. Under `inherit` there is no app default, so a leftover `default_profile_id` is **not**
  folded in — the account or global default decides there, and folding it in would widen the list
  by one for no stated reason.
- **Only meaningful for `inherit` and `prefer`.** `force` pins the app's launch profile outright.
  Setting an allow-list on a `force` app is **`400 validation_failed`**, and switching an app *to*
  `force` **clears** any stored list even when the request says nothing about it. Both halves are
  the mirror of the admin UI hiding the control: a stored list that can never apply is a rule that
  does nothing today and silently takes effect the moment the policy changes back.
- **Write semantics.** On create, absent or `[]` = unrestricted. On patch, **absent = unchanged**,
  `[]` = clear, a non-empty array = replace wholesale (it is a **set**, not an ordered list — order
  is a launch profile's internal concern, not this one's). **Explicit `null` is `400`**: the
  contract gives it no meaning here (unlike `default_profile_id` and `runtime_preset_id`, where
  `null` means "clear"), `[]` already says clear, and reinterpreting it would silently act on a
  value the caller clearly meant something by.
- Every id must name a **user-visible launch profile** (`400` otherwise). A **rung id** (a stream
  profile, e.g. `1080p60-h264`) is not a launch profile and is rejected — the two id spaces look
  alike and differ only in table. Duplicates are deduped, not rejected.
- **Deleting a launch profile CASCADES** its allow-list rows. It is deliberately **not** added to
  `DELETE /v1/admin/launch-profiles/{id}`'s refuse-if-referenced set: an allow-list entry is a
  restriction naming a catalogue object, not a reference that would be left pointing at nothing,
  and refusing would make retiring a profile harder the more carefully an operator had curated
  their apps. The cost is that a cascade which empties a list turns it back into "unrestricted";
  the affected apps are recorded in the admin activity log so the widening is never silent.

**And the enforcement is at `POST /v1/sessions`, not here.** See §Sessions — the filtered read is a
convenience, the launch check is the gate.

### Favourites — owner-self surface *(UI-P1)*
`RequireAuth`, **any authenticated account — explicitly not admin**. The owner is the **bearer
identity**; `{app_id}` is the only path parameter and there is no `user_id` anywhere in the
surface. The **presence of the row is the fact** — there is no boolean column, no soft delete,
and the composite primary key `(user_id, app_id)` is simultaneously the uniqueness constraint
and the idempotency key (`schema.md` `user_app_favourites`).

**`PUT /v1/me/favourites/{app_id}` — favourite an app:**
```json
// 204 No Content — the app is now among the caller's favourites
```
- **Idempotent** (`INSERT … ON CONFLICT DO NOTHING`). A repeat `PUT` is another `204` and does
  **not** re-stamp `created_at` — favouriting twice must not look like favouriting again.
- `404 not_found` when the app id does not resolve **under the same visibility rule as
  `GET /v1/apps/{id}`** (non-admin: absent *or* disabled; admin: absent). A `204` on a disabled
  app would confirm the existence of something the caller cannot read.
- **`403 forbidden` when the caller is not entitled to the app** *(Steam library discovery Phase
  2)*, checked **after** the `404` above rather than folded into it. This is the one read-adjacent
  place the contract gives a distinguishable answer instead of a uniform `404`, and it is a
  considered trade: `GET /v1/apps/{id}` is a *read*, so collapsing "not entitled" into "not found"
  costs the caller nothing, but this is a **write** the client offers as a toggle on a tile — an
  app the caller can no longer launch should say so rather than appear to have evaporated. The
  existence signal it concedes is bounded, because the caller must already hold a valid app UUID
  to reach it. **Applied to every role, admin included**, unlike the visibility rule above:
  `/v1/me/*` is the user surface by definition, an admin favouriting an app that is not in their
  own library is meaningless, and a role arm here would be the first crack in the no-bypass rule.
- `400 validation_failed` on a malformed UUID. `401` on a missing/invalid token.

**`DELETE /v1/me/favourites/{app_id}` — unfavourite:**
```json
// 204 No Content — the app is not among the caller's favourites
```
- **Idempotent and unconditional** for a well-formed UUID: never-favourited, since-disabled and
  since-deleted all return `204`. It **deliberately never `404`s** — the caller's intent ("this
  is not one of my favourites") is satisfied either way, and an app delete cascades the row away
  on its own, so a `404` here would be unactionable noise. Same posture as
  `DELETE /v1/admin/invites/{id}` and `POST /v1/auth/logout`.
- `400 validation_failed` on a malformed UUID. `401` on a missing/invalid token.

> **No `GET /v1/me/favourites`.** `GET /v1/apps` already carries the joined per-item
> `favourite` state, so a list endpoint would be a **second source of truth** for the same fact
> — two shapes that can disagree, and a client that has to decide which one wins. The favourites
> view is `GET /v1/apps` filtered client-side. This is a decision, not an oversight; revisit it
> only if the catalogue outgrows a single page.

### Entitlements — who may see and launch an app *(Steam library discovery Phase 2, admin)*

An **entitlement** is one fact: *"this subject may see and launch this app"*. It is the object the
roadmap's library-provider model already owns, deliberately built here rather than a narrower
Steam-shaped shortcut (a `visible_to_user_id` column on the app could express neither "everyone"
nor an admin grant nor a future group, and would have to be torn out when a second provider
arrives). **Presence of the row is the fact** — no `revoked` boolean, no soft delete.

`RequireAuth → RequireAdmin`, like every other admin route. **These four are the only way to widen
visibility**, which is exactly what lets `GET /v1/apps` and `POST /v1/sessions` stay filtered for
admins too: an admin who cannot see something grants it here, and the grant is written to
`GET /v1/admin/activity` (`app.entitlement.grant` / `app.entitlement.revoke`).

**Two subject shapes, and only two in Phase 2.** `subject_type: "all"` (with **no** `subject_id`)
means everyone; `subject_type: "user"` (with a user UUID) is a personal grant. `"group"` is
additive later — a new value and a third uniqueness key, no shape change — and is deliberately not
shipped now.

**The entitlement object** (identical in all three read shapes):
```json
{ "id": "<uuid>",
  "subject_type": "user",          // "user" | "all"
  "subject_id": "<uuid>",          // null when subject_type is "all"
  "subject_username": "alice",     // null when subject_type is "all"; joined for display
  "app_id": "<uuid>", "app_name": "Foo",
  "granted_by": "admin",           // "admin" | "provider" | "migration"
  "granted_by_user": "<uuid>",     // the acting admin, null otherwise
  "source_ref": "",
  "created_at": "..." }
```
`granted_by` is **provenance, not authority** — every one of the three grants the same access.
`"migration"` is the 0043 backfill and only ever that, so *"who made this app public"* answers
"it was public before entitlements existed" rather than falsely attributing it to whichever admin
happened to act first. `"provider"` is written by library discovery in **Phase 4** — nothing
writes it yet; it is in the contract now so revoking one is already a working path the day the
first one appears. `source_ref` is free-form provenance for a provider grant and is `""` for
everything Phase 2 writes.

**`GET /v1/admin/apps/{id}/entitlements` — who can see this app:**
```json
// 200
{ "items": [ { "subject_type": "all", "subject_id": null, ... },
             { "subject_type": "user", "subject_username": "alice", ... } ] }
```
Ordered **`all` first, then by username** — the "Visible to" control reads top-down and "everyone"
is the fact that subsumes the rest. `404 not_found` if the app does not exist; `400
validation_failed` on a malformed UUID.

**`POST /v1/admin/apps/{id}/entitlements` — grant:**
```json
// request
{ "subject_type": "user", "subject_id": "<uuid>" }
// 201
{ "entitlement": { ...the object above... } }
```
- `subject_type: "all"` must **omit** `subject_id` (or send it empty); anything else is
  `400 validation_failed`. `subject_type: "user"` **requires** a user UUID. Any other
  `subject_type` is `400`.
- **`409 conflict` when that subject already holds an entitlement for this app.** Not a silent
  idempotent `201`: the two are genuinely different outcomes for an admin who believes they are
  granting access to someone new, and the underlying uniqueness is per **shape**, so the honest
  answer to "grant again" is "there is already one".
- `404 not_found` if the app or the named user does not exist.
- The grant is always recorded as `granted_by: "admin"` with the acting admin in
  `granted_by_user`. A client cannot assert either.

**`DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}` — revoke:**
```json
// 204 No Content
```
- **Scoped to the app in the path**, not a bare delete by id: the entitlement must belong to
  `{id}`, and a well-formed pair that does not match is `404 not_found`. So a stale admin page
  cannot revoke an entitlement on some *other* app by replaying an id it still holds, and the URL
  means what it reads as.
- `400 validation_failed` if either id is malformed.
- **Revoking an `all` row does not revoke anybody's personal grant, and vice versa.** They are
  independent facts about the same app and the schema deliberately allows both to exist.
- *(Amendment 23)* **A revoke ends the sessions it left unentitled.** A session on this app, or
  on a tile derived from it, whose owner no longer holds an entitlement is `stopping` before
  the `204`. The rule is in §Derived tiles, amendment 23.
- **A `granted_by: "provider"` revoke is not permanent** and a client showing this surface should
  say so: the next library sync re-grants it if the title is still installed. Permanent fleet-wide
  suppression is the ignore-rule path (Phase 4), not per-user revocation — otherwise an admin
  revokes the same junk tile once per user, forever.

**`GET /v1/admin/users/{id}/entitlements` — the per-user direction:**
```json
// 200
{ "items": [ { "subject_type": "user", "app_name": "Foo", ... } ] }
```
Ordered by app name. `404 not_found` if the user does not exist.

> **This returns the user's PERSONAL grants only — deliberately not the `all` rows they also
> benefit from.** It is the one place in this surface where the obvious implementation is the
> wrong one, so the reasoning is recorded rather than left to be rediscovered. Including the `all`
> rows would make this screen **a per-user copy of the entire catalogue**, on which every Revoke
> button has a **fleet-wide** effect — an admin looking at *alice's* page, clicking Revoke on a
> row shown as alice's, and removing the app from **everyone**. The narrower answer is also the
> one that matches the question this route exists to answer: *"what has been granted to this
> person specifically?"* The fleet-wide view of an app's access is the app-direction route above,
> where an `all` row is unmistakably an app-level fact. A future reader who wants "everything this
> user can see" should note that it is already answerable — it is `GET /v1/apps` as that user —
> and that widening *this* route to produce it is the change being warned against.

### `DELETE /v1/apps/{id}` — remove an app *(admin-delete)*
Admin-only. Removes an app from the catalog entirely.
```json
// 204 No Content — app removed; its terminal session history is purged
```
- **Refuse-if-in-use.** `409 conflict` if any **non-terminal** session
  (`pending`/`assigned`/`starting`/`running`/`stopping`) references the app — disable it
  (`PATCH … {"enabled": false}`) and let live sessions drain first.
- **Cascade.** On success the app row is deleted; its **terminal session history** (and those
  sessions' metrics/tokens) cascade away, and its managed homes are tombstoned for GC. FK policy in
  `schema.md` (`sessions.app_id` → `ON DELETE CASCADE`, `user_homes.app_id` → `ON DELETE SET NULL`,
  migration `0014`). *(Phase 2: its **entitlements** cascade away too — `entitlements.app_id` is
  `ON DELETE CASCADE`. An entitlement to an app that no longer exists has no meaning, and leaving
  one behind would silently re-grant access if the id were ever reused.)*
- *(Amendment 22)* **Refuse deleting a provider's only app while discovery is on.** `409
  provider_enabled` when the app has a `library_provider`, no other app has that provider, and
  library discovery is enabled: the next reconcile would create a new provider app open to
  everyone and drop this app's restriction. Same rule as the `PATCH` clear (§Provider
  entitlement mode), under the same per-provider lock. Disable library discovery in Settings
  first; with discovery off, or another app holding the provider, the delete goes through.
- **Errors:** `404 not_found` (no such app); `409 conflict` (in use by a non-terminal session
  or a canonical managed-home hold awaiting cleanup proof or audited repair); `409
  provider_enabled` (amendment 22, above).

### Runtime presets *(UI-P3, admin)*
A **runtime preset** is a reusable container configuration many apps inherit instead of
repeating: image, launch arguments, environment, mounts, and the managed-home storage defaults.
`apps.runtime_preset_id` points at one; **`null` means the app carries everything itself, which
is exactly the pre-UI-P3 behaviour.**

> **Not a launch profile.** UI-P4's *launch profiles* are the quality/encode chain and *stream
> profiles* are its rungs. A runtime preset configures **what container runs**; a launch profile
> configures **how the stream is encoded**. They are unrelated objects that happen to sit one
> admin page apart, so the vocabulary must never be blurred — in the API, the docs, or the UI.

All five routes are **`RequireAuth → RequireAdmin`**, server-enforced.

**`GET /v1/admin/runtime-presets`** — list every preset:
```json
// 200
{ "items": [
    { "id": "<uuid>", "name": "Steam (Proton)", "description": "...",
      "image": "ghcr.io/quasar/steam:latest",
      "args": ["-silent"], "env": { "PROTON_VERSION": "9.0" },
      "mounts": ["/data/steam-cache:/cache"],
      "managed_home": true, "home_container_path": "/home/quasar",
      "network": "bridge",
      "used_by": [ { "id": "<uuid>", "name": "Weston Smoke" } ],
      "created_at": "...", "updated_at": "..." } ] }
```
`used_by` is **resolved per read, never stored** — the apps whose `runtime_preset_id` is this
preset. It is what makes the admin UI's "Used by" row and its disabled-Delete affordance
possible; it is not the enforcement (see `DELETE` below). It is `[]` for an unused preset.

**`GET /v1/admin/runtime-presets/{id}`** — one preset, same shape, wrapped in
`{ "runtime_preset": … }`. `404` if absent.

**`POST /v1/admin/runtime-presets`** — create. Only `name` is required; **every other field
absent falls through to the server default and is never written as a zero value**. `args` and
`mounts` must be arrays of strings and `env` an object of string values (`400` otherwise);
`home_container_path` must be absolute. A duplicate `name` is `409 conflict`. Returns `201` with
`{ "runtime_preset": … }`.

**`network`** *(first-run-experience §S2, additive)* is one of the **closed** set
`"" | "none" | "bridge"`; any other value is `400 validation_failed`. `"host"` is refused the same
way, with the `400` naming `QUASAR_CONTAINER_NETWORK` and why: `--network host` removes the
container's network namespace rather than widening it, exposing the host's own loopback (control
plane, Postgres, the docker proxy, any admin-only port) to the app — and because a preset is
portable (it can be materialized from a catalog image manifest authored on another machine),
accepting `host` here would let a manifest dissolve the isolation boundary on every host that
installs it. Host networking stays reachable only through the agent's own host-local
`QUASAR_CONTAINER_NETWORK` operator knob, never through this API. On create, absent falls through
to the server default (`""`, inherit) like every other field. On patch, absent means unchanged and
an explicit `""` is a real, meaningful write — it clears an app-owned override back to inherit,
distinct from omitting the key.

**`PATCH /v1/admin/runtime-presets/{id}`** — edit. **Absent means unchanged**, never "reset to
default". The edit **takes effect on the next launch of every app using the preset, with no app
edit** — that is the entire point of the object (see the merge rules below). `404` if absent,
`409` on a name collision.

**`DELETE /v1/admin/runtime-presets/{id}`** — delete, **refuse-if-in-use**:
- `409 conflict` while **any** app references the preset, *including a disabled one* — a disabled
  app still holds the reference and would still be silently reconfigured. Point the apps
  elsewhere (`PATCH /v1/apps/{id} {"runtime_preset_id": null}`) first.
- The DB foreign key is `ON DELETE RESTRICT` (`schema.md`) as a **backstop**, not the gate:
  `SET NULL` would silently strip an app's image/env/mounts and let it launch with a smaller
  spec instead of failing, which is precisely the class of silent misconfiguration this feature
  exists to prevent.
- `204` on success, `404` if absent.

**The app write shape and `runtime_preset_id`.** `AppWrite` gains an **optional**
`runtime_preset_id`. On create, absent/`null` = no preset. On patch it is **tri-state**: absent =
unchanged, explicit `null` = clear the reference (the app goes back to carrying everything
itself), a uuid = set it. A uuid that does not resolve is `400 validation_failed` at write time —
never an FK error surfacing at launch. It is returned on **`AdminApp`** only: a preset is
container configuration like `runtime_spec`, not library presentation, so no public read shape
carries it. The value returned is the app's **own stored column** — the read shape shows the
operator what they typed, never a pre-flattened merge.

**Merge rules — resolved server-side at launch.** The control plane flattens the preset and the
app's own runtime configuration into the single opaque spec the node agent receives, on the same
per-launch path that already assembles `runtime_spec`. **The agent sees no difference: exactly
one flattened `app` object, and `agent-api.md` is unchanged.** Flattening is deliberately *not*
done in the admin UI on save — that would freeze a copy per app and an edit to the preset would
reach nobody.

| field | rule |
|---|---|
| `env` | preset first, app second. **A key present on both takes the app's value** — the app is the more specific object. |
| `mounts` | **appended**, preset first, **no dedupe**. Two mounts on the same container path is a real misconfiguration and must **surface**, not be silently resolved by the server picking one. |
| `args` | appended, preset first. Argument order is meaningful; the app's follow the preset's. |
| `image` | the app overrides when set; **blank or absent inherits the preset's**. |
| `managed_home` / `home_container_path` | the preset provides the **default**; the app may override. `apps.managed_home` is `NOT NULL DEFAULT false` with no "unset", so an app can turn a managed home **on** when its preset has none but cannot turn a preset's **off** — a preset that provisions a per-user home is a storage guarantee for everything inheriting it. An app whose `home_container_path` is still the schema default has expressed no preference and takes the preset's path. |
| `network` | *(first-run-experience §S2, additive)* same rule as `image`: the app's own `runtime_spec.network` overrides when set; blank/absent inherits the preset's. **When neither states one, the key is omitted entirely** from the flattened `app` object sent to the agent — not sent as `""` — so the agent's own host fallback chain (`QUASAR_CONTAINER_NETWORK`, else `none`) applies exactly as it does for an app with no preset at all (`agent-api.md` `session_assign.app.network`). (none|bridge only — see POST above) |

Any other key in the app's `runtime_spec` (`gpu`, and anything added later) passes through
untouched. **An app with no preset dispatches a `runtime_spec` byte-identical to before this
feature existed** — the no-preset path returns the stored JSONB verbatim, without even a
decode/re-encode round trip.

*(Amendment 82, accreleus/quasar#1201, 2026-11-16, additive.)* The admin app shape (`AdminApp`:
`GET /v1/admin/apps`, the admin branch of `GET /v1/apps/{id}`, and the app create and PATCH
answers) gains two read-only fields, the home a launch of the app gets now:
**`effective_managed_home`** (bool) and **`effective_home_container_path`** (string). They are
the `managed_home` / `home_container_path` merge above, computed at read time by the same rule
the launch path uses, from the app's own values and its runtime preset's (for a derived tile,
its parent's values and preset). With no preset they equal the stored values. `managed_home` and
`home_container_path` keep their meaning, the app's own stored columns. Both new fields are
always serialized by an amendment-aware server, absent from an older one, and ignored on write.
`effective_home_container_path` is where a managed home would be mounted; when
`effective_managed_home` is false nothing is mounted there. Known under-declaration:
`openapi.yaml` still declares the admin branch of `GET /v1/apps/{id}` and the create and PATCH
answers as `{ app: App }`, though an admin receives the `AdminApp` shape there, these fields included. A
generated client reads them from `AdminApp`.

---

## Stream profiles and launch profiles *(UI-P4, admin)*

Two objects, and keeping them distinct is the entire point of this section. A third noun,
**runtime preset** (above), configures *what container runs*; these two configure *how the stream
is encoded*. Blurring any of the three in a field name, a route or UI copy is the specific mistake
this naming exists to prevent.

- **Stream profile** = **one encode rung**: one codec, one resolution, one frame rate, one bitrate,
  one ABR floor, one playout0, one hardware-encoder requirement, one browser-support hint, plus its
  eligibility thresholds. "AV1 1440p60 at 9 Mbps" is one row. **Not user-facing** — no user ever
  picks one directly, and they are never returned outside an admin read or a launch profile's
  `rungs[]`.
- **Launch profile** = an **ordered list of stream profiles**, best first. This is what a user
  picks, what the global default points at, what a user preference points at, and what an app pins.
  "High" is AV1 1440p60, then HEVC 1440p60, then H.264 1080p60.

Resolution can rise with codec efficiency because each rung carries its **own** resolution **and**
its own bitrate. Falling through a rung can therefore change resolution as well as codec. That is
intended, and it is the whole reason for the two objects.

**Fall-through happens at LAUNCH ONLY, never mid-session.** A mid-session resolution change is a
WebRTC renegotiation and is deliberately out of scope; the one-offer-per-session invariant is
unaffected by this feature.

### Stream profiles — `/v1/admin/stream-profiles`

```json
// GET /v1/admin/stream-profiles → 200
{ "items": [
  { "id": "1440p60-av1", "display_name": "AV1 · 1440p60",
    "codec": "av1",
    "width": 2560, "height": 1440, "fps": 60,
    "nominal_bitrate_kbps": 9000, "abr_floor_kbps": 3500,
    "min_offer_bandwidth_kbps": 11000, "recommended_offer_bandwidth_kbps": 13500,
    "headroom_factor": 1.5, "max_startup_rtt_ms": 0, "min_decode_height": 1440,
    "high_refresh_display": "none", "hardware_encoder_required": true,
    "browser_client": "recommended", "playout0_ms": 50,
    "h264_profile": "high", "visibility": "internal",
    "used_by": [ { "id": "high", "display_name": "High" } ] }
] }
```

- **`codec`** is a single value from the **catalog** vocabulary `h264 | hevc | av1`. Note `hevc`,
  not the wire `h265`; the rename is bridged in exactly one place server-side and never on this
  surface. **This replaces the old `codecs[]` list and its `launchable | future | unsupported`
  status enum, both of which are gone** (amendment B3). A rung *is* a codec.
- **`h264_profile`** stays on the rung and applies to the `h264` codec only. The browser (WebRTC)
  receiver rejects High on both VA and NVENC, so a browser launch still negotiates down to the
  constrained-baseline floor; the rung records the preference for a capable client. Unchanged.
- `POST` creates, `PATCH /{id}` edits, `DELETE /{id}` removes. **`DELETE` is `409 conflict` while
  the rung is listed by any launch profile *or* while any session recorded it as the rung it
  resolved to.** The admin UI's disabled Delete button is a UX affordance, never the enforcement.
- `used_by` lists the launch profiles that list this rung, and is shown **inside the editor** as
  well as the list: editing a shared object changes every consumer, and that is worth seeing
  before you type.
- **`session_count`** (additive, admin read only, omitted when zero) is the **second** `used_by`
  dimension: the number of sessions whose `stream_profile_id` is this rung. It exists because
  `sessions.stream_profile_id` is a plain foreign key with **no `ON DELETE` clause** — deliberately
  `NO ACTION`, since `ON DELETE SET NULL` would erase which rung a historical session actually got,
  which is the whole reason the column exists. One historical session therefore refuses the delete
  at the database, and a rung named by session history is effectively **permanent**. A client must
  treat a non-zero `session_count` exactly like a non-empty `used_by` when deciding whether to
  offer Delete; a rung with only session references can be removed from every launch profile but
  never deleted.

### Launch profiles — `/v1/admin/launch-profiles`

```json
// GET /v1/admin/launch-profiles → 200
{ "items": [
  { "id": "high", "display_name": "High",
    "description": "The 1440p rung for modern codecs, 1080p on H.264.",
    "visibility": "user", "sort_order": 20,
    "rungs": [ { "position": 1, "stream_profile": { "id": "1440p60-av1",  "...": "..." } },
               { "position": 2, "stream_profile": { "id": "1440p60-hevc", "...": "..." } },
               { "position": 3, "stream_profile": { "id": "1080p60-h264", "...": "..." } } ],
    "used_by": { "apps": [ { "id": "<uuid>", "name": "Steam" } ],
                 "global_default": true, "user_preferences": 2 },
    "warnings": [] }
] }
```

- *(Amendment 54, accreleus/quasar#1026)* A launch profile also carries **`transport`**
  (`webrtc` | `webtransport_opt_in` | `webtransport`, default `webrtc`): whether its sessions may
  use WebTransport (§Transport — WebRTC and WebTransport). *(Amendment 61, accreleus/quasar#1217:
  also `default`, now the default: follow the instance setting `default_transport`, §Transport ▸
  The instance default.)*
- *(Amendment 55, accreleus/quasar#1050; amendment 58)* and **`pyrowave_mode`**
  (`off` | `allow` | `prefer`, default `off`) and **`pyrowave_kbps`** (default `null`): whether its
  users may pick Ultra-low latency (PyroWave), whether Auto may pick it, and the most bitrate it
  may use (§Ultra-low latency (PyroWave)).
- **Order is preference.** The write shape takes an **ordered array of stream-profile ids**; the
  server assigns `position` from that order. A client does not send positions.
- A stream profile may appear **at most once** in one launch profile (`400 validation_failed` on a
  duplicate).
- **The H.264 floor rule.** A launch profile **must** contain at least one rung whose `codec` is
  `h264`: `400 validation_failed` otherwise. **"And it must be last" is a warning, not a
  rejection** — see the amendment block for why. Two warning codes:
  - `h264_floor_not_last` — every rung after the H.264 rung is unreachable, because H.264 passes
    every clamp.
  - `floor_not_least_demanding` — the H.264 rung has a higher `min_offer_bandwidth_kbps` or
    `min_decode_height` than a rung above it, or requires a hardware encoder while a rung above it
    does not. A floor that is harder to satisfy than the rung above it is a misconfiguration.
  - *(Amendment 55; amendment 58)* `pyrowave_needs_webtransport` — `pyrowave_mode` is `allow` or
    `prefer` while `transport` is `webrtc`, so PyroWave can never be offered.
- `DELETE /{id}` is **`409 conflict`** while the launch profile is referenced by any app
  (`apps.default_profile_id`), by the global policy
  (`stream_profile_policy.global_default_profile_id`), or by any user preference
  (`user_profile_preferences.default_profile_id`). All three are foreign keys as of migration 0036;
  the `409` is the application-layer gate and the FK is the backstop, not the other way round.
  *(UI-P5)* Membership of an app's **`launchable_profile_ids`** allow-list is deliberately **not**
  a fourth dimension: it is a *restriction* naming this profile, not a reference that would be left
  pointing at nothing, so the join row **cascades away** with the profile and the delete proceeds.
  The cost — a cascade that empties an app's list turns that app back into "unrestricted" — is
  bounded (the widened set is still only what the device is eligible for, which is the pre-UI-P5
  behaviour, and this list is stream-quality curation, never an authorization boundary) and the
  affected apps are written into the admin activity log so it is recorded rather than silent.

### `GET` / `PATCH /v1/admin/profile-policy`

```json
{ "global_default_profile_id": null, "user_overrides_allowed": true }
```
`global_default_profile_id` names a **launch profile** (`400 validation_failed` for an id that is
not a user-visible launch profile). `null` means there is no global default and the per-user
recommendation from `GET /v1/me/profiles` decides — which is the shipped state, and migration 0036
deliberately does **not** populate it, because doing so would change the effective resolution of
every `inherit` app for every user in one invisible step.

### `GET` / `PATCH /v1/me/profile-preferences`

```json
{ "default_profile_id": "high", "global_default_profile_id": null, "user_overrides_allowed": true }
```
`default_profile_id` names a **launch profile**, owner is the bearer identity, and it is honoured
only while `user_overrides_allowed` is true. The two policy fields are echoed read-only so a client
can render "your admin has pinned everyone to the default" without a second call. *(Amendment 39,
#759:)* both verbs also carry `steam_dialogs` (§Warm Steam, "`steam_dialogs`").

### `GET` / `PATCH /v1/me/ui-preferences`

Per-user client presentation state. The server stores and validates it; it never
acts on it. Nothing in the session pipeline, scheduler, or encode path reads this
table — a corrupt value can only produce a differently-drawn overlay.

`PATCH` is a **partial merge, one level deep**: a body of
`{"session_overlay": {"strip_position": "top"}}` changes only that field and
leaves `strip_preset`, `strip_items` and `strip_auto_hide` alone. Top-level keys
the server does not recognise are **preserved verbatim**, so an older control
plane cannot silently delete a newer client's preferences.

Invalid enum values are a `400 validation_failed`, not a silent clamp: a client
sending `strip_position: "middle"` has a bug, and clamping it to `bottom` would
hide that bug on every device the user owns. *(`strip_position` accepts all four
docks — `top`, `bottom`, `left`, `right` — since the UI v3 amendment,
2026-08-28. The v3 session HUD renders all four; the vocabulary was widened
ahead of it so a user's choice of a side dock can be persisted.)*

`strip_items` mixes two kinds of thing. `signal`, `identity`, `codec`, `metrics`
and `hint` are **readouts** — turning one off removes information. `capture`,
`exit`, `mic` and `fullscreen` are **actions**: they put the controls that were
previously drawer-only onto the always-on strip, so none of them requires
summoning the drawer first. The server treats all nine identically (a validated
boolean it never reads), but a client must not: an action drawn while input is
captured is unreachable, because the pointer is locked to the game. Draw them
only while input is free.

An action item asks the client to **draw** a control; it never grants the
capability behind it. `mic` is the case where the distinction bites: whether a
session may capture microphone audio is `session.mic_granted`, a server
decision, and the two are independent. `mic=true` on a session with
`mic_granted=false` means "the user wants this control on their strip" and must
render as unavailable — not hidden (the user asked for it) and not enabled (the
server said no).

---

### `GET /v1/me/highlights` *(home-rail amendment, 2026-08-05)*

The featured rail on the logged-in landing page. Additive: a new path, no
existing shape changed.

**The server owns the ranking.** That was the explicit decision at sign-off, and
it is the reason this endpoint exists rather than a pair of fields on
`AppListItem`. Order and the per-item `reason` are produced here; a client
renders what it is handed. A client must **not** re-derive the rail by sorting
`/v1/apps` against `/v1/sessions` — two rankers drifting apart is the failure
this design forecloses.

**Why not fields on `AppListItem`.** `AppListItem` is `allOf`-inherited by both
`App` and `AdminApp`, so a field there lands on three read shapes at once,
including admin ones with no use for it. `GET /v1/apps` is also paginated, and
"most played" cannot be *ordered by* a value computed after `LIMIT/OFFSET` has
already been applied — ranking the catalogue by play time would push a
per-row aggregate over `sessions` into the sort key of the hottest endpoint in
the product, to render five cards.

**Entitlement filtering is a correctness requirement, not politeness.** A
session row outlives the entitlement that authorised it: revoking a user's
entitlement does not delete their history. This endpoint therefore applies the
same entitled + enabled predicate as `GET /v1/apps`. Omit it and a revoked title
reappears on the user's home page with its play time attached. The launch itself
is still refused at `POST /v1/sessions` — this endpoint is UX, not the
authorization boundary — but surfacing a revoked app is an information leak on
its own terms.

**Best-effort by contract.** `items` may be shorter than five and is empty for a
user who has never launched anything. An empty rail is a normal state a client
must render, never an error.

`play_seconds` is clamped per session, so an unreconciled `NULL ended_at` is
bounded rather than open-ended, and `state='failed'` sessions are excluded — a
launch that never ran is not play time. *(Amendment 39, #759:)* a parked session
(`kind = 'parked'`) is never counted either: it is a warm Steam, not play (§Warm Steam).

Deliberately **absent** from `Highlight`: the app's name, artwork, kind and
favourite flag (the client already holds the full `AppListItem` and joins on
`app_id` — a second copy would drift the moment artwork is re-resolved), and any
host name (a user-facing `Session` carries `host_id` only, and `GET /v1/hosts`
is admin-gated).

### `GET /v1/me/play-history` *(Amendment 38, #720, signed off 2026-10-16)*

The caller's own play history, one item per app they have played. **`RequireAuth`**; the subject
is always the bearer. No `user_id` parameter, no query parameters, no admin variant.
```json
// 200
{ "items": [
    { "app_id": "<uuid>", "last_played_at": "2026-10-15T21:04:10Z", "total_seconds": 151200,
      "sessions": 42 }
  ] }
```
- **Which sessions count:** the caller's sessions that reached `running` (`started_at` is set)
  and did not end `failed`, a live one included. A launch that never reached `running` is not
  play. A `failed` session is left out even if it ran: that is the rule `play_seconds` on
  `GET /v1/me/highlights` already applies, so the two reads never disagree about a session.
  *(Amendment 39, #759:)* a parked session is never counted, by either read (§Warm Steam).
- **One session's duration:** `started_at` to `ended_at`, or to the time of the request while
  it has not ended, bounded to 0 – 24 hours. That is the highlights clamp: a session whose host
  vanished before it was reconciled has no `ended_at` and cannot grow without bound, and a skewed
  clock cannot make it negative. A session that ended as it started counts, with 0 seconds.
- `total_seconds`: the sum of the app's counted sessions, in whole seconds rounded down, over all
  time.
- `sessions`: how many sessions counted.
- `last_played_at`: the latest end of a counted session, where a session ends at `started_at`
  plus its duration above. A live session makes it the time of the request. Never null.
- **Entitlement-filtered, like highlights.** Only apps the caller can see appear: the enabled and
  entitled predicate of `GET /v1/apps`, amendment 22's parent rule included. A session row
  outlives the entitlement that authorised it, so without this a revoked title would come back
  with its history attached. Revoking access hides the history; it deletes nothing.
- Ordered by `last_played_at`, newest first, then `app_id`. Unpaginated: at most one item per app
  the caller can see. `items` is empty for a user who has never played; that is a normal `200`.
- Nothing here names another user, a host, or how a session streamed. The last session's
  requested-versus-delivered figures are not served: the session row holds what was requested,
  what was delivered exists only as raw telemetry samples, and a host's name is admin-only.

**Why a read of its own.** Not fields on `AppListItem`, for the reasons highlights gives: they
would land on `AdminApp` too, and a per-user aggregate over `sessions` does not belong in the
paginated list. Not highlights itself: that is a ranked rail of at most five.

### Home layout *(Amendment 101, accreleus/quasar#1701, signed off 2026-11-28)*

Which sections the Home page shows, in what order, under what titles. Additive: new paths, no
existing shape changed.

**The server owns the structure; the existing reads still own the content.** A section carries
no data: no apps, no counts, no ranking. It is a reference, and the client fetches each kind's
content from the read that served it before this amendment:

| `kind` | content from |
|---|---|
| `highlights` | `GET /v1/me/highlights` (the featured rail) |
| `jump_back_in` | `GET /v1/me/play-history`, joined to `GET /v1/apps` on `app_id` |
| `favourites` | `GET /v1/apps`, the items with `favourite: true` |

Clients render what they are handed, in the order handed; a client must not re-order, re-title or
add sections of its own.

**The hero is not a section.** A client's page heading or hero (the web client's "Game on") is
its own chrome and is not in the layout. The `highlights` section is the featured rail, and it
goes where the layout puts it. A client whose design draws the rail inside its hero draws the
hero at that position, and at the top of the page without the rail when no `highlights` section
is shown. The featured rail is drawn at most once: at the first shown `highlights` section; a
later one is skipped. "Shown" means enabled and of a kind the client knows (client rules 1 and 2),
whether or not the rail has cards: an empty rail still places the hero.

**Three layers, first one set wins, whole:**
1. the caller's **override** (`PUT /v1/me/home`), `source: "user"`;
2. else the **admin default** (`PUT /v1/admin/home`), `source: "admin"`;
3. else the **built-in default**, `source: "builtin"`:

```json
{ "source": "builtin",
  "sections": [
    { "id": "highlights",   "kind": "highlights",   "title": "Highlights",   "enabled": true, "params": {} },
    { "id": "jump_back_in", "kind": "jump_back_in", "title": "Jump back in", "enabled": true, "params": {} },
    { "id": "favourites",   "kind": "favourites",   "title": "Favourites",   "enabled": true, "params": {} }
  ] }
```

Layers are never merged: an override is a complete layout and replaces the admin default
entirely. A section kind a later server adds therefore reaches the built-in and admin layouts,
not an override saved before it existed; the user sees it after clearing or re-saving theirs.

#### The layout (`HomeLayout`)

- `source`: `"user"`, `"admin"` or `"builtin"`, as above.
- `sections`: ordered, top of the page first; 0 to 16 items. Each item:
  - `id`: the section's stable name within this layout, `^[a-z0-9][a-z0-9_-]{0,31}$`, unique
    within the layout. A client may key state on it (focus, scroll); it means nothing else.
  - `kind`: what the section shows. Today `highlights`, `jump_back_in`, `favourites`; the set
    is open and grows by amendment. A kind may appear more than once.
  - `title`: the heading to show, 1 to 64 characters (Unicode code points), not only
    whitespace, and no control characters (Unicode category Cc). Shown as given. Where a
    client's design gives a kind no visible heading (the web
    client's featured rail), the title is the section's accessible name.
  - `enabled`: `false` keeps the section in the layout but off the page.
  - `params`: an object of per-kind source parameters, always present on a read. **No kind
    defines any today**, so it is `{}`; an amendment that adds one names its key, type, default
    and which kind reads it.

#### Rules for clients (normative)

1. **Skip an unknown `kind`.** Render the remaining sections in order. Never fail the page.
2. **Skip `enabled: false`.**
3. **Ignore `params` keys you do not know.** A missing key takes its documented default.
4. **`404` means an older server:** render the built-in default above, exactly. Any other
   failure of `GET /v1/me/home` (5xx, network) also renders the built-in default rather than an
   empty Home; the read is best-effort, like highlights.
5. A section whose content read is empty (no favourites, never played) may be left off the page,
   as before this amendment. That is presentation, not a layout change.
6. A client need not make the content read of a kind the layout leaves out or disables.

#### `GET /v1/me/home`

**`RequireAuth`**; the subject is always the bearer. `200` with the effective `HomeLayout`.
Always `200` for an authenticated caller: a user with no override on an instance with no admin
default reads the built-in default.

#### `PUT /v1/me/home` · `DELETE /v1/me/home`

**`RequireAuth`**, the bearer's own override only.
- `PUT` replaces the caller's override with the body, `{"sections": [ … ]}` (`HomeLayoutWrite`),
  and answers `200` with the effective layout, now `source: "user"`. Whole replace: there is no
  partial form, and the last write wins.
- `DELETE` clears the override and answers `200` with the layout the caller now sees (`admin` or
  `builtin`). Idempotent: clearing an absent override is the same `200`.

#### `GET` / `PUT` / `DELETE /v1/admin/home`

**Admin** (`RequireAuth` → `RequireAdmin`, §Authorization). The default every user without an
override sees.
- `GET`: `200`, `HomeLayout` with `source` `"admin"` when a default is set, else `"builtin"`.
- `PUT`: body `HomeLayoutWrite`, sets the default; `200`, `source: "admin"`. A user's override
  is untouched.
- `DELETE`: clears the default; `200`, the built-in layout. Idempotent.

Both writes are recorded in the activity log, `home_layout.set` and `home_layout.cleared`, with
`target_type` `instance` and no `details`. A user's own override is not an administrative action
and is not recorded.

#### Validation on write (`PUT`, both routes)

A body that breaks any rule is `400 validation_failed` and nothing is written:
- `sections` is present and an array of 0 to 16 objects;
- the body is at most 64 KiB;
- each section has `id`, `kind`, `title` and `enabled`, meeting the rules above, and no other key
  but `params`. Keys match exactly: a key that differs only in case (`"ID"`) or appears twice in
  one section is refused;
- `title` holds no control character (Unicode category Cc);
- every `id` is unique within the body;
- `kind` is one this server knows (the table above). Unknown kinds are a read-side rule only:
  a server never stores a kind it cannot validate;
- `params`, when present, is an object holding only keys defined for that kind, so `{}` today.
  Absent reads back as `{}`.

Top-level keys other than `sections` are ignored, so a client may send back the body it read,
`source` included. A layout stored by a newer server and read by an older one after a downgrade is
served as stored; its unknown kinds fall to client rule 1.

**Why its own route, not a key in `ui-preferences`.** `ui-preferences` is state the server
stores and never reads, merged one level deep with unknown keys preserved. A Home layout is read
by the server to answer `GET /v1/me/home`, is validated and replaced whole, and needs a "clear,
fall back to the admin default" verb (`DELETE`). It is stored in its own column, never inside the
`ui-preferences` document, so neither route can see or write the other's value (`schema.md`
§`user_ui_preferences`).

---

## Sessions (launch + lifecycle)

### `POST /v1/sessions` — launch
Creates a session, runs the scheduler (pick host+GPU, reserve VRAM+encode slots), tells the
agent to assign+start, and returns the **signaling coordinates** the client connects with. This
is the single hinge to `signaling.md`.
```json
// request — app_id required; profile_id is the normal user-facing selector
// (AS10-03); the explicit stream block remains available for admin/debug/back-compat.
{
  "app_id": "<uuid>",
  "profile_id": "1080p60",
  "stream": { "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 15000 }
}
// 201
{
  "session": {
    "id": "<uuid>", "app_id": "<uuid>", "state": "assigned",
    "profile_id": "1080p60",
    "stream_profile_id": "1080p60-h264",
    "stream": { "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 15000, "h264_profile": "constrained-baseline", "codec": "h264" },
    "created_at": "..."
  },
  "signaling": {
    "url": "wss://<control-plane-host>/v1/signal",
    "token": "<single-use, plaintext, this response only>",
    "expires_at": "2026-06-01T12:01:00Z"
  }
}
```
- *(Amendment 54, accreleus/quasar#1026:)* the request takes an optional `transport`, and the
  `201` carries `transport_options` when the session's transport is WebTransport, beside the
  unchanged `signaling` block (§Transport — WebRTC and WebTransport).
- *(Amendment 39, #759:)* a launch of a Steam parent app or one of its derived tiles by a caller
  who holds a parked session may adopt it rather than place a new one; the request and the `201`
  are unchanged (§Warm Steam, "Claim").
- The scheduler reserves transactionally against `gpus` availability (`schema.md`), and first
  enforces the caller's per-user session quota. Rejections (see §Admission control for the exact
  rule) — in all of which **no session row persists** (quota/availability is checked before the
  row is committed, or the row is rolled back):
  - **`403 forbidden`** *(Steam library discovery Phase 2 — a **new terminal status** on this
    endpoint, which is why that amendment is not additive)* — the caller holds neither an `all`
    nor a personal entitlement for `app_id`. **This is the authorization boundary of the whole
    entitlements feature**; the filtered `GET /v1/apps` is UX, and a client that ignores it and
    posts an app id directly is refused here.
    - **`403`, not `404`.** `GET /v1/apps/{id}` answers `404` for a non-entitled app precisely
      because a *read* can afford to say nothing. A launch cannot: the caller named this app
      deliberately, and "no such app" would send them to report a broken catalogue instead of
      asking an admin for access.
    - **`403`, not `409`.** The three `409`s around it (`profile_ineligible`,
      `profile_not_launchable_for_app`, quota) all mean "valid request, wrong right now". This one
      is a statement about the **caller**, which is what `403` means in this contract.
    - **Checked inside the scheduling transaction, before the quota check and before placement.**
      Authorization precedes resource accounting — a caller who is both unentitled and at their
      session limit must be told "you may not launch this", not "you have too many sessions" —
      and nothing is reserved for a launch that is going to be refused.
    - **For every role, admin included; there is no bypass.** An admin who wants to launch an app
      they have restricted grants themselves the entitlement (`POST
      /v1/admin/apps/{id}/entitlements`), which is one call and leaves an audit row.
  - **`409 session_quota_exceeded`** — the caller already holds `max_concurrent_sessions` active
    sessions (`state ∈ {pending, assigned, starting, running}`, parked sessions not counted).
    *(Amendment 39, #759: this listed `stopping` too. The quota has not counted `stopping` since
    at least the public move; §Admission control has the rule.)*
  - **`503 no_host_available`** — no online host has a GPU that could serve the request.
  - **`503 capacity_exhausted`** — a matching GPU is online but its available encode slots / VRAM
    (totals − active reservations) cannot satisfy the request right now; retryable once a session
    ends.

  At N=1 with generous slots and a quota of 3, the single GPU always satisfies an in-quota
  request — the reservation and quota code paths still run. *(Phase-1 documented a single
  `409 capacity_unavailable` here; P2-01 supersedes it with the codes above — see the amendment
  note at the top of this file.)*
- `signaling.token` is single-use, short-TTL (default 60 s), stored **hashed** on the session
  (`signaling_token_hash`). It is returned plaintext only here. The client must connect promptly.
- The response returns as soon as the session is `assigned` (reservation committed, assign sent
  to the agent). The client then connects to `signaling.url?token=…` and watches the session
  advance `assigned → starting → running` via signaling/`GET`.
- `state` may already be `starting`/`running` by the time the client reads it — these are the
  `schema.md` states verbatim.

### `POST /v1/sessions/{id}/signaling-token` — reconnect signaling

Mints fresh signaling coordinates for an existing session owned by the authenticated caller.
Allowed states are `assigned`, `starting`, and `running`. The operation does not create a session,
reschedule it, or restart its container.

**`503 agent_not_connected` is RETRYABLE and must not be treated as terminal** (amendment,
2026-09-08, Quasar #128). A session now survives a control-plane restart: the agent holds it for a
bounded grace window and re-reports it on reconnect. So this row can be `running` while its host
agent is still reconnecting, and the control plane refuses to mint during that window.

The refusal is deliberate. Minting would hand the caller fresh coordinates, and re-seating them
destroys the peer connection that is still carrying media — after which the attach fails because
the agent is not back yet. A client that retries with backoff keeps its stream and reconnects when
the agent returns; a client that treats this as fatal throws away a working session.

Retry until the host decides: the agent's own grace window is the authority, so a client's retry
budget should outlast it (`QUASAR_SESSION_GRACE_SECS`, 90 s by default). Once that window expires
the session goes terminal and this endpoint answers `409` instead, which IS fatal.

**Response `201`:**
```json
{
  "signaling": {
    "url": "wss://quasar.example/v1/signal",
    "token": "<single-use plaintext token>",
    "expires_at": "2026-07-12T01:02:03Z"
  }
}
```

- `404 not_found`: the session does not exist or belongs to another user.
- `409 session_not_reconnectable`: the session is terminal or stopping. *(Amendment 23: that
  includes a session stopped because its owner lost access, and `/v1/signal` refuses a token
  minted before the stop.)*
- Each successful call inserts a new `session_tokens` row. Concurrent calls are allowed and
  produce independent tokens; consuming one does not invalidate another.
- Normal authenticated API rate limits apply. Plaintext is returned once and never logged.

> **Amendment (#509, 2026-08-26) — operator-configured ICE servers on the signaling coordinates.
> Additive, requires sign-off.** `SignalingCoords` gains **`ice_servers`**, an array that carries
> the STUN/TURN servers the client must configure its `RTCPeerConnection` with. Because the field
> lives on `SignalingCoords`, it reaches the client on **both** paths that mint signaling
> coordinates — the `POST /v1/sessions` launch response and the
> `POST /v1/sessions/{id}/signaling-token` reconnect response — with one addition and no second
> endpoint.
>
> **Shape.** Each element is an `ICEServer` object: `urls` (array of one or more strings, required,
> non-empty) plus optional `username` and `credential`. This is the W3C `RTCIceServer` dictionary
> as the browser already accepts it, so the client passes the array straight through with no
> translation step to get wrong, and a future native client reads the same vocabulary. Every URL
> carries a `stun:`, `stuns:`, `turn:`, or `turns:` scheme. A `turn:`/`turns:` entry carries
> `username` and `credential`; a `stun:`/`stuns:` entry carries neither, since STUN has no
> authentication.
>
> **Always serialized, empty by default.** The control plane puts the array on every response, and
> an unconfigured deployment sends `[]`. That is exactly what the client hardcoded before this
> amendment, so a deployment that configures nothing behaves identically. The field is
> nevertheless declared **optional** in `openapi.yaml`, not required: a client generated at this
> pin must still parse a response from an older control plane that has no such key. A missing key
> and `[]` mean the same thing — connect with host candidates only — so a client reads it as
> `ice_servers ?? []` and needs no other branch.
>
> **Where the value comes from is deliberately not in this contract.** The control plane sources
> the list from its own configuration. Operators of a LAN deployment configure nothing.
>
> **Why the coordinates and not the signaling handshake.** ICE servers are deployment
> configuration, not a negotiated per-message value, and the web client already talks only to the
> control plane (architecture invariant #1). Putting them on the coordinates keeps `signaling.md`
> unchanged — that contract stays a relay of host↔client offer/answer/ICE messages — and gets the
> list to the client before the peer connection is constructed, which is the only moment it can
> be applied. It also lets a deployment mint short-lived TURN credentials per launch later
> without a further contract change, since the coordinates are already minted per launch.
>
> **Secrecy note for implementers.** A `credential` here is readable by every authenticated user
> who launches a session — that is inherent to browser TURN, not a property of this contract.
> Deployments should issue ephemeral (time-limited) TURN credentials rather than a shared static
> password. Like `signaling.token`, `ice_servers` is never written to the admin activity log.

**Response `201` with ICE servers configured** (the same shape on both endpoints):
```json
{
  "signaling": {
    "url": "wss://quasar.example/v1/signal",
    "token": "<single-use plaintext token>",
    "expires_at": "2026-07-12T01:02:03Z",
    "ice_servers": [
      { "urls": ["stun:stun.example.net:3478"] },
      {
        "urls": ["turn:turn.example.net:3478?transport=udp"],
        "username": "<ephemeral>",
        "credential": "<ephemeral>"
      }
    ]
  }
}
```

### `GET /v1/admin/activity` — administrative activity log

Admin-only, newest-first, cursor-paginated history of destructive and operational actions. Each
item contains `id`, `actor_user_id`, `action`, `target_type`, optional `target_id`, bounded
non-secret `details`, and `created_at`. Required actions include configuration changes, agent
restart, host drain/uncordon, console changes, storage GC, and destructive app/host/user/session
operations. Tokens, passwords, invite codes, and signaling payloads are never recorded.

*(UI v3 amendment, 2026-08-28)* Each item also carries `actor_username` (joined at read time,
null when the actor row is gone or the event had no actor) and a server-derived
`severity: info | warn | err`; the feed accepts the optional filters `?action=` (prefix),
`?actor_user_id=`, `?target_type=`, `?since=` and `?q=`. The **action vocabulary in use** is
`app.delete` · `app.entitlement.{grant,revoke,set_mode}` · `app.artwork.{set,upload,cleared,reresolve}` ·
`app.library.rule.{set,delete}` · `library.scan.force` · `runtime_preset.{create,update,delete}` ·
`stream_profile.*` · `launch_profile.*` · `host.{drain,uncordon,delete,restart}` ·
`host.recovery.release` *(amendment 51)* ·
`host.webtransport.update` *(amendment 54)* ·
`host.settings.update` · `console.config.update` · `storage.home.tombstone` · `storage.gc.confirm` ·
`session.{stop,capture,launched,failed}` · `job.{run,update}` · `instance.secret.{set,cleared}` ·
`instance.settings.updated` · `home_layout.{set,cleared}` *(amendment 101)* · `user.{role_changed,disabled,enabled,quota_changed,deleted}` ·
`invite.{minted,revoked}` · `device_sign_in.{approved,denied,issued}` *(amendment 102)* · `device_pairing.{approved,denied,contested,issued}` *(amendment 103)* · `image.{installed,uninstalled,pinned,unpinned,updated,synced}`.
That list is **documentation, not an enum** — `action` is a free string in both `schema.md`
and this contract, and a consumer must render an unrecognized value rather than reject it.
Filter semantics, the severity derivation table, and the `details` shape of each newly-recorded
action are in the UI v3 amendment section below.

#### Launch by profile (AS10-03)
> *Additive amendment — adds an optional `profile_id` request field and an optional
> `profile_id` response field (persisted on the session, `schema.md`); changes no existing
> shape. Wants Opus + human sign-off per the frozen-contract rule.*

`profile_id` is the normal user-facing way to launch: it names a profile from the AS10-01
catalog (the user-facing ids returned by `GET /v1/me/profiles`) and the control plane resolves
it to concrete `width`/`height`/`fps`/`bitrate_kbps`/`h264_profile`/`playout0_ms`. Rules:

- **Resolution & FPS are fixed for the session.** In-session adaptation (ABR, AS10-04+) changes
  bitrate/quality only — never the resolution or frame rate.
- **H.264 profile is negotiated for the transport.** A profile's nominal `h264_profile` (e.g.
  `high`) is its preference for a capable client; the **browser (WebRTC) receiver rejects High**
  (verified on both VA and NVENC), so for today's browser-only transport the launch resolves
  `h264_profile` down to the **constrained-baseline** floor. The selected `profile_id` still
  records the rung. A future native client (AS10-12) — or an explicit `stream.h264_profile`
  override — lifts it. (This is why the resolved `stream.h264_profile` above reads
  `constrained-baseline` even for a `high`-nominal profile.)
- **Eligibility gate.** A user-facing launch naming a profile that is **`ineligible`** for the
  caller's device (the same verdict `GET /v1/me/profiles` returns) is rejected with
  **`409 profile_ineligible`** and no session row persists. A `risky` profile is allowed. A
  caller with no/stale probe is never rejected for eligibility (unknown → allow).
- **Unknown `profile_id`** → `400 validation_failed`.
- **Overrides & bypass (back-compat / admin / debug).** An explicit `stream` block beats the
  profile field-by-field, and its presence — or an **admin** caller — bypasses the eligibility
  gate (and allows selecting a non-user-facing debug/internal profile such as `720p30`). With no
  `profile_id`, behaviour is exactly as before (AS-02 tier selection capped by the app defaults).
- The selected `profile_id` is **persisted on the session** and echoed in every session body
  (launch + `GET`); it is `null` for a legacy/tier/override launch. The resolved concrete values
  live in `stream`; full profile metadata is at `GET /v1/me/profiles` keyed by this id.

*(UI-P5)* **The app's launchable allow-list is enforced HERE.** A `profile_id` outside the app's
allow-list is **`409 profile_not_launchable_for_app`**, and **no session row persists** (the check
runs before the scheduler, so there is nothing to roll back and no reservation to leak). The
allow-list is `AdminApp.launchable_profile_ids` (§Library — per-app launchable launch profiles); it
is empty and therefore inert for every app an operator has not restricted.

- **This is the enforcement, and the UI filter is not.** `GET /v1/me/profiles?app_id=…` returns the
  filtered menu so a client renders the right thing, but this endpoint checks the list itself,
  regardless of which client called. A client-side-only allow-list would be the same class of
  defect as a client-side admin flag.
- **The implicit path is closed too.** A launch with **no** `profile_id` resolves through the app
  pin → user preference → global default → recommendation chain, and the middle two know nothing
  about the app. A user preference or global default outside the allow-list is therefore
  **skipped**, falling through to the next source; the recommendation is computed over the
  **filtered** catalogue. Without this, the implicit path would silently grant what the explicit
  path is rejected for. The app's own pin is never skipped — it is implicitly always included.
- **An explicit `stream` override does NOT bypass it.** This is the one place the override hatch
  stops. `stream` is available to **every authenticated caller** — it carries no role gate on this
  endpoint — so letting it through would make the allow-list opt-out-able by exactly the party it
  constrains: one extra field would defeat the feature, and because an override also short-circuits
  profile resolution, the disallowed chain's rungs, codec and `profile_id` would all be persisted
  and dispatched. The override hatch beats the **eligibility gate** (a device-capability judgement
  an operator may want to force past); it does not beat operator **configuration** of which chains
  an app offers at all. The two claims are different: *"the user could already reach 1080p through
  an override"* is not *"the user can launch a chain the operator removed."*
- **Admin bypasses it**, exactly as admin bypasses the eligibility gate and the override policy.
  `role=admin` is read from the users table server-side, never a client assertion.
- **`force` apps are never restricted** by it: that policy pins the profile, so there is no menu
  for an allow-list to constrain.
- **Why `409`, and why its own code** rather than `400`, `403` or the generic `conflict`: see the
  UI-P5 amendment block. Short version — the id is valid and resolves (so not the `400` reserved
  for an unknown `profile_id`), the refusal says nothing about the caller's identity (so not the
  `403` this API reserves for the role gate), and it is the one 409 on this endpoint a client can
  actually recover from by re-reading its menu (so not the `conflict` shared with "overrides
  disabled" and "codec unsupported by host").
- **KNOWN GAP — an app SWAP does not re-resolve the profile.** `POST /v1/sessions/{id}/swap`
  validates only that the new app fits the held reservation; it does not re-check the allow-list,
  so a session launched on an unrestricted app at `1440p60` and then swapped into an app whose
  allow-list is `["720p60"]` keeps `profile_id = 1440p60` and the stream it was already running.
  **This is deliberate, not an oversight.** A swap must not renegotiate: P2-07's contract is
  explicitly no-resize (the reservation is fixed and the encode pipeline is never structurally
  touched — re-pointing `interpipesrc.listen-to` is the whole operation), and changing the stream
  mid-session would force a WebRTC renegotiation, which is the failure mode issue #68 exists to
  prevent. The allow-list is therefore a **launch-time** rule, and it is stated here rather than
  left to be discovered. It is not a privilege escalation: the wider stream was already granted at
  launch by an app that offered it, and the swap target's own reservation fit is still enforced.
  Narrowing it would mean either refusing such swaps or renegotiating, and both are contract
  changes well beyond this amendment.

*(UI-P4)* `profile_id` now names a **launch profile**, which is the object a user picks. The
**rung** the launch actually resolved to is the separate, additive **`stream_profile_id`** field,
also persisted and echoed in every session body, and also `null` on a legacy/tier/override launch.
`profile_id` answers "what did the user pick"; `stream_profile_id` answers "what did they get".
Because a rung carries its own resolution, those two can legitimately disagree about width, height,
fps and bitrate, and **`stream` is always the truth** for a live session.

#### Rung resolution *(UI-P4)*
> *Supersedes the codec-only clamp chain in §Codec resolution below, which described the same walk
> when the only thing that varied was the codec.*

The launch walks the resolved launch profile's **rungs**, in `position` order, and takes the first
that survives every clamp. The scheduler does not filter by rung: the session is admitted against
the **top rung** (the highest-demand one, so admission can never admit what it would have refused),
and the rung resolves **after** placement, where the host and GPU are known. The resolved rung is
then written back in the single post-schedule stream update the certification cap already performs.

*(amendment 12, #296)* Placement is **codec-aware**, in two grades, and the GPU is still chosen
before the rung:

- **Codec constraint.** An explicit `stream.codec` (the launch panel sends it when the user picks a
  codec by hand; admin and diagnostic callers send it as before) is a **candidacy gate**: only a GPU
  whose codec set contains that codec is a candidate, in the pick, the re-check and the refusal
  diagnosis alike (§Admission control). Nothing is downgraded to another codec.
- **Codec preference.** A launch without `stream.codec` (Auto) carries the distinct wire codecs of
  the chain's rungs, in chain order, that survive the client-side clamps (2/3 and 4). It **orders**
  candidate GPUs — a GPU that can encode an earlier codec ranks first — and never excludes one. A
  legacy/tier launch has no chain and therefore no preference.
- A GPU's **codec set** is `agent-api.md` `capacity.gpus[].codecs`; a GPU that reported none
  inherits its host's `capacity.codecs`, and a host that reported none is h264-only.

> **Amendment 12 withdraws** the sentence *"Placement is deliberately codec-blind: the scheduler
> does not filter hosts by rung"*. What survives of it is that the scheduler does not filter by
> rung; what changes is that it applies the codec constraint and ranks by the codec preference,
> and that clamps 0 and 1 below read the placed GPU's codec set instead of the host's.

| # | clamp | rule |
|---|---|---|
| 0 | explicit `stream.codec` *(amendment 12: sent by the launch panel for a hand-picked codec, and by admin/diagnostic callers)* | selects the first rung with that codec. No such rung ⇒ `400 validation_failed` (unchanged). Because the codec is a placement gate, the placed GPU can always encode it; the refusals move to placement: a capable GPU exists but none is free (slots, VRAM veto) ⇒ **`503 capacity_exhausted`**; no online usable GPU can encode it ⇒ **`503 no_host_available`**; both messages name the codec. *(amendment 12: the former "host cannot encode it ⇒ `409 conflict`" arm is removed from the launch path; `409` for that condition survives only on the certification bench)* |
| 1 | GPU encoder set *(amendment 12; was "host encoder set")* | reject a rung whose codec is not in the **placed GPU's** codec set (`agent-api.md` `capacity.gpus[].codecs`; a GPU reporting none inherits the host's `capacity.codecs`; a host reporting nothing is h264-only). The reason string stays `host_encoder` (§Codec decision) |
| 2/3 | client decode probe | reject a rung whose codec is hard-gated and unproven *(Amendment 35, #605, signed off 2026-10-15.)* (`h265`/`av1` need an explicit `true`, and a stale or absent probe means no; `h264` is rejected only on an explicit `false` in a fresh probe). **Additionally** reject a rung whose `min_decode_height` exceeds the probe's measured decode height — new, because a rung now carries its own resolution |
| 4 | decode-failure history | reject a rung this (user, device) previously failed to decode. **Keyed by rung id** for rows written from UI-P4 onward; a pre-UI-P4 row keyed `(launch profile, codec)` bans every rung of that launch profile using that codec, which is exactly its old meaning |
| 5 | hardware encoder | reject a rung with `hardware_encoder_required` when the placed host has no hardware encoder. Explicit as a clamp for the first time: it was previously only an eligibility input, where host capability is usually unknown |
| — | **floor** | if **no** rung survives, dispatch the **last h264 rung**, bypassing clamps 0 through 5 *(Amendment 35.)* (so an `h264: false` probe never prevents the floor) **including its own `hardware_encoder_required`**. The user picked the launch profile, eligibility already approved it, and a session that cannot resolve anything is a failed launch rather than a degraded one. Same silent-downgrade-to-H.264 posture as Sunshine/Moonlight |

**Why clamp 4 had to change grain.** Two rungs may share a codec at different resolutions, which is
legal under the floor rule and is the normal shape of a real launch profile, and a
`(launch profile, codec)` key cannot tell them apart. Decode failure is also resolution-dependent
(which is why `min_decode_height` exists), so a failure recorded on an AV1 4K rung would otherwise
permanently and wrongly clamp the AV1 1080p rung of the same launch profile on that device.
Presentation-side failures and passes still record at **launch-profile** grain, because they are
genuinely codec- and resolution-independent, and they are what feeds the eligibility check.

#### `client_type` — Path-B identity binding (SPT-05)
> *Additive amendment — one optional top-level string request field; changes no existing shape
> (absent ⇒ today's behavior exactly). No schema column, no frozen `protocol/` contract touched
> beyond this file.*

`POST /v1/sessions` accepts an optional `"client_type": "native" | "browser"` field (absent ⇒
`"browser"`; parsed **leniently** — any value other than the exact string `"native"` is treated as
`"browser"`, never rejected). Its **only** effect is the SPT Path-B H.264 profile lift: the lift to
a rung's preferred `main`/`high` profile fires only when the launch request itself declares
`client_type:"native"` **and** the account's latest stored device probe is native and can decode
that profile. A `"browser"`/absent declaration keeps the constrained-baseline floor regardless of
what probe is stored — this binds the lift to the **launching client's own declaration** rather
than the account's last-seen probe, so a native session can never poison a subsequent browser
launch on the same account with a profile Chrome cannot decode. The web SPA does not send this
field; a native client (Phase 9) must send `client_type:"native"` to receive the lift.

#### `mic` — microphone capture request (2026-08-02)
> *Additive amendment — one optional top-level boolean request field on `POST /v1/sessions`, one
> boolean on every session `stream` body, one instance setting. Changes no existing shape or
> status code (absent ⇒ today's behavior exactly).*

`POST /v1/sessions` accepts an optional `"mic": true | false` field (absent ⇒ `false`). When
`true` **and** the instance setting `mic_capture_enabled` is on, the control plane grants
microphone capture for the session: `session_assign.stream.mic = true` is dispatched to the
agent (`agent-api.md`), and the host's `pc:"audio"` offer carries a client→host microphone
m-line (`signaling.md` §Microphone m-line). When the instance setting is off (or the field is
absent/`false`), the launch **succeeds normally** with no microphone — a mic request against a
mic-disabled instance is not an error, it is silently not granted, and the response reflects
what was granted.

Every session body's `stream` object gains **`mic`: bool** — the granted state, not the
requested state. Enforcement is server-side at launch; there is no per-app or per-user
granularity in v1.

`mic_capture_enabled` (boolean, default `false`) joins `instance_settings` and appears on
`GET /v1/admin/settings` / `PATCH /v1/admin/settings` (optional-pointer decode rule, same as
every other settings field). Admin-gated server-side via the standard `RequireAuth →
RequireAdmin` chain. Flipping it affects only **subsequent** launches; live sessions are
untouched. Microphone *content* is never recorded, relayed to any endpoint other than the
session's own app container, or logged; admin surfaces see only the granted/negotiated state
(`session.effective_media`).

#### Codec resolution (multi-codec)
> *Additive amendment — session bodies gain `stream.codec`; `POST /v1/sessions` gains an optional
> `stream.codec` override. Signed off 2026-07-25. Changes no existing shape or status code.*

Every session is one codec, chosen **server-side at launch** and reported as `stream.codec`
(`"h264" | "h265" | "av1"`; `h265` is HEVC on the wire). The client never selects or negotiates the
codec: it answers the single video codec the host offers. Resolution is, in order:

- **candidates** = the selected profile's `codecs` with status `launchable`, in catalog preference
  order (an `auto` launch with no profile, or a legacy/tier launch, has a single candidate: h264);
- **clamp 1, host encoder** = the placed host's reported wire `codecs` set (`agent-api.md`
  `capacity.codecs`; an old agent reporting nothing is h264-only); *(amendment 12, #296)* now the
  **placed GPU's** codec set (`capacity.gpus[].codecs`, inheriting the host's `codecs` when the GPU
  reported none), as in §Rung resolution clamp 1;
- **clamp 2/3, client decode** = the launching device's capability probe
  (`user_devices.capabilities.codecs`, `POST /v1/me/devices`): h265 and av1 are **hard-gated** on a
  proven `true` (a stale/absent probe resolves to the h264 floor, because sending an undecodable
  codec is a black stream, not a quality drop); *(Amendment 35, #605, signed off 2026-10-15.)*
  h264 is rejected only on an explicit `false` in a fresh probe (`codecs.h264: false`); an absent, stale or non-boolean value accepts it, because absent is not false (`native-client.md` rule 2);
- **clamp 4, decode-failure history** = a non-h264 codec this (user, device, profile) previously
  failed to decode is skipped (`schema.md` `user_device_profile_history.codec`, migration 0032), so
  the session degrades to the next candidate rather than the profile vanishing from the picker;
- **result** = the first candidate surviving all clamps, with a **guaranteed h264 floor**
  *(Amendment 35.)* (h264 is launchable in every profile, so a session can never fail to resolve a codec. A probe's `h264: false` moves the session onto another codec the device decodes, but never removes the floor: if nothing else survives, h264 is dispatched as before, the same silent-downgrade-to-H.264 posture as Sunshine/Moonlight).

**Admin/diagnostic override** *(amendment 12, #296: the explicit codec — the launch panel also
sends it for a hand-picked codec)*. `POST /v1/sessions` accepts an optional `stream.codec` (validated
against `h264|h265|av1`; a bad value ⇒ `400 validation_failed`). It is **orthogonal** to the
`stream.*` resolution envelope: a codec-only override does **not** bypass the profile eligibility
gate (unlike the other `stream.*` fields). It forces a concrete codec, bypassing clamps 2/3
(device decode), 4 (failure history), 5 (hardware encoder) and 6 (encoder throughput). This is
exactly the forced re-test path by which a
previously-failed codec on a since-fixed encoder gets a fresh trial, whose sustained smooth run
records the clearing pass. It does **not** bypass clamp 1 (host encoder capability is physics),
but *(amendment 12, #296)* the explicit `stream.codec` is a codec constraint applied at placement,
so the session is only ever placed on a GPU that can encode it and clamp 1 cannot reject it: no
free capable GPU ⇒ **`503 capacity_exhausted`**; no online capable GPU ⇒
**`503 no_host_available`**; both messages name the codec and no session persists. *(Before
amendment 12, forcing a codec the placed host could not encode returned `409 conflict`; that arm
leaves the launch path and survives only on the certification bench. See §Rung resolution
clamp 0.)* Authorization is unchanged: codec resolution is server-side and the override is honoured
per the caller's role exactly like the other `stream.*` overrides; the codec field is never a
client-asserted capability or an access-control input.

> **UI-P4 retires this paragraph.** `codecs[]` and its `launchable | future | unsupported` status
> enum no longer exist. An admin enables a codec by **adding a rung** using it to a launch profile
> and disables it by **removing that rung** (§Stream profiles and launch profiles). The h264-floor
> requirement survives the change of mechanism: a launch profile must contain an h264 rung. The
> paragraph is kept below as the record of how the rollout switch worked before UI-P4.

**Enabling a codec (admin).** A profile ships with hevc/av1 at status `future` (not launchable), so
the default catalog resolves h264 for everyone. An admin turns a codec on per profile by setting its
`codecs[].status` to `launchable` via the `/v1/admin/stream-profiles` write path (admin-only). The
write validates the catalog codec vocabulary (`h264|hevc|av1`, note `hevc`, the catalog spelling,
not the wire `h265`), rejects a duplicate codec, and requires that **h264 stay launchable** in a
non-empty list (h264 is the unconditional resolution floor, so the catalog must never present it as
disabled while sessions still fall back to it); an empty list maps to SQL NULL and reads back as the
in-code default. A bad codec/status value or a missing h264 floor ⇒ `400 validation_failed`.

#### Codec decision *(UI-P6)*
> *Additive amendment — session bodies gain `codec_decision` and `negotiated_codec`;
> `POST /v1/sessions/{id}/stats` samples gain an optional `codec_mime_type`. Changes no existing
> shape, no status code, no route, and no authorization rule. Nothing on the agent wire
> (`agent-api.md`) is touched: this is a record of a decision the control plane already made.*

The clamp chain above answers "which rung did this session get". It did not answer **"why not the
one above it"** — the resolver's per-rung verdicts were logged and discarded, so after the fact the
only way to explain a fallback was to re-derive it by hand from the host codec set, the device
probe and the failure history, on the assumption all three still read the same as they did at
launch. `codec_decision` is that record, persisted at launch (`schema.md` `sessions.codec_decision`)
and echoed on **every** session body.

```json
"codec_decision": {
  "result_rung": "1080p60-h264",
  "result_codec": "h264",
  "override": null,          // the operator/diagnostic stream.codec that pre-empted the walk
  "floor": false,            // true ⇒ NO rung survived and the unconditional h264 floor fired
  "considered": [            // every rung WALKED, in position order
    { "rung_id": "1440p60-av1",  "codec": "av1",  "rejected_by": "client_decode",
      "selected": false, "clamps_bypassed": false },
    { "rung_id": "1440p60-hevc", "codec": "h265", "rejected_by": "host_encoder",
      "selected": false, "clamps_bypassed": false },
    { "rung_id": "1080p60-h264", "codec": "h264", "rejected_by": null,
      "selected": true,  "clamps_bypassed": false }
  ]
}
```

- `rejected_by` is the clamp that killed the rung, `null` when it passed:
  `host_encoder` (1) · `client_decode` (2/3, codec) · `decode_height` (2/3, resolution) ·
  `decode_history` (4) · `hardware_encoder` (5) · `encoder_throughput` (6) · `unknown_codec` (a rung
  whose catalog codec does not map — hand-edited data; `codec` then carries the raw catalog value).
  Treat the set as **open**: a client must render an unrecognised reason rather than assume the list
  is closed.
- `encoder_throughput` *(NEW, #506)* means the placed host advertises the codec but reported a
  sustained encode throughput below what the launch needs — the **launch-effective**
  `width × height × fps` (the rung's own values, with an explicit `stream.*` size override applied)
  against `capacity.codec_throughput[codec].max_pixel_rate_mpix_s` (agent-api.md). The size is the
  effective one and not the rung's nominal one because an encoder's budget is spent on the pixels
  actually encoded: sizing a 1440p120 chain down to 720p60 asks for 55 Mpix/s, not 442, and must not
  cost the codec. Note this is the one clamp a `stream.*` size override *retargets* rather than
  bypasses — a `stream.codec` override still skips it outright. It exists because
  throughput is codec-asymmetric on the same silicon (a measured 5090 sustains ~395 Mpix/s on
  `vulkanh265enc` and ~1400 on `vulkanh264enc`), and an encoder that cannot keep up back-pressures
  the compositor rather than dropping — so the session runs below its tier with zero drops and zero
  freezes, invisibly. A host that reports no hint for the codec never rejects this way.
- `considered` holds only the rungs actually **walked**. The walk stops at the first survivor, so a
  clean top-rung win lists exactly one entry — that is not a truncated record, it is the whole
  decision.
- `codec_decision` is `null` for every pre-UI-P6 session and for any launch that walked no rung
  chain (console; a legacy/tier launch that resolved no launch profile). Always serialized.

**The three outcomes are deliberately distinguishable, and a client must not collapse them.** The
`codec` a session ends up with is identical in all three; only this record tells them apart:

| outcome | how it reads |
|---|---|
| **won on merit** | `selected: true`, `rejected_by: null`, `clamps_bypassed: false`, `floor: false`, `override: null` — it was measured against every clamp and survived |
| **operator override** (clamp 0) | `override` names the forced codec and the selected rung has `clamps_bypassed: true` with `rejected_by: null`. It **skipped** clamps 2/3, 4, 5 and 6 rather than surviving them — clamp 1 is the only one an override honours, and *(amendment 12, #296)* since the explicit codec is a placement gate the placed GPU can always encode it, so a `rejected_by: "host_encoder"` here is an invariant breach, not a launch outcome (formerly the `409` path; no session persists) |
| **the floor** | `floor: true`, and the selected rung is `clamps_bypassed: true` **while still carrying the `rejected_by` that killed it during the walk**. That pairing is the point: the terminal rung was dispatched *despite* being rejected. Recording it as an unqualified pass would misinform an operator about a session that is, for example, running a codec this device has already failed to decode |

`floor` and `clamps_bypassed` answer different questions — "did anything survive?" versus "was
*this* rung measured?" — and the override case sets the second without the first. Do not merge them.

**`negotiated_codec` — what the receiver actually decoded.** The session body also carries the wire
codec the **client** reports it is decoding (`"h264" | "h265" | "av1"`, or an unrecognised
lower-case token, or `null` until reported), beside `stream.codec`, which is what the **server**
resolved. They should agree. When they do not, that is how a silent fallback or a mis-negotiated
m-line presents, so **both are kept and neither is reconciled away** — a value the server never
resolves (`vp9`) is preserved rather than dropped precisely because it is the loudest case there
is. Comparison is the reader's: the API states two facts and flags nothing.

The value arrives on the existing telemetry path: each sample in `POST /v1/sessions/{id}/stats`
accepts an optional **`codec_mime_type`** (the `getStats()` codec `mimeType`, e.g. `"video/H264"`),
a **sibling string field** alongside `client_health` for the same reason — the `schema.md` browser
metrics dictionary is numeric, and a codec name has nowhere to live inside it. The server takes the
newest sample in the batch that carries a usable value (a batch legitimately ends with samples
posted before `getStats()` resolved the codec), normalises it to the wire vocabulary, bounds it,
and writes it to the session **only when it changes** and **only while the session is non-terminal**
— a late flush from a torn-down client never rewrites the historical record. An unparseable value is
dropped, never stored, and never masks an earlier good one; the POST still returns `202`.
Authorization is unchanged (owner-or-admin, the bearer identity): this is telemetry, and a
non-owner's `403` writes nothing.

### Admission control (P2-01)
> *Additive amendment — the rule the launch path enforces. Defines wire behaviour only; the
> implementation (atomic, no-double-admit-under-concurrency) is P2-03.*

A `POST /v1/sessions` launch is admitted only if **both** gates pass, evaluated in this order:

1. **Per-user session quota.** Let `active` = the caller's sessions in `state ∈ {pending,
   assigned, starting, running}` — see `schema.md` `users.max_concurrent_sessions`. If
   `count(active) ≥ user.max_concurrent_sessions`, reject
   with **`409 session_quota_exceeded`** and persist no row. A `max_concurrent_sessions` of `0`
   blocks every launch for that user. This gate is per-user and independent of host capacity.
   *(Amendment 39, #759, approved in principle by the operator 2026-10-18; text reviewed before
   landing.)* Two corrections. `stopping` is not in the set: this said it was, but the code has
   counted only these four states since at least the public move. A session being torn down
   still holds its GPU reservation (gate 2) and its managed home (`409 home_in_use`), so leaving
   it out of the quota lets nothing run over it. And a parked session (`kind = "parked"`,
   §Warm Steam) is never counted.

2. **Per-GPU capacity (the governor).** The request's resource ask comes from the app row —
   `requested_encode_slots = apps.default_encode_slots` (clients never set this; the `stream`
   block carries resolution/bitrate, not resource reservations). A GPU admits the launch iff
   **each** of the following holds *(amendment 12 adds (c); it was "both")*, with availability derived per `schema.md` §gpus
   (`total − Σ reservations of sessions in {assigned, starting, running, stopping}`):

   **(a) The encode-slot reservation.** This is the real budget and the only race-safe one:
   ```
   encode_slots_available ≥ requested_encode_slots
   ```

   **(b) The live free-VRAM veto** *(#383, amended)*. A GPU whose most recent live sample
   (`gpus.vram_mb_free`, reported on the agent heartbeat — `agent-api.md` §heartbeat) shows less
   free memory than the server's floor is not a candidate, even with slots free. The floor is
   **server policy, not a client or per-app input**.

   The veto is **advisory**: it refuses a GPU that is *already* out of memory; it does not
   allocate or reserve memory, and slots remain the reservation. Because a sample lags reality,
   sessions admitted too recently for the sample to reflect their allocation are debited against
   it.

   The veto **abstains** — admission falls through to (a) alone — whenever the answer is not
   trustworthy: no sample, no sample timestamp, a sample older than the server's freshness
   window, a GPU whose reported total is at or below the floor (an AMD APU's UMA carve-out is not
   the pool the workload lives in), or the floor configured to zero. **Unknown telemetry must
   never reduce availability**: an agent whose sampler breaks cannot be allowed to strangle its
   own host.

   **(c) The codec constraint** *(amendment 12, #296)*. When the launch carries an explicit
   `stream.codec`, a GPU whose codec set (`agent-api.md` `capacity.gpus[].codecs`, inheriting the
   host's `capacity.codecs` when the GPU reported none; h264-only when neither did) does not contain
   that codec is not a candidate. Unlike (b) it is a statement about the GPU's capability, not its
   load, so it applies to the **totals probe** as well as to the candidate and recheck queries: the
   pick, the recheck and the refusal diagnosis all see the same candidate set, as they do for the
   host pin and the image gate. A launch without `stream.codec` has no constraint.

   > **Declared per-app VRAM is no longer part of admission.** `apps.default_vram_mb` and
   > `sessions.reserved_vram_mb` are **deprecated** (`schema.md`). The API still accepts
   > `default_vram_mb` on app write and it is still returned on read, but it no longer influences
   > placement, and new sessions record `reserved_vram_mb = 0`. It was never enforceable — no
   > VRAM cap is applied to a session — so it only ever encoded a guess that under-declaring
   > could silently oversubscribe.

   - If **no online host** has any GPU that could serve the request — no host is `online`, or none
     has a GPU whose **encode-slot totals** could ever satisfy the ask *(amendment 12: or none has
     such a GPU that can encode the constrained codec — the message then names the codec)* —
     reject with **`503 no_host_available`**. This is the "fleet is empty/down" condition; it is distinct from
     "full". Note the VRAM floor is deliberately *not* part of this test: a GPU whose total is at
     or below the floor is abstained from the veto and is therefore servable, so counting the
     floor here would report a merely-busy host as one the fleet can never serve.
   - If a candidate GPU exists (its totals suffice) but **no** candidate currently has enough
     **available** slots, or none currently shows enough **free VRAM**, reject with
     **`503 capacity_exhausted`**. This is the "up but full right now" condition; it is
     **retryable** — a later launch may succeed once an active session ends, or once memory is
     released and the next sample reflects it. *(amendment 12: with a codec constraint, "candidate"
     means a GPU that can encode the codec, so an explicit codec whose capable GPUs are all busy is
     `capacity_exhausted` — the message names the codec — and is never placed on a GPU that cannot
     encode it.)*
   - Otherwise the scheduler picks a satisfying GPU and reserves transactionally
     (`SELECT … FOR UPDATE` on the `gpus` row, P1-8 / P2-03) so concurrent launches cannot
     oversubscribe, commits the `sessions` row as `assigned`, and returns `201`.
     *(amendment 12, #296)* Among satisfying GPUs, a launch without `stream.codec` is ordered by
     its **codec preference** (§Rung resolution): a GPU that can encode an earlier codec in the
     preference ranks ahead of one that can only encode a later one. The key sits **after** the
     home-locality preference (a home on another host is a different install and wins) and
     **before** the load-spread policy, so a free GPU that can give the client its preferred codec
     is chosen over a less loaded GPU that cannot. An empty preference orders nothing. The
     preference is a sort key only — it never excludes a GPU, and the recheck does not apply it.

> **Amendment 11 (#260):** a third sibling, **`503 host_not_ready`**, is returned when an online
> host/GPU would otherwise have qualified and a failing evidence-based readiness check is the only
> reason none did — see "Evidence-gated readiness". The readiness filter sits in the shared
> candidate and recheck filter beside rules (a)–(c); unlike (c) *(amendment 12)* it is **not** in the totals probe, and abstains
> on a stale or absent report.

Both 503s carry the uniform error body and **no** session row persists. The two conditions are
kept distinct so the client and the admin UI can tell "nothing is serving" (`no_host_available`
— operator should check why the agent is offline) from "everything is busy" (`capacity_exhausted`
— a transient, retry-later condition). `503` (not a 4xx) because in both cases the request is
well-formed and authorized; the server simply has no room to place it now.

> **Amendment 40 — a machine-readable reason on `no_host_available` (#602), signed off by the operator 2026-10-21. Additive: one
> optional field on the error body; no status, code or existing field changes.** When the
> launch is pinned to the host that holds the caller's home for this app (§RH05: an existing
> home is a hard host constraint) and that host is `offline` or no longer enrolled, the
> `503 no_host_available` body carries `reason`:
> ```json
> { "error": { "code": "no_host_available", "reason": "home_host_unavailable", "message": "…" } }
> ```
> It is set with or without a codec constraint and names no host. A home host in any other
> status, and every other `no_host_available`, omits it. Only an admin clears this refusal
> (bring the host back, or forget it and release the claim on the saves), so a client SHOULD
> NOT spend its automatic retry on it and SHOULD show its own copy. `reason` is an open string:
> a client treats a value it does not know as absent.

*(Amendment 53, #1001, signed off 2026-10-31.)* `reason` is also set on `409 home_in_use`: `steam_library_open_in_desktop`
when the holder mounts the Steam library as a shared home, `steam_game_running` when the refused
launch (or, amendment 60, swap) shares the library and a Steam-family session holds it. It is absent when the holder is
already `stopping`, and on every other `home_in_use`. `home_host_unavailable` also covers a
sharing launch pinned to the host of the caller's Steam home (§Storage, "A shared Steam
library").

*(Amendment 56, accreleus/quasar#1066.)* `reason` is also `compat_tool_missing` on
`503 no_host_available` when the only reason no online host qualified is that none has the GE
compatibility tool the launched game's per-game mapping names (§Compatibility tools,
"Placement"). Every enabled tool installs on every host, so it clears without an admin once a host
has installed it. If that host's install failed, it clears only when the failed hold is released
(§Compatibility tools, "The first difference").
*(Amendment 71, accreleus/quasar#1178.)* On `POST /v1/sessions/{id}/swap` the same `reason` means
the target game's mapped GE tool is not among the tools the session mounted at launch; the message
says to launch the game on its own, and a retry changes nothing.

*(Amendment 59, accreleus/quasar#1133.)* `reason` is also `steam_restarting` on every
`503 capacity_exhausted` a launch gets while the caller's parked session is stopping (a claim that
fails stops it) or the caller's released runtime holds the home (§Warm Steam, "Claim" and "Park on
exit"). The client keeps its automatic retry for it.

### `GET /v1/sessions/{id}` — poll lifecycle
```json
// 200
{ "session": {
    "id": "<uuid>", "app_id": "<uuid>", "host_id": "<uuid|null>",
    "state": "running", "state_detail": "pipeline live", "error_message": null,
    "profile_id": "1080p60",
    "stream": { "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 15000, "h264_profile": "main", "codec": "h264" },
    "created_at": "...", "started_at": "...", "ended_at": null
  } }
```
Only the owner (or an admin) may read a session (`403` otherwise). *(Amendment 39: a parked
session answers `404` to a caller who is not an admin, §Warm Steam.)* The signaling token is
**never** returned here — only in the launch response.

#### `home_seed` — actual initial managed-home seeding outcome (RH05 #344)

The served owner/admin session read shape (`POST /v1/sessions`,
`GET /v1/sessions/{id}` and session lists, including admin oversight) gains an always-present
nullable `home_seed` object with `{mode,reason}`. Modes are `reflink`, `copy`,
`cold`, `existing`; their exact safe reasons and evidence meaning are in
`agent-api.md` `session_state.home_seed`. `null` means no authenticated outcome
was accepted, including an older agent, a non-managed home or a terminal
failure before provisioning. Never infer cold from null, image readiness,
published-template readiness or a filesystem probe. This is the initial app
launch's outcome only; a later app swap does not update it.

Only a `session_state{state:"starting"}` on the current authenticated
connection from the session's assigned host may set it, while the row is
`assigned` or `starting`. The agent sends this after provisioning; its earlier
`starting` report has no outcome. Once the row reaches `running` or a terminal
state, all seed reports are late and ignored, so a later swap cannot supply the
first outcome. Validate the exact closed mode/reason combinations and object
shape, then write once while the column is null. An identical duplicate is
idempotent; a later conflicting, late, displaced-connection or cross-host
report is ignored. Absence never clears an accepted value. An invalid field
(wrong type, missing/extra key or invalid pair) rejects only `home_seed`: the
`session_state` still drives lifecycle. Decode and validate the field
separately so an invalid type cannot drop a `running` or terminal callback.
Log only fixed `invalid_home_seed`, never the raw value. The field is
observational and never changes admission, lifecycle, image preparation or
home-claim materialization. The documented session SSE route is not yet served;
when implemented, its envelope carries `home_seed` and an accepted outcome
triggers an event, as for other session read fields. Until then, GET/list reads
remain the authority for the operator UI.

The operator UI labels `reflink` as a completed reflinked home; `copy` as a
completed full copy with **no reflink storage saving**; `cold` as a cold start
with no such saving; and `existing` as an existing home preserved. Unknown
future codes render as unknown, not as seeded or storage saving. The accepted
code set is closed; extending it needs a reviewed contract and CHECK migration.
No home path,
user identifier beyond the existing session boundary, command output or
free-text reason is exposed.

#### `app_launch_state` — in-container application launch state (2026-08-02)
> *Additive amendment — one optional, read-only string on the session resource (user and admin
> session GET/list alike), plus one new conventional `state_detail` value. Changes no existing
> shape, field or status code; a client that ignores it behaves exactly as before.*

Every session read shape gains an optional **`app_launch_state`**:
`"starting" | "client_only" | "game_running" | "game_exited"` — the coarse in-container
application launch state last reported by the agent (`agent-api.md`
`session_metrics.app_launch_state`, which is the normative definition of the enum and its
semantics). Read-only: there is no request field and no endpoint that sets it.

**Absence semantics, by reference to `agent-api.md`.** The field is **omitted entirely** when
the app image does not report launch state, and absence means *unknown*. A client MUST treat an
absent field and an unrecognized value identically — as unknown — and fall back to
transport-level readiness. It is a **hint and a metric, never a session-state authority and
never access control**: `state` remains the only progress signal, and every session must
function identically if the field never appears. An unrecognized value is not an error.

**`state_detail` gains `"game exited"`.** A session that ends because the target title exited
ends `stopped` with `state_detail = "game exited"` — a normal end, not a failure. Like every
other `state_detail` value it is free-text, human-readable and advisory (`schema.md`); clients
must not branch on it for correctness.

#### `failure_code` / `app_log_tail` — app-exit-before-frames detail (first-run-experience §S5)
> *Additive amendment — two optional, read-only fields on the session resource (user and admin
> session GET/list alike). Changes no existing shape, field or status code; a client that ignores
> them behaves exactly as before.*

Every session read shape gains two fields, **always serialized, both `null` unless a terminal
failure warrants them**:
- **`failure_code`** — a machine-readable classification of the failure. Today's only defined
  value is `"app_exited_early"` (the app container exited before it ever presented a frame —
  #463). It sits **beside** `error_message`, not in place of it: `error_message` remains free-text
  operator prose that may be rewritten at any time, while `failure_code` is the stable key a
  client branches on.
- **`app_log_tail`** — the app container's own captured log tail (newline-joined, oldest first,
  ~100 lines bound). App containers run `--rm`, so these lines are otherwise unrecoverable the
  moment the daemon reaps the container; this is the only surviving copy of the decisive output.

Sourced from the agent's `session_state.reason_code` / `session_state.app_log_tail`
(`agent-api.md`) and stored as `sessions.failure_code` / `sessions.app_log_tail` (`schema.md` —
note the wire/column name difference on the first field). Read-only: there is no request field
and no endpoint that sets either. **The UI renders `error_message` as prose and `app_log_tail`
preformatted** — the two fields have different rendering needs and must not be conflated in a
client. Neither field is a session-state authority: `state` remains the only progress signal.

#### `stop_reason` — why the control plane stopped the session (amendment 24, #516)
> **Amendment 24 — the session read says when a revoke ended it (#516), additive, signed off by
> the operator 2026-10-10 for exactly this field.** One read-only field on the session resource
> (user and admin session GET/list alike). Changes no existing shape, field or status code; a
> client that ignores it behaves exactly as before.

Every session read shape gains **`stop_reason`**, always serialized, `null` unless the control
plane stopped the session for a reason in this closed set:

| value | meaning |
|---|---|
| `"entitlement_revoked"` | the owner lost access to the app the session runs (amendment 23) |

- **When it is set:** in the same write that moves the session to `stopping`, by both stops of
  amendment 23 (the admin routes and the entitlement sweep). It is kept through `stopped`, and
  a later stop of the same session does not replace it.
- **When it is `null`:** a live session, a `failed` one, and every other stop (the owner's own,
  an admin's, a host drain). Those reasons are recorded (`schema.md` `sessions.stop_reason`)
  and not served.
- **What it does not say:** who removed the access, or which entitlement row. The value is the
  same whether an admin revoked it or the library sync did.
- **Clients:** treat an unrecognised value as `null`; extending the set needs an amendment. A
  client whose signaling closed `4404`, or whose `POST /v1/sessions/{id}/signaling-token`
  answered `409 session_not_reconnectable`, reads the session to tell the user why.
- Read-only, and not a session-state authority: `state` remains the only progress signal.

Backed by `openapi.yaml` (`Session.stop_reason`) and `schema.md` (`sessions.stop_reason`,
migration 0101).

#### `kind` / `launch_progress` — parked sessions and shader progress (amendment 39, #759)
Every session read shape gains `kind` (`"play"` or `"parked"`) and `launch_progress` (an object or
`null`), both always serialized and read-only. A user-facing read never returns a parked session,
so it only ever shows `kind: "play"`. The rules are in §Warm Steam ("`kind` on the session read",
"Shader progress").

#### `stream.external_width` / `external_height` / `external_resize_supported` / `external_owner` / `rungs` — live external (encoded) resolution (session-display-stream, approved 2026-08-16)
> *Additive amendment, approved 2026-08-16 (PR #15). Extends the `stream` block already
> returned by session GET/list and by `PATCH /v1/sessions/{id}/display`'s `202` body; no existing
> `stream` field changes meaning or presence rule. See the vocabulary note at the top of this
> document and `openapi.yaml` `Stream`.*

The session `stream` block gains:
- **`external_width` / `external_height`** *(optional int)* — the session's **current**
  encoded/streamed size. **Present whenever the control plane KNOWS the current external size** —
  i.e. it has seen either a `202` from `PATCH /v1/sessions/{id}/display` or a `session_metrics`
  sample reporting it (`agent-api.md`) — **including when that size equals the launch size.**
  **Absent means *unknown*, not "at launch":** a control plane that has not yet received either
  signal for this session (freshly restarted, or no `stream_width`/`stream_height` update and no
  metrics sample have landed yet) omits the pair entirely, and a client MUST NOT infer "still at
  launch size" from absence. (`stream.width`/`stream.height` remain "the truth of the profile"
  and never move — `session-display-update` never touched them and this amendment doesn't
  either.) Moved only by `PATCH /v1/sessions/{id}/display`'s `stream_width`/`stream_height`. Like
  `session-display-update`'s render size, this pair is **ephemeral** — not written to the
  `sessions` table — but the control plane keeps an **in-memory cache of the last-known value**
  (populated from the `202` ack path and from the agent's `session_metrics`, `agent-api.md`) so a
  `GET` between updates still reflects the current external size without a client having to
  remember it; **a control-plane restart drops the cache**, and the pair reads as absent again
  until the next `202` or `session_metrics` sample repopulates it.
- **`external_resize_supported`** *(optional bool)* — whether the assigned host's encoder can
  live-resize the stream at all; readback of `agent-api.md` `session_metrics.
  external_resize_supported`. **Absent until the agent reports** (older agent, or no sample yet)
  — absence means *unknown*, never `false`. A client that wants a hard answer either waits for a
  sample or attempts the `PATCH` and handles `409 external_resize_unsupported`.
- **`external_owner`** *(optional string, `"auto"` | `"pinned"`, abr-resolution-fps-ladder
  amendment, approved 2026-08-16 (PR #15))* — who currently owns the current external
  size: the host's ABR resolution ladder (`"auto"`) or a manual `PATCH` (`"pinned"`, see §Pin /
  release semantics below). Readback of `agent-api.md` `session_metrics.external_owner`, cached
  the same way and on the same lifecycle as `external_width`/`external_height` (in-memory only,
  lost on a control-plane restart). **Present only when known AND `external_width`/
  `external_height` differ from the launch `width`/`height`** — the agent itself only reports
  `external_owner` in that same window (there is no meaningful owner of the launch size), so this
  is a narrower presence rule than `external_width`'s "present whenever known, including at
  launch". A client renders an "Auto · `external_width`×`external_height`" chip when this reads
  `"auto"`, a plain size otherwise, and nothing extra when the key is absent.
- **`rungs`** *(array of `[width, height]` pairs, always present for a `running` session)* — the
  discrete external-resolution steps this session may be set to via
  `PATCH /v1/sessions/{id}/display`, filtered to the launch profile's aspect-ratio family and to
  sizes `≤` the launch size (the launch size is always one of the listed pairs). The fixed rung
  table, by family:
  - **16:9** — 3840x2160, 2560x1440, 1920x1080, 1600x900, 1280x720, 960x540, 640x360
    *(Amendment 70, accreleus/quasar#1397, approved by the lead as additive 2026-11-14: the two
    sizes under 720p, so the resolution ladder can go below it where the link needs it.)*
  - **16:10** — 2560x1600, 1920x1200, 1680x1050, 1440x900, 1280x800
  - **21:9** — 3440x1440, 2560x1080
  - **4:3** — 1600x1200, 1280x960, 1024x768
  **21:9 family membership is by a set of reduced ratios, not one single ratio** — `3440x1440`
  reduces to `43:18` and `2560x1080` reduces to `64:27` (a third, `7:3`, is reserved for a future
  entry); this control-plane table is the reference for family membership, not a computed
  tolerance.
  `stream_width`/`stream_height` on `PATCH /v1/sessions/{id}/display` MUST be one of these pairs
  (after filtering to `≤` launch) or the request is `400 validation_failed` — see
  §`PATCH /v1/sessions/{id}/display`. **Not to be confused with the admin-configured stream-profile
  "rungs"** (§Stream profiles, AS10-01) — this is a fixed, aspect-ratio-derived table for live
  external-resize, unrelated to the admin encode-rung catalog and not itself admin-editable.
- **`console_mode`** *(optional object `{width, height, refresh_millihz}`, console-mode-switch
  amendment, approved by the owner 2026-10-03, #445)* — the **physical display mode a local
  console session runs at**, readback of `agent-api.md` `session_metrics.console_mode`
  (`refresh_millihz` is the exact DRM timing). **Present once the control plane has seen a
  console sample for the session**; absent on every streamed session and before the first
  sample, so absence means "not a known local console", never "at the launch mode". Moves when
  the app in the session picks another mode in its own display settings (*amendment 19:* the
  desktop drives the display itself and the agent reports the connector's current mode);
  `width`/`height`/`fps` above stay the launch mode. Same in-memory, restart-dropped cache and lifecycle as `external_width`. Not
  settable through this API: the choice is the player's, made inside the session.
- **`render_width` / `render_height` / `ui_scale`** *(optional int, int, number; amendment 84,
  accreleus/quasar#996, 2026-11-16, additive)* — the session's **current render size** (the
  app-facing mode inside the compositor) and UI scale, as `PATCH /v1/sessions/{id}/display` set
  them. **Present whenever the control plane knows them, including at the pinned stream size and
  `1.0`; absent means unknown**, the `external_width` rule. The control plane knows them from a
  `202` of that PATCH, or from a display-aware `session_metrics` sample (one carrying
  `external_resize_supported`, `agent-api.md`), in which an absent `render_width`/`render_height`
  means the session's pinned stream size (`stream.width`/`stream.height`, what `session_assign`
  set) and an absent `ui_scale` means `1.0`. Same in-memory,
  restart-dropped cache and lifecycle as `external_width`. A client that opens a running session
  (a second tab, a takeover) reads them instead of assuming the launch size.

### `GET /v1/sessions/{id}/events` — session lifecycle push (SSE, 2026-08-02)
> *Additive amendment — one new read-only endpoint, no existing shape changes. Signed off
> alongside the game-exit lifecycle work; exists to replace client lifecycle POLLING with
> push. The endpoint is for API clients (the browser SPA, a native client); app containers
> never reach the control plane and are unaffected.*

`text/event-stream` (SSE). Owner-or-admin bearer, exactly the authorization of
`GET /v1/sessions/{id}` (`403` otherwise). Browsers consume it with fetch-streaming rather
than `EventSource` so the `Authorization` header carries as normal.

**One event type: `session`.** Its `data` is the same `{ "session": { ... } }` envelope as
`GET /v1/sessions/{id}` — no new vocabulary, no delta encoding. Sent once immediately on
subscribe (snapshot), then on every change to `state`, `state_detail`, `app_launch_state`,
`home_seed`, or `health_state` (coalesced, best-effort). The event carrying a **terminal** state is
final: the server sends it and closes the stream. Comment lines (`:`) act as keep-alives
(~25 s cadence).

**A latency optimization, never an authority.** `GET /v1/sessions/{id}` remains canonical.
A client MUST keep polling as its fallback: an older control plane answers `404` (feature
absent — poll exactly as before this amendment), and a dropped stream is re-subscribed or
polled — a client MUST NOT treat stream loss as a session-state signal.

### `GET /v1/sessions` — the user's sessions
List, newest first, owner-scoped. Same item shape as `GET /v1/sessions/{id}`. *(Amendment 39,
#759:)* it never lists a parked session (§Warm Steam, "What leaves a parked session out").

### `DELETE /v1/sessions/{id}` — stop
Requests teardown: control plane sends `session_stop` to the agent (`agent-api.md`), session
goes `stopping → stopped`, reservation released. `202` with the current session body. Idempotent
on an already-terminal session (`200`/`202`, no error).

### `POST /v1/sessions/{id}/swap` — swap the running app (P2-02)
Swaps the **source app** of a live session (launcher → game, or game → game) **without tearing
down the WebRTC transport**: the node-agent swaps the source container behind a GStreamer
interpipe boundary while encode + `webrtcbin` stay up, so the browser stream never re-negotiates
(`signaling.md` is unchanged — same offer, same DataChannel). Owner-or-admin (same rule as
`DELETE`).
```json
// request — the app to swap to
{ "app_id": "<uuid>" }
// 202 — swap accepted; agent is performing it. Body is the current session.
{ "session": {
    "id": "<uuid>", "app_id": "<uuid>",   // app_id is still the OLD app until the swap completes
    "state": "running", "state_detail": "swapping", "error_message": null,
    "stream": { "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 15000, "h264_profile": "main" },
    "created_at": "...", "started_at": "...", "ended_at": null
  } }
```
- *(Amendment 39, #759:)* between two derived tiles of one Steam parent, the swap may run inside
  the running Steam rather than swapping the container (`in_place`, §Warm Steam, "Quick switch").
  The request, the `202` and the errors below are unchanged.
- **Async, like launch/stop.** The control plane validates, sends `session_swap_app`
  (`agent-api.md`) to the assigned host, sets `state_detail = "swapping"`, and returns `202`. The
  client polls `GET /v1/sessions/{id}` to watch `state_detail` go `swapping → ` (a running detail)
  on success. **The top-level `state` stays `running` throughout** — swap does not change the
  session's scheduled/reserved status (see `schema.md`).
- **On success** the control plane sets `sessions.app_id` to the new app and clears the `swapping`
  detail. **On a failed swap that the agent rolled back**, `app_id` is unchanged and the session
  stays `running` on the previous app (the detail reports the failure). **On a failed swap with no
  recoverable previous app**, the session goes `failed` and its reservation is released
  (`agent-api.md` defines which). A browser already attached keeps its media throughout.
- **Reservation rule (Phase 2, amended by #383): the swap must fit within the held reservation.**
  The new app's `default_encode_slots` must be ≤ the session's `reserved_encode_slots`. If not,
  `409 swap_exceeds_reservation` and **no** swap is attempted (the session is untouched).
  Reservation *resize* on swap is deferred past Phase 2. The VRAM half of this rule is
  **removed**: declared per-app VRAM no longer participates in admission, so it cannot bound a
  swap either. The live free-VRAM veto is an *admission*-time check and is deliberately not
  applied to a swap — the session already holds its GPU and its memory, and refusing the swap
  would not release anything.
- **The stream is NOT re-resolved** *(stated for UI-P5)*. Reservation fit is the only thing checked;
  the session keeps its `profile_id`, `stream_profile_id` and `stream` across the swap. So a
  session launched on an unrestricted app can end up running an app whose
  `launchable_profile_ids` would not have offered that profile at launch. That follows directly
  from this endpoint's no-resize / no-renegotiate contract — see §Sessions (UI-P5) for the full
  reasoning and why narrowing it is a larger change than this amendment.
- **Errors** (the session is left untouched in every rejection):
  - `409 session_not_swappable` — the session is not in a swappable state: top-level `state` is not
    `running`, or a swap is already in progress (`state_detail = "swapping"`), or *(amendment 91,
    accreleus/quasar#1429, 2026-11-19, additive)* the target has a managed home (its own, or its
    parent's for a derived tile) and the session's host agent is not connected or does not report
    `terminal_home_cleanup_v1`: no hold could own the target's home between the guard and the
    commit, so the swap is refused rather than run unprotected.
  - `404 not_found` — no such app, or the app is disabled (same visibility rule as `GET /v1/apps/{id}`).
  - `409 swap_exceeds_reservation` — as above.
  - `503 no_host_available` *(Amendment 71, accreleus/quasar#1178; the first arm is how the
    endpoint already answers)* — the session's host cannot take the target: the app is not selected
    for that host (§App placement), or, with `reason: "compat_tool_missing"`, the target is a
    derived Steam game whose per-game mapping names a GE tool that this session did not mount at
    launch, or *(amendment 87; amendment 90)* whose mapping was committed after the launch read it, so the
    table the session carries may not hold it (§Compatibility tools, "Placement"). Neither is retryable: a swap does not move hosts
    and does not wait for an install.
  - `403 forbidden` — caller is neither owner nor admin; `404 not_found` — no such session.
  - **`403 forbidden` — the session's OWNER is not entitled to the target app** *(Steam library
    discovery Phase 2 — a **new terminal condition** on this endpoint; the status code itself
    already existed here for the ownership check)*. Same code, same reasoning and same no-role-bypass
    rule as `POST /v1/sessions`.
    - **Why it exists at all.** A swap *is* a launch of a different app into a live session, so
      without this check the launch gate is defeatable in two requests: launch an app you are
      entitled to, then swap into one you are not, and the launch check never sees the second app.
      This is the only enforcement site the spec's §6.3 list does not name; it is here because
      leaving it out makes the rest of the feature decorative.
    - **Keyed on the session OWNER, not the caller** — and this is the load-bearing half. Swap is
      owner-**or-admin**, so keying on the caller would let an admin swapping someone else's
      session launder their own entitlements into that user's session: the session would end up
      running an app its owner may not launch, and its owner keeps the stream. The question this
      check asks is "may this session run this app", and a session's access is its owner's.

### `PATCH /v1/sessions/{id}/display` — change render resolution / interface scale (live)
> *Additive amendment (session-display-update), pre-approved 2026-08-15. New endpoint; no change
> to any existing shape. Modelled on `POST /v1/sessions/{id}/swap` — a best-effort relay to the
> assigned host's agent that never transitions session state and whose rejection is always a
> no-op.*

> **Amendment — session-display-stream (live external/encoded resolution), additive, approved 2026-08-16 (PR #15)
> 2026-08-16, approved 2026-08-16 (PR #15).** Adds `stream_width`/`stream_height` to the request body (below)
> and `409 external_resize_unsupported` to this endpoint's error set. See the vocabulary note at
> the top of this document. **APPROVED (Michael, 2026-08-16); PR #15 merged.**

Lowers (or restores) the **INTERNAL** (app-facing compositor `wl_output` logical mode) and/or
**EXTERNAL** (encoded/streamed) resolution of a live session, and/or pushes a new **UI scale**
(`wp_fractional_scale_v1 preferred_scale`) to its toplevels. INTERNAL and EXTERNAL are
independent request-field pairs on the same endpoint — see the vocabulary note in the amendment
banner at the top of this document. Owner-or-admin (same rule as `DELETE`/`swap`).
```json
// request — at least one field/pair; render_width/render_height and stream_width/stream_height
// are each both-or-neither, independently of one another
{ "render_width": 1280, "render_height": 720, "ui_scale": 1.5, "stream_width": 1920, "stream_height": 1080 }
// 202 — accepted; agent is applying it. Body is the current session (stream gains optional
// external_width/external_height/external_resize_supported/rungs — see §GET /v1/sessions/{id}).
{ "session": {
    "id": "<uuid>", "app_id": "<uuid>",
    "state": "running", "state_detail": "running", "error_message": null,
    "stream": { "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 15000, "h264_profile": "main",
                "external_resize_supported": true, "rungs": [[1920,1080],[1600,900],[1280,720],[960,540],[640,360]] },
    "created_at": "...", "started_at": "...", "ended_at": null
  } }
```
- **Async, best-effort relay — like swap, but with no state-machine involvement at all.** The
  control plane validates the request, sends `session_display_update` (`agent-api.md`) to the
  assigned host, and returns `202`. **No `state` or `state_detail` transition accompanies this
  call** — unlike swap there is no `swapping`-style detail to poll, because neither render size,
  UI scale, nor external/stream size are part of the session state machine (`schema.md`).
- **Render resolution and UI scale are EPHEMERAL** (unchanged from session-display-update).
  Neither value is written to the `sessions` table. *(Amendment 84, accreleus/quasar#996:)* the
  control plane caches the last-known values, from this endpoint's `202` and from
  `session_metrics`, and serves them on the `Session` resource, here and from
  `GET /v1/sessions/{id}`, as `stream.render_width` / `render_height` / `ui_scale` (§Sessions,
  same rules as `stream.external_width`). `session_metrics` (`agent-api.md`) stays the
  authoritative readback; a client reads the resource's values, and keeps its own last-acked
  value only while they are absent.
- **External/stream resolution is also EPHEMERAL, with one difference:** it changes what
  is actually **encoded**, so the control plane keeps an **in-memory cache of the last-known
  external size** — populated from this endpoint's own `202` ack path as well as from
  `session_metrics` — and surfaces it on the `Session` resource as `stream.external_width` /
  `stream.external_height` (present whenever the control plane knows the current external size,
  **including when it equals the launch size**; absent means *unknown*, not "at launch" — see
  §GET /v1/sessions/{id}) purely for UI convenience; it is still not written to the `sessions`
  table, and the cache is lost on a control-plane restart (fields read as absent again) until the
  next `202` or `session_metrics` sample repopulates it. `session_metrics` remains the sole
  *authoritative* readback, same as render size.
- **Semantics of `stream_width`/`stream_height`:** changes the **coded size** — what is
  encoded and streamed — at the **next IDR**; there is **no WebRTC renegotiation**
  (`signaling.md` unchanged), the client `<video>` element simply follows the new coded size.
  `stream.width`/`stream.height` (the launch size, "the truth of the profile") are **never**
  affected by this call. **The app-facing (INTERNAL/render) size is never affected by this call
  either (2026-08-16 amendment):** render and external/stream size are independent axes, each
  bounded only by the session's pinned LAUNCH size, never by each other. When the external size
  lands below the current render size, the encoder's scale stage simply downsamples the
  (unchanged) render framebuffer into the smaller encoded frame — the app never sees a mode
  change from a stream-only update, and stepping the external size back up later is a
  passthrough. This replaces the earlier "agent clamps the render size down to match" rule.
- **The encoded stream resolution does not change unless `stream_width`/`stream_height` is
  present.** Absent, `stream.width`/`stream.height` (and the rest of the `stream` block) stay
  exactly as the session was launched (and any subsequent swap) left them.
- **Validation (`400 validation_failed`):**
  - `render_width`/`render_height` supplied together or not at all; both **even**; `16 ≤
    render_width ≤` the session's **pinned LAUNCH** width and `16 ≤ render_height ≤` the
    session's pinned LAUNCH height (2026-08-16 amendment: render is bounded only by the launch
    size — independent of the external/stream size entirely, never by "current external"); `ui_scale`,
    if present, within `[1.0, 3.0]`.
  - `stream_width`/`stream_height` supplied together or not at all; the pair MUST be
    one of the session's `stream.rungs` (§GET /v1/sessions/{id}) — the fixed, aspect-ratio-filtered
    table, always `≤` the launch size. A pair not on that list (wrong aspect family, above launch,
    or simply not a listed rung) is `400 validation_failed`.
  - At least one of `render_width`+`render_height`, `ui_scale`, or `stream_width`+
    `stream_height` must be present.
- **Errors:**
  - `404 not_found` — no such session. **Checked before the ownership check**, so a non-owner
    cannot use this endpoint to probe whether a session id exists.
  - `403 forbidden` — caller is neither owner nor admin.
  - `409 session_not_running` — the session's top-level `state` is not `running`.
  - `409 display_update_rejected` — the agent rejected the update (out-of-range values it
    re-validated, or no `session_state`-adjacent hold on the session), or no `ack` arrived within
    the control plane's normal command timeout. **The session is left untouched in every
    rejection** — same no-op contract as a rejected swap; this call never fails or changes the
    session's `state`/`state_detail`.
  - **`409 external_resize_unsupported`** — the assigned host's encoder cannot live-resize
    the stream at all (`stream.external_resize_supported` reads `false`, or the agent's ack said
    so). Only returned for a request that includes `stream_width`/`stream_height`; a
    render-size-only or ui-scale-only request never sees this code. Like every other rejection on
    this endpoint, the session is left untouched.
- **Semantics recap:** this is a live, best-effort **presentation** (and **encode-size**)
  knob relayed to the host agent — not a renegotiation, not a session-state transition, and (aside
  from the external-size cache, which is a convenience readback, not the source of truth)
  not persisted anywhere in the control plane.
- **Pin / release semantics.** A `stream_width`/`stream_height` PATCH is a
  **statement of ownership**, not just a resize:
  - **PATCH to any NON-launch size ⇒ the session is PINNED.** The host's ABR resolution
    ladder (`abr_ladder_resolution`, per-host Host Settings) stops moving the external size
    for the rest of the session, or until released. A human chose; the ladder must not
    fight them.
  - **PATCH to the session's LAUNCH size ⇒ RELEASED back to auto.** "Back to launch" is the
    release; there is no separate field, and none will be added — the launch size is
    already the one value every client can name and every session accepts.
  - The ownership is **agent-held and ephemeral**, like the size itself. It is reported
    back on `session_metrics.external_owner` (`"auto" | "pinned"`, agent-api.md) and is not
    stored in the `sessions` table. **The control plane also surfaces it on the `Session`
    resource as `stream.external_owner`** (abr-resolution-fps-ladder amendment, approved 2026-08-16
    2026-08-17 — see §GET /v1/sessions/{id} above), the same way `external_width`/
    `external_height` mirror the size — so a client never has to open its own path to
    `session_metrics` just to render the "Auto ·" chip. A client renders "Auto · 1920×1080"
    vs a plain size from that key.
  - A PATCH that the agent **rejects** changes neither the size nor the ownership.
  - On a host where the ladder is off (the default), every session is effectively `"auto"`
    until a PATCH pins it — the flag is still reported, and still released the same way.

---

## Transport — WebRTC and WebTransport *(Amendment 54, accreleus/quasar#1026, pre-approved by the owner 2026-11-06)*

> *Additive. One optional launch-request field, three session fields, one optional launch-response
> object, one launch-profile field, one owner endpoint, one admin endpoint pair, additive device-probe
> keys, one trace event type and migration 0111 (`schema.md`). No existing shape, status code or
> endpoint changes. The wire contract is `transport-webtransport.md`; the agent side is
> `agent-api.md` amendment 54. An independent Opus review runs before merge.*
>
> **Invariant 6.** The client still talks only to the control plane for the API and all control.
> Its **media** may connect to the agent, or to an edge in front of it, with a short-lived token
> this API mints. The quasar-side ADR 0010 (accreleus/quasar#1027) rewords `CLAUDE.md` invariant 6
> to that: media may connect to the agent with a control-plane-minted token; API and control never.

A session's **transport** is how its media reaches the client: `webrtc` (`signaling.md`, the
default and the guaranteed floor) or `webtransport` (`transport-webtransport.md`, experimental,
opt-in). It is chosen once, at launch, by the stream plan, after the codec. **WebRTC is always
available**: every launch response carries `signaling`, and a client whose WebTransport connect
fails, or whose stream dies, falls back to it on its own (*transport fallback*).

### The launch profile's `transport`

`LaunchProfile` and `LaunchProfileWrite` (§Stream profiles and launch profiles) gain
**`transport`**:

| value | meaning |
|---|---|
| `default` | *(Amendment 61)* the default. Follow the instance setting `default_transport` (§The instance default). |
| `webrtc` | Sessions use WebRTC; a request for WebTransport is not honoured. |
| `webtransport_opt_in` | WebRTC unless the launch request asks for WebTransport (the client's developer URL switch), or *(amendment 58)* the stream plan wants PyroWave. |
| `webtransport` | WebTransport (experimental) unless the request asks for WebRTC (or, amendment 58, the plan wants PyroWave). |

Always serialized on the read. Optional on the write: absent on `POST` is `default`
*(amendment 61; it was `webrtc`)*, absent on `PATCH` leaves it unchanged; any other value is
`400 validation_failed`. Admin-only, like the rest of the launch-profile write path.

### The instance default *(Amendment 61, accreleus/quasar#1217, signed off 2026-11-08)*

> *Additive except for one write default. One instance setting, one launch-profile `transport`
> value, one `transport_reason` value and migration 0116 (`schema.md`). Absent `transport` on a
> launch-profile `POST` now means `default` instead of `webrtc`, and existing `webrtc` profiles
> read `default` after the upgrade (below); with the shipped instance default both still mean
> WebRTC. No endpoint, status code or session field changes. The transport fallback, the checks
> under "The choice" and the launch request's `transport` switch are unchanged.*

The instance setting **`default_transport`** (`webrtc` | `webtransport`, **default `webrtc`**;
`GET`/`PATCH /v1/admin/settings`, admin-only, absent on `PATCH` = unchanged, any other value
`400 validation_failed`) is the transport of every launch profile whose `transport` is `default`.
It is audited like every settings change (`instance.settings.updated`).

A launch profile's **effective transport** is its `transport`, or `default_transport` when that is
`default`. `default_transport: "webrtc"` behaves exactly as `webrtc` in the table above;
`"webtransport"` exactly as `webtransport`. Everywhere else this document reads a launch profile's
`transport` (the choice below, the PyroWave eligibility, candidate and launch-option checks, the
warning `pyrowave_needs_webtransport`), it reads the effective transport.

A launch reads `default_transport` once, with its launch profile, and every step of that launch
uses that value. Changing it affects launches that start afterwards, including a claim of a
parked session; a running session keeps the transport it launched with.

**Upgrade.** Migration 0116 sets every launch profile whose `transport` is `webrtc` to `default`,
and `default_transport` starts at `webrtc`, so no session's transport changes on upgrade. Profiles
set to `webtransport_opt_in` or `webtransport` keep that value. Migration 0111 is in no release
yet, so on an install upgrading from a release every `webrtc` this rewrites is the column default,
not an admin's choice. On an install that ran a pre-release build with 0111, an admin's explicit
`webrtc` also becomes `default`; that
still means WebRTC until an admin changes `default_transport`, and the admin can set the profile
back to `webrtc` to pin it. There is no bulk "switch all to default" endpoint; the console's
profile editor offers "Use instance default" per profile.

### `POST /v1/sessions` — `transport`

The request accepts an optional **`transport`: `"webrtc" | "webtransport"`**, the client's
preference; absent means the profile decides. Any other value is `400 validation_failed`.
*(Amendment 58: a developer and test switch only, the web client's `?transport=` URL parameter;
no player UI offers a transport choice, §Ultra-low latency (PyroWave) ▸ Transport.)*

**The choice** (a pure step of the stream plan, after the codec is resolved; it never changes the
codec). WebTransport is wanted when the profile is `webtransport` and the request is not
`"webrtc"`, or the profile is `webtransport_opt_in` and the request is `"webtransport"`, or
*(amendment 58)* the stream plan wants PyroWave and the profile is not `webrtc`
(§Ultra-low latency (PyroWave) ▸ The stream plan, step 3). A request
for `"webtransport"` on a `webrtc` profile is not an error: the session is `webrtc` with
`transport_reason: "profile_disallows"` *(amendment 61: `"instance_default_disallows"` when the
profile's `transport` is `default` and `default_transport` is `webrtc`)*. A wanted WebTransport
is chosen only when all of these hold; otherwise the session is `webrtc` and `transport_reason`
says which failed first:

| check | `transport_reason` |
|---|---|
| the placed host's WebTransport endpoint is usable (§WebTransport endpoint) | `host_no_endpoint` |
| the launching device's fresh probe has `webtransport.available` and `webtransport.datagrams` true | `device_no_webtransport` |
| *(amendment 78, erratum)* the session's codec is one the WebTransport media path carries (today `h264`, `hevc` and `av1`, so this check never fails yet) | `codec_unsupported_on_transport` |
| the same probe has `webcodecs.<codec>` true for the session's codec (catalog spelling, `hevc`) and `webcodecs.opus_decode` true | `device_no_webcodecs` |
| *(amendment 78)* the same probe has `webgpu.available` true | `device_no_webgpu` |

*(Amendment 78, accreleus/quasar#1424, 2026-11-16, erratum.)* The `webgpu` check is the web
client's presenter requirement: it draws every WebTransport frame with WebGPU, so a browser
without a usable adapter fell back to WebRTC on every launch
(`transport_fallback_reason: "decoder_unsupported"`). The check plans it onto WebRTC from the
start. It reads the existing key with its existing meaning: `available` is true only for a
hardware adapter, so a browser with only a software adapter (`isFallbackAdapter`) is planned
onto WebRTC too. Any client that wants WebTransport, a native one included, reports
`webgpu.available: true` when it can present the frames; a probe without the `webgpu` key fails
this check. The check runs last, so a session that fails an earlier one keeps that reason. This
`device_no_webgpu` is a `transport_reason`; PyroWave's `device_no_webgpu` (§Ultra-low latency
(PyroWave)) is a `pyrowave.reason`. The two never share a field. The
`codec_unsupported_on_transport` row is an erratum: the control plane already returns it.

A probe is fresh under the same rule as the codec clamp (§Codec resolution). Placement does not
look at transport: a host without an endpoint is never avoided, it yields `webrtc`. A console
session (`local_only`) and a parked session are always `webrtc`. A claim of a parked session plans
its transport like any launch. *(Amendment 106, accreleus/quasar#1214.)* On a host whose current
agent connection advertised `adopt_restream_transport_v1`, the transport it plans may differ from
the parked session's: the capability permits that claim (§Warm Steam, "Claim", check 4). The agent
then moves the warm runtime to that transport's media tail, or refuses and builds the session
fresh (`agent-api.md` §`session_assign`, `adopt_session_id`, step (d) and its failure branch). A
swap keeps the session's transport.

**The `201`.** Unchanged, plus `transport_options` when the session is `webtransport` (omitted
otherwise, never `null`):

```json
{ "session": { "...": "...", "transport": "webtransport", "transport_reason": null,
               "transport_fallback_reason": null },
  "signaling": { "url": "wss://<control-plane-host>/v1/signal", "token": "…",
                 "expires_at": "…", "ice_servers": [] },
  "transport_options": {
    "webtransport": {
      "url": "https://192.0.2.10:4433/wt",
      "token": "<single-use, plaintext, this response only>",
      "expires_at": "2026-11-06T12:01:00Z",
      "cert_hashes": [ { "algorithm": "sha-256", "value": "<base64>" } ]
    }
  } }
```

- `url` is opaque: the client passes it to `new WebTransport(url, …)` unchanged.
- `token` is the transport token: single-use, 60 s, stored hashed (`schema.md` `session_tokens`,
  `kind = 'transport'`), plaintext only here. **Tokens do not cross:** `/v1/signal` redeems only
  `kind = 'signaling'` rows (a transport token there is closed `4401`), and only `kind =
  'transport'` hashes reach the agent, so a signaling token in a WebTransport `hello` is
  `auth_failed`. An implementation test proves both directions. *(Implementation obligation,
  accreleus/quasar#1030, A05: the control plane's signaling token store looks a token up by hash
  alone today; it must filter on `kind = 'signaling'`.)*
- `cert_hashes`: always serialized; the client passes it as `serverCertificateHashes` (base64
  decoded) when it is non-empty. `[]` on an edge endpoint, or when the agent presents a publicly
  trusted certificate.
- `signaling` is the fallback and is minted exactly as before. A client whose fallback comes after
  that token's TTL mints a fresh one with `POST /v1/sessions/{id}/signaling-token`.

**The session body** (`Session`, every read) gains three fields, always serialized by a server
implementing this amendment (optional in `openapi.yaml`, so a client reads an absent field as the
pre-amendment value):

- **`transport`** — `"webrtc"` or `"webtransport"`: what the stream plan chose. `"webrtc"` for every
  earlier session.
- **`transport_reason`** — why a wanted WebTransport was not chosen (the table above), else
  `null`. An open string.
- **`transport_fallback_reason`** — the reason the client last reported for falling back
  (§Transport fallback), else `null`. An open string.

### Transport fallback

A client SHOULD give WebTransport a connect deadline (to the agent's `hello_ack`) well below its
own launch give-up time, and fall back to WebRTC when it passes, when `hello` is refused
(`transport-webtransport.md` §Hello), when its decoder cannot configure, or when the stream is
lost and a fresh transport token does not restore it. A client that was displaced (close `4410`,
`bye {reason: "taken_over"}`) does not fall back: it stops.

*(Amendment 76, accreleus/quasar#1330, 2026-11-15.)* A client MAY also fall back without a fresh
token when a fresh connection on the same path would be lost the same way, as when the path
reorders and the client gives up frames for several seconds running. It reports that fallback
as `stream_lost`.

**Close first.** A client that falls back closes its WebTransport session before it opens
signaling, and sends no WebTransport `hello` for the session after that, so a late `hello` of its
own cannot take over its WebRTC peer (`transport-webtransport.md` §Falling back to WebRTC).

It reports the fallback as a trace event (§Session trace) of the new type **`transport.fallback`**:

```json
{ "ts_unix_ms": 1762400000123, "type": "transport.fallback",
  "payload": { "from": "webtransport", "to": "webrtc", "reason": "connect_timeout" } }
```

`reason` is an open string, `^[a-z0-9_]{1,64}$`; the client's vocabulary is `connect_timeout`,
`connect_failed`, `auth_failed`, `unsupported_version`, `takeover_rate_limited`,
`decoder_unsupported`, `decode_error`, `stream_lost` and `internal`. On ingest the control plane
also writes `reason` to `sessions.transport_fallback_reason` while the session is non-terminal,
latest wins; a malformed reason is dropped. This is observability, never session state: nothing
is decided on it. The trace allow-list (`trace-format.md`, in the quasar repository) gains the
type.

### `POST /v1/sessions/{id}/transport-token` — a fresh transport token

Mints a WebTransport token for an existing session owned by the authenticated caller, for a
reconnect (a reload, a lost connection) or a takeover from another device. Mirrors
`POST /v1/sessions/{id}/signaling-token`: the same allowed states (`assigned`, `starting`,
`running`), the same ownership rule and rate limits; concurrent calls produce independent tokens;
each inserts a `session_tokens` row (`kind = 'transport'`).

The control plane resolves the endpoint again (so a rotated certificate or a changed override is
picked up), sends the token's hash to the agent (`agent-api.md` `session_transport_token`) and
answers only after the agent's `ack{ok:true}`.

**Response `201`:**
```json
{ "transport_options": { "webtransport": {
    "url": "https://192.0.2.10:4433/wt", "token": "<single-use plaintext token>",
    "expires_at": "2026-11-06T12:05:00Z",
    "cert_hashes": [ { "algorithm": "sha-256", "value": "<base64>" } ] } } }
```

- `404 not_found`: no such session, or another user's.
- `409 session_not_reconnectable`: terminal or stopping, as for the signaling token.
- `409 transport_unavailable` *(new code)*: the session's `transport` is `webrtc`, or its host's
  endpoint is no longer usable. The client uses WebRTC (`signaling-token`) instead.
- `503 agent_not_connected`: retryable, exactly as for the signaling token; also when the agent
  has not acked within 5 s.

### WebTransport endpoint *(admin)*

Each host's endpoint comes from its agent's report (`agent-api.md` `capacity.webtransport`) and an
optional admin **override**. The control plane resolves it at every mint:

- **No override (direct).** `url` = `https://<address>:<port>/wt`, `address` the first reported
  `addresses` entry (an IPv6 address in brackets), `cert_hashes` = the reported certificates not
  yet expired.
- **Override, `certificate: "public"` (edge).** `url` = `public_url`, `cert_hashes` = `[]`. The
  edge proxy forwards to the agent's listener; how is the operator's.
- **Override, `certificate: "agent"`.** `url` = `public_url`, `cert_hashes` as in direct mode: a
  port forward, or a name the agent's own certificate is presented under.

The endpoint is **usable** when the host is online, its agent lists `"webtransport"` in
`capacity.transports`, there is a URL (an override, or at least one address), and, when hashes are
needed, at least one reported certificate is unexpired. Otherwise `reason` says why:
`not_reported`, `host_offline`, `no_address` or `certificate_expired`.

#### `GET /v1/admin/hosts/{id}/webtransport` (admin)

```json
{ "reported": { "transports": ["webrtc", "webtransport"], "port": 4433,
                "addresses": ["192.0.2.10"],
                "certificates": [ { "sha256": "<base64>", "not_before": "…", "not_after": "…" } ] },
  "override": { "public_url": "https://play.example.com/wt/host-a", "certificate": "public" },
  "endpoint": { "url": "https://play.example.com/wt/host-a", "mode": "edge", "cert_hashes": [] },
  "usable": true, "reason": null }
```

`reported` is `null` until the agent reports `webtransport`; `override` is `null` when unset;
`endpoint` is `null` when not usable; `mode` is `direct` or `edge` (`edge` means
`certificate: "public"`). `404 not_found` for an unknown host.

#### `PATCH /v1/admin/hosts/{id}/webtransport` (admin)

```json
{ "public_url": "https://play.example.com/wt/host-a", "certificate": "public" }
```

`public_url`: an absolute `https` URL with a host, no user info and no fragment, at most 2048
characters, or `null` to clear the override. `certificate`: `"public"` (default) or `"agent"`.
Anything else is `400 validation_failed`. Returns the `GET` body. Takes effect on the next mint;
live connections are untouched. Audited as `host.webtransport.update` (details: the new
`public_url` and `certificate`).

### The device probe

`POST /v1/me/devices` `capabilities` (§Extended capability / certification record) gains three
optional objects. The column is schema-free, so nothing else changes:

```json
"webtransport": { "available": true, "datagrams": true },
"webcodecs": { "h264": true, "hevc": true, "av1": true, "opus_decode": true, "opus_encode": true },
"webgpu": { "available": true, "features": ["subgroups", "shader-f16"] }
```

`webcodecs` keys use the catalog codec spelling, like `codecs`; a key is `true` only when the
client proved `isConfigSupported` for the configuration it would use. `webgpu` is stored for the
presenter and for PyroWave and decides nothing in this amendment. *(Amendment 55:
`webgpu.available` gates PyroWave, §Ultra-low latency (PyroWave).)* *(Amendment 78: it also gates
WebTransport, §`POST /v1/sessions` — `transport`.)* A native client reports the
same keys (`native-client.md` additive superset).

## Ultra-low latency (PyroWave) *(Amendment 55, accreleus/quasar#1050, pre-approved by the owner 2026-11-06; revised by amendment 58, accreleus/quasar#1059, pre-approved by the owner 2026-11-07)*

> *Amendment 55: additive. Launch-profile fields and one warning code, one optional
> launch-request field, one session object, a new meaning for the existing `webgpu` device-probe
> key, and a migration (`schema.md`). The wire contract is `codec-pyrowave.md`; the agent side is
> `agent-api.md` amendment 55.*
>
> **Amendment 58 (accreleus/quasar#1059, owner review 2026-11-07, pre-approved) revises amendment 55
> before anything implements it.** PyroWave moves from a session-overlay toggle into the Launch
> options Codec list, and a profile can let Auto pick it at launch:
>
> 1. The launch profile's boolean `pyrowave_allowed` is deleted and replaced by
>    **`pyrowave_mode`**: `off | allow | prefer` (§The launch profile's `pyrowave_mode` and
>    `pyrowave_kbps`). `pyrowave_kbps` is unchanged; the console calls it "Maximum bitrate".
> 2. **Launch-time Auto rule** for `prefer` (§The stream plan), using the device probe's
>    `bandwidth_kbps` and `rtt_ms`, which amendment 55 had excluded. They are an unauthenticated
>    hint and count only within the **network-figure window** (10 minutes). `Session.pyrowave`
>    gains `choice` and `auto_reason`.
> 3. **A per-GPU PyroWave ceiling**, the instance setting `pyrowave_max_per_gpu` (default 1),
>    held under the scheduler's own locks (§The PyroWave ceiling). A launch over it gets its
>    standard codec with `reason` `gpu_pyrowave_busy`; it never fails.
> 4. **No user-facing transport choice.** PyroWave implies WebTransport; the launch request's
>    `transport` is a developer and test switch (§Transport).
> 5. `GET /v1/me/profiles` launch profiles gain **`pyrowave`**, what the Launch options Codec entry
>    needs (§Launch options).
> 6. **Mid-session switching on is withdrawn from 0.6** and deferred to 0.6.1:
>    `PATCH /v1/sessions/{id}/pyrowave` and `agent-api.md` `session_pyrowave` are removed
>    (§Mid-session switching). The agent's own switches off PyroWave (`codec-pyrowave.md`
>    §Switching codec) stay.
>
> Deleting an amendment 55 field, and removing a route and an agent message, is allowed here only
> because nothing implements them: on 2026-11-07 no branch of
> accreleus/quasar has a migration, handler, agent message or UI for them; they appear only in the
> generated `web/src/api/schema.d.ts`. Migration 0112 was pencilled in for amendment 55; the lead
> has since decided PyroWave's migration takes **the next free number at landing, 0114 or above**
> (`schema.md`).

**Ultra-low latency (PyroWave)** is the user-facing name for streaming a session in **PyroWave**,
an intra-only wavelet codec decoded by the client in WebGPU, at about 200 Mbit/s and up. It is
**WebTransport-only and LAN-only**, and off everywhere until an admin sets a launch profile to
`allow` or `prefer`. The user picks it as a fifth entry in the Launch options Codec list, or, on a
`prefer` profile, Auto picks it. PyroWave is not a rung: the rung walk (§Rung resolution, §Codec
resolution) still resolves the session's **standard codec** (`stream.codec`,
`h264 | h265 | av1`), which a WebRTC fallback and every step-down use. PyroWave is an overlay on
that session, decided once at launch.

### The launch profile's `pyrowave_mode` and `pyrowave_kbps`

`LaunchProfile` and `LaunchProfileWrite` gain:

| field | console label | meaning |
|---|---|---|
| `pyrowave_mode` *(amendment 58)* | Ultra-low latency (PyroWave): Off / Allow / Prefer when possible | `off` (default): this profile's users never get PyroWave and the Codec entry is disabled. `allow`: a user gets it only by picking it in the Launch options Codec list. `prefer`: as `allow`, and a launch whose codec is Auto gets it when the Auto rule holds (§The stream plan). |
| `pyrowave_kbps` | Maximum bitrate (blank = automatic by resolution) | the **maximum** PyroWave bitrate, kbit/s, `50000 … 1000000`, a cap on the default, not a fixed target; `null` (default) = no cap below 1 000 000. The session's target is `min(floor(height_default × fps / 60), pyrowave_kbps ?? 1 000 000)`, with `height_default` **200 000 up to 1080, 300 000 up to 1440, 400 000 above** by the session's encoded stream height at launch (`codec-pyrowave.md` §Rate, the formula of record). |

Both always serialized on the read. Optional on the write: absent on `POST` is the default, absent
on `PATCH` leaves it unchanged; any other `pyrowave_mode` value, a wrong type or an out-of-range
`pyrowave_kbps` is `400 validation_failed`. `pyrowave_mode` `allow` or `prefer` with
`transport: "webrtc"` is legal and draws the warning `pyrowave_needs_webtransport`: such a profile
never yields PyroWave. Upgrading changes nothing: every existing profile reads `off`. Admin-only,
like the rest of the launch-profile write path.

**Amendment 55's `pyrowave_allowed` is deleted**: it is in no request or response shape, and
nothing maps it. A write that sends it gets what any unknown key on this write path gets: the
launch-profile write decodes with `DisallowUnknownFields()`, so the request is rejected whole with
`400 validation_failed` and the generic malformed-body message, the API's existing rule (§Library,
`AppWrite` and `hero_url`; §Placement ▸ Shape rules on the write path). No build stored it, so
there is nothing to migrate.

### `POST /v1/sessions` — `pyrowave`

The request accepts an optional **`pyrowave`: boolean**: `true` means the user picked
**Ultra-low latency (PyroWave)** in the Launch options Codec list *(amendment 58; it was the
overlay toggle's remembered state)*. The web client then sends no `stream.codec`, so the rung walk
resolves the standard codec as for Auto. Absent is `false`; any other type is
`400 validation_failed`. It is a wish, never an error: a launch that asks for PyroWave on a
session that cannot have it does not get it, and `session.pyrowave.reason` says why. A request
with both `pyrowave: true` and a `stream.codec` is legal: the explicit codec is the standard codec.
The server keeps no per-user or per-device PyroWave preference: the client keeps its own record of
the user's Codec pick, and sends `pyrowave: true` from it.

A launch is **Auto** for this section when it has no `stream.codec` and no `pyrowave: true`.

### The stream plan

PyroWave is decided in pure steps of the stream plan, after placement and the rung walk (the
standard codec is known) and around the transport choice (§Transport). They never change the
standard codec.

**1. Eligibility.** PyroWave is **eligible** when all of these hold; otherwise `reason` names the
first that failed:

| check | `reason` |
|---|---|
| the launch profile's `pyrowave_mode` is `allow` or `prefer`, and its `transport` is not `webrtc` | `profile_disallows` |
| the placed GPU's codec set lists `pyrowave` (`agent-api.md` `capacity.gpus[].codecs`, inheriting the host's) | `host_no_pyrowave` |
| the launching device's fresh probe has `webgpu.available` true | `device_no_webgpu` |

**2. Wanted.** An eligible session **wants** PyroWave when:

- the request has `pyrowave: true` (`choice: "explicit"`), on an `allow` or `prefer` profile; or
- the launch is Auto, the profile is `prefer`, and the **Auto rule** holds (`choice: "auto"`).

An ineligible session never wants it. An `allow` profile never wants it on an Auto launch, and no
profile wants it on a launch with a `stream.codec` and no `pyrowave: true`.

**2b. The ceiling.** A session that would want PyroWave by step 2 wants it only when it holds a
**PyroWave slot** on the placed GPU (§The PyroWave ceiling). Without one it does not want it, it is
not allowed, and `reason` is **`gpu_pyrowave_busy`**, for an explicit pick and an Auto pick alike:
the session gets its standard codec, the Codec note says why, and the launch never fails.

**The Auto rule.** Condition (a), the device probe shows PyroWave decode (`webgpu.available`),
already holds on an eligible session. The rest are checked in this order; the first that fails is
`auto_reason`:

| condition | `auto_reason` when it fails |
|---|---|
| the probe was measured within the network-figure window, and has both `bandwidth_kbps` and `rtt_ms` as usable numbers (below) | `no_measurement` |
| (c) `rtt_ms` ≤ `max_rtt_ms` (5) | `rtt_too_high` |
| (b) `bandwidth_kbps` ≥ the session's PyroWave target (`target_kbps` below: `codec-pyrowave.md` §Rate's formula, capped by `pyrowave_kbps`) | `link_too_slow` |

The measurement is the **launching device's probe** (`POST /v1/me/devices`), the same row the
stream plan already reads for the codec clamps and the probe envelope. It is the only network
figure the stream plan has at launch: no earlier session's ABR estimate is a stream-plan input, and
none is added.

- **The network-figure window** is **10 minutes**: for the Auto rule, `bandwidth_kbps` and
  `rtt_ms` count only when the probe's server-stamped `measured_at` is at most 10 minutes before
  the launch. It is this rule's own window, separate from (and much shorter than) the freshness
  rule of the codec clamps, which still decides `webgpu.available` in step 1. A client SHOULD post
  a fresh probe with the existing `POST /v1/me/devices` before it launches when its last post is
  older than the window; one post per window fits that endpoint's rate limit.
- **Usable numbers.** A value that is not a number, is 0 or less, or a `bandwidth_kbps` above
  10 000 000 (10 Gbit/s) is treated as absent.
- **No measurement means no Auto pick**: no probe, a probe outside the window, or an absent or
  unusable field is `no_measurement`, and the session gets its standard codec.

**The figures are advisory.** `bandwidth_kbps` and `rtt_ms` are unauthenticated client reports.
They are a hint for Auto and nothing else: they grant nothing, and a client that lies about them
gains nothing it could not get by picking PyroWave explicitly. What enforces PyroWave's limits is
the agent's QUIC round-trip gate (`max_rtt_ms`), its 1 s step-down on the QUIC-capped rate estimate
(`codec-pyrowave.md` §Link, §Rate), and the per-GPU ceiling (§The PyroWave ceiling).

They also measure client ↔ control plane, not client ↔ host (`codec-pyrowave.md` §Link), and their
errors fail safe: a control plane across the internet reads a high `rtt_ms` and Auto never picks
PyroWave (ADR 0011: never automatic over the internet); a probe that under-reads a fast LAN only
loses the Auto pick; a probe that over-reads is caught by the agent, which starts PyroWave only when
the session's own QUIC round trip passes `max_rtt_ms` and steps down within a second if the link
cannot hold the target, with `switch_reason` `rtt_too_high` or `congestion`. Condition (b) stays,
as the owner asked. The web probe's bandwidth figure comes from one small download and can
under-read a LAN; making it read true (best of several samples, or a larger sample) is a client fix
for B12 (accreleus/quasar#1061), not a contract change.

**3. Transport.** PyroWave implies WebTransport: a session that wants PyroWave **wants
WebTransport** (§Transport, "The choice"), whatever the request's `transport` says. Step 1 already
excluded a `webrtc` profile. Amendment 54's checks then decide, as for any session.

**4. The grant.** PyroWave is **allowed** for the session when it is eligible, the ceiling did
not refuse it (step 2b), and the session's transport is `webtransport`; an eligible session that
ended on WebRTC has `reason` `not_webtransport` (`transport_reason` says why). A console session (`local_only`) and a parked
session are never WebTransport, so never allowed. Placement does not look at PyroWave: a GPU
without it is never avoided, it yields `host_no_pyrowave`. A swap keeps the grant. A claim of a
parked session plans it like any launch.

When allowed, the control plane sends the grant as `session_assign.pyrowave` (`agent-api.md`):
`wanted` = step 2's result; `target_kbps` = `min(floor(height_default × fps / 60),
pyrowave_kbps ?? 1 000 000)` (`codec-pyrowave.md` §Rate), where `height_default` is 200 000, 300 000 or 400 000 kbit/s for an
encoded stream height at launch (`stream.height` as resolved: the rung's or a `stream.*`
override's, never the display or render size) up to 1080, up to 1440, or above, and `fps` is the
session's launch fps; `floor_kbps` = half the target; `max_rtt_ms` = 5. The agent starts the
session's WebTransport client in PyroWave when it is wanted and the link qualifies. The Auto rule
computes `target_kbps` the same way, from the same resolved stream, before the grant.

`webgpu.features` (`subgroups`, `shader-f16`) decide nothing: the client picks its decoder path,
and it has one that needs neither.

### The PyroWave ceiling *(amendment 58)*

A PyroWave encode at 200 Mbit/s and up costs a GPU far more than a standard one, so the instance
setting **`pyrowave_max_per_gpu`** (integer, **default 1**, `1 … 4`; `GET`/`PATCH
/v1/admin/settings`, admin-only, absent on `PATCH` = unchanged, anything else
`400 validation_failed`) caps how many sessions on one GPU hold a **PyroWave slot**
(`schema.md` `sessions.pyrowave_slot`).

- **Taken under the scheduler's locks.** A launch is a *PyroWave candidate* when its launch
  profile's `pyrowave_mode` is `allow` or `prefer`, its `transport` is not `webrtc`, and the
  request has `pyrowave: true` or (on `prefer`) is an Auto launch. The scheduling transaction that
  admits the session, while it holds the picked GPU's row lock (the `FOR UPDATE` it already takes
  for the encode-slot check, host first, `schema.md` encode slots), counts that GPU's sessions with
  `pyrowave_slot` true in the **active set**, `state IN ('assigned','starting','running','stopping')`,
  the same set as the encode-slot reservation (`schema.md` `gpus`, encode slots). When the launch
  is a candidate and the count is below `pyrowave_max_per_gpu`, it inserts the session with
  `pyrowave_slot` true. A launch inserts its row in `assigned`, already in the active set, so it
  counts at once. The count and the insert are one transaction under one lock, so two launches
  cannot both take the last slot.
- **Released when unused.** The stream plan's one write (§The stream plan) clears the slot when the
  session ends up not allowed or not wanted. A session that is allowed and wanted keeps its slot
  until it reaches a terminal state **or steps down to its standard codec** for `rtt_too_high`,
  `congestion`, `client_decode_error` or `encoder_error` *(amendment 64, accreleus/quasar#1252,
  signed off 2026-11-10; the text had it keep the slot after a step-down)*: a 0.6 session never
  switches back on (§Mid-session switching), so a kept slot would only read `gpu_pyrowave_busy` to
  the next launch. The write that records the step-down (`wanted` cleared, §The session's
  `pyrowave`) clears `pyrowave_slot` with it.
- **Never a refusal.** A candidate that finds no free slot is admitted as before with
  `pyrowave_slot` false, and step 2b gives it its standard codec with `reason`
  `gpu_pyrowave_busy`. A candidate that finds a free slot but whose plan does not want PyroWave
  gives it back at once; for that moment it can make another launch read busy, which fails safe.
- **No PyroWave-aware placement in 0.6.** Placement does not look for a GPU with a free PyroWave
  slot, just as it does not avoid a GPU without PyroWave: a busy GPU yields `gpu_pyrowave_busy`.
- A swap keeps the slot with the grant. A claim of a parked session (Hot Loading) plans it like
  any launch, taking the slot on the parked session's GPU in its own transaction, which locks
  `FOR UPDATE` in the order **session row → host row → GPU row**, then counts and writes as above.
  Lowering `pyrowave_max_per_gpu` ends no session; it only refuses new slots.
- The Launch options preview (§Launch options) cannot know the placed GPU and does not report the
  ceiling; `Session.pyrowave.reason` does.

### The session's `pyrowave`

`Session` (every read) gains **`pyrowave`**, always serialized by a server implementing this
amendment: `null` for every session before it, otherwise:

```json
"pyrowave": { "allowed": true, "reason": null, "wanted": true, "choice": "auto",
              "auto_reason": null, "active": true, "used": true,
              "target_kbps": 200000, "switch_reason": "launch" }
```

- **`allowed`** / **`reason`**: the grant above, written once at launch. `reason` is `null` when
  allowed; an open string.
- **`wanted`**: the session wants PyroWave now: step 2's result at launch; cleared when the agent
  steps down for `rtt_too_high`, `congestion`, `client_decode_error` or `encoder_error`.
- **`choice`** *(amendment 58)*: why it was wanted at launch: `"explicit"` (the user picked it) or
  `"auto"` (Auto, on a `prefer` profile); `null` when it was not wanted, including an explicit pick
  the plan refused (then `reason` says why). Written once at launch. The client keeps its own
  record of what the user picked; `choice` is the plan's record, not the user's.
- **`auto_reason`** *(amendment 58)*: on an Auto launch of an eligible session on a `prefer`
  profile that Auto did not pick, why: `no_measurement`, `rtt_too_high` or `link_too_slow` (an
  open string); otherwise `null`. Written once at launch.
- **`active`**: the media client is receiving PyroWave now. **`used`**: it ever did, this
  session.
- **`target_kbps`**: the grant's target; `null` when not allowed.
- **`switch_reason`**: the reason of the latest switch, on or off (`codec-pyrowave.md`
  §Switching codec; an open string), `null` before the first. With `active: false` it is why
  PyroWave is off.

**The Codec note.** The client explains the launch's codec from these fields, first match wins:
`active` with `choice: "auto"` ("Auto chose PyroWave: you're on the local network"); `active`
("Ultra-low latency (PyroWave)"); `wanted` was set and `switch_reason` is a switch off ("Not
PyroWave: <switch_reason>"); `auto_reason` ("Not PyroWave: <auto_reason>", e.g. "the link is too
slow"); `reason` on a launch that asked for PyroWave (the client's own record) or on a `prefer`
profile ("Not PyroWave: <reason>", e.g. `gpu_pyrowave_busy`). The wording is the client's; the codes are the contract.

`wanted`, `active`, `used` and `switch_reason` follow the agent's `codec.switched` trace events
(`agent-api.md`). They are observability and UI state: nothing in scheduling, admission or the
stream plan reads them back.

`negotiated_codec` (§Codec decision) may read `pyrowave` when the client reports it is decoding
PyroWave (`codec_mime_type` `video/pyrowave`). While `pyrowave.active` is true that is the
expected value, not a mismatch with `stream.codec`.

### Launch options *(amendment 58)*

The Launch options Codec list shows **Auto**, the profile's standard codecs, and a fifth entry,
**Ultra-low latency (PyroWave)**, with a "local network only" note. The entry is enabled, or shown
disabled with its reason, never hidden. Neither `LaunchProfileEvaluation` nor the device record
carried enough for that, so each launch profile in `GET /v1/me/profiles` (§What this endpoint
returns after UI-P4, with or without `?app_id=`) gains **`pyrowave`**, always serialized by a
server implementing amendment 58:

```json
"pyrowave": { "mode": "prefer", "available": true, "reason": null,
              "auto": false, "auto_reason": "link_too_slow" }
```

- **`mode`**: the profile's `pyrowave_mode`.
- **`available`** / **`reason`**: whether the entry is enabled, and else the first failing check,
  computed from what is known before placement: `profile_disallows` (`mode` is `off`, or the
  profile's `transport` is `webrtc`), `host_no_pyrowave` (no GPU in the caller's candidate union
  lists `pyrowave`, computed as for `host_encoder_not_supported`), `device_no_webgpu`, then
  `device_no_webtransport` (the fresh probe lacks `webtransport.available` or
  `webtransport.datagrams`). `reason` is `null` when available; an open string.
- **`auto`** / **`auto_reason`**: whether an Auto launch would pick PyroWave by the Auto rule, using
  the top rung's height and fps for the target; `auto_reason` as on the session. `auto` is `false`
  and `auto_reason` `null` unless `mode` is `prefer` and `available` is true.

Like the rest of this endpoint it is **advisory**: the launch decides (§The stream plan), on the
placed GPU and the resolved rung, and `Session.pyrowave` records what it decided. A user picks the
entry, and the client sends `pyrowave: true`.

### Transport *(amendment 58)*

There is **no user-facing transport choice**. The transport follows the stream plan: PyroWave
implies WebTransport (step 3 above), and otherwise the launch profile's `transport` decides. The
launch request's `transport` (§Transport — WebRTC and WebTransport) is a **developer and test
switch only**, set by the web client's `?transport=` URL parameter. No player UI offers it, and a
client must not present it as a setting.

### Mid-session switching *(amendment 58: deferred to 0.6.1)*

0.6 decides PyroWave **only at launch**. Switching a running session on to PyroWave, or off it at
the user's request, is deferred to 0.6.1, where it is planned to follow the client → encoder
telemetry, under its own amendment. Amendment 55's `PATCH /v1/sessions/{id}/pyrowave`, its error
codes `pyrowave_unavailable` and `pyrowave_rejected`, and `agent-api.md` `session_pyrowave` are
**withdrawn**: a server does not register the route. The agent's own switches stay
(`codec-pyrowave.md` §Switching codec): the launch start, a reconnect of a session that still
wants PyroWave, and every switch off (link, congestion, decode or encoder failure, a WebRTC peer).

## Compatibility tools *(Amendment 56, accreleus/quasar#1066, pre-approved by the owner 2026-11-06)*

> *Additive and admin-gated. Ten admin routes, two `instance_settings` fields
> (`compat_tools_max_enabled`, `compat_tools_disk_reserve_gib`), one host-scoped agent job
> (`compat_tools.converge`) on the existing jobs framework, one new `reason` value on
> `503 no_host_available`, a sixth claim check for a parked Steam, and migration 0113
> (`schema.md`). The agent side is `agent-api.md` amendment 56: a `register` capability, a
> `capacity` field and a `session_assign` field. No existing shape, status code or endpoint
> changes. Spec accreleus/quasar#1063; measured inputs accreleus/quasar#1064. An independent Opus
> review runs before merge.*

A **compatibility tool** is a host resource that lets a library provider run a Windows game: in
this amendment always a Proton build (`kind: "proton"`). It is **provider-neutral**: the tool
knows nothing of Steam, and each provider binds it its own way. The Steam provider binds it
through Steam's per-game `CompatToolMapping` (below). A later provider (an umu-based launcher)
binds the same installed directory through its own variable (`PROTONPATH`); nothing here assumes
Steam except that binding.

Two **families**:

- **`valve`**: Valve's own Proton builds (`proton_experimental`, `proton_hotfix`,
  `proton_<major>`). Each home's Steam downloads them itself, so Quasar never installs one; it
  only maps to them. The library denylist that hides them from game tiles is unchanged.
- **`ge`**: GE-Proton releases from `GloriousEggroll/proton-ge-custom` on github.com. Quasar
  installs an **enabled** GE tool on **every host**, as fleet-wide desired state, under the trust
  rules below. Two sources: the **recommended list** shipped with each Quasar release (each entry
  pinned by SHA-512), and any other release **tag** an admin adds, pinned at add time to the
  SHA-512 in that release's own checksum file.

A tool's **Steam name** is the name Steam registers it under. For a Valve build it is the fixed
name above. For a GE build it is the key in the tarball's `compatibilitytool.vdf`, read by the
agent from the verified tarball, never derived from the tag (GE-Proton 11 registers
`GE-Proton11-12` as `GE-Proton11-12-x86_64`). Grammar, for every Steam name:
`^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`. It is a directory name on the host and a token in an
environment value, so no other character, and no `.` or `-` first, is ever accepted. A GE tool's
Steam name must also start with `GE-Proton`, so it can never collide with a Valve name (T6).

### The catalogue

`CompatTool`:

```json
{ "id": "6f1c…", "kind": "proton", "family": "ge", "source": "recommended",
  "tag": "GE-Proton11-12", "steam_name": "GE-Proton11-12-x86_64",
  "display_name": "GE-Proton11-12-x86_64", "recommended": true, "enabled": true,
  "asset": { "name": "GE-Proton11-12-x86_64.tar.gz",
             "url": "https://github.com/GloriousEggroll/proton-ge-custom/releases/download/GE-Proton11-12/GE-Proton11-12-x86_64.tar.gz",
             "size_bytes": 566859228, "sha512": "2e3744…3e" },
  "hosts": { "installed": 2, "installing": 0, "waiting": 1, "failed": 0, "unsupported": 0 },
  "mappings": 3, "is_default": false, "name_conflict": false, "pin_conflict": false,
  "created_at": "…" }
```

- `source`: `steam` (a Valve build), `recommended` (from the shipped list), `tag` (added by an
  admin). `recommended` says whether the tool is on the list this Quasar release ships; a tool can
  have `source: "recommended"` and `recommended: false` after a later release drops it.
- `steam_name`: `null` only for a GE tag no host has installed yet (the name is learned from the
  first verified install). `display_name`: the Valve label (`Proton Experimental`, `Proton 11`),
  else `steam_name`, else `tag`.
- `asset`: `null` for a Valve build. `url` is derived for display and never sent to an agent
  (T1); it is always
  `https://github.com/GloriousEggroll/proton-ge-custom/releases/download/<tag>/<asset.name>`,
  and `asset.name` is `<tag>-x86_64.tar.gz` or, for releases before GE-Proton 11, `<tag>.tar.gz`.
- `hosts`: per-host install state counts over the hosts in scope (§Per-host install state); `null`
  for a Valve build. `mappings`: how many per-game mappings name the tool.
- `name_conflict` (§Install job, "A reported name that conflicts") and `pin_conflict` (below):
  either one keeps the tool out of desired state. Always `false` on a Valve build.

The **recommended list** and the Valve builds are **code-owned**. Each recommended entry ships in
the Quasar release with its tag, asset, `size_bytes`, SHA-512 and `steam_name`, so `name_mismatch`
(T6) applies from its first install. The control plane reconciles them into the catalogue at every
boot, the way it reconciles job identities. A new entry is
inserted disabled (a Valve build enabled). The reconcile never deletes a row and never changes
`enabled`; it sets `recommended` from the list. A recommended entry whose tag already exists as a
`tag` row with the **same** SHA-512 marks that row `recommended`. With a **different** SHA-512 the
row is never re-pinned: the reconcile sets its **`pin_conflict`**, which takes it out of desired
state (hosts that hold it remove it) and refuses enabling it (`409 compat_tool_pin_conflict`). Two
pins for one tag mean the release changed after one of them was taken (T4), so neither is trusted
silently. The mark clears when a later release ships the row's own SHA-512 again; otherwise an
admin disables the row and deletes it, and the delete inserts the shipped entry at once
(`DELETE /v1/admin/compat-tools/{id}`, §Every state has an exit).

### Admin routes

All admin-only (§Authorization: `401`, then `426`, then `403` before any lookup). Every accepted
write is audited (§Audit).

**`GET /v1/admin/compat-tools`** → `200 { "items": [CompatTool…], "default_tool_id": "<uuid|null>" }`.
Valve builds first (Experimental, Hotfix, then numbered newest first), then GE tools, newest tag
first.

**`POST /v1/admin/compat-tools`** — add a GE-Proton release by tag. Body `{ "tag": "GE-Proton11-12" }`.
The tag must match `^GE-Proton[0-9]{1,3}-[0-9]{1,4}$`. The control plane resolves the release
(github.com release metadata), picks the asset (`<tag>-x86_64.tar.gz`, else `<tag>.tar.gz`),
downloads `<asset stem>.sha512sum` and checks it under the trust rules (§Trust rules, T1–T4), then
stores the row **disabled** with `source: "tag"` and the pinned SHA-512 and size. Nothing is
installed until the tool is enabled. `201 { CompatTool }`.

| condition | status | code |
|---|---|---|
| body malformed, unknown key, or tag outside the grammar | `400` | `validation_failed` |
| a tool with this tag exists (any source) | `409` | `compat_tool_exists` |
| the release, a usable asset or its checksum file is missing, or the checksum file is malformed, names another file, or the asset exceeds the size cap | `422` | `compat_tool_unverifiable` (`message` names which: `release_not_found`, `asset_not_found`, `checksum_missing`, `checksum_malformed`, `asset_too_large`) |
| github.com unreachable or answered 5xx / rate-limited | `503` | `upstream_unavailable` (retryable; nothing stored) |

**`PATCH /v1/admin/compat-tools/{id}`** — `{ "enabled": bool }`, the only writable field. `200 { CompatTool }`.
Enabling a GE tool makes it desired on every host (§Install job). Disabling makes it undesired, and
each host removes it; new sessions stop seeing it at once (only enabled tools are mounted,
`agent-api.md` §`session_assign`), while a running session keeps what it started with. A repeat
of the current value is a `200` no-op and is not audited. At most
`instance_settings.compat_tools_max_enabled` GE tools (default **8**, 1–32, `PATCH
/v1/admin/settings`) may be enabled at once: each is about 1.6 GB on every host. An enable runs in
one transaction that first locks the `instance_settings` row `FOR UPDATE` (so concurrent enables
serialize and the count cannot overshoot), then counts the enabled GE tools, then flips `enabled`
and sets `first_enabled_at = COALESCE(first_enabled_at, now())` in the same `UPDATE`. A disable
locks the tool row `FOR UPDATE` (§Usable). Both follow the lock order (§Usable, "Lock order").

| condition | status | code |
|---|---|---|
| malformed body, unknown key, wrong type | `400` | `validation_failed` |
| no such tool | `404` | `not_found` |
| disabling a tool that a per-game mapping names or that is the fleet default | `409` | `compat_tool_in_use` (`message` gives the count of mappings and whether it is the default) |
| enabling a GE tool when `compat_tools_max_enabled` GE tools are already enabled | `409` | `compat_tool_limit` |
| enabling a tool marked `pin_conflict` | `409` | `compat_tool_pin_conflict` |

**`DELETE /v1/admin/compat-tools/{id}`** — removes a GE row in one of two cases, decided by **one
conditional statement** (`DELETE … WHERE id = $1 AND family = 'ge' AND NOT enabled AND (…)`, in the
lock order of §Usable), so
no concurrent enable, mapping or install can slip in between a check and the delete:
- **never enabled** — `first_enabled_at IS NULL AND NOT recommended`: a tag row, or a recommended
  row the current release no longer ships. No host ever installed it and nothing ever named it.
- **a stuck `pin_conflict`** — `pin_conflict` and no mapping names it, it is not the default, no
  `host_compat_tools` row holds its SHA-512 and no live session's `compat_tool_names` holds its
  name. When the current release ships that tag, the same transaction inserts the shipped entry
  (disabled, `recommended`), so the shipped pin is available without a restart.

`204`. `404 not_found` unknown tool; `409 conflict` when the statement deleted nothing (a Valve
row, an enabled row, a tool once enabled and not in conflict, or one still mapped, installed or
mounted; disable it instead, and hosts remove it). Audited as `compat_tool.delete`.

**`POST /v1/admin/compat-tools/{id}/force-remove`** — the **emergency pull** for a GE tool, body
`{}`. One transaction locks `instance_settings` `FOR UPDATE`, then the tool's row `FOR UPDATE` (the
lock order of §Usable, so it serializes with every launch holding the row's share lock), deletes every per-game mapping naming the tool, clears the fleet
default if it is the tool, disables it (bypassing `compat_tool_in_use`), supersedes every parked
session (§Hot Loading), and sets `compat_tools.force_remove_pending_at`.
`force_remove_pending_at` is `clock_timestamp()` read after the supersede step, as the
transaction's last statement. After commit, the **stop
step** stops, as an admin `DELETE /v1/sessions/{id}` does, every live session whose
`sessions.compat_tool_names` holds the tool's Steam name. The stop step targets only sessions
created at or before `force_remove_pending_at`; the mark clears when none of those remain live.
So no running session keeps it mounted, and every host's removal runs without waiting on
`in_use`. The stop step is **crash-safe**: while `force_remove_pending_at` is set, the control
plane re-runs it at startup and every 60 s. It works on an already-disabled tool too: a
repeat `force-remove` sets the mark again and stops every session that still holds the name.
`200 { "tool": CompatTool, "mappings_cleared": 3, "default_cleared": false, "sessions_stopped": 2 }`.
`sessions_stopped` counts the first pass. `404 not_found`; `409 conflict` a Valve build (Quasar
installs none). Audited as `compat_tool.force_remove` with the counts. Ending users' sessions is the point: use it only when
the tool itself must not run again.

**`PUT /v1/admin/compat-tools/default`** — `{ "tool_id": "<uuid>|null" }`. Sets or clears the
**fleet default**. `null` (the install default) means Steam's own default applies, as before this
amendment. A GE default never constrains placement: on a host that lacks it, the session simply
gets Steam's own default (§Effective mapping). It locks `instance_settings` `FOR UPDATE` first,
then takes `FOR SHARE` on the tool row and checks usable after the lock (§Usable, "Lock order").
`200 { "default_tool_id": … }`. `400` malformed;
`404 not_found` unknown tool;
`409 compat_tool_disabled` a tool that is not usable (disabled, or marked; §Usable).

**`GET /v1/admin/compat-tools/mappings`** → `200 { "items": [CompatToolMapping…] }`, ordered by
`provider`, then `external_id` numerically:

```json
{ "provider": "steam", "external_id": "1145360", "tool_id": "6f1c…", "forced": true,
  "app_ids": ["8b11…"], "updated_at": "…" }
```

`app_ids` lists the apps whose `(external_source, external_id)` is this game (the derived tiles,
§Derived tiles), for the app editor; it may be empty (a mapping can precede discovery).

**`PUT /v1/admin/compat-tools/mappings/steam/{external_id}`** — `{ "tool_id": "<uuid>", "forced": bool }`
(`forced` optional, default `false`). Sets the **tool mapping** for one Steam game, fleet-wide:
it applies to every user's tile of that game. The key is the Steam appid, never an app id or a
user's tile. `external_id` matches `^[1-9][0-9]{0,9}$` (the `apps_external_id_ck` regex; appid
`0` is the fleet default's slot and is not writable here). The primary key makes this a replace,
never an accumulation. It takes `FOR SHARE` on the tool row first and checks usable after the
lock (§Usable). `200 { CompatToolMapping }`. `400` malformed appid or body;
`404 not_found` unknown tool; `409 compat_tool_disabled` a tool that is not usable; `409 conflict` the table
already holds 1000 mappings and this appid is not one of them.

**`DELETE /v1/admin/compat-tools/mappings/steam/{external_id}`** — clears the mapping: the game
falls back to the fleet default, else to Steam's own choice. `204`, also when none existed (not
audited then). `400` malformed appid.

**`GET /v1/admin/hosts/{id}/compat-tools`** — the host card. `404 not_found` unknown host.

```json
{ "supported": true, "free_bytes": 182536110080, "reported_at": "…",
  "tools": [ { "tool_id": "6f1c…", "steam_name": "GE-Proton11-12-x86_64", "tag": "GE-Proton11-12",
               "state": "installed", "bytes": 1717986918, "reason": null, "run_id": null } ] }
```

One entry per GE tool that is enabled, or installed on that host, or has an open run there, plus
any installed tool no catalogue row matches (`tool_id` `null`, listed until it is removed).
`supported`: the host's current agent connection advertised `compat_tools_v1` (`agent-api.md`
§`register`); when false, `free_bytes` is `null` and every enabled tool reads `unsupported`.
`bytes` is the installed size (`null` unless installed). `run_id` is the open or latest run of
`compat_tools.converge` for this tool on this host (Fleet ▸ Jobs).

### Available tools *(Amendment 57, accreleus/quasar#1067, pre-approved by the owner 2026-11-07)*

> *Additive and admin-gated. One read route, `GET /v1/admin/compat-tools/available`, and one more
> release-metadata URL the control plane may read under trust rule T2. No existing shape, status
> code or route changes. `schema.md` and `agent-api.md` are unchanged: the route stores nothing,
> and no agent sees it. It feeds the Library ▸ Compatibility "Add tool" picker (owner revision on
> accreleus/quasar#1067); installing still goes through the amendment 56 routes.*

**`GET /v1/admin/compat-tools/available`** — the GE-Proton releases an admin can install: the
recommended list this Quasar release ships, plus the latest GE-Proton releases on github.com.
Admin-only (§Authorization: `401`, then `426`, then `403`). A read, so not audited. No query
parameters, no request body.

```json
{ "items": [
    { "tag": "GE-Proton11-12", "source": "recommended", "display_name": "GE-Proton11-12-x86_64",
      "published_at": "2026-10-30T18:02:11Z", "tool_id": "6f1c…", "enabled": true,
      "pin_conflict": false, "name_conflict": false,
      "hosts": { "installed": 3, "installing": 0, "waiting": 0, "failed": 0, "unsupported": 0 } },
    { "tag": "GE-Proton11-14", "source": "github_latest", "display_name": "GE-Proton11-14",
      "published_at": "2026-11-05T09:40:00Z", "tool_id": null, "enabled": false,
      "pin_conflict": false, "name_conflict": false, "hosts": null } ],
  "github_latest": { "available": true, "reason": null, "fetched_at": "2026-11-07T01:12:09Z" } }
```

- `items`: every recommended entry, newest tag first (comparing the two numbers of
  `GE-Proton<major>-<minor>` numerically), then the `github_latest` entries in the order of
  §The GitHub list. A tag appears **once**: a recommended tag that GitHub also lists is listed only
  as `recommended`. Valve builds are never listed (Quasar installs none; they are choices in the
  selects).
- `source`: `recommended` (on the list this release ships) or `github_latest` (fetched, below).
- `tool_id`, `enabled`, `pin_conflict`, `name_conflict`, `hosts`: the catalogue row with this
  `tag` (§The catalogue), read live on every request, never cached. When no row has the tag,
  `tool_id` and `hosts` are `null` and `enabled`, `pin_conflict` and `name_conflict` are `false`.
  `hosts` is the row's `CompatTool.hosts`, so "installed on 3 / 3" reads from it. A recommended
  entry always has a row (the boot reconcile inserts it).
- `display_name`: the row's `display_name` when a row exists, else the `tag`. Release names and
  release notes from GitHub are never passed through.
- `published_at`: GitHub's `published_at` for the tag when the served GitHub list holds it and the
  value is an RFC 3339 date-time, else `null` (the recommended list ships no date).
- `github_latest.available`: whether the GitHub part was served. When `false`, `items` holds only
  the recommended entries, `reason` says why (below) and `fetched_at` is `null`. When `true`,
  `fetched_at` is when the served list was fetched and `reason` is `null`.

`200` always, for an admin. **An upstream failure is never a 5xx and never an error envelope**: it
is `github_latest.available: false` with a `reason`. A client reads `reason` as an open string (a
later amendment may add one); the control plane emits **exactly one** of these four, and never a
raw DNS, dial, TLS, address-check or decoding error. The detail goes only to the control plane's
own log.

| reason | when |
|---|---|
| `unreachable` | DNS, connect, TLS or timeout failure, or the T2 address check refused the address |
| `rate_limited` | `429`, or `403` with `X-RateLimit-Remaining: 0` |
| `upstream_error` | any other status than `200`, a `3xx` included (no redirect is followed) |
| `response_invalid` | the decoded body is over the 1 MiB cap, is not JSON, or is not an array of releases |

**The GitHub list.** On a cache miss (below) the control plane makes **one** request,
`GET https://api.github.com/repos/GloriousEggroll/proton-ge-custom/releases?per_page=10`, under
trust rule T2 as it applies to release metadata: `https` on port 443 with certificate
verification, no credential sent, **no redirect followed**, a **direct** connection (proxy
variables ignored) and the **connect-time address check**. It sends `Accept-Encoding: identity`.
It reads at most **1 MiB** of body and stops there, the cap counting **decoded** bytes: an answer
that arrives compressed anyway is decompressed under the same 1 MiB cap on its output, so a small
compressed body cannot expand without bound. The whole request has a **10 s** deadline.

From the answer, in order:
1. **Filter.** Keep a release only when `draft` and `prerelease` are both `false`, `tag_name`
   matches `^GE-Proton[0-9]{1,3}-[0-9]{1,4}$`, and its `assets` names hold the pair add-by-tag
   would use: the asset is `<tag>-x86_64.tar.gz` if present, else `<tag>.tar.gz` (T1), and that
   asset's `<asset stem>.sha512sum` must also be present. A release whose picked asset has no
   checksum file is dropped, even when the other asset name has one.
2. **Dedupe.** Keep one release per `tag_name`, compared as an exact string: the first in
   GitHub's answer.
3. **Drop recommended tags.** Drop every release whose tag is on the recommended list; its
   `published_at` is kept for that recommended entry.
4. **Order and cut.** Order by `published_at` descending, a release with no RFC 3339
   `published_at` last, then by `tag_name` descending as a byte string. Keep the first **5**. So up
   to 5 `github_latest` items are shown, counted after the recommended tags are dropped.

Nothing else from the answer is kept. **No checksum is fetched and nothing is pinned:** the list
is advisory; the pin is taken only by `POST /v1/admin/compat-tools` (T4).

**Cache and rate limit.** The control plane keeps the outcome of its last fetch in memory, per
process:
- a **successful** fetch is served for **1 hour**;
- a **failed** fetch is served (as `available: false` with its `reason`) for **5 minutes**. After
  `rate_limited` it is served until the time GitHub names, if that is later than 5 minutes, but
  never more than 1 hour. The time is read from `Retry-After` in its delta-seconds form, else from
  `X-RateLimit-Reset` (Unix seconds). A header that is absent, unparseable, negative or names a
  time already past is ignored, and so is `Retry-After` in its HTTP-date form; then 5 minutes
  applies.

A request that finds the outcome still within that window is answered from it and makes no
upstream request. A request that finds none starts the fetch, and concurrent requests that miss
share that one fetch (single-flight). **The shared fetch runs under its own context**, bounded only
by its 10 s deadline, never the context of the request that started it. A caller that aborts (a
closed connection, its own timeout) only stops waiting: the fetch carries on for the others, and
its outcome, not the abort, is what is cached. An abort is never cached as a failure.

So each control-plane process makes **at most one upstream request per window**: at most one an
hour while GitHub answers, at most twelve an hour while it does not, which stays inside GitHub's
unauthenticated limit. Nothing fetches in the background, and no request can force a refresh. The
cache is not state (invariant 5): it holds only public upstream data that is re-fetched when lost,
so a restart costs one fetch. A stale successful list is deliberately **not** served after a failed
fetch, so a failure always reads as one rather than as an old list that looks current.

**Installing a listed tool** uses the amendment 56 routes unchanged; this route writes nothing:
- `tool_id` `null`: `POST /v1/admin/compat-tools` with `{ "tag": "<tag>" }`, then
  `PATCH /v1/admin/compat-tools/{id}` with `{ "enabled": true }` on the returned row.
- `tool_id` set, `enabled` `false`, `pin_conflict` `false`: the `PATCH` alone. A recommended entry
  normally takes this path; a `POST` for any tag that has a row is `409 compat_tool_exists`.
- `pin_conflict` `true`: cannot be installed from here; the enable is
  `409 compat_tool_pin_conflict`. The exits are in §Every state has an exit.
- `name_conflict` `true` (the row is enabled but out of desired state): no picker write installs
  it; the exit is disable, then enable (§Every state has an exit).
- `enabled` `true` and neither mark: nothing to install.

The UI shows why an item with either mark cannot be installed, from these two fields.

Add-by-tag holds as written for a tag picked from this list: the tag is in its grammar, and the
`POST` resolves the release and checks its checksum file itself under T1–T4, trusting nothing this
list returned. It can therefore still answer `422 compat_tool_unverifiable` or
`503 upstream_unavailable` for a listed tag. The `POST` does not require the tag to be listed; the
picker narrows what the UI offers, which is never the access control.

### Per-host install state

A host is **in scope** while it is enrolled. For each GE tool and host in scope, `state` is the
first that holds:

| state | when |
|---|---|
| `unsupported` | the host's current (or last) agent connection did not advertise `compat_tools_v1` |
| `removing` | an open `remove` run for the tool on the host |
| `installing` | an open `install` run for the tool on the host |
| `installed` | the host's latest capacity report lists the tool's SHA-512 |
| `failed` | the tool is marked `name_conflict` (`reason` `name_conflict`), or it is held back by a failed run on the host (§Install job, "The first difference"; `reason` = that run's `summary.reason`) |
| `waiting` | the tool is enabled and none of the above (`reason` = a deferred run's `summary.reason`, else `null`) |

An installed tool that is disabled reads `installed` until its removal runs. The catalogue's
`hosts` counts `installing` and `removing` together as `installing`.

### Usable: the one predicate

Every decision about whether a tool may run uses **one predicate**, never a variant of it:

- A tool is **usable** when it is `enabled` and carries neither `name_conflict` nor
  `pin_conflict`. (A Valve build is never marked, so for it this is `enabled`.)
- A tool is **usable on host H** when it is usable and, for a GE tool, H's current connection
  advertised `compat_tools_v1` and H's latest report lists the tool's SHA-512 under the tool's
  bound `steam_name`. A Valve build that is usable is usable on
  every host.

Exactly four things read it, and they read the same predicate:

| reader | what it uses |
|---|---|
| placement (§Effective mapping, "Placement") | a launch whose per-game mapping names a GE tool may go only to a host where that tool is usable |
| `session_assign.compat_tools.mount` | the GE tools usable on the placed host |
| `session_assign.compat_tools.entries` (the wrapper's mapping) | Valve builds that are usable, and GE tools in `mount` |
| `force-remove` | the sessions whose `compat_tool_names` holds the tool's name, i.e. every session that had it mounted |

**Where it is evaluated.** A launch (a claim included) evaluates it **inside its scheduling
transaction**, after taking a share lock (`SELECT … FOR SHARE`) on every `compat_tools` row it
reads: its per-game mapping's tool, the default, and the GE rows it puts in `mount`. Every write
that can make a tool unusable (disable, `force-remove`, setting a mark) first locks the row
`FOR UPDATE`. So a launch and such a write serialize on the row: a launch that committed first is
already a live session with the tool in `compat_tool_names`, which `force-remove` stops; a launch
that commits after sees the tool unusable and neither mounts it nor maps to it. A mapping or
default `PUT` takes `FOR SHARE` on the tool row first and checks usable after the lock; a tool that
is not usable is `409 compat_tool_disabled`.

**Lock order.** Every transaction here takes its locks in one order: the `instance_settings` row,
then `compat_tools` rows by `id`, then mapping rows, then session rows. `force-remove` and the
default `PUT` lock `instance_settings` `FOR UPDATE` first. A launch or claim takes its
`compat_tools` share locks before locking any session row. Enable, the default `PUT`,
`force-remove`, a launch, a claim and `DELETE` all follow it.

### Every state has an exit

| state or mark | entered by | left by |
|---|---|---|
| **never enabled** (`first_enabled_at` NULL) | add-by-tag; the boot reconcile inserting a recommended or Valve row | enable; `DELETE` (a tag row, or a recommended row the current release no longer ships) |
| **enabled** | enable (sets `first_enabled_at` in the same statement) | disable (refused while a mapping or the default names it, so clear those first); `force-remove` |
| **disabled**, ever enabled | disable; `force-remove` | enable |
| **`name_conflict`** | a first install reports a name that fails T6 or another row holds | disable (clears the mark), then enable; `force-remove` (disables, so clears it) |
| **`pin_conflict`** | the boot reconcile finds the shipped SHA-512 differs from the row's | automatically, when a release ships the row's own SHA-512 again; or `DELETE` once the row is disabled, unmapped, not the default, not installed on any host and mounted by no live session, which inserts the shipped entry in the same transaction |
| **failed hold** (per host, tool, SHA-512 and action) | an install run fails | transient reasons (`download_failed`, `io_error`): automatically **1 hour** after the failure, when the reconciler schedules the retry (or at a reconnect after that); every reason: enable again, a new pin, or Run now for the host |
| **deferred** run | `insufficient_disk`, `in_use` | the framework's ladder, with freshly computed params (§Install job) |
| **force-remove pending** (`force_remove_pending_at` set) | `force-remove` | automatically, once no session created at or before `force_remove_pending_at` whose `compat_tool_names` holds the tool's name remains live |

### Install job — `compat_tools.converge`

A code-owned job on the existing framework (§Background jobs): `plane: "agent"`,
`scope: "host"`, `schedule_kind: "event"`, `managed: true`. Its claim, report, deadline,
single-flight, reaper and deferral ladder are the framework's, unchanged, **with one exception:
what a deferred run retries** (below). `agent-api.md` is unchanged by it. It is enabled by
default; disabling it (the operator's kill switch) stops installs and removals and changes nothing
on disk.

**Desired state.** For each host in scope whose current connection advertised `compat_tools_v1`:
every enabled GE tool not marked `name_conflict` or `pin_conflict` installed, every other GE tool
this agent installed absent.

**The first difference.** The reconciler compares that with the host's latest
`capacity.compat_tools` and orders the differences:
1. removals, except one whose latest run on this host was deferred `in_use`;
2. installs, in catalogue order, **except** one held back by a **failed hold** (below);
3. the removals left out of 1.

**A failed hold** exists while the latest run for the tool on this host failed. A failed hold is
per host, tool, SHA-512 and **action**. Steps 1 and 3 skip a removal under a failed hold; it is
released as in step 2. A new pin (a later release's recommended entry) is a new difference with no
hold. It is released by:
- the tool being enabled again, or an admin's Run now for this host — for **every** reason;
- **a timer** — **only** for the transient reasons `download_failed` and `io_error`: the hold is
  released automatically **1 hour** after the failure finished, and the reconciler schedules the
  host's next run for that moment (a reconnect after the hour releases it too, but is not needed).
  Every
  other reason (`checksum_mismatch`, `size_mismatch`, `redirect_refused`, `unsafe_archive`,
  `archive_too_large`, `vdf_invalid`, `name_reserved`, `name_mismatch`, `name_conflict`,
  `invalid_params`) is the same bytes failing the same check, and reconnecting would only fetch
  them again; those wait for an admin.

The first entry is the **first difference**. One failed tool therefore never stalls later
installs on that host, and a removal waiting on a session never blocks an install.

**When a run is materialized.** When the host has no open run of this job and a first difference
exists, the reconciler materializes **one** run for it. It runs when a tool is enabled or
disabled, when a host's report changes its installed set, when the host's agent connects, and
when a run of this job on that host ends. Run now (`POST /v1/admin/jobs/compat_tools.converge/run`
with `host_id`) releases that host's failed holds and materializes or pulls forward its run.
An offline host catches up when it connects; a reinstalled host reports nothing installed and
receives every enabled tool.

**The exception: a deferred run never retries verbatim.** When a run is reported `deferred`, the
framework's retry row is scheduled as usual: at the ladder's time, with `attempt` carried over.
But its `params` are **not** a copy of the deferred run's. The control plane fills them **when it
hands the row to the agent** (`GET /v1/agent/jobs/pending`) with the host's **current** first
difference, recomputed from desired state. If there is none at that moment, the row is closed
`skipped` and not handed out. A desired-state change (a tool enabled or disabled) pulls a pending
row of this job forward to now, keeping its `attempt`, as Run now does. So a retry never removes a
tool that was re-enabled meanwhile, a deferred removal never blocks the install after it, and a
deferred install never blocks the removal that would free its disk.

**Params** (one action per run, built by the reconciler; an admin never supplies them):

```json
{ "action": "install", "tool_id": "6f1c…", "tag": "GE-Proton11-12", "asset": "x86_64",
  "size_bytes": 566859228, "sha512": "<128 lowercase hex>",
  "expected_name": "GE-Proton11-12-x86_64", "reserve_bytes": 10737418240 }
{ "action": "remove", "tool_id": "6f1c…", "name": "GE-Proton11-12-x86_64", "sha512": "<128 hex>" }
```

A `remove` for an installed tool no catalogue row matches carries `tool_id: null`.
No URL, host or path is ever a param (T1). `asset` is `x86_64` or `plain` (T1). `sha512` is the
fleet desired state's value (T4). `expected_name` is the tool's `steam_name`: always set for a
recommended entry, `null` for a tag until the first install reports one. `reserve_bytes` is the T7 disk reserve. The `install` runner
follows §Trust rules. `deadline_secs` is 3600.

**Report.** `succeeded` with `summary`
`{ "action", "tool_id", "name", "sha512", "bytes", "already_installed": bool }`;
`deferred` or `failed` with `summary.reason` and `error` text. A `checksum_mismatch` summary also
carries `expected_sha512` and `actual_sha512`, so both digests are visible in Fleet ▸ Jobs.
Reasons (an open string; these are the ones this amendment defines):

| reason | outcome |
|---|---|
| `insufficient_disk` | `deferred` — free space below the T7 requirement before download |
| `in_use` | `deferred` — a `remove` while a live, **non-parked** session on the host mounts that tool |
| `invalid_params` | `failed` — params outside T1–T3, or a `remove` whose `name` is outside the Steam-name grammar; nothing fetched or deleted |
| `download_failed`, `redirect_refused`, `size_mismatch` | `failed` — T2–T3 |
| `checksum_mismatch` | `failed` — T4 |
| `unsafe_archive`, `archive_too_large` | `failed` — T5 |
| `vdf_invalid`, `name_reserved`, `name_mismatch`, `name_conflict` | `failed` — T6 |
| `io_error` | `failed` |

**A reported name that conflicts.** A tag's Steam name is **bound at its first successful
install**: on a `succeeded` install of a tag whose `steam_name` is `null`, the control plane
stores the reported `name`, in the same statement that checks it is still `null`, when it passes
T6's checks and no other catalogue row holds it. From then on every run carries it as
`expected_name`, so another host's agent refuses a differing name (`name_mismatch`); a
`succeeded` report from another host whose `name` differs from the bound one (two installs raced
before the binding) is recorded as that host's failed hold with `name_mismatch`, and the host is
asked to remove it: that `remove` carries **the host's own reported name**, not the bound one, so
it deletes exactly the directory that host holds. If the first reported name fails those checks, the control plane marks the
tool `name_conflict` and writes an audit row for the mark
(`schema.md` `compat_tools.name_conflict`): the tool leaves desired state, so a host that installed
it removes it; the tool reads `failed` with reason `name_conflict` on every host; and nothing
retries it, so there is no reinstall loop. Only an admin clears the mark, by disabling the tool
and enabling it again. The agent sends a fresh `capacity` after every install or removal, so the
per-host state does not wait for the periodic report.

### Trust rules (normative)

GE-Proton is executable code from outside Quasar's images. These rules are what allow it; an
implementation that cannot meet one refuses the install. The control plane applies T1–T4 when it
adds a tag; the agent applies T1–T8 to every install, whatever the control plane checked.

- **T1 — source.** The project is pinned to `GloriousEggroll/proton-ge-custom`; no other
  repository, fork, mirror or compression format is ever fetched. **The wire carries only the
  tag, never a URL:** no admin route takes one, and the job params carry the tag and which of the
  two fixed asset names applies, never a URL, host or path. The agent builds the only URLs it
  fetches from that tag: `https://github.com/GloriousEggroll/proton-ge-custom/releases/download/<tag>/<asset>`,
  `<asset>` being `<tag>-x86_64.tar.gz` (`asset: "x86_64"`) or `<tag>.tar.gz`
  (`asset: "plain"`, releases before GE-Proton 11). The **asset stem** is the asset name without
  `.tar.gz`; the checksum file is `<asset stem>.sha512sum`. The agent re-checks the tag
  against `^GE-Proton[0-9]{1,3}-[0-9]{1,4}$`.
- **T2 — HTTPS every hop; redirects only to GitHub's asset hosts.** Every request and every
  redirect hop is `https` with certificate verification, on port 443, never plain HTTP. No
  credential is sent, and none is forwarded across a redirect. github.com answers each release-asset
  request (the asset and its `.sha512sum`) with a redirect to its own asset host, so redirects are
  followed, but **only** to a URL whose host is exactly one of this allowlist:
  - `github.com`, and then **only** with a path that starts with
    `/GloriousEggroll/proton-ge-custom/releases/download/<tag>/` (the run's own tag). The prefix is
    matched byte for byte on the **cleaned** path: a path holding a `.` or `..` segment, an empty
    segment, a percent-encoded dot or slash (`%2e`, `%2f`, any case), a backslash or a NUL is
    refused before matching, never normalized into a match;
  - `release-assets.githubusercontent.com` (where GitHub sends release assets at this amendment)
    and `objects.githubusercontent.com` (where it sent them before), with any path.

  *Implementation note:* the redirect check reads the raw `Location` header before any URL
  normalization; a URL library that normalizes (the Rust `url` crate resolves `..` and `%2e`)
  must not see it first, or a refused path would be cleaned into a match.
  No other host, no subdomain or suffix match, at most 5 redirects; anything else is
  `redirect_refused` and nothing is kept. **Address check:** the address actually **connected**
  to, checked at connect time on every hop (not a separate lookup that a second resolution could
  change), after unmapping an IPv4-mapped IPv6 address, must not be loopback, private
  (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`), link-local, CGNAT `100.64/10`, NAT64
  `64:ff9b::/96`, multicast, unspecified, or any other IANA special-purpose or reserved range;
  otherwise `redirect_refused`. Connections are **direct**: proxy environment variables
  (`HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY` and the rest) are ignored. The control plane reads
  release metadata only from
  `https://api.github.com/repos/GloriousEggroll/proton-ge-custom/releases/tags/<tag>` and, for the
  available list only (*Amendment 57*, §Available tools),
  `https://api.github.com/repos/GloriousEggroll/proton-ge-custom/releases?per_page=10`, under the
  same address and proxy rules, and follows no redirect there. Changing either list is a contract
  amendment. **The allowlist is containment, not proof:** the SHA-512 (T4) is what proves the
  bytes, whichever allowed host served them.
- **T3 — download caps.** The asset is at most 2 GiB (2 147 483 648 bytes); the checksum file at
  most 4 KiB, and the control plane stops reading it there. The agent reads at most
  `size_bytes` + 1 bytes and fails `size_mismatch` unless it read exactly `size_bytes`.
- **T4 — checksum provenance.** The SHA-512 an agent verifies against always comes from the
  control plane's fleet desired state (`compat_tools.asset_sha512`), so every host verifies the
  same value and installs identical bytes. Its source is one of two:
  - a **recommended-list** entry: the SHA-512 ships in the Quasar release; no checksum file is
    fetched;
  - an **arbitrary tag**: the **control plane** fetches `<asset stem>.sha512sum` **once**, when the
    tag is added (T1–T3 apply), checks that it is exactly one line in GNU `sha512sum` format
    (128 lowercase hex, two spaces or a space and `*`, a file name, an optional trailing newline)
    and that the file name in it equals the asset's, then records that SHA-512. Anything else is
    `422 compat_tool_unverifiable` (`checksum_malformed`) and nothing is stored. Agents never fetch
    a checksum file.

  **Threat model.** A pin is only as good as the release was when the pin was taken: it proves every
  host installs exactly those bytes and that a later change to the release is caught, but it cannot
  prove the release was untampered at that moment. The checksum file sits in the same release as the
  asset, so an attacker able to replace both before an admin adds the tag defeats it. A recommended
  entry narrows that window to Quasar's own release process. Two pins that disagree for one tag are
  never resolved silently (`pin_conflict`, §The catalogue).

  The agent hashes the download as it writes it into its temporary directory and compares with
  `params.sha512` **before** reading the archive; a mismatch (`checksum_mismatch`) deletes it.
  Nothing from an unverified download is ever extracted or kept.
- **T5 — extraction.** The agent extracts the verified gzip tar itself into a temporary directory
  on the same filesystem as the tools directory and **outside** it. It is refused
  (`unsafe_archive`) unless every entry:
  - lies under one top-level directory, with a relative path that has no `..` component, does
    not start with `/`, and holds no NUL;
  - appears **once**: a duplicate archive path is refused, never overwritten;
  - is a **regular file**, a **directory**, or a **symlink** whose target is relative (an absolute
    target is refused) and, after extraction, names an entry that exists inside the tool's
    directory (a **dangling** symlink is refused, even one that stays inside).

  **Hardlinks, character and block devices, FIFOs, sockets and every other type are refused.**
  **Paths resolve physically, never lexically.** Every entry is created relative to a descriptor on
  the temporary tree's root, with `openat2` and `RESOLVE_BENEATH | RESOLVE_NO_SYMLINKS` (or an
  equivalent walk that opens one component at a time with `O_NOFOLLOW` and refuses to leave the
  root), so nothing is ever written through a symlink. A symlink entry is created with `symlinkat`
  on a parent directory descriptor opened that way (`RESOLVE_NO_SYMLINKS`), so creating it never
  follows another link. After the last entry, every symlink is resolved as
  `openat2(topfd, "<the link's own path>", RESOLVE_BENEATH)`: the link is followed from where it
  lives, relative to a descriptor on the tool's top-level directory, so a safe in-tree link like
  `tool/a/b/l -> ../x` is accepted and `tool/a -> ..` is refused. One that would leave the tool's
  directory (`EXDEV`), loops (`ELOOP`) or names nothing (`ENOENT`) is refused. Caps: at most **4 GiB unpacked** and
  **200 000 entries**, counted while extracting; past either the run fails `archive_too_large`.
  Owner and group are the agent's whatever the archive says, extended attributes are dropped, and
  modes are set **without following links** (`fchmodat` with `AT_SYMLINK_NOFOLLOW`, or `fchmod` on
  an open descriptor): setuid, setgid and sticky cleared. The finished tree enters the tools
  directory by **one** `renameat2` with `RENAME_NOREPLACE` (T6), so a half-installed tool is never
  visible and an existing directory is never replaced. Only **after** that rename is it made
  read-only, the same way without following links (directories `0555`; files `0444`, or `0555`
  when executable). The temporary directory is removed on every outcome.
- **T6 — the Steam name.** Every Steam name matches `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`; `.` and
  `..` are refused (the grammar cannot match them, and the agent checks them explicitly, because
  the name becomes a directory name). The top-level directory holds `compatibilitytool.vdf`, at
  most 64 KiB, parsed under a **strict grammar**: UTF-8; tokens are double-quoted strings with no
  escape sequences and no line breaks, `{`, `}`, and `//` comments to the end of a line; nothing
  else (no unquoted tokens, no `#include` or `#base`); and **no key twice in one block**. Its shape
  is exactly `"compatibilitytools" { "compat_tools" { "<name>" { … } } }` with one `<name>`
  block, which holds `install_path` = `.`, `from_oslist` = `windows`, `to_oslist` = `linux`, and
  optionally `display_name`, and no other key. Anything else is `vdf_invalid`. That `<name>` is
  the tool's Steam name:
  - it must pass the grammar (`vdf_invalid`);
  - it must start with `GE-Proton` (`name_reserved`), so it can never collide with a Valve name;
  - as a second check, it is refused (`name_reserved`) when it starts with `proton_`,
    `steamlinuxruntime` or `legacysteamruntime`, compared **case-insensitively**;
  - it must equal `expected_name` when that is set (`name_mismatch`); a tag's name is bound at its
    first successful install (§Install job, "A reported name that conflicts");
  - it must not be an existing directory in the tools directory holding a different SHA-512
    (`name_conflict`); `RENAME_NOREPLACE` catches a race the check missed, with the same reason.

  The agent then renames the tree into the tools directory as `<name>`. An install of a SHA-512
  already installed under that name succeeds at once with `already_installed: true`.
- **T7 — disk, against the unpacked cap.** Before downloading, free space on the tools filesystem
  must be at least `size_bytes` + 4 GiB (the T5 unpacked cap) + the **disk reserve**, or the run
  is `deferred` (`insufficient_disk`) with nothing fetched. Extraction also stops (`io_error`,
  temporary directory removed) if free space falls below the reserve. The reserve is
  `instance_settings.compat_tools_disk_reserve_gib` (default **10 GiB**, 1–1024, `PATCH
  /v1/admin/settings`), sent in the params as `reserve_bytes`. The agent clamps `reserve_bytes` to
  at least 1 GiB, whatever the params say.
- **T8 — never executed by the agent.** The agent never runs, sources or loads any file from a
  download. Tools run only inside a user's session container, from a read-only, `nosuid,nodev`
  mount of each enabled tool (`agent-api.md` §`session_assign` `compat_tools`), with the session's
  own privileges.

**The install record.** The agent records each tool it installed (name, tag, SHA-512, bytes) in its
own state, **outside** the tools directory, never inside a tool's tree, which the archive controls.
That record, not anything under the tools directory, is what `capacity.compat_tools` reports and
what `remove` matches. The record entry is written durably, marked `installing` or `removing`,
BEFORE the rename or removal. On start the agent finishes or rolls back each such entry, and it
drops any recorded tool whose directory is missing before reporting or mounting.

**Removal.** A `remove` run is `deferred` (`in_use`) while any live **non-parked** session on the
host has **that tool** mounted. A parked session does not hold it back: it runs no game, and when
a removal succeeds the control plane supersedes the parked sessions on that host
(`parked_superseded`), so none keeps a registered tool whose directory is gone. Otherwise the
agent moves the tool's directory out of the tools directory with `renameat2` (`RENAME_NOREPLACE`),
restores write permission on the tree without following links (it is read-only, T5), deletes it
without following links, drops it from its install record, and reports `succeeded`. It removes
only a directory its record holds, matched by `name` and SHA-512. The emergency path that does not
wait for running sessions is `POST /v1/admin/compat-tools/{id}/force-remove`.

**Relation to the Steam preparation policy.** `agent-api.md` §Steam preparation source policy
says a policy "never accepts arbitrary executable commands, host paths or credentials". That rule
stands. This amendment adds one narrow, separate path for executable content, and only this one:
GE-Proton release assets admitted under T1–T8, stored in the agent-owned tools directory, mounted
read-only into Steam-family sessions. It is not a source policy, carries no host path, command or
credential from the control plane, never reaches a template or a managed home, and no other kind
of download or upload is admitted by it. Uploading a tarball is out of scope.

### Effective mapping and the Steam binding

For a Steam game with appid *X*, the **effective tool** is its per-game mapping if one exists,
else the fleet default (never forced), else none (Steam's own choice).

**Placement.** Only **per-game mappings** constrain placement. A launch that names a game (a
derived tile with `external_source = "steam"`, or a claim of one) whose **per-game mapping** names a
**GE** tool may be placed only on a host where that tool is **usable** (§Usable): the same predicate
`mount` uses, so a launch is never placed for a tool it will not be given. This is a candidate
filter beside the codec constraint, and it is in the totals probe: when it is the only reason no online host qualifies, the launch is
`503 no_host_available` with `reason: "compat_tool_missing"` and a `message` naming the tool (and,
when the tool is not usable anywhere, why: disabled or marked). When a host with the tool exists but is full, the answer is `503 capacity_exhausted` as usual. A
launch pinned to one host by its home (§RH05) gets `503 no_host_available` with
`compat_tool_missing` until that host has installed the tool; after a `failed` install there, the
error clears only when that failed hold is released (§Install job, "The first difference"). A
Valve tool never constrains placement, and neither does the fleet default (a GE default missing
on a host falls back to Steam's own default there, because the payload leaves it out). A launch of
the Steam parent app itself (or a parked start) names no game and has no tool constraint.

*(Amendment 71, accreleus/quasar#1178.)* **A swap** into a derived Steam game whose per-game
mapping names a GE tool is admitted only if that tool's `steam_name` is in the session's
`compat_tool_names`, the tools it mounted at launch, and *(amendment 87, accreleus/quasar#1427,
2026-11-16, erratum; amendment 90, accreleus/quasar#1555, 2026-11-18, erratum)* that mapping was
committed before the launch read the mappings: `compat_tool_mappings.revision` ≤
`sessions.compat_mapping_revision`. Every mapping write takes a new revision under the mapping lock,
held until it commits, so revisions follow commit order, and the launch records the highest revision
it read, reading it before the mappings. A mapping committed later may be missing from the table
the session carries, even when its tool is mounted, so the swap is refused; any write counts, a
re-save of the same tool included, which errs toward refusing. `updated_at` is not compared: it is
the write transaction's start, which can predate the session when that write waited on the lock. A
session with no recorded revision (`NULL`, every session launched before migration 0118) carries
no mapping, so every swap from it into a game with such a mapping is refused and the game is
launched on its own. A swap sends no compat block and the agent
carries the running session's launch-time table into the target, so the host's install state now
decides nothing: a tool installed after the session started does not apply to it, and a tool the
session mounted keeps working if the host's report later drops it. A session with no recorded
names mounts nothing. Otherwise the swap is `503 no_host_available` with
`reason: "compat_tool_missing"`, before any claim, hold or write, and never waits. It is checked
after the swap's reservation, entitlement and placement checks, so a target that fails those
reports their reason. A tool that is not usable (§Usable) reads as disabled or marked in the message.

**What the session receives.** At every `session_assign` of a Steam-family app (the enabled app
with `library_provider = "steam"` and the tiles derived from it, parked sessions included) to a
host whose connection advertised `compat_tools_v1`, the control plane sends
`session_assign.compat_tools` (`agent-api.md`):
- `mount`: the Steam names of the GE tools **usable on that host** (§Usable). The agent mounts only
  these, one read-only bind
  mount per tool, so a disabled tool is invisible to every new session at once, even before its
  host has removed it. A running session keeps the tools it started with; the emergency pull is
  `force-remove` (§Admin routes).
- `entries`: the fleet default as appid `0`, then every per-game mapping, **filtered by the same
  predicate**: a Valve build that is usable, a GE tool only if it is in `mount`. A game whose GE tool
  is not mounted is left out, so Steam uses its own choice for it: a name Steam does not know would
  run the Windows executable with no tool at all.

All of it is computed in the launch's scheduling transaction under the share locks of §Usable. The
control plane records `mount` on the session (`schema.md` `sessions.compat_tool_names`). Template
preparation runs never receive
`compat_tools`, so no mapping is baked into a template.

**How Steam's image applies it** (normative for the Steam image's launch wrapper, which reads
`QUASAR_COMPAT_TOOLS`, `agent-api.md`): before Steam starts, with no Steam running for that home,
it writes each entry into `config.vdf`
`InstallConfigStore/Software/Valve/Steam/CompatToolMapping` (appid `0` is Steam's "all other
titles" slot). A **forced** entry replaces whatever is there. An unforced entry is written only
when the home has no entry for that appid, or the existing entry is exactly what Quasar last wrote
there; any other entry is the user's own choice and is kept. An entry Quasar last wrote whose
appid is no longer sent is removed, unless the user has since changed it. The wrapper writes no
name it cannot see in the mounted tools directory unless the name is a Valve name.

**The wrapper's record of its writes** lives in the user's home, so it survives image upgrades and
travels with the home: `~/.local/share/quasar/compat-tool-fills`. UTF-8 text, one
`<appid>=<name>` line per entry Quasar wrote and still owns (the `QUASAR_COMPAT_TOOLS` token
grammar, without `!`), each appid at most once. It is rewritten whole after `config.vdf`, through a
temporary file and a rename. A line that does not parse is ignored. A missing or unreadable record
means Quasar owns nothing, so every existing entry counts as the user's own choice: the safe
reading, at the cost of not updating an earlier fill. Prefixes (`steamapps/compatdata`) stay in
the home whichever tool runs.

### Hot Loading

A running or parked Steam uses the mapping it loaded at start (accreleus/quasar#1064). So any
change to the effective mapping (a mapping `PUT` that changes `tool_id` or `forced`, a mapping
`DELETE` that removed a row, a default `PUT` that changed it) **supersedes every parked session**:
in the same transaction as the write, each non-terminal parked session moves to `stopping`, and
after commit it is sent `session_stop` with `reason: "parked_superseded"` (§Warm Steam). The next
heartbeat warms Steam again with the new mapping. Play sessions are not stopped; the change
reaches their next start.

The claim of a parked session (§Warm Steam, "Claim") gains a **sixth check**: when the launch
names a game whose **per-game mapping** names a GE tool, that tool's Steam name is in the parked
session's `compat_tool_names` (it was mounted when that Steam started). A parked
Steam started before its host finished installing the tool fails the check and is superseded like
any other failed check. A claim copies the parked session's `compat_tool_names` onto the adopting
session, and takes its `compat_tools` share locks before locking any session row (§Usable, "Lock
order"). A claim share-locks the `compat_tools` rows for the parked session's `compat_tool_names`,
in id order and before any session lock (per the lock order); if any of them is not usable, the
claim fails like any other check and the parked session is superseded.

### Audit

Every row names its **actor, the tool's tag and SHA-512, and the target hosts**. Each accepted
admin write writes one `admin_activity` row, actor the admin:

| action | target | details |
|---|---|---|
| `compat_tool.add` | the tool | `tag`, `asset`, `sha512`, `source`, `host_ids: []` (nothing is desired yet) |
| `compat_tool.enable`, `compat_tool.disable` | the tool | `tag`, `sha512`, `host_ids`: the hosts in scope that will install or remove it |
| `compat_tool.default.set` | `instance` | `tool_id`, `previous_tool_id`, and `tag`/`sha512` of each GE tool named |
| `compat_tool.mapping.set`, `compat_tool.mapping.clear` | type `compat_tool_mapping`, id `steam:<appid>` | `tool_id`, `forced`, the previous values, and `tag`/`sha512` of each GE tool named |
| `compat_tool.delete` | the tool | `tag`, `sha512`, `host_ids: []` (never enabled, so on no host) |
| `compat_tool.force_remove` | the tool | `tag`, `sha512`, `host_ids` (every host in scope), `mappings_cleared`, `default_cleared`, `sessions_stopped`, and the stopped session ids (at most 100) |

The control plane's own marks are audited with a `null` actor (the system): `compat_tool.name_conflict`
(target the tool; details `tag`, `sha512`, the reported `name`, the reporting `host_id`, `run_id`)
and `compat_tool.pin_conflict` (details `tag`, the row's `sha512`, the shipped `shipped_sha512`).

Each `succeeded` or `failed` report of `compat_tools.converge` writes `compat_tool.install` or
`compat_tool.remove`; a deferral is not audited (it shows in Fleet ▸ Jobs). The target is the
host. The actor is the admin whose Run now queued the run, or else the admin whose latest enable or disable of the tool made the change desired, or `null`
(the system) when there is neither. Details: `tag`, `sha512`, `host_id`, `name`, `state`, `reason`,
`run_id`. A Valve tool has no SHA-512 or hosts; its rows carry `steam_name`. `host_ids` holds at
most 100 ids, with `host_ids_truncated: true` past that, to stay inside the 4096-byte details
bound. Tags and names are stamped into `details`, so a row stays readable after a tool is gone
(§Audit-log names).

## Warm Steam — parked sessions *(Amendment 39, #759)*

> *(Amendment 39, #759, approved in principle by the operator 2026-10-18; text reviewed before
> landing.)* Additive, admin-gated and off by default. One new route (`PUT /v1/me/steam-warm`),
> two read-only fields on every session read shape (`kind`, `launch_progress`), one field on the
> profile preferences (`steam_dialogs`), three instance settings, and new behaviour behind
> `steam_warm_enabled`. With the switch off, and with every agent that did not advertise
> `parked_sessions_v1` (`agent-api.md` §`register`), every route answers exactly as before. The
> wire half is `agent-api.md` (`session_assign.kind` / `adopt_session_id`,
> `session_state.runtime_held` / `launch_progress`, `session_swap_app.in_place`, three
> `session_stop` reasons); the storage half is `schema.md` migration 0105.

A Steam launch spends 20–35 s before the game: Steam starts, checks for updates and waits for the
network. A warm Steam does that in the background while the user browses the library, so a click
on a Steam game shows the loader and then the game.

### The model

- **A parked session** is a session row with `kind = "parked"`: the user's Steam parent app (the
  enabled app with `library_provider = "steam"`) running on one GPU with Steam started `-silent`
  (no game, no Big Picture). It holds a normal reservation and has no viewer. A user has at most
  one (`schema.md` `sessions_one_parked_per_user`).
- **One play is still one session row.** Every user-facing read and count leaves parked rows out
  ("What leaves a parked session out", below). Admins see them, with `kind`.
- **GPU capacity counts a parked reservation**: it holds an encode slot, and the VRAM it uses shows
  in the live free-VRAM veto (§Admission control). The per-user quota does not count it.
- **It runs the same managed home as a Steam launch of its family** (the parent app and the tiles
  derived from it), so the single-writer lock (§Derived tiles, `409 home_in_use`) covers it.
- **Only on a host whose current agent connection advertised `parked_sessions_v1`.** A parked
  session is always `stream_only`; console and direct-display sessions are out of scope.

### `PUT /v1/me/steam-warm` — the library heartbeat

**`RequireAuth`**; the subject is always the bearer. No request body (one that is sent is
ignored), no query parameters, no admin variant. Once authenticated it **always answers `204`
with no body**, whatever it did or failed to do: the client learns nothing from it and shows
nothing. Like every bearer route it may answer `426 client_too_old` first (§Client version gate on
bearer-authenticated endpoints). The web client calls it every 60 s while the library page is
open.

Each call does two things:
1. **If the caller has no parked session and every rule below allows one, it creates one.** That
   is a launch of the Steam parent app exactly as `POST /v1/sessions` with that `app_id`, no
   `profile_id` and `mic: true` (what the web client sends) would launch it for this caller: the
   same default profile, codec resolution under the token's device, gates and placement. It
   differs in five ways: `STEAM_STARTUP_FLAGS` is `-silent`, `kind` is `parked`, no signaling token
   is minted, no `session.launched` audit row is written, and it is placed only on the host that
   holds the caller's home for that app (a hard pin, as for a derived tile, §Derived tiles).
   Placement never evicts anything and never waits on a settling home hold: no room means no
   parked session. *(Only the web client sends the heartbeat today, and it launches with
   `mic: true`. A launch with another `mic` fails claim check 4 and launches cold; photon gets warm
   Steam when it sends the heartbeat itself.)*
2. **It sets the caller's parked session's `parked_until`** to now plus `steam_warm_idle_minutes`,
   while its Steam parent app is still enabled and visible to the caller and the caller's
   `max_concurrent_sessions` is above `0`. Otherwise it stops it (`parked_superseded`).

It creates nothing when any of these holds:
- `steam_warm_enabled` is false;
- the caller can see no Steam parent app (the enabled + entitled predicate of `GET /v1/apps`), or
  more than one *(this amendment's reading: a heartbeat names no app, so with two it cannot
  choose)*;
- the caller has no managed home for that app yet (no `user_homes` row that is not tombstoned), so
  a warm start never does first-launch work;
- the caller already has a live (non-terminal) session of any kind, a parked one included;
- the caller's `steam_warm_suppressed` is set (§Non-Steam apps, below);
- the caller's `max_concurrent_sessions` is `0`;
- a parked session of the caller's was evicted (`parked_evicted`) in the last 5 minutes, so the
  refused launch's retry finds the room the eviction freed (§A real launch always wins);
- the bearer token is not bound to a device, so there is no capability probe to resolve a codec
  from;
- placement finds no room on an `online`, uncordoned host that advertised `parked_sessions_v1`;
- a platform apply run is cordoning the fleet;
- *(Amendment 106, accreleus/quasar#1214; records the behaviour of accreleus/quasar#1163 and
  #1224.)* the home's host did not advertise `adopt_restream_transport_v1` on its current
  connection, and the caller's launch would plan `webtransport` on every GPU of that host (the
  launch's own stream plan, run as a play on each GPU). A parked session is always `webrtc`
  (§Transport), so no such launch could adopt it there. When the launch would plan `webtransport`
  on some of that host's GPUs and `webrtc` on others, the parked session is placed only on the
  lowest-index GPU that plans `webrtc`. On a host that advertised the capability the planned
  transport withholds nothing, except that a launch that would want PyroWave
  (`session_assign.pyrowave.wanted`) on every GPU is withheld the same way, and pinned the same
  way on a mixed host: a parked session is never built for a PyroWave grant, so the agent would
  not adopt it warm for one (`agent-api.md` §`session_assign`, step (d), "PyroWave").

### Claim: a Steam launch adopts the parked session

`POST /v1/sessions` is unchanged on the wire, request and response alike. When the caller holds a
parked session and launches its Steam parent app or one of that app's derived tiles, the launch's
scheduling transaction locks the parked row and checks, after entitlement and before placement:
1. it is the caller's, and its app is the launched app's home app (the parent itself, or the
   tile's `parent_app_id`);
2. it is `running`, and `parked_until` has not passed;
3. its host is `online` and not cordoned, and its current agent connection advertised
   `parked_sessions_v1`;
4. the stream the launch resolves on that GPU matches what the parked session encodes: the same
   `codec`, `fps`, `bitrate_kbps`, `h264_profile` and `mic`, and a `width` and `height` no larger
   than the parked session's *(this amendment's reading: the spec names the codec only, but the
   others cannot change on a live session, and a display update can only shrink below the launch
   size, `agent-api.md` §`session_display_update`)*. A launch whose codec that GPU cannot encode
   fails this check;
   *(Amendment 59, accreleus/quasar#1133.)* When that host's current agent connection also
   advertised `adopt_restream_v1` (`agent-api.md` §`register`), check 4 is instead: the launch's
   `mic` matches, and its `width`, `height` and `fps` are no larger than the parked session's.
   `codec`, `h264_profile` and `bitrate_kbps` may differ; the agent moves the warm runtime to them
   when it adopts (`agent-api.md` §`session_assign`, `adopt_session_id`). A launch whose codec that
   GPU cannot encode still fails this check. Without the capability, check 4 is the text above,
   unchanged;
   *(Amendment 106, accreleus/quasar#1214.)* Check 4 also compares the transport the launch plans
   (§Transport) with the parked session's, which is always `webrtc`, and fails on a difference,
   unless that host's current agent connection also advertised `adopt_restream_transport_v1`
   (`agent-api.md` §`register`): then the transport may differ, and the agent moves the warm
   runtime to it when it adopts (`agent-api.md` §`session_assign`, `adopt_session_id`, step (d)).
   The rest of check 4 is as above. *(The transport compare is the control plane's behaviour since
   accreleus/quasar#1161; this amendment records it, and its place in the order: after the codec
   gate, before the other stream fields.)*
5. the launched app's reservation fits on that GPU once the parked reservation is released.
6. *(Amendment 56, accreleus/quasar#1066)* when the launch names a game whose per-game
   compatibility-tool mapping names a GE tool, the parked session was started with that tool
   (`sessions.compat_tool_names`; §Compatibility tools, "Hot Loading").

**A parked session that is still warming is left to finish.** When check 2 fails only because the
parked session is `pending`, `assigned` or `starting` and its `parked_until` has not passed, it is
not stopped: the launch answers `503 capacity_exhausted` with `Retry-After: 2`, and the client's
retry claims it once it is `running`. If it fails instead, the retry launches without it.

When every check passes, the same transaction:
- inserts the play session `assigned` on the parked session's host and GPU, with the stream the
  launch resolved and its own reservation, which takes the room the parked row releases. It
  copies the parked session's managed-home binding and records the adoption
  (`sessions.adopt_session_id`, `schema.md`); the hold stays on the parked id (below);
- moves the parked row to `stopped` with `state_detail = "claimed"`, releasing its reservation
  (`schema.md` §Session state machine);
- and the `session_assign` that follows carries `kind: "play"` and
  `adopt_session_id: "<parked id>"` (`agent-api.md`).

**The managed-home hold moves when the agent adopts, not at the claim.** The agent adopts at
`session_start`, and reports under the play id only once it has adopted the runtime or that
runtime has ended (`agent-api.md` §`session_assign`, `adopt_session_id`). So the hold moves from
the parked id to the play session in the same write that stores the play session's first
non-terminal report. If the parked runtime's own cleanup proof arrives first while the play
session is live (the agent tore it down to build fresh), the hold passes to the play session
instead of clearing, so the home is never unheld in between. Until one of those, only the parked
runtime's own proof clears the hold. A play session that ends before the agent adopted (its
assign lost, refused or unacknowledged, its start refused or unacknowledged, a stop, a reap,
a control-plane restart) therefore leaves the hold on the parked id, and the agent's proof for
the play id clears nothing. An assign failure sends a best-effort stop to the parked id. The heartbeat's
orphan stop and the cleanup reconcile also stop that runtime once no live session adopts it.
Meanwhile a launch is answered as one held by a released runtime (§Park on exit), the 2 minutes
counting from the play session's end.

The response is today's `201`: the new session, `assigned`, with its signaling token. The client
connects as for any launch, and the agent sends it a fresh offer. When the agent no longer holds
the parked runtime (it restarted, or the container is gone), it builds the session fresh from the
app, so a claim never fails because the parked session was lost. When the agent declines an
adoption and still holds the old runtime, the fresh build waits for its runner to exit.
Verified cleanup is a separate proof for the managed-home hold. Expiry, eviction, drain and
superseding launches stop live parked sessions. A claim that ends before adoption can still
stop the old id as described above. If `session_start` is refused or its dispatch fails, the
control plane records the failure and immediately queues a best-effort stop for the new session.
The same start-failure handling applies to the new parked session on park on exit.

When any other check fails, the parked session is stopped (`session_stop`, `reason: "parked_superseded"`)
and this launch is refused **`503 capacity_exhausted` with `Retry-After: 2`**. While that Steam
shuts down it still holds the home, so the launch cannot run yet; the client's existing capacity
retry launches it as a launch without a parked session once the parked one has stopped. *(Review
decision: not `409 home_in_use`, which the web client does not retry and which would point at a
session the caller cannot see.)* **A `home_in_use` body never names a parked session**: when the
holder is parked, `session_id` is omitted, as for a holder the guard cannot name. A launch whose
home is still held by the caller's parked session gets the same `503 capacity_exhausted` with
`Retry-After: 2` until that session has stopped, and a live one is stopped first
(`parked_superseded`). A swap into that family while the caller's parked session is still
stopping (a launch outside the family superseded it), or while the caller's released runtime
still holds the home (§Park on exit), answers `409 home_in_use` without `session_id`; a launch
never answers `home_in_use` for either.

*(Amendment 59, accreleus/quasar#1133.)* Every `503 capacity_exhausted` a launch gets while the
caller's parked session is stopping (a claim that fails stops it) or the caller's released runtime
holds the home (§Park on exit) carries `reason: "steam_restarting"` (§`POST /v1/sessions`, the
`reason` field of amendment 40). The status, code and `Retry-After` are unchanged and the client
keeps its retry. A client SHOULD say that Steam is restarting for this launch instead of showing a
generic wait for a free slot. The value does not depend on `adopt_restream_v1`.

**Two launches racing for one parked session.** The first to lock the parked row claims it. The
other finds the row already `stopped` (`claimed`) and is answered as any launch whose home a live
session of the caller's holds: `409 home_in_use` naming that play session, or an earlier refusal
(the quota, for instance) as for any launch. It is never `503 capacity_exhausted` with
`steam_restarting`, and it stops nothing.

The control plane logs each superseded claim at `INFO` (`warm steam: claim superseded`) with
`cause`, the first check that failed in the order listed above: `not_running`, `expired` (check
2), `host_unavailable` (check 3), `mic_differs`, `size_larger`, `fps_higher`, `codec_unsupported`
(the GPU cannot encode the launch's codec), *(amendment 106)* `transport_differs` (the launch plans
`webtransport`, on a host without `adopt_restream_transport_v1`), `stream_differs` (any other
check-4 difference, on a host without `adopt_restream_v1`), `no_room` (check 5) and `compat_tool`
(check 6). Check 1 is
never logged: a launch claims only a parked session of its own family, so check 1 cannot fail for
it. A claim lost to a racing launch (above) is not a supersede and is not logged here. `cause` is
logged, never served. A claim that adopts with a stream other than the parked session's logs
`warm steam: claim adopted` with `restream`, the fields that differ (`size`, `fps`, `bitrate`,
`codec`, `h264_profile`, and *(amendment 106)* `transport`).

The play row holds the stream the launch resolved (`codec`, `bitrate_kbps`, `width`, `height`,
`fps`, `h264_profile`, `mic`), as for every claim, so `GET /v1/sessions/{id}` shows the new stream
from the `201`, and `session_metrics` reports what is encoded, which matches once the agent has
adopted. When the agent builds fresh instead (`agent-api.md`, "If any of (a)–(c) fails"), the row
is still right.

A claim whose plan grants PyroWave takes a `pyrowave_slot` on the parked session's GPU in the
claim's scheduling transaction, the one this section describes (amendment 58's "its own
transaction" means this one), under the lock order §Ultra-low latency (PyroWave) states (session
row → host row → GPU row). The parked row's move to `stopped` and the slot therefore commit
together: no other transaction sees the parked row `stopped` before the slot is decided. A parked
session never holds a slot, because it is always `webrtc`. The agent starts PyroWave on the
adopted runtime as on any session (`codec-pyrowave.md`).

The play session counts against the quota as any session does, and the parked one does not, so a
claim is admitted at the quota exactly when the same launch with no parked session would be. Any
admitted launch of a Steam parent app or derived tile, claim or not, clears the caller's
`steam_warm_suppressed`.

### Park on exit

When the control plane stores a `stopped` report carrying `runtime_held: true` (`agent-api.md`
§`session_state`), it ends the play session as for any `stopped` and, in the same transaction,
parks or releases the runtime:
- **It parks it** when `steam_warm_enabled` is on, the user has no other live session, the
  host is `online` and not cordoned, the ended session was still `running` when the report
  arrived (a session that was `stopping`, because the control plane asked it to stop, is never
  parked; the agent sends no `stopping` before this report, `agent-api.md` §`session_state`), and
  its Steam parent app is enabled and visible to the user (the predicate of `GET /v1/apps`). It inserts a parked row for the Steam parent app on the same
  host and GPU, with the ended session's stream columns (what the runtime encodes) and
  `device_id`, and `parked_until` = now plus `steam_warm_idle_minutes`. *(Amendment 59,
  accreleus/quasar#1133.)* On a host whose current connection advertised `adopt_restream_v1`,
  when the ended session adopted a runtime (`adopt_session_id`), the parked row's `width`,
  `height` and `fps` are instead those of the row it adopted, so the parked row keeps the size and
  frame rate the runtime was built with, and a 1440p, 1080p, 1440p series of launches adopts each
  time. Its other stream columns are still the ended session's. A runtime the agent rebuilt
  smaller (it built fresh) is caught by the agent's own compare, which declines it. The ended session's
  reservation and managed-home binding move to it in the same write, so the GPU is never shown
  free in between; its hold stays on the ended play id and moves as for a claim, when the agent
  adopts (§Claim). It then sends
  `session_assign{kind:"parked", adopt_session_id:"<ended play id>"}` and `session_start`; the
  assign's `app` is the Steam parent app with `-silent`, for the case where the agent builds
  fresh. If the parked row ends before the agent adopted, the ended play row still holds the
  home and its runtime is released as below.
- *(Amendment 106, accreleus/quasar#1214; records accreleus/quasar#1212.)* **It never parks the
  runtime of a session whose `transport` is `webtransport` on a host whose current connection did
  not advertise `adopt_restream_transport_v1`**: it releases it (below), because no launch could
  adopt that park there. On a host that advertised it, such a runtime parks as any other: the
  parked row is `webrtc`, as every parked row is, and the agent releases the runtime's
  WebTransport sender when it adopts it as parked (`agent-api.md` §`session_assign`, step (d)).
- **Otherwise it releases it**, with `session_stop{reason:"user_requested"}` for the ended id. A
  `runtime_held` report is not RH05 terminal proof (`agent-api.md` §`session_state`): on a
  connection that advertised `terminal_home_cleanup_v1`, the ended row keeps its managed-home
  claim and holds until the agent's qualified terminal `stopped` for that id, which follows the
  release. The control plane records `stop_reason = "runtime_released"` on the ended row
  (`schema.md`, not served).
  - Until that proof arrives, a launch whose managed home is held only by the released runtime is
    answered as one held by a stopping parked session: `503 capacity_exhausted` with
    `Retry-After: 2`, never `home_conflict`. That holds while the host stays connected and for 2
    minutes after the release (for a runtime a claim or park did not adopt, after that session
    ended); after that the hold reads as one awaiting repair (`409 home_conflict`).
  - If the proof never arrives (the agent died holding the runtime), the hold is recovered as any
    unproven cleanup is: by the agent's proof after it reconnects, or by audited repair
    (`POST /v1/admin/storage/home-claims/release`).

*(This amendment's reading of the spec's "the user's heartbeat is fresh": no heartbeat is sent
while the user plays and no column records the last one, so the park instead takes a fresh
deadline. The library page the user returns to extends it; with no heartbeat the parked session
expires at that deadline.)*

The play session has ended at once, so the browser can go back to the library at once: Steam's
shutdown is no longer on the path.

### Expiry

A managed, instance-scoped job, **`session.parked_expire`**, runs every 60 s (§Background jobs;
its interval is admin-editable like any job's, minimum 60 s). Each run stops, with
`session_stop{reason:"parked_expired"}`, every parked session whose `parked_until` has passed,
every parked session whose Steam parent app is disabled, and every parked session while
`steam_warm_enabled` is off.

### A real launch always wins

When placement for any `POST /v1/sessions` launch finds no room, and releasing one parked
session's reservation on a GPU the launch could use would make room, the control plane stops the
oldest such parked session (`reason: "parked_evicted"`). It still refuses this attempt exactly as
it would without that step, with today's `Retry-After`. For a GPU whose totals fit that is `503 capacity_exhausted`, not
`no_host_available` (§Admission control). The client's existing capacity retry gets the room once
that session is `stopped`. At most one parked session is stopped per refused attempt. Steam gets
its normal stop window, so a cloud sync in progress finishes. A heartbeat's placement never evicts.
When the parked session is the caller's own, the reason is `parked_superseded` instead, with what
follows from it (§Non-Steam apps): only a launch outside its Steam family reaches this point,
because a launch inside it claims it or stops it first.

### Non-Steam apps

- A launch admitted, or a swap accepted, into an app outside the parked session's Steam family
  stops the caller's parked session with `reason: "parked_superseded"`.
- What happens next follows `steam_warm_rewarm`:
  - `library_open` (default): nothing more. A later heartbeat warms Steam again once the user has
    no live session.
  - `next_steam_launch`: the user's `steam_warm_suppressed` is set, and heartbeats create nothing
    until the user's next admitted launch of a Steam parent app or derived tile clears it.
- Console auto-start (§Console mode) never claims: a console session is direct-display and a
  parked one `stream_only`. When the caller's parked session holds the console app's home it is
  stopped (`parked_superseded`), and the auto-start runs again once it has stopped; when the
  caller's released runtime holds it (§Park on exit), the auto-start runs again once its cleanup
  proof arrives. A console launch outside the family supersedes the parked session as any
  admitted launch does.

### Quick switch: the in-place swap

`POST /v1/sessions/{id}/swap` is unchanged on the wire. When the session's current app and the
target are two derived tiles of one Steam parent, and the host's current connection advertised
`parked_sessions_v1`, the control plane sends `session_swap_app` with `in_place: true`
(`agent-api.md`). The control plane cannot see whether the launch helper is attached; the agent
can, and does today's container swap when it is not. Every other swap is sent as today.
- A client sees `swapping` as today, then `swap complete` (the control plane commits `app_id`),
  then `app booting` → `app presented` as for a launch. The loader stays until `app presented`.
- If B cannot be started, the session ends `stopped` with `state_detail = "game exited"`. There is
  no rollback, because A is gone.

### `steam_dialogs` — the account setting

`GET` / `PATCH /v1/me/profile-preferences` gain **`steam_dialogs`**: `"show"` (the default) or
`"dismiss_safe"`.
```json
{ "default_profile_id": "high", "steam_dialogs": "dismiss_safe",
  "global_default_profile_id": null, "user_overrides_allowed": true }
```
- `GET` always returns it, and so does the `PATCH` response. On `PATCH`, an absent
  `steam_dialogs` leaves it unchanged, and any other value, `null` included, is
  `400 validation_failed`. A `PATCH` that names `steam_dialogs` but not `default_profile_id`
  leaves the profile unchanged; a `PATCH` without `steam_dialogs` keeps the existing rule: an
  absent or `null` `default_profile_id` clears it. Both fields are written in one statement.
- It is not gated by `user_overrides_allowed`, which governs profiles only.
- At a launch of the Steam parent app or a derived tile, the parked kind included, the control
  plane sets `QUASAR_STEAM_DIALOGS=dismiss_safe` in the app's env when the setting is
  `dismiss_safe`, and removes the key otherwise. The value comes from this fixed set, never from
  free text or the app's own runtime spec. A parked session keeps the value it started with;
  changing the setting while Steam is parked takes effect at the next warm start.
- With `dismiss_safe` the launch helper may answer only a fixed list of Steam's waits, in v1 the
  controller notice. It always shows sign-in, Steam Guard, a cloud conflict, the EULA, an install,
  and every wait it does not recognise.

### Admin settings

`GET` / `PATCH /v1/admin/settings` gain three fields, optional pointers on `PATCH` like every other
settings field (absent means unchanged), stored on the `instance_settings` singleton (`schema.md`):

| field | type | default |
|---|---|---|
| `steam_warm_enabled` | boolean | `false` |
| `steam_warm_rewarm` | `"library_open"` or `"next_steam_launch"` | `"library_open"` |
| `steam_warm_idle_minutes` | integer, 1–60 | `10` |

Any other value is `400 validation_failed`. All three are read per request, so a change needs no
restart. Turning `steam_warm_enabled` off creates no more parked sessions, and the expiry job stops
the existing ones at its next run. While it is off the control plane also omits
`session_assign.kind` (`agent-api.md`), so no session assigned while it is off holds its
runtime. A new `steam_warm_idle_minutes` applies from each parked session's next heartbeat. Values
below 2 can expire a parked session between two heartbeats while the library page is open.

### Shader progress: `launch_progress`

Every session read shape gains **`launch_progress`**, always serialized: `{"step":"shaders",
"percent":42}` while the agent reports Steam processing the game's Vulkan shaders, `null`
otherwise. `GET /v1/sessions/{id}`, which the loader polls every second, returns it.
- It is stored (`sessions.launch_progress`) from `session_state.launch_progress` (`agent-api.md`)
  only when that report comes on the current connection of the session's assigned host, for a
  `running` session whose `state_detail` is `app booting`.
- It is validated as exactly `{"step":"shaders","percent":<integer 0–100>}`. Anything else drops
  the field only, never the report, and is logged with a fixed token, never the raw value.
- It is cleared when the session's `state_detail` leaves `app booting`: on `app presented`, on a
  swap, and when the session ends.
- It is a hint from inside the app container: for display only, never a session-state authority.
  When the session SSE route is served, a change to it sends an event.

### `kind` on the session read

Every session read shape gains **`kind`**, `"play"` or `"parked"`, always serialized. A user-facing
read only ever returns `"play"`, because those reads never return a parked row.
`GET /v1/admin/sessions` returns parked rows with `kind: "parked"`, filtered by `?state=` like any
other.

### What leaves a parked session out

- **`GET /v1/sessions`**, the user's own list (and so the account's sessions page).
- **Every route under `/v1/sessions/{id}` for a caller who is not an admin**: `404 not_found`, as if
  the session did not exist. For an admin, `GET` reads it and `DELETE` stops it, and every other
  route under `/v1/sessions/{id}` answers `404 not_found`.
- **`GET /v1/me/play-history`** and **`GET /v1/me/highlights`**: no parked row counts.
- **The per-user quota** (§Admission control).
- **`active_session_id`** on `GET /v1/me/devices` never names a parked session. Revoking the device
  still stops a parked session launched from it.
- **`AdminApp.sessions_30d`**, which counts plays of the app *(this amendment's reading)*.
- **`stop_reason`**: the three parked reasons are recorded in `sessions.stop_reason` and not served,
  so the closed set is unchanged and a parked row reads `stop_reason: null` unless an entitlement
  revoke stopped it.

Admin reads that include parked sessions: `GET /v1/admin/sessions`, host capacity, and
`AdminUser.active_session_count`, because a parked session is open on its host.

### Drains and platform applies

- **A host drain** (`POST /v1/hosts/{id}/drain`, graceful or forced), **a host apply attempt** when
  it cordons its host, and **a fleet run** when it cordons the fleet stop every parked session on
  the hosts they cordon, with `session_stop{reason:"host_draining"}`. A parked session is not a
  player's session to wait for, so it never holds back a drain or an apply *(this amendment's
  reading for a graceful drain, which otherwise stops nothing: a heartbeat would extend a parked
  session there for as long as the library stays open)*.
- **A parked session holds its host like any live session.** Golden-home warm-up, which runs only
  with no live session on the host, waits for it, and the user's managed home stays on that host
  until it ends.

### Costs

- A parked session holds a full reservation, encode slot included, while its user browses the
  library. That is why the switch is off by default. Releasing the encode slot while parked is a
  later change, to be measured first.
- The encoder keeps encoding a desktop nobody watches. Pausing it is a later change.

---

## Region and Input settings *(Amendment 49, #845)*

> *(Amendment 49, #845, approved in principle by the operator 2026-10-26; text signed off before
> landing.)* Additive. One new route (`GET` / `PATCH /v1/me/region-input`), nine install defaults
> on `/v1/admin/settings`, two optional strings in the device record, and nine keys in the app's
> env at launch. No existing field, route or status changes. The wire half is `agent-api.md`
> (§`session_assign`, Amendment 49); the storage half is `schema.md` migration 0108.

Each user picks their own timezone, language, region format, keyboard layout, and mouse, scroll
and gamepad behaviour. The settings are stored on the account, so they follow the user to any
device, and apply from the user's next launch. Admins set install-wide defaults. A user who has not
picked a value gets the default; no value can be locked.

### `GET` / `PATCH /v1/me/region-input`

**`RequireAuth`**; the subject is always the bearer. No admin variant: one user's settings are
unreadable by anyone else.
```json
{
  "region": { "timezone": null, "language": "de-DE", "region_format": null },
  "input": {
    "keyboard": { "layout": "de", "variant": "nodeadkeys" },
    "match_cursor": null, "mouse_sensitivity": 1.5,
    "raw_mouse": null, "flip_scroll": true, "nintendo_layout": null
  },
  "defaults": {
    "region": { "timezone": "UTC", "language": "en-US", "region_format": null },
    "input": {
      "keyboard": { "layout": "us", "variant": "" },
      "match_cursor": "auto", "mouse_sensitivity": 1,
      "raw_mouse": false, "flip_scroll": false, "nintendo_layout": false
    }
  }
}
```
- `region` and `input` are the caller's own values. `null` means not set, and the field resolves
  as below. A user who has saved nothing reads every field `null`.
- `defaults` holds the install defaults (§Admin settings, below), read-only, so a client can show
  what a `null` resolves to. Every field in it has a value except `region_format`, where `null`
  means the same as the language.
- `PATCH` is a partial merge one level deep, as for `ui-preferences`: an absent field is
  unchanged, `null` clears it, and `keyboard` is replaced whole. `defaults` and
  `parked_session_stopped` are ignored on a `PATCH`. Any other key, and any value outside the
  table below, is `400 validation_failed`, and nothing is written. The response is the `GET` body
  plus `parked_session_stopped` (§Saving ends an idle Steam).

| field | accepted values | built-in default |
|---|---|---|
| `region.timezone` | an IANA time zone name the control plane's own tz database knows, its backward-compatible links included (`Asia/Calcutta` as well as `Asia/Kolkata`), other than `Local` | `UTC` |
| `region.language` | a language and region, `ll-RR` (`^[a-z]{2,3}-[A-Z]{2}$`), e.g. `de-DE` | `en-US` |
| `region.region_format` | as `region.language` | the language |
| `input.keyboard` | `{"layout", "variant"}`: one xkeyboard-config layout name (`^[A-Za-z0-9_-]{1,32}$`) and one of its variant names (`^[A-Za-z0-9_-]{0,64}$`, `""` for the basic variant) | `{"layout": "us", "variant": ""}` |
| `input.match_cursor` | `"auto"`, `"on"` or `"off"` | `"auto"` |
| `input.mouse_sensitivity` | a number from 0.25 to 4, inclusive | `1` |
| `input.raw_mouse` | boolean | `false` |
| `input.flip_scroll` | boolean | `false` |
| `input.nintendo_layout` | boolean | `false` |

The control plane checks the form of a language, region format, layout and variant, not whether
an image carries that locale or xkeyboard-config has that layout. A locale an image lacks falls
back as its C library does; a layout the compositor cannot build falls back to `us`
(`agent-api.md`). Clients offer the names from their own lists.

### What the app container gets

For every `session_assign` and `session_swap_app` it sends, the control plane resolves four
values, each from the first of these that has one:
- **timezone**: the user's `region.timezone`, the device record's `timezone` (below), then
  `default_timezone`;
- **language**: the user's `region.language`, the device record's `language`, then
  `default_language`;
- **region format**: the user's `region.region_format`, `default_region_format`, then the
  resolved language;
- **keyboard**: the user's `input.keyboard`, then `default_keyboard`.

It sets these keys in that `app`'s env, over any value the app or its runtime preset carries:

| key | value |
|---|---|
| `TZ` | the timezone, e.g. `Europe/London` |
| `LANG` | the language as `ll_RR.UTF-8`, e.g. `de_DE.UTF-8` |
| `LC_TIME`, `LC_NUMERIC`, `LC_MONETARY`, `LC_MEASUREMENT`, `LC_PAPER` | the region format, in the same form |
| `XKB_DEFAULT_LAYOUT` | the keyboard layout |
| `XKB_DEFAULT_VARIANT` | the keyboard variant, `""` for the basic one |

- The values come only from the validated settings and device record, never from free text.
- The control plane sets neither `LC_ALL` nor `LANGUAGE`. Either one, set by an image or an app's
  env, overrides these values in the container, so Quasar's images set neither.
- The agent also builds the session's keymap from the two `XKB_DEFAULT_*` keys (`agent-api.md`
  §`session_assign`, Amendment 49).
- A session keeps the values it started with. A swap's new container gets the values resolved at
  the swap; the session's keymap does not change.

**The device record.** `POST /v1/me/devices` `capabilities` may carry two more strings:
`timezone`, the browser's IANA zone (`Intl.DateTimeFormat().resolvedOptions().timeZone`), and
`language`, the browser's preferred language as `ll-RR`. The control plane reads them from the
record that rung resolution reads (`schema.md` `sessions.device_id`, Amendment 31), and reads a
value that fails the rules above as absent. A client posts its record again as soon as either value
changes. A client that sends neither gets the install defaults for a user who has not picked a
value.

### What the client applies

`match_cursor`, `mouse_sensitivity`, `raw_mouse`, `flip_scroll` and `nintendo_layout` never reach
the agent. The client resolves each as the user's value, then the install default, and applies it
in the next session view it opens; the input wire (`input.md`) is unchanged.

| field | what the client does |
|---|---|
| `match_cursor` | `on` scales relative mouse movement by the compositor's size over the size the stream is shown at, keeping the fractional remainder. The compositor's size is the render size last acknowledged by `PATCH /v1/sessions/{id}/display`, else the launch `stream.width`/`stream.height`. It differs from the stream's size only while the render or external size has moved. `auto` is `on` for an app whose `kind` is `desktop`, `off` for every other kind. *(Amendment 52, #898, signed off by the operator 2026-10-31.)* |
| `mouse_sensitivity` | multiplies relative mouse movement, after `match_cursor` |
| `raw_mouse` | `true` asks for pointer lock with `unadjustedMovement`; a browser that cannot locks as today and the client says so |
| `flip_scroll` | `true` reverses the wheel direction before sending |
| `nintendo_layout` | `true` swaps gamepad buttons A with B and X with Y before sending |

### Saving ends an idle Steam

When a `PATCH` changes the stored `region.timezone`, `region.language`, `region.region_format` or
`input.keyboard` and the caller has a parked session (§Warm Steam), the control plane stops it with
`session_stop{reason:"parked_superseded"}`, so the next heartbeat warms Steam again with the new
values. The response then carries `"parked_session_stopped": true`, and otherwise `false`. It never
stops a session in use and never sets `steam_warm_suppressed`. A change to a client field stops
nothing.

A claim (§Warm Steam, "Claim") does not compare these values. When the parked or held runtime was
started with other ones (an install default changed, or the browser reported another zone), the
agent does not adopt it and builds the session fresh (`agent-api.md`), so no launch runs with stale
values.

### Admin settings

`GET` / `PATCH /v1/admin/settings` gain the install defaults, optional on `PATCH` like every other
settings field (absent means unchanged), stored on the `instance_settings` singleton
(`schema.md`):

| field | accepted values | default |
|---|---|---|
| `default_timezone` | as `region.timezone` | `"UTC"` |
| `default_language` | as `region.language` | `"en-US"` |
| `default_region_format` | as `region.region_format`, or `null` for the same as the language | `null` |
| `default_keyboard` | as `input.keyboard` | `{"layout": "us", "variant": ""}` |
| `default_match_cursor` | as `input.match_cursor` | `"auto"` |
| `default_mouse_sensitivity` | as `input.mouse_sensitivity` | `1` |
| `default_raw_mouse` | boolean | `false` |
| `default_flip_scroll` | boolean | `false` |
| `default_nintendo_layout` | boolean | `false` |

`null` is accepted only for `default_region_format`; any other value outside the table is
`400 validation_failed`. A change applies from each user's next launch and stops no session.

---

## Hosts (admin lifecycle, P3-01)
> *Additive, admin-gated amendment. New endpoints; no change to any existing shape. The host
> status values and transitions are defined in `schema.md` §"Host status state machine".*

Host **read** oversight (`GET /v1/hosts`, `GET /v1/hosts/{id}`, and the P2-09 capacity reads) is
the admin oversight surface. P3-01 adds the two **lifecycle** operations an operator uses to take a
host out of service for maintenance and bring it back. Both are **admin-only** (a valid non-admin
bearer is `403`, before any host lookup, per §Authorization) and both return the updated host body.

*(Amendment 77, accreleus/quasar#1293, 2026-11-16, erratum.)* `GET /v1/hosts/{id}` answers
`{ "host": { ... } }`, the same envelope as the drain and uncordon bodies below, never a bare
host. `PATCH /v1/users/{id}` likewise answers `{ "user": { ... } }` (an `AdminUser`). This is what
the control plane has always sent; `openapi.yaml` declared the bare shapes and now declares the
envelopes.

> **Amendment — host-observability, additive.** The host body (`GET /v1/hosts`,
> `GET /v1/hosts/{id}`, and the host list) gains `storage` — the agent-reported storage
> volumes from its latest `capacity` report (`agent-api.md` `host.storage`): an array of
> `{ label, path, total_mb, available_mb }`, serialized always (`null` until an
> amendment-aware agent reports). Canonical schema: `openapi.yaml` `Host` / `StorageVolume`.

> **Amendment — host-observability-2, additive.** The host body additionally gains
> `cpu_model` (agent-reported CPU marketing name, `null` until reported). The GPU capacity
> read (`GET /v1/hosts/{id}/gpus`) gains `render_node` per GPU — the stable by-path device
> path from the capacity report (`agent-api.md` `gpus[].render_node`, `null` until reported);
> the admin UI uses these to offer a render-node picker (`software` + one entry per reported
> GPU) instead of a free-text field. Also adds `POST /v1/admin/hosts/{id}/restart` (below).

> **Amendment — first-run-experience §S1 (host readiness), additive.** The host body
> (`GET /v1/hosts`, `GET /v1/hosts/{id}`, and the host list) gains two fields, **both always
> serialized**: `readiness` (array of `{ id, status, summary, remediation }`, or `null` — `null`
> means no amendment-aware agent has reported yet, distinct from `[]` meaning "reported, nothing
> to say") and `readiness_reported_at` (RFC3339 timestamp, or `null` — when the stored
> `readiness` value last changed, so the admin UI can show a report as stale rather than silently
> presenting old evidence as current). Sourced from the agent's `capacity.readiness`
> (`agent-api.md`), stored opaquely (`schema.md` `hosts.readiness` / `readiness_reported_at`).
> ~~**ADVISORY WORDING ONLY** — it never gates registration, admission, or scheduling, and no
> endpoint anywhere refuses a request because a check failed.~~ **Superseded by amendment 11
> (#260, "Evidence-gated readiness" below):** registration is still never gated, and a check
> without `blocks` is still guidance only, but a check that rests on evidence and fails now
> excludes the launches it names from admission. `readiness_reported_at` is stamped on **every
> real report**, not only on a change (the shipped behaviour since migration 0062; the earlier
> "last changed" wording was wrong), which is what makes it usable as the gate's freshness
> signal. Canonical schema: `openapi.yaml` `Host` / `ReadinessCheck`.

> **Amendment — platform-release identity, additive (amendment 1, #104/#106).** The host body
> (`GET /v1/hosts`, `GET /v1/hosts/{id}`, and the host list) gains four fields, **all always
> serialized**: `source_commit` (the git commit the running agent binary was built from, 7–40
> lowercase hex as reported), `built_at` (RFC3339), `install_mode` (`"registry"` | `"source"`) and
> `updater_present` (bool). Each is `null` until an amendment-aware agent reports it. Sourced from
> the agent's `register` message (`agent-api.md` §`register`, four OPTIONAL fields), stored on
> `hosts` (`schema.md`, migration 0074).
> **Identity is per-connection truth: the four are replaced WHOLESALE on every `register`, and an
> absent field is stored NULL** — deliberately unlike `images`/`storage`/`readiness`, which are
> keep-if-absent. Those describe hardware an older agent merely fails to re-report; these describe
> the binary that is connected right now, so an agent downgraded to a pre-amendment build must read
> as identity-unknown again rather than keep a commit nothing is running.
> A host with **any** of the four null is "identity unknown" and is **never eligible for an apply**
> (§Platform releases). Canonical schema: `openapi.yaml` `Host`.

> **Amendment 14 (#353), additive.** `install_mode` gains `"owned"`, and the host body gains three
> fields, `recovery_actor_version`, `recovery_actor_source_commit` and `seed_version`: always
> serialized by a server implementing the amendment, null until an owned host reports them,
> replaced wholesale on every `register` like the four above, and not part of "identity unknown".
> See §"RH06 — Quasar-owned installation", "Owned hosts on the host body and the release view".

> **Amendment 17 (RH07 #393; specification #390), additive.** The host body gains three fields
> naming the host's **container engine** and **engine mode** (`CONTEXT.md` "Engines and
> privilege"), sourced from the agent's `register` (`agent-api.md` §`register`, "Engine facts") and
> stored on `hosts` (`schema.md`):
> - **`engine`** — `"docker"`, `"podman"`, or another lowercase token a newer agent reports; a
>   client shows an unrecognised value verbatim.
> - **`engine_version`** — the engine's own product version, opaque, never parsed or ordered.
> - **`engine_mode`** — `"rootful"` or `"rootless"`; there is no third value.
>
> A server implementing the amendment **always serializes** all three on `GET /v1/hosts`,
> `GET /v1/hosts/{id}` and the host list, **null** until an amendment-aware agent reports them. They
> are optional in `openapi.yaml` so a client written against it still accepts an older server, and a
> client reads an absent field as null ("engine unknown"). They follow amendment 1's
> **wholesale-replace** rule (absent ⇒ null on every `register`). They are **informational**: not
> part of `identity_known`, and no admission, scheduling, readiness-gate, platform-release or
> authorization decision reads them. A capability an engine mode lacks is reported by the host's
> readiness checks (`readiness`), never inferred by a client from these fields.

> **Amendment 54 (accreleus/quasar#1026), additive.** A host's WebTransport endpoint, as its agent
> reports it, and the admin override that puts an edge proxy in front of it, have their own
> sub-resource, `GET`/`PATCH /v1/admin/hosts/{id}/webtransport` (§Transport — WebRTC and
> WebTransport, "WebTransport endpoint"). The host body does not change.

### `POST /v1/hosts/{id}/drain` — cordon a host
RH05 owner-scoped semantics supersede the single-status rules below; see
"Active admission reasons on the existing Host response".
Marks an `online` host `draining`: the scheduler places **no new sessions** on it, while its
existing sessions are allowed to finish (graceful) or are stopped now (force). The host stays
`draining` (reachable, still heartbeating) until an admin uncordons it — it does **not**
auto-transition to `offline`.
```json
// request — force is optional (default false = graceful)
{ "force": false }
// 200 — host is now draining
{ "host": { "id": "<uuid>", "node_name": "gpu-host-01", "status": "draining", "...": "..." } }
```
- **Graceful (`force:false`, default):** the host goes `draining`; running sessions are left to end
  on their own. The drain stops nothing. *(Amendment 39, #759: except parked sessions, which
  either drain stops, §Warm Steam, "Drains and platform applies".)*
- **Force (`force:true`):** the host goes `draining` and the control plane sends `session_stop` with
  `reason:"host_draining"` (`agent-api.md`) to every non-terminal session on the host; each tears
  down `stopping → stopped` and releases its reservation.
- **Idempotent.** Draining an already-`draining` host is a `200` no-op (a `force:true` re-drain
  stops any sessions that have since appeared).
- **Errors:** `404 not_found` (no such host); `409 conflict` (host is `offline` — nothing to drain).

### `POST /v1/hosts/{id}/uncordon` — return a host to service
RH05 owner-scoped semantics supersede the single-status rules below; see
"Active admission reasons on the existing Host response".
Returns a `draining` host to `online` so the scheduler may place on it again.
```json
// 200 — host is back online
{ "host": { "id": "<uuid>", "node_name": "gpu-host-01", "status": "online", "...": "..." } }
```
- Requires the host's **agent to be connected** to return to `online` (only a live, heartbeating
  host can accept work). *(Amendment #11, 2026-09-04:)* if it is not connected — a `draining`
  row left behind by a control-plane restart — the cordon is still lifted but the `200` body
  reports the host as `offline`; it comes back `online` on its own when its agent reconnects.
  Idempotent on an already-`online` host (`200` no-op).
- **Errors:** `404 not_found`; `409 conflict` (host is `offline` — its agent is not connected, so
  there is nothing to return to service; the host comes back `online` on its own when its agent
  reconnects).

### `DELETE /v1/hosts/{id}` — forget a host *(admin-delete)*
Removes a host record entirely — the operator's way to clear a **dead/decommissioned** host from
the fleet. Intended for an `offline` host (its agent is gone for good); a host that is merely
draining or temporarily offline does not need forgetting, since it returns to service on its own
when its agent reconnects. A forgotten host that later re-enrolls comes back as a **fresh** record.
```json
// 204 No Content — host record, its GPUs, and its terminal session history are removed
```
- **Refuse-if-in-use.** The host must be **offline** (its agent is **not** connected) **and** hold
  **no non-terminal session**. The online check is against the live agent connection, not only the
  stored `status`, so a host that reconnected since the page loaded is not silently deleted.
- **Cascade.** On success the host row is deleted; its `gpus` rows and its **terminal session
  history** (with the sessions' metrics/tokens) cascade away, and its managed homes are tombstoned
  for GC (the backing store died with the host). FK policy in `schema.md` (migration `0014`).
- **Errors:** `404 not_found` (no such host); `409 conflict` (host is online, or still holds a
  non-terminal session). The body distinguishes the two.
  *(Amendment 69, accreleus/quasar#1288, approved by the lead as additive 2026-11-14.)*
  `409 host_not_removable`: the host's agent is the one on the control plane's own machine, the
  same refusal `POST /v1/admin/platform/hosts/{id}/remove` makes; the host row is kept.
  *(Amendment 89, accreleus/quasar#1395, 2026-11-17, erratum.)* When an owned control plane (one
  with a recovery actor) can name neither a machine role nor its own enrollment node, it cannot tell
  which host is its own and refuses every host; when it knows its own node, it refuses only that
  host, as before. The guard fails closed, because removing the control plane's own host by mistake
  is worse than refusing another. The refusal is server-side whatever the client shows.

---

## Telemetry & devices (P4-01)
> *Additive, observability amendment. New endpoints; no change to any existing shape, status
> code, or endpoint. Reads are admin-gated, writes are owner-gated (the bearer identity, never
> a body field) — telemetry and device data are **observability, never the access control**,
> enforced server-side like every endpoint here. Stored per `schema.md` `session_metrics` /
> `user_devices`. No consumer/optimizer reads `user_devices` in this phase.*

### `POST /v1/sessions/{id}/stats` — client posts its session telemetry
The browser reports its own `getStats()`-derived telemetry for **its** live session. Owner-or-
admin (same ownership rule as `DELETE /v1/sessions/{id}`; a non-owner is `403`, an unknown id
`404`). Returns **`202`** (accepted, no body). Untrusted client input: the body is bounded to
**≤ 64 samples per request and ≤ 32 KB**, and **rate-limited** (`429 rate_limited`); only the
keys in the `schema.md` field dictionary are persisted (unknown keys are ignored, not stored).
```json
// request — a small batch of recent samples (client clock, ms)
{ "client": "native",   // optional (P9-01): "browser" (default) | "native"; sets session_metrics.source
  "samples": [
    { "ts_unix_ms": 1735689600000,
      "metrics": { "fps": 59.6, "bitrate_kbps": 14710, "rtt_ms": 12, "jitter_buffer_ms": 28,
                   "decode_ms": 1.4, "packets_lost": 0, "frames_dropped": 0,
                   // presentation pacing (#108, always-on; schema.md dictionary):
                   "present_fps": 59.8, "present_interval_sd_ms": 2.9,
                   "present_interval_p95_ms": 18.0, "playout_target_ms": 100,
                   // present cadence — the distribution, not just its mean
                   // (additive, approved 2026-08-23; read present_fps_median):
                   "present_fps_median": 60.0, "present_interval_median_ms": 16.67,
                   "present_interval_max_ms": 33.4, "present_beat_fraction": 0.02,
                   "present_long_frames": 0, "present_n": 59,
                   // RVFC captureTime capability (not abs-capture-time wire proof):
                   "rvfc_capture_time_available": 1, "abs_capture_time_negotiated": 0,
                   // RVFC capture-to-display estimate. Both keys carry the SAME
                   // value this release: glass_to_glass_ms is deprecated (it
                   // overclaims — this is capture-time-to-present, not glass to
                   // glass) and rvfc_capture_to_display_ms is its replacement:
                   "glass_to_glass_ms": 71, "rvfc_capture_to_display_ms": 71,
                   "network_pacing_ms": 7.5,
                   "decode_display_ms": 30.9,
                   // measured client-side and posted, but DROPPED at ingest (they
                   // are not in the browser allow-list) — see the manifest:
                   "input_msg_per_sec": 118, "input_backpressure": 0 },
      // optional sibling STRING fields (the metrics dictionary is numeric):
      "codec_mime_type": "video/H264" }   // UI-P6; see §Codec decision
  ] }
// 202 — accepted (no body); samples are written with source = the `client` value (default 'browser')
```
- Each sample becomes a `session_metrics` row with `source =` the request's `client`
  (default `'browser'`; `'native'` for the native client — P9-01; an unknown `client` value
  is rejected, not silently coerced). `rvfc_capture_time_available` records whether this browser
  yielded a valid RVFC `captureTime` sample; it returns to `0` and staged keys stop when valid
  captureTime becomes stale, even if RVFC callbacks continue with null/invalid metadata.
  `abs_capture_time_negotiated` remains `0` until SDP/RTP-extension wire
  proof exists. The legacy staged keys (`glass_to_glass_ms`, `network_pacing_ms`,
  `decode_display_ms`) are emitted only after valid, fresh RVFC capture-to-display samples. They
  are not a strict abs-capture-time measurement. *(Supersedes the removed
  deep-trace toggle / pixel-overlay instrument.)*
- **The field dictionary of record is `docs/session-trace/metrics.json` in the quasar repo — the
  *metric manifest*.** For every key on either telemetry wire it states the unit, the clock the
  value sits on, the window it summarises, the estimator that produced it, and the key carrying
  its sample count. The taxonomy, the browser ingest allow-list, the diagnostics-panel labels and
  the `trace-format.md` §2 table are all derived from it mechanically. `schema.md`'s field
  dictionary remains the storage-shape reference; the manifest is where a key's MEANING lives, and
  the two must not be duplicated into each other. The manifest is also where a key that is posted
  and then dropped (`input_*`), or declared and never produced (`encode_ms`), is named as such.
- *(Additive, approved 2026-08-23)* **`rvfc_capture_to_display_ms`** replaces `glass_to_glass_ms`
  under a name that does not overclaim: the number is RTP capture-time to browser present, a
  **median over a never-drained ring of up to 600 RVFC samples** — minutes of history sitting
  beside 1 s numbers — and it excludes app render and client scan-out, so it was never
  glass-to-glass. The client posts **both** keys with the same value this release; the taxonomy
  carries `client.rvfc_capture_to_display_ms` alongside `client.glass_to_glass_ms`, and no
  falsifier, derived window or stored series changes.
- *(Amendment 63, accreleus/quasar#1035, additive, signed off 2026-11-10)* **A WebTransport session posts the same
  samples**, measured where that transport has the facts: present cadence from the client's own
  present times, `decode_ms` from a unit entering the decoder to its frame leaving it, and
  `packets_lost` as the cumulative count of video fragments it found missing (each counted once,
  at its first NACK). Keys it cannot measure (`jitter_buffer_ms`, `frames_dropped`,
  `display_refresh_hz`, the RVFC and abs-capture-time keys) are absent, never zero. Two keys are
  its own: **`wt_capture_to_present_ms`**, the agent's `capture_us` to present submission on the
  agent's clock (median over a ring of up to 600 frames; absent until the ping/pong offset is
  stable; not RVFC-qualified), and **`wt_keyframe_requests`**, the `keyframe_request` messages it
  sent in the window. A WebRTC session posts neither. It also posts `…/trace/clock` from the
  control stream's `pong` (`tw`), with the same min-RTT estimate.
- *(Amendment 66, accreleus/quasar#1317 and #1318, additive; number taken at landing)* **WebTransport display cushion
  and audio dropouts.** A WebTransport client may hold decoded video frames for a **display cushion** that follows
  its measured frame-arrival jitter: `playout_target_ms` carries the cushion in force (it was always `0` on that
  transport; it stays `0` on a clean link and never exceeds three frame intervals or 50 ms), and the new
  **`wt_arrival_jitter_ms`** carries the smoothed arrival jitter behind it. Two keys report audio dropouts on **both**
  transports, cumulative for the page view, absent until audio has been measured: **`audio_concealed_samples`**
  (sample frames played that the stream did not supply; 48000 is one second) and **`audio_concealment_events`**
  (separate dropouts). WebRTC posts the browser's `inbound-rtp` `concealedSamples` and `concealmentEvents`;
  WebTransport posts silence played for want of audio plus the fade that replaces a lost packet, and counts one
  event per gap: a run of silence, or a lost packet's fade with any silence after it, however many packets were lost
  in a row. A client that predates the keys omits them; an ingest that predates them drops them as unknown.
- *(Amendment 68, accreleus/quasar#1346, additive; number taken at landing)* **WebTransport audio buffer.** Three
  keys let a WebTransport session's audio dropouts be read apart, absent until that client's audio has played and
  never posted by a WebRTC session. **`wt_audio_buffer_ms`** is the least audio queued in its playout ring at a
  quantum since the previous sample, in ms of audio: `0` means the ring ran empty and played silence, a value at
  **`wt_audio_target_ms`** (the depth it aims for: the larger of its base target, what the output device and posting
  need, and the jitter allowance it measures from audio packet arrival, capped at 150 ms) means it was never in
  danger. **`wt_audio_underruns`** is cumulative for the page view: the times
  the ring ran empty and played silence, however long each run lasted. It is the silence-run half of
  `audio_concealment_events`, so that count minus this one is the dropouts a lost packet's fade caused: events
  rising with underruns flat is packet loss, underruns rising is the buffer running dry. A client that predates the
  keys omits them; an ingest that predates them drops them as unknown.
- *(Amendment 85, accreleus/quasar#1302, additive, 2026-11-16)* **WebTransport FEC repairs.**
  **`wt_fec_repaired`** is cumulative for the page view: the video fragments a WebTransport
  client rebuilt from FEC repair datagrams (`transport-webtransport.md` §FEC). It is accumulated
  like `packets_lost`: each connection's own count is added to the page's total, so a reconnect
  never resets it. Both keys count video **fragments**, not packets. A rebuilt fragment is never
  NACKed, so it is not in `packets_lost`: on that transport `packets_lost` is the fragments FEC
  did not repair, and `packets_lost` + `wt_fec_repaired` is the fragments the path lost. Posted only
  while the connection's `hello_ack.fec` names a scheme; never posted by a WebRTC session. Its
  agent-side companions are `session_metrics.wt_fec_overhead_pct` and `wt_fec_kbps`
  (`agent-api.md`). A client that predates the key omits it; an ingest that predates it drops
  it as unknown.
- *(Amendment 100, accreleus/quasar#1674, additive, signed off 2026-11-28)* **WebTransport decoder
  failures.** **`wt_decode_errors`** is cumulative for the page view: the video decoder failures a
  WebTransport client recovered from (by replacing the decoder) or ended on, each decoder counted
  once however many errors it raised. Absent on a PyroWave-only session and never posted by a
  WebRTC session. A client that predates the key omits it; an ingest that predates it drops it as
  unknown.
- *(UI-P6, additive)* `codec_mime_type` is an optional per-sample **string** carrying the
  `getStats()` codec `mimeType` the receiver is actually decoding. It is a sibling of the numeric
  `metrics` object, not a key inside it. The server normalises it to the wire codec vocabulary and
  records it on the session as `negotiated_codec` so an operator can compare it against the
  server-resolved `stream.codec` — see §Codec decision for the full rule (newest usable value wins,
  written only on change, never for a terminal session, junk dropped).
- *(Present cadence, additive, approved 2026-08-23)* `present_fps` is fps from the **mean**
  presentation interval and keeps that meaning forever — the stored series must stay comparable.
  It is no longer the number to read: when the source frame rate equals the client's display
  refresh rate, a single missed vsync doubles one interval and drags the mean, which is how a
  healthy 2560x1440@120 session reported 88-108 fps on 2026-08-22. The six additive keys ship the
  distribution instead. `present_fps_median` and `present_interval_median_ms` are the estimator
  that survives a doubled frame; `present_interval_max_ms` is the window's real longest interval
  (and the source of `client.freeze_detected`'s `gap_ms`, which is now omitted rather than
  fabricated when unknown); `present_beat_fraction` is the share of intervals within +/-20% of
  exactly 2x the median — the inherent vsync beat when source fps == display Hz, not stutter;
  `present_long_frames` counts intervals above 2.5x the median, which the beat never produces, so
  a beat with zero long frames is benign; `present_n` is how many intervals the window held. Below
  five intervals every `present_*` key is omitted rather than computed from a fragment. All six are
  optional: a client that predates them simply omits them, and the server stores what arrives.
- Best-effort: a malformed sample is dropped, not fataled. Accepting telemetry never affects
  session state — with the single, deliberate exception of the two observability fields the client
  is the only source of truth for: the AS10-11 `client_health` class and the UI-P6
  `codec_mime_type`. Neither is a lifecycle transition, an admission input, or an access-control
  input.

### `GET /v1/admin/sessions/{id}/metrics` — read per-session telemetry (admin)
Returns the **bounded recent window** of telemetry for one session, both sources, newest first.
Admin-only (`403` before any lookup per §Authorization; `404` for an unknown session to an admin).
```json
// 200 — paginated, newest first; ?limit=&cursor=&source=agent|browser|native optional
{ "items": [
    { "source": "agent",   "ts_unix_ms": 1735689600000,
      "metrics": { "fps": 59.8, "bitrate_kbps": 14820, "encode_ms": 4.6, "frames_dropped": 1 } },
    { "source": "browser", "ts_unix_ms": 1735689600100,
      "metrics": { "fps": 59.6, "rtt_ms": 12, "jitter_buffer_ms": 28, "decode_ms": 1.4,
                   "rvfc_capture_time_available": 1, "abs_capture_time_negotiated": 0,
                   "glass_to_glass_ms": 71 } }
  ],
  "next_cursor": null }
```
The window is bounded by `schema.md`'s retention policy — this is "recent history", not the full
series. The admin session **list** (`GET /v1/admin/sessions`) may additionally carry an optional
additive `latest_metrics` object per item (the most-recent merged sample) so the list view shows
current values without an N+1 fan-out; absent when a session has no telemetry yet.

> **Amendment — #385 item 7 (admin session display names), additive, admin-gated.**
> `AdminSession` additionally carries `username`, `app_name` and `host_name` — the display names of
> the `user_id` / `app_id` / `host_id` the session references. **Additive and omit-when-absent:** no
> existing field changes shape, and a client that ignores them sees the response it saw before.
> ```json
> { "items": [ { "id": "743a921f-…", "user_id": "7622e7d4-…", "username": "deltest",
>                "app_id": "e808ef43-…", "app_name": "Redout: Enhanced Edition",
>                "host_id": "741dc00a-…", "host_name": "gpu-host-1", "state": "running", "…": "…" } ],
>   "next_cursor": null }
> ```
> - Resolved by a **`LEFT JOIN`** on the admin read path only. Each field is **omitted** when the
>   join resolves nothing, and the client falls back to the truncated id — a session whose app or
>   host row has been deleted must still appear in an operator's oversight view, not vanish from it.
>   `host_name` is additionally omitted while the session is unassigned (`host_id` is `null`), which
>   is the routine case, not an edge.
> - **Admin-gated, and deliberately not on the user-facing `Session`.** `GET /v1/sessions` and
>   `GET /v1/sessions/{id}` are unchanged: the owner-facing session body does not begin disclosing
>   other rows' names. This is the documented additive/admin-gated exception in §Authorization.
> - Restores the signed-off `admin-sessions` mockup, which has always specified the User cell as
>   *id + username stacked* and the App cell as the app's name.

### `POST /v1/me/devices` — upsert the caller's device capability
The client posts its login-time connection + decode-capability probe. Owner is the **bearer
identity** (never a body field); a user can only write their own devices. Upsert on
`(user_id, device_key)` (`schema.md` `user_devices`): insert on first sight, update
`capabilities`/`last_seen_at`/`user_agent` thereafter. Body is **size-validated** (`400
validation_failed` on garbage) and **rate-limited** (`429`, low ceiling — the upsert is
idempotent on `(user_id, device_key)`, so a login-frequency call is ample). `measured_at` in
`capabilities` is **server-stamped**, ignoring any client-supplied value.
```json
// request
{ "device_key": "<client-generated opaque id, persisted in localStorage>",
  "capabilities": { "codecs": {"h264":true,"hevc":false,"av1":false,"vp9":true},
                    "max_decode_height": 2160, "bandwidth_kbps": 48000, "rtt_ms": 12 } }
// 200 — upserted (no sensitive body)
{ "device": { "id": "<uuid>", "first_seen_at": "...", "last_seen_at": "..." } }
```
- `device_key` is an app-scoped opaque id the client generates and persists — **not** a hardware
  fingerprint (see `schema.md` `user_devices` privacy note). The probe is **best-effort and
  non-blocking** at login (`P4-08`); failure to post is silent and never blocks sign-in.
- **No consumer.** Nothing in this phase reads `user_devices` to alter a session/codec/fps
  decision — the optimizer is a later phase; Phase 7 surfaces/manages the device list.

> **Amendment — AS10-12 (native-client capability/metrics/cert contract), additive, requires sign-off.**
> A **future native client** reports its capabilities, playback metrics, and per-profile
> certification through the **same `POST /v1/me/devices`** endpoint, into the **same
> `user_devices.capabilities` JSONB column**, as an **additive superset of the web probe**
> documented below. The native report's full wire schema is the new **frozen** contract
> `protocol/native-client.md`. **No endpoint, request/response shape, status code, or DB
> migration changes** — the server additively validates a `report_version` integer (dropped
> if non-integer) and passes the native sub-objects (`os`, `decode`, `audio`, `input`,
> `metrics`, `health`) through within the existing sanitizer bounds (depth 8 / width 64 /
> string 512); the flat `codecs` map stays the eligibility surface (the richer per-codec
> `decode{}` is forward-data, not a new gate). An existing web blob is, unchanged, a valid
> (minimal) native-family report and stores byte-identically. The 8 KB body cap
> (`maxDeviceBodyBytes`) is unchanged — a worst-case native payload fits with headroom (see
> `protocol/native-client.md` §Server handling). No live consumer in AS10-12 — stored
> forward-data, like the web probe.

#### Extended capability / certification record (AS10-08)

> *Additive amendment (AS10-08). The `capabilities` JSON column is deliberately
> **schema-free** (`schema.md` `user_devices`) — this section documents the
> richer shape the web client now posts, but **no existing field, request, or
> response shape changes**, and **no DB migration** is involved. The server
> stores the blob opaquely after **sanitizing** it (bounded string lengths,
> validated `client_type`, clamped numeric ranges, structural junk dropped) and
> server-stamping `measured_at`. Fields the server does not model round-trip
> verbatim within those bounds.*

The probe evolved from a connection/decode probe into a **client performance
certification record**. The extended (and entirely optional/best-effort) fields:

```json
{ "device_key": "<opaque id>",
  "capabilities": {
    "client_type": "web",
    "codecs": {"h264":true,"hevc":false,"av1":false,"vp9":true},
    "max_decode_height": 2160,
    "bandwidth_kbps": 48000,
    "rtt_ms": 12,
    "browser":  { "name": "Chrome", "version": "126.0.0.0" },
    "platform": "macOS",
    "display":  { "width": 2560, "height": 1440, "refresh_hz": 120 },
    "features": { "jitter_buffer_target": true, "playout_delay_hint": true,
                  "pointer_lock": true, "coalesced_pointer_events": true, "gamepad": true },
    "profiles": {
      "<profile-id>": {
        "h264_profile_decoded": "constrained-baseline",
        "decode_pass": true, "present_pass": true,
        "decode_ms": 1.4, "present_fps": 59.8, "dropped_ratio": 0.0,
        "measured_at": "<RFC3339>"
      }
    }
  } }
```
- `client_type` is validated against a known set (`web`/`native`); anything else
  is normalised to `web` server-side.
- `browser`/`platform`/`display`/`features` are **best-effort feature detection**;
  any may be absent. `display.refresh_hz` is omitted when not measurable.
- `profiles` is a **per-profile certification map**, keyed by stream-profile id
  (`GET /v1/me/profiles`). Its purpose is the AS10-03 finding that **browser codec
  acceptance is not proof of hardware decode** — `h264_profile_decoded` records the
  H.264 profile that *actually decoded* (e.g. `constrained-baseline`), with
  decode/presentation pass-fail and basic playback metrics. In AS10-08 it is the
  **shape only** (populated empty / where trivially available); the harness that
  fills it from historical playback is AS10-10.
- *(Amendment 54, accreleus/quasar#1026)* `webtransport`, `webcodecs` and `webgpu`: what the
  WebTransport path needs (§Transport — WebRTC and WebTransport, "The device probe").
- *(Amendment 49, #845)* `timezone` and `language`: the browser's zone and preferred language,
  read at launch (§Region and Input settings, "The device record").

### `GET /v1/me/devices` — read the caller's latest device capability record (AS10-08)

> *Additive, user-self amendment (AS10-08). New endpoint; changes no existing
> request/response shape, status code, or frozen endpoint. Follows the same
> user-self pattern as `POST /v1/me/devices` / `GET /v1/me/profiles`.*

Returns the caller's **most-recently-seen** device row (by `last_seen_at`),
including the stored capability record verbatim. Owner is the **bearer identity**;
a user can only read their own devices. `404 not_found` when the caller has no
device row yet.
```json
// 200
{ "device": {
    "id": "<uuid>", "device_key": "<opaque id>",
    "first_seen_at": "...", "last_seen_at": "...",
    "capabilities": { "...": "the sanitized, measured_at-stamped blob, verbatim" } } }
// 404 — caller has no device record
{ "error": { "code": "not_found", "message": "no device record for caller" } }
```

---

### `GET /v1/me/profiles` — stream profile eligibility + recommendation (AS10-02)

> *Additive, user-self amendment (AS10-02). New endpoint; changes no existing
> request/response shape, status code, or frozen endpoint. Follows the same
> user-self pattern as `POST /v1/me/devices` / `GET /v1/me/storage`. Wants Opus +
> human sign-off per the frozen-contract rule.*

> **Amendment 34 (#632), signed off by the operator 2026-10-14.** A probe whose `browser.name`
> is `Safari` and whose `display.refresh_hz` is omitted is not marked `display_refresh_unknown`:
> the control plane treats its display as able to present high-refresh profiles. A Safari probe
> that reports a rate keeps today's rules. A Safari screen that is really 60 Hz is therefore
> offered, and by default recommended, high-refresh profiles.

Returns the stream profile catalog (AS10-01, user-facing profiles only) annotated
with an **eligibility verdict** and **reason codes** for the caller's device, plus a
**recommended** profile. Owner is the **bearer identity**. **Advisory only** — this does
**not** change what a launch does (the launch path still flows through the legacy tier
ladder until AS10-03 migrates it). The verdict is computed from the caller's latest
**fresh** `user_devices` probe (≤ 30 days; a stale/absent probe yields a conservative,
low-confidence recommendation).

Each profile is classified `eligible` (passes every hard check and has bandwidth
headroom), `risky` (launchable but with a soft concern — thin headroom, browser-client
risk, or an unconfirmable high-refresh display), or `ineligible` (fails a hard check).

The one exception is a probe whose `browser.name` is `Safari` and whose `display.refresh_hz` is omitted. Safari holds `requestAnimationFrame` near 60 Hz on every display, so the page cannot confirm the rate, and the control plane treats such a display as able to present high-refresh profiles: `display_refresh_unknown` is not raised for it. A Safari probe that reports a rate keeps today's rules. (Owner decision 2026-10-14, #632.) A Safari screen that is really 60 Hz is therefore offered, and by default recommended, high-refresh profiles.

`recommended_id` is the highest fully-eligible profile (catalog order); with no usable
probe it is the conservative default (`1080p60`) and `confidence` is `low`.

```json
// 200
{
  "recommended_id": "1080p60",
  "confidence": "high" | "low",
  "notes": [ { "code": "probe_missing", "message": "..." } ],
  "profiles": [
    {
      "id": "1080p60", "display_name": "1080p · 60 FPS",
      "width": 1920, "height": 1080, "fps": 60,
      "codecs": [ { "codec": "h264", "status": "launchable" },
                  { "codec": "hevc", "status": "future" },
                  { "codec": "av1",  "status": "future" } ],
      "h264_profile": "high",
      "nominal_bitrate_kbps": 12000, "min_offer_bandwidth_kbps": 14400,
      "recommended_offer_bandwidth_kbps": 18000, "headroom_factor": 1.5,
      "abr_floor_kbps": 4000, "max_startup_rtt_ms": 0, "min_decode_height": 1080,
      "high_refresh_display": "none", "hardware_encoder_required": false,
      "browser_client": "recommended", "playout0_ms": 50, "visibility": "user",
      "eligibility": "eligible",
      "reasons": [ { "code": "bandwidth_too_low", "message": "..." } ]
    }
  ]
}
```
- **Reason codes** (stable, append-only): `bandwidth_too_low`, `rtt_too_high`,
  `decode_height_too_low`, `codec_not_supported`, `host_encoder_not_supported`,
  `display_refresh_unknown`, `display_refresh_too_low`, `browser_playout_unsupported`,
  `historical_client_performance_failed`, `probe_missing`, `probe_stale`.
  Network/decode/codec checks are skipped for an unmeasured probe field (unknown → allow);
  host-encoder and historical-failure inputs are not yet populated in AS10-02 (reserved for
  later issues) and are part of the contract from the start.
  `display_refresh_too_low` is advisory: a measured display below 98% of a profile's
  nominal frame rate makes that profile risky and prevents recommendation, but does not
  make an otherwise eligible profile unlaunchable.
- *(Amendment 35, #605, signed off 2026-10-15.)* An `h264` rung is `codec_not_supported` only when the fresh probe says `codecs.h264: false`.
- *(amendment 12, #296)* **`host_encoder_not_supported` is computed over GPU codec sets.** A codec
  is host-encodable for this caller when some GPU that could take the caller's launch has it in its
  codec set (`agent-api.md` `capacity.gpus[].codecs`, inheriting the host's `capacity.codecs` when
  the GPU reported none) — the union of GPU codec sets over the GPUs that pass the launch's
  candidacy without the free-slot term (a busy GPU still counts), with the host pin for a derived
  tile and the image gate as before, and **the readiness gate applied**, so a codec only a
  readiness-blocked GPU offers is not offered. It was the union of host codec sets over candidate
  hosts. The reason vocabulary is unchanged, and a non-admin still sees only the reason, never a
  host or GPU.
- Debug/internal profiles (`720p30`) are **never** returned.

#### What this endpoint returns after UI-P4 *(BREAKING — read this before the shape above)*

It returns **launch profiles**, not stream profiles. The body above is the pre-UI-P4 shape and is
retained as the record of what changed. The new shape:

```json
// 200
{
  "recommended_id": "balanced",
  "confidence": "high" | "low",
  "notes": [ { "code": "probe_missing", "message": "..." } ],
  "profiles": [
    {
      "id": "high", "display_name": "High",
      "description": "The 1440p rung for modern codecs, 1080p on H.264.",
      "nominal": { "width": 2560, "height": 1440, "fps": 60, "bitrate_kbps": 9000 },
      "eligibility": "risky",
      "reasons": [ { "code": "decode_height_too_low", "message": "..." } ],
      "rungs": [
        { "position": 1, "id": "1440p60-av1",  "codec": "av1",
          "width": 2560, "height": 1440, "fps": 60, "...": "...",
          "eligibility": "ineligible", "reasons": [ { "code": "codec_not_supported", "message": "..." } ] },
        { "position": 2, "id": "1440p60-hevc", "codec": "hevc", "...": "...",
          "eligibility": "ineligible", "reasons": [ { "code": "codec_not_supported", "message": "..." } ] },
        { "position": 3, "id": "1080p60-h264", "codec": "h264", "...": "...",
          "eligibility": "eligible", "reasons": [] }
      ]
    }
  ]
}
```

- **A launch profile is `eligible` if ANY rung is.** This inverts the old semantics on purpose: a
  4K launch profile no longer vanishes for a client that cannot decode 4K, it is offered and
  resolves to its H.264 floor rung. Refusing to start is worse than starting lower.
- **A launch profile whose TOP rung is ineligible while a lower one is not is `risky`, not
  `eligible`.** `recommended_id` only ever picks a fully eligible entry, so a launch profile that
  is *going* to fall through can never become the recommendation. Without this rule the inverted
  semantics would silently recommend a "4K" profile that always streams 1080p.
- **`nominal` echoes the TOP rung's numbers and is advertised, not resolved.** It exists so a
  picker and the admin app-editor preview have something to render. It is **not** what the session
  will stream if a rung falls through; the session's own `stream` block is. Clients must not treat
  it as a promise.
- Each entry in `rungs[]` is a full stream profile plus its own `eligibility` and `reasons`, so a
  client can say *"you will get the H.264 1080p rung on this device, because your browser cannot
  decode HEVC"* instead of implying 1440p. Reason codes are the same stable, append-only set.
- Debug/internal **launch profiles** are never returned. A rung's own `visibility` is `internal`
  by construction and is not a filter here: rungs are returned as part of the launch profile that
  lists them, never standalone.
- **Client impact.** Any consumer reading `profiles[].width` breaks. Known consumer:
  `quasar-client` (`ffi_control.rs`, `ffi.rs`) hand-projects `width`/`height`/`fps` off the
  evaluation. Its protocol pin is already five tags stale; the re-pin is deferred to its own piece
  of work rather than done blind alongside this change.

#### `?app_id=` — the per-app launch menu *(UI-P5, additive)*

`GET /v1/me/profiles?app_id=<uuid>` narrows `profiles[]` to the launch profiles **that app offers**
(its `launchable_profile_ids` allow-list, plus its implicit default), intersected with eligibility
exactly as before. `recommended_id`, `confidence` and `notes` are computed over the **narrowed**
set, so the recommendation can never name a profile the app does not offer.

- The parameter is **optional**. Without it the response is exactly the pre-UI-P5 one, and an app
  with an empty allow-list produces the same body either way.
- An `app_id` that does not resolve is **`404 not_found`**, under the same visibility rule as
  `GET /v1/apps/{id}` (non-admin: absent *or* disabled). Falling back to the full catalogue on a
  typo would silently widen the menu, and a `200` for an app the caller cannot read would confirm
  its existence.
- A `force` app is never narrowed: its policy pins the profile, so no allow-list applies.
- **This is a convenience, not the gate.** `POST /v1/sessions` enforces the same allow-list
  independently (§Sessions), so a client that omits this parameter — or ignores what it returns —
  cannot launch anything extra. Prefer it over filtering client-side anyway: the server is the only
  party that knows the allow-list, and re-deriving the intersection in a client is a second
  implementation of a rule that has exactly one correct answer.

---

## Session trace (Observability v2, ST-01)
> *Additive, admin-gated amendment. New endpoints; no change to any existing shape, status code,
> or endpoint. Reads are admin-gated (`RequireAuth → RequireAdmin`, `403` before any resource
> lookup); the two client ingest endpoints are owner-or-admin, identical to `POST .../stats`.
> Telemetry is observability, never access control and never a session-state authority. Backing
> DDL: `schema.md` §`session_trace_events` / §`session_trace_clock`, migration `0016`. Format
> reference: `docs/session-trace/trace-format.md`.*

A **trace** is the read-time union of everything already keyed by `session_id`: the existing
`session_metrics` samples, the new discrete `session_trace_events`, and the optional
`session_trace_clock` offset. There is no separate `trace_id` and no new retention mechanism —
traces reuse the `session_metrics` rolling-window + terminal-prune + `ON DELETE CASCADE` model.
Every read below is a **bounded window**: default the recent 5 min, clamped to `[2, 10]` min.

### `POST /v1/sessions/{id}/trace/events` — client posts trace events
The browser reports its own discrete events for **its** live session. Owner-or-admin (same
ownership rule as `POST /v1/sessions/{id}/stats`; non-owner `403`, unknown id `404`). Returns
**`202`** (accepted, no body). Untrusted input: body bounded to **≤ 64 events per request and
≤ 32 KB**, and **rate-limited** (`429 rate_limited`); an event whose `type` is not in the
`trace-format.md` §3.3 v1 allow-list is **dropped, not stored**.
```json
// request — a small batch of recent client events (client clock, ms)
{ "client": "browser",   // optional: "browser" (default) | "native"
  "events": [
    { "ts_unix_ms": 1735689600100, "type": "playout.changed",
      "payload": { "from_ms": 100, "to_ms": 67, "reason": "degrade" } },
    { "ts_unix_ms": 1735689600250, "type": "client.visibility_changed",
      "payload": { "hidden": true } }
  ] }
// 202 — accepted (no body); known-type events stored source='browser', unknown types dropped
```
Best-effort: a malformed event is dropped, not fataled. Accepting trace events never affects
session state.

**`bench.window` is instrument-only.** It is emitted solely by the SPA's bench mode
(`?bench=1`), which decodes the `quasar-benchapp` per-frame marker in the page and posts one
aggregate per second; an ordinary user session never emits it. Its payload is free-form like
every other event payload — deliberately NOT a persisted stats key, because the browser stats
series is allow-listed per `schema.md` and a measurement instrument must not extend that
contract. Additive: no existing event's shape changes, and a control plane that does not know
the type simply drops it (the bench harness therefore also reads its windows straight out of
the page, and does not depend on this ingest path).

### `POST /v1/sessions/{id}/trace/clock` — client posts a clock-offset estimate
The browser reports its client↔host clock-offset estimate (from the deep-trace ping/pong sync)
for **its** live session. Owner-or-admin (same ownership rule as the trace-events POST). Returns
**`202`** (accepted, no body). A client with no stable estimate simply never posts here — absence
of a `session_trace_clock` row means **unmeasured**, never a synthesized `client_offset_ms: 0`
(`trace-format.md` §4, no false precision).
```json
// request
{ "client_offset_ms": -3.2, "uncertainty_ms": 1.8 }
// 202 — accepted (no body); upserts the session's session_trace_clock row
```
A malformed/non-finite (`NaN`/`Infinity`) value is dropped, not stored.

### Trace reads (admin)
All admin reads accept `?limit=&cursor=` pagination (existing convention) and the window above.

- **`GET /v1/admin/sessions/{id}/trace`** — the bounded recent trace: clock + the taxonomy series
  + events. `404` for an unknown session (to an admin).
  ```json
  // 200
  { "session_id": "<uuid>", "window": { "from_ms": 1735689300000, "to_ms": 1735689600000 },
    "clock": { "client_offset_ms": -3.2, "uncertainty_ms": 1.8, "measured_at": "..." },
    "series": { "encoder.encode_ms": [ { "ts_unix_ms": 1735689600000, "v": 4.6 } ],
                "client.present_interval_sd_ms": [ { "ts_unix_ms": 1735689600100, "v": 2.9 } ] },
    "events": [ { "source": "agent", "ts_unix_ms": 1735689600000, "type": "abr.retarget",
                  "payload": { "from_kbps": 14000, "to_kbps": 11000, "reason": "gcc_downshift" } } ] }
  ```
- **`GET /v1/admin/sessions/{id}/trace/window?from=&to=`** — same shape, explicit window
  (`from`/`to` are `ts_unix_ms`); clamped to the 10-min max.
- **`GET /v1/admin/sessions/{id}/trace/metrics?names=encoder.encode_ms,abr.setpoint_kbps`** — only
  the requested taxonomy series (`{ "series": { … } }`); unknown names omitted.
- **`GET /v1/admin/sessions/{id}/trace/events?types=abr.retarget,playout.changed`** — only the
  requested event types (`{ "events": [ … ] }`); all types if `?types=` omitted.
- `clock` is **either** `{client_offset_ms, uncertainty_ms, measured_at}` **or**
  `{"unmeasured": true}` — never an offset-0 default.
- `series` values are normalized-at-read from existing `session_metrics` JSONB (taxonomy v1,
  `trace-format.md` §2); no new sample write path.

### `POST /v1/admin/sessions/{id}/trace/annotations` — operator annotation (admin)
Admin-only. Records an operator marker on the trace timeline (e.g. "flipped
`QUASAR_ABR_FLOOR_KBPS` here" during an A/B). Returns `201`. Stored as a `session_trace_events`
row with a reserved type (`operator.annotation`), so it appears inline on the timeline.
```json
// request
{ "ts_unix_ms": 1735689600500, "label": "flipped abr floor to 4000", "tags": ["ab-test"] }
// 201 — { "id": "<uuid>" }
```

### `GET /v1/admin/sessions/{id}/diagnostic-bundle` — the money endpoint (admin)
Admin-only (`403` before lookup; `404` unknown session). Assembles, for a bounded window (default
5 min, clamp `[2,10]` min), everything needed to answer "network, encoder, or client?" in one
call. Built by joining the existing `session_metrics` JSONB (normalized to taxonomy v1) +
`session_trace_events` + `session_trace_clock`. Includes a v0 **observational** classifier verdict
(no automatic action).
```json
// 200
{
  "trace": { "session_id": "<uuid>", "host_id": "<uuid>", "profile_id": "1080p60",
             "started_at": "2026-06-26T12:00:00Z", "ended_at": null },
  "window": { "from_ms": 1735689300000, "to_ms": 1735689600000 },
  "clock": { "client_offset_ms": -3.2, "uncertainty_ms": 1.8, "measured_at": "..." },
  "series": {
    "encoder.encode_ms":   [ { "ts_unix_ms": 1735689600000, "v": 4.6 } ],
    "encoder.fps":         [ { "ts_unix_ms": 1735689600000, "v": 59.8 } ],
    "abr.setpoint_kbps":   [ { "ts_unix_ms": 1735689600000, "v": 11000 } ],
    "transport.rtt_ms":    [ { "ts_unix_ms": 1735689600100, "v": 28 } ],
    "transport.packets_lost": [ { "ts_unix_ms": 1735689600100, "v": 14 } ],
    "client.present_interval_sd_ms": [ { "ts_unix_ms": 1735689600100, "v": 12.4 } ],
    "client.rvfc_capture_time_available": [ { "ts_unix_ms": 1735689600100, "v": 1 } ],
    "client.abs_capture_time_negotiated": [ { "ts_unix_ms": 1735689600100, "v": 0 } ],
    "client.glass_to_glass_ms":      [ { "ts_unix_ms": 1735689600100, "v": 71 } ]
  },
  "events": [
    { "source": "agent",   "ts_unix_ms": 1735689600000, "type": "abr.retarget",
      "payload": { "from_kbps": 14000, "to_kbps": 11000, "reason": "gcc_downshift" } },
    { "source": "browser", "ts_unix_ms": 1735689600100, "type": "playout.changed",
      "payload": { "from_ms": 50, "to_ms": 75, "reason": "degrade" } }
  ],
  "derived_windows": {
    "hitches":                   [ { "from_ms": 1735689600050, "to_ms": 1735689600120, "present_interval_sd_ms": 18.6 } ],
    "abr_downshifts":            [ { "ts_unix_ms": 1735689600000, "from_kbps": 14000, "to_kbps": 11000 } ],
    "encoder_saturation":        [ { "from_ms": 1735689600000, "to_ms": 1735689600200, "encode_ms_p95": 20.1 } ],
    "likely_network_congestion": [ { "from_ms": 1735689600050, "to_ms": 1735689600200, "packets_lost_delta": 14, "rtt_ms_p95": 60 } ]
  },
  "classifier": { "…": "the Verdict value — see below" }
}
```
- `classifier` is the **Verdict** (ST-09): the same `verdict` + `evidence` it always carried, plus
  `reason`, `window`, `clock`, `evidence_tier`, `falsifiers` and `thresholds_version`. It is
  identical to the body of `GET .../verdict` below.

### `GET /v1/admin/sessions/{id}/verdict` — the Verdict alone (admin)
### `GET /v1/sessions/{id}/verdict` — the same Verdict, owner-or-admin
*(ST-09, additive, approved by Michael 2026-08-23.)* Both return **the same body**: the value the
bundle carries as `classifier`, without the series and events. The admin form is admin-gated
(`403` before lookup, `404` unknown session); the owner form applies the ownership check
`DELETE /v1/sessions/{id}` uses (`404` unknown, `403` not yours) and is rate-limited per session.
Both accept the bundle's `?from=&to=` unix-ms window and apply the same default (5 min) and clamp
(`[2,10]` min). Neither has any session authority: reading a verdict never changes a session.
```json
// 200
{
  "verdict": "likely_network_congestion",
  "evidence": [ "network congestion: {\"packets_lost_delta\":14,\"rtt_ms_p95\":60}",
                "client tab not hidden during the window" ],
  "reason": "Packet loss and round-trip time both crossed their congestion thresholds over a 300 s window (612 host, 598 client samples).",
  "window":  { "from_ms": 1735689300000, "to_ms": 1735689600000, "n_host": 612, "n_client": 598 },
  "clock":   { "quality": "measured", "offset_ms": -3.2, "uncertainty_ms": 1.8 },
  "evidence_tier": "full",
  "falsifiers": [
    { "name": "transport.packets_lost", "estimator": "delta", "value": 14, "op": ">",  "threshold": 5,  "unit": "count", "n": 300, "holds": true },
    { "name": "transport.rtt_ms",       "estimator": "p95",   "value": 60, "op": ">",  "threshold": 50, "unit": "ms",    "n": 300, "holds": true },
    { "name": "encoder.encode_ms",      "estimator": "p95",   "value": 4.6,"op": "<",  "threshold": 16, "unit": "ms",    "n": 298, "holds": true },
    { "name": "client.is_hidden",       "estimator": "any",   "value": 0,  "op": "==", "threshold": 0,  "unit": "bool",  "n": 298, "holds": true }
  ],
  "thresholds_version": "2026-08-23.1"
}
```
- **`verdict`** is **observational only** — today one of `likely_encoder_saturation` /
  `likely_network_congestion` / `likely_client_presentation_limit` / `nominal` /
  `indeterminate_client_hidden` / `unknown`, with its `evidence` logged. **No automatic action.**
  `nominal` = healthy session (no negative signal AND the tab was not hidden);
  `indeterminate_client_hidden` fires when the *only* reason no verdict was reached is the
  `client.is_hidden` guard; `unknown` is reserved for genuine insufficient-data windows.
  **The control plane owns this vocabulary and grows it: a string a consumer does not recognise
  is DATA. Report it verbatim; never fail on it.**
- **`falsifiers`** are the few numbers that would overturn the verdict — each is a taxonomy series
  `name`, the `estimator` applied to it over the window (`p10|p95|max|delta|mean|any`), the
  computed `value`, and the `op`/`threshold`/`unit` of the condition the verdict relies on.
  `holds` is whether the data satisfies that condition. A series with no samples in the window
  reports `value: null`, `n: 0`, `holds: false` and a `note`. `evidence` (prose) and `falsifiers`
  (numbers) are deliberately separate: neither replaces the other.
- **`evidence_tier`** — `full` (both host and client contributed ≥3 samples **and** the clock was
  measured), `host_only` / `client_only` (one side missing, or the clock unmeasured so the two
  sides cannot be aligned), `insufficient` (neither side reached 3 samples).
- **`clock.quality`** is `measured` only when the session has a `session_trace_clock` row;
  `unmeasured` caps `evidence_tier` below `full` and is called out in `reason`.
- **`thresholds_version`** identifies the golden threshold set the falsifier thresholds came from
  (`docs/session-trace/thresholds.json` in the quasar repo).

## On-demand capture (session-capture, approved by Michael 2026-08-23)
> *Additive, admin-gated, observability-only amendment. Two new endpoints and one new key on
> the diagnostic bundle; no existing shape, status code, or endpoint changes. Reads and the
> arm are both `RequireAuth → RequireAdmin` (`403` before any resource lookup). Wire contract:
> `agent-api.md` §`session_capture` (downstream) and §`session_trace_event` `diag.*`
> (upstream). **No new table and no migration** — a capture is stored as a
> `session_trace_events` row, exempt from the rolling prune. No session authority: arming,
> polling, or reading a capture never changes a session.*

A **capture** is a bounded, admin-triggered observation of a live session: arm it, the agent
observes within a byte **and** time budget, and reports once. It exists because the three
things that cost the most debugging time in August 2026 — *what is the encode graph actually
wired as right now*, *what is the encoder's live property set*, and *what do encode times look
like at a finer grain than the heartbeat* — were each answerable only by an ssh hop, a rebuild,
or a guess. It is deliberately **not** a probe: nothing is inserted into the media path.

### `POST /v1/admin/sessions/{id}/capture` — arm one capture (admin)
```json
// request
{ "kind": "pipeline_dot", "params": { "windows": 20, "window_ms": 250 } }
// 202 — the agent acked; the result arrives later
{ "capture_id": "<uuid>", "kind": "pipeline_dot", "session_id": "<uuid>",
  "accepted_at": "2026-08-23T12:00:00Z" }
```
- `kind` is required: `pipeline_dot` | `encoder_props` | `burst_stats`. `params` is optional
  and read only by `burst_stats` (`windows` 1–40, `window_ms` 100–1000; both clamped, by the
  control plane and again by the agent).
- The `capture_id` is minted here, before dispatch, so the caller holds the join key the moment
  it gets its `202`.
- **`202`, never `200`:** the ack means *armed*, not *done*. The result is fetched from the
  read below.

| status | code | meaning |
|---|---|---|
| `202` | — | armed; poll the read below |
| `404` | `not_found` | no such session (to an admin) |
| `409` | `capture_busy` | a capture is already in flight for this session — **single-flight, never queued** |
| `409` | `session_not_running` | the session is not `running`, so there is nothing to observe |
| `422` | `capture_kind_unsupported` | the agent does not know this `kind`, or cannot do it on this session right now |
| `501` | `capture_unsupported` | this host's agent predates captures (it never acked). Rebuild the agent; retrying will not help |
| `503` | `agent_not_connected` | the session's host has no live agent connection |

### `GET /v1/admin/sessions/{id}/captures/{capture_id}` — read the result (admin)
```json
// 200 — the stored diag.* event, verbatim payload plus its timestamp
{ "capture_id": "<uuid>", "kind": "pipeline_dot", "ts_unix_ms": 1735689600000,
  "encoding": "gzip+base64", "content_type": "text/vnd.graphviz",
  "data": "<base64 of gzip>", "bytes": 48213, "compressed_bytes": 6104,
  "original_bytes": 48213, "truncated": false, "duration_ms": 42 }
```
- **`404` until the result arrives.** That is the poll signal, not an error: arm, then poll
  until `200` or the budget's `max_ms` plus a small grace elapses. A capture that failed after
  being accepted returns `200` with `error` set — so a poller always terminates on a body.
- `encoding` is `gzip+base64` (payload in `data`) or `json` (payload in `json`).
- The read is **not** window-bounded, unlike every other trace read: captures are sparse,
  explicitly requested, and exempt from the rolling prune, so scoping them to a recent window
  would hide exactly the artifact the caller asked for.

### The bundle gains `captures[]`
`GET /v1/admin/sessions/{id}/diagnostic-bundle` grows one key: every capture belonging to the
session, **regardless of the bundle's window** (same reasoning as above — they are sparse and
prune-exempt), each entry the shape of the read above.
```json
"captures": [
  { "capture_id": "<uuid>", "kind": "encoder_props", "ts_unix_ms": 1735689600000,
    "encoding": "json", "content_type": "application/json",
    "json": { "encoder_factory": "vulkanh264enc", "…": "…" },
    "bytes": 812, "compressed_bytes": 812, "original_bytes": 812,
    "truncated": false, "duration_ms": 3 }
]
```
The array is always present (empty when the session has no captures), and the payloads ride
inside it — bounded by construction, since no capture may exceed its `max_bytes`.

### What a capture may never contain
The agent enforces the envelope (`agent-api.md` §`session_capture`), and it is repeated here
because it is the reason this surface is safe to expose at all: no media (pixels, audio,
bitstream), no input or microphone, no credentials, no `node_secret`, no environment
wholesale, no path outside the session's scratch directory. `encoder_props` reads an
**allow-list** of property names and elides long string values. A capture is bounded in bytes
and in time, single-flight per session, and refused rather than queued.

---

## Host encoder certification (Stream Perf Tuning Phase C, SPT-05)
> *Additive, admin-gated amendment. New endpoints; no change to any existing shape, status code,
> or endpoint. `403` before any resource lookup; `404` for an unknown host/run to an admin;
> `409 conflict` if a run is already in flight on that host, or the host is not `online`. Backing
> DDL: `schema.md` §`host_encoder_certification`, migration `0018`. `agent-api.md` is unchanged —
> certification composes entirely from the existing session lifecycle + `session_metrics` upstream
> message. See `docs/stream-perf/contract-amendment.md` §B.*

Records the measured, sustainable encode envelope of a concrete (host, GPU, encoder, **rung**,
bench-bitrate) configuration, so the scheduler can avoid default-starting something a host cannot
hold in real time.

> **Migration 0041 re-keyed this on the RUNG (`stream_profile_id`), not the launch profile.**
> Encode cost is codec- and resolution-dependent and a Phase-4 launch profile chains rungs for up
> to all three codecs, so a verdict measured on the h264 rung was being applied to an AV1 or HEVC
> launch at the same launch profile and bitrate. Wire effect, all **additive**: `stream_profile_id`
> (and `codec` where a codec is implied) appear on the certification row, the run cell plan, and the
> cell/finalize responses; `stream_profile_id` is accepted on the `/cells` and `/finalize` request
> bodies and on the list filter. `profile_id` keeps its place and its meaning as *the launch profile
> the bench ran under* — a request that sends only `profile_id` still works and resolves that
> chain's first h264 rung, which is exactly what the bench streamed before. Backing DDL:
> `schema.md` §`host_encoder_certification`, migration `0041`.

**As-built (SPT-06): script-orchestrated, not control-plane-autonomous** — a
bench session needs a real WebRTC peer to drive frame flow, so the harness
(`scripts/harness/run-spt06-certify.sh`) supplies a Chrome-for-Testing peer and drives the loop: open a run
→ per-cell (launch → CFT peer drives → finalize) → complete. The control plane still owns the
measurement-to-verdict logic (read `session_metrics` → derive verdict → upsert); it does not spawn
a browser itself.

### `GET /v1/admin/hosts/{id}/encoder-certification` — read verdicts (admin)
Returns the **latest** `host_encoder_certification` row per configuration for the host (the
upsert-latest table means "latest" is just "the row"). Optional filters
`?gpu_index=&encoder=&profile_id=&stream_profile_id=` narrow the set; `?max_age_s=` treats anything
older as omitted (the staleness horizon below).
```json
// 200
{ "host_id": "<uuid>",
  "certifications": [
    { "gpu_index": 0, "encoder": "va", "profile_id": "1080p60",
      "stream_profile_id": "1080p60-h264",
      "width": 1920, "height": 1080, "fps": 60, "bitrate_kbps": 8000,
      "verdict": "unsafe",
      "encode_ms_p50": 19.2, "encode_ms_p95": 20.1, "encode_ms_max": 24.8,
      "output_fps": 45.3, "drop_rate": 0.0, "live_write_stable": true,
      "sample_window_ms": 20000, "sample_count": 900, "agent_version": "0.6.0",
      "measured_at": "2026-06-27T03:00:00Z", "updated_at": "2026-06-27T03:00:00Z" }
  ] }
```
An uncertified host (no rows) returns `{ "host_id": "<uuid>", "certifications": [] }` — **not** a
`404` (the host exists; it simply has no verdicts yet). The scheduler treats "no row" exactly as
"uncertified" (no cap).

### Run lifecycle (admin, script-orchestrated)
**1. `POST .../runs` — open a run.** Body optionally scopes launch profiles/encoders/bitrates;
absent ⇒ the host's default matrix. `profiles` names LAUNCH profiles and each is **expanded into
its rungs** (0041), so a multi-codec chain is measured per codec rather than at whichever rung the
bench happened to pick; a rung id may also be named directly to certify one codec. An id that
resolves to neither is skipped. Reserves the per-host lock, returns the cell plan:
```json
// request (all fields optional)
{ "gpu_index": 0, "encoder": "va", "profiles": ["1080p60","1080p45","720p60"],
  "bitrates_kbps": [4000,6000,8000,12000] }
// 202 — run opened
{ "run_id": "<uuid>", "host_id": "<uuid>", "status": "running", "started_at": "...",
  "cells": [ { "profile_id": "1080p60", "stream_profile_id": "1080p60-h264",
               "codec": "h264", "bitrate_kbps": 8000 } ] }
```
**2. `POST .../cells` — launch one cell.** Body
`{run_id, stream_profile_id, bitrate_kbps}` (`profile_id` alone is still accepted and resolves that
launch profile's first h264 rung). Launches a Diagnostics session pinned to the target host/GPU,
**streaming the rung's own codec** — a verdict must be measured on the codec it is filed under — and
returns its `session_id` + signaling token so the harness can attach a CFT peer. Subject to normal
admission control (a fully reserved GPU → `409`, not a stolen slot). A rung whose codec the pinned
host cannot encode is refused up front rather than failing opaquely (`409 conflict`, the arm
amendment 12 retired from `POST /v1/sessions`); a stream profile that is not a
rung, or a rung no launch profile lists, is `400` (neither can ever be launched, so neither can be
meaningfully certified).

**3. (harness) connects a CFT peer** to that session so frames flow + decode.

**4. `POST .../cells/{sid}/finalize`** — reads the session's **real** agent metrics
(warmup-skipped window), computes the verdict, **upserts** `host_encoder_certification`, and tears
the session down. **If zero agent samples survived, returns `422` and writes NO row** — it never
fabricates a false `unsafe`.

**5. `POST .../runs/{run_id}/complete`** — closes the run, releases the per-host lock.

### `GET /v1/admin/hosts/{id}/encoder-certification/runs/{run_id}` — poll a run (admin)
```json
// 200 — in progress
{ "run_id": "<uuid>", "host_id": "<uuid>", "status": "running",
  "started_at": "2026-06-27T03:00:00Z", "progress": { "completed": 6, "total": 12 } }
// 200 — done
{ "run_id": "<uuid>", "host_id": "<uuid>", "status": "completed",
  "started_at": "2026-06-27T03:00:00Z", "ended_at": "2026-06-27T03:04:30Z",
  "certified_count": 12, "summary": { "ok": 7, "capped": 2, "unsafe": 3 } }
// 200 — failed (e.g. host went offline mid-run)
{ "run_id": "<uuid>", "host_id": "<uuid>", "status": "failed",
  "error_message": "host_lost during bench" }
```
`status ∈ {running, completed, failed}`.

### Scheduler decision rule — certification-aware session-start cap
> *Behavioral rule in the scheduler / profile-resolution path. Changes **no** request/response
> shape — `POST /v1/sessions` and `GET /v1/me/profiles` are unchanged on the wire.*

At session start, resolving the **default** profile for a launch on a target host (host + GPU +
active encoder already chosen by placement):
0. **(0041) Resolve the RUNG first.** The cap is keyed on the rung, so it cannot be evaluated
   before the launch profile's rung walk has said which rung is being started. If the cap then
   fires, the rung is re-resolved over the lower launch profile. The walk consumes no
   certification input, so this ordering cannot change which rung a given chain produces, and the
   SPT-07 probe envelope is still applied to the FINAL rung's bitrate in the single
   post-placement write.
1. Look up the latest `host_encoder_certification` row for `(host_id, gpu_index, encoder,
   stream_profile_id)`, at the bitrate that rung would actually dispatch at. A row older than a
   staleness horizon (default 7 days, tunable) counts as **uncertified**. A verdict for a
   *different* rung of the same launch profile — another codec, another resolution — is **not** a
   verdict about this launch and is never read as one.
2. **The cap:** do not default-start a profile whose certified `encode_ms_p95 > 0.70 ×
   budget_ms` (`budget_ms = 1000.0 / fps`) on the target host — equivalently, `verdict='unsafe'`
   is not a default start.
3. **Cap to the next sustainable rung** of the same resolution family, preferring an fps downshift
   over a resolution drop. `sessions.profile_id` still records the **served** rung.
4. **`capped` verdict** ⇒ start the rung but not at the top of its bitrate band, only if
   `live_write_stable = true`; if `false`, treat `capped` as `unsafe` for default-start.
5. **(#144) The row must describe THIS encode path.** A certification measures one silicon +
   driver + encode-stack combination, so a row is read only when its `encoder` **and** its
   `driver_identity` (`schema.md`, from `agent-api.md` `capacity.gpus[].driver_identity`) match
   what the target host reports now. A driver change therefore retires the caps measured before
   it, and they return as the rungs are re-certified.
6. **Uncertified / stale / unknown encoder / unknown driver identity** ⇒ no cap — today's
   tier-default behavior. Unknown is on BOTH sides: a host that reports no identity, and a row
   stored with none (every row predating migration 0078), keep matching everything, because
   dropping a cap starts a session at a rung the host may not sustain. The cap only ever *lowers*
   a default, never raises one.
7. **Explicit override wins.** An explicit `profile_id`/width/height/fps on `POST /v1/sessions`, or
   an admin force flag, bypasses the cap entirely.

---

## Storage (P5-01)

> *Additive amendment — per-user managed homes (Phase 5). DDL companion: `schema.md`
> `user_homes` + `apps.managed_home`/`home_container_path`.*

When an app has `managed_home = true`, the control plane injects one extra mount into the
app's `mounts` array at dispatch (assign **and** swap) so the user's per-(user, app) home is
bound at `home_container_path` (default `/home/quasar`). The wire shape of
`session_assign`/`session_swap_app` is untouched — the home rides in the existing opaque
`mounts` array (`agent-api.md` unchanged, by design).

Launch-path behaviour (POST /v1/sessions, additive rule only):
- managed-home app + the caller already has a live session of the **same app** ⇒
  `409 home_in_use` (single-writer per (user, app); a different app concurrently is fine).

Storage usage is **visibility-only** in this amendment: `bytes_used` is reported and
surfaced (admin + self reads below) but nothing enforces a cap. A per-user quota, if ever
wanted, is a later additive amendment (one column + one error code).

### A shared Steam library *(Amendment 53, #1001, signed off 2026-10-31.)*

> *Additive. One app field, one session field, one launch-response field, two `home_in_use`
> reasons and one migration (`schema.md` 0110). `agent-api.md` is byte-identical: the extra
> mount rides in the opaque `app.mounts` array like the managed home.*
>
> The agent treats a mount whose container target lies inside another home mount's target as no
> second home: it creates it, owned by the app user (nothing when that user's uid or gid is 0), and never seeds, measures or counts it. An
> agent before this release does not, so turn sharing on only once every host runs this release.

An admin may set `share_steam_library` on an app (`AppWrite`, `AdminApp`; default `false`).
It is refused with `400 validation_failed` on a derived tile and on a library provider app.
It takes effect only on a managed-home app; the admin editor offers it on desktop apps.

**What a sharing session mounts.** The **user's Steam app** is the one enabled, root,
`library_provider = 'steam'`, managed-home app the caller is entitled to (the warm-Steam
choice); with none, or more than one, nothing is shared and the `201` carries the notice. A
sharing launch carries, after its own managed-home mount, one more mount:

    {steam home ref}/.local/share/Steam:{home_container_path}/.local/share/Steam:rw

`{steam home ref}` is the `user_homes.ref` of the user's Steam app on the session's host. When
the user has neither a Steam home nor a Steam claim, the control plane creates its `user_homes` row and claim on the
session's host, but only when the Steam app's placement selects that host; otherwise the launch
runs without sharing, with the notice. A Steam home created this way is not seeded from the
Steam golden home, and its claim stays `reserved` until a Steam-family session runs on it. The
session's own managed-home binding (`managed_home_id`, its digest) is unchanged. The session
row records the Steam app in `shared_home_app_id`.

**Same host.** A sharing launch runs on the host of its own home. When the desktop has no home
yet and the Steam home exists, the launch is pinned to the Steam home's host if the desktop
app's placement selects it; while that host is offline or no longer enrolled the launch is
refused `503 no_host_available`, `reason: home_host_unavailable`, as a launch pinned to its own
home is (Amendment 40). The launch runs **without** sharing, and the `201` carries a `notice`
(below), when the Steam home is on a different host from the desktop's home, when the desktop
has no home and its placement does not select the Steam home's host, when the caller has neither a Steam home nor a Steam claim and the Steam app's placement does not select the launch's host, when the Steam home
needs operator review or its hold will not clear by itself, or when the caller has no Steam app.
Nothing is moved.

**One Steam at a time.** No two sessions ever mount one Steam data dir at once. A session
holds the home it mounts as a shared home exactly as it holds its own:

- the single-writer guard (launch and swap) counts a live session whose `shared_home_app_id`
  is the home-owning app. So while a sharing session is live, every Steam-family launch or swap
  (the parent and every tile) and every sharing launch of another app is `409 home_in_use`
  naming it, `reason: steam_library_open_in_desktop`. A second launch of the same desktop app
  collides on its own home first and gets the ordinary `home_in_use`, with no `reason`.
  *(Amendment 60, accreleus/quasar#1006, signed off 2026-11-08.)* A swap into a sharing app is
  refused the same way, naming the sharing session. *(Amendment 62, accreleus/quasar#1232, signed off 2026-11-09.)* The
  swapping session never counts against itself: a sharing session may swap into the Steam family
  or into another sharing app (below);
- a sharing launch is refused `409 home_in_use` while a Steam-family play session is live,
  naming it, `reason: steam_game_running` (message "Close your Steam game first.");
  *(Amendment 60.)* so is a swap into a sharing app;
- while the caller's own **parked** Steam (§Warm Steam) holds the library it is superseded, and
  the launch answers the retryable `503 capacity_exhausted` with `Retry-After`, as a family
  launch does; a released held runtime (§Warm Steam, "Park on exit") answers the same `503`.
  Once the parked session has stopped, the launch waits for its home hold to clear for the same
  bounded time as any launch waiting on a settling hold, then answers `409 home_conflict` if the
  hold has not cleared.
  *(Amendment 60.)* A swap into a sharing app supersedes the parked Steam the same way; it then
  answers `409 home_in_use` with no `reason` and the "still shutting down" message, as it does
  while a released held runtime holds the library (a swap has no `Retry-After` answer). A swap
  does not wait for a settling Steam hold: it answers `409 home_conflict` at once. A console
  auto-start supersedes the parked Steam the same way and runs again once it has stopped;
- a sharing session takes the Steam claim's pending-home hold together with its own, under one
  token; the agent's qualified terminal for the session clears both (RH05, `schema.md`);
  *(Amendment 60.)* a swap into a sharing app takes it in its swap guard transaction, under the
  target's token;
- the home-tombstone, claim-release, GC claim-cleanup and app-delete in-use checks count it too;
- when the control plane fails a sharing launch before its assignment reaches the agent, it deletes
  the Steam claim if that claim is `reserved` with no hold, no home row of the Steam family exists,
  and no live session uses it.

A `home_in_use` naming a session that is already `stopping` keeps the existing "still shutting
down" message and carries no `reason`.

When the sharing session ends, warm Steam re-warms by its existing setting
(`steam_warm_rewarm`); nothing else changes.

*(Amendment 60, accreleus/quasar#1006, signed off 2026-11-08.)* This replaces amendment 53's rule
that only `POST /v1/sessions` shares.

**Where sharing applies.** A launch (`POST /v1/sessions`), a swap into a sharing app (§Quick
switch) and a console auto-start of one (§Console mode) all share: each makes the same
single-Steam choice, claims the Steam home on the session's host in the same transaction and
lock order as its own home, and holds it. A swap or console auto-start that cannot share (the
Steam home is on another host, needs operator review or carries a hold that will not clear by
itself, there is no Steam app to share, or a Steam claim would be created on a host the Steam
app's placement does not select) runs without
the library; a launch says so in its `201` `notice`, while a swap and a console auto-start have
no response to carry one and record it only in the control plane's log. A console auto-start
goes through the launch's placement transaction, pinned to the console's host, so every rule
above for a launch applies to it.

A swap target's dispatch carries the shared mount after its own managed-home mount, as a
launch's does. The session records `shared_home_app_id` when the agent reports the swap
complete, in the commit that records the new `app_id`; until then it keeps the old app's value.
A swap away from a sharing app releases, in that same commit, this session's pending-home hold
on the Steam claim and sets `shared_home_app_id` to `null`: the agent reports the swap complete
only after the outgoing container has stopped, so the data dir it mounted is unmounted by then.
*(Amendment 62, accreleus/quasar#1232; until then such a swap was refused, naming the session
itself.)* A sharing session may swap into the Steam family or into another sharing app. The agent
starts the target only after the outgoing container has stopped and its exit is proven; a stop it
cannot prove fails the swap and starts nothing, so the library is never mounted twice. The
session's Steam hold carries over to the target instead of being released: when the target mounts
the same Steam home, as its own managed home or as its shared home, the commit keeps this
session's hold on that claim; only a Steam home the target does not mount is released.

`shared_home_app_id` on the session read (`Session`): the Steam app whose library the session
mounts, `null` otherwise. Always serialized. A client marks that app's family in use (as it does
for a live session's own family) and may render it dimmed.

`notice` on the `POST /v1/sessions` `201`: present only when the app shares and the launch runs
without the library; omitted, never empty.

```json
{ "session": { … }, "signaling": { … },
  "notice": { "code": "steam_library_not_shared",
              "message": "Your Steam library is on another host" } }
```

`message` is display text: `"Your Steam library is on another host"` when the Steam home is on a
host this launch cannot run on (the homes are on different hosts, or the desktop has no home and
its placement does not select the Steam home's host), `"Your Steam library could not be shared
with this desktop"` otherwise. A client shows `message` and never branches on it.

### `GET /v1/admin/storage/homes` — list managed homes (admin)
Query: `user_id`, `app_id`, `pending_gc` (bool) — all optional filters. Paginated like
`GET /v1/users`.
```json
{ "items": [ { "id": "…", "user_id": "…", "app_id": "…", "host_id": "…",
  "username": "mike", "app_name": "Steam", "host_name": "gpu-host-1",
  "provider": "volume", "ref": "quasar-home-…", "bytes_used": 123456789,
  "created_at": "…", "last_used_at": "…", "gc_after": null } ], "next_cursor": null }
```

**Resolved names (`username`, `app_name`, `host_name`) — additive, nullable.**
*Additive amendment: three new fields on the storage-home object. Nothing existing changes
shape; a client that ignores them behaves exactly as before.*

Each is the human-readable name of the entity named by the id beside it —
`users.username`, `apps.name`, `hosts.node_name`, i.e. the same column the admin Users,
Apps and Hosts surfaces already display, so the storage listing agrees with them. They exist
because an operator reading this list cannot tell whose home is holding 249 GB from a
truncated UUID.

**All three are nullable, and that is not an oversight.** `user_id`, `app_id` and `host_id`
are themselves nullable: a home routinely **outlives** the user, app or host it belonged to
(the owning columns are `ON DELETE SET NULL`), and such a row **must stay in the listing** —
its bytes are still on disk, and an orphaned home is exactly what an admin opens this page to
find. So the name is resolved with an outer join and comes back `null` whenever the
referenced row is gone or the id was never set. Dropping the row instead of nulling the name
would hide the very storage the endpoint exists to account for. A client must render a
missing name as an explicit placeholder (the id, or a dash), never treat it as an error.

**The ids remain authoritative.** Names are display-only and are not unique, not stable
across a rename, and not resolvable back to a row. `DELETE /v1/admin/storage/homes/{id}` and
every other action key off the ids, which are still present on every item.

### `DELETE /v1/admin/storage/homes/{id}` — tombstone a home (admin)
Marks the home for GC (`gc_after = now()`); the janitor reaps the backing store
asynchronously. `202` accepted; `404` unknown; `409 home_in_use` if a live session of that
(user, app) currently mounts it.
Under RH05 claim enforcement this also blocks that user's launches of the
canonical app and derived tiles with `409 home_conflict` until confirmed reap
(after the existing 24-hour grace) or audited operator repair (#347). Data is
not moved, merged or deleted by a later launch.

### `GET /v1/me/storage` — the caller's own usage
```json
{ "items": [ { "app_id": "…", "app_name": "…",
  "bytes_used": 123456789, "last_used_at": "…" } ] }
```
Owner is the bearer identity.

### Agent storage GC (#175 amendment — signed off 2026-06-12)

> *Backing-store reaping for tombstoned homes. The control plane tombstones a `user_homes`
> row (`gc_after = now()`) but cannot remove the home's backing store — it has no host/docker
> access (invariant #1). So the **node-agent pulls** the reapable homes on its own host,
> removes the docker named volume / local directory host-side, and confirms the ids, which is
> what hard-deletes the row. This is a **new additive HTTP surface; the agent WebSocket
> contract (`agent-api.md`) is byte-identical** — no new WS message.*

**Authentication (not a user bearer token).** These two endpoints authenticate the calling
*node-agent*, not a user. The agent presents:
- `Authorization: Bearer {node_secret}` — the per-node secret issued at enrollment (the same
  credential the agent uses to reconnect over `/agent/ws`).
- `X-Quasar-Node: {node_name}` — the agent's stable node name.

The control plane looks up the `hosts` row by `node_name` and verifies `node_secret` against
`hosts.node_secret_hash` using the **same `hex(sha256(secret))` scheme** the agent WS reconnect
uses (constant-time). The resolved `host_id` scopes every query — an agent can only ever see
and reap homes pinned to its own host. Any failure (missing/empty headers, unknown node, bad
secret) → `401 unauthorized`; the response never distinguishes which.

#### `GET /v1/agent/storage/gc-pending`
Returns up to 100 homes pinned to the calling agent's host that are ready for backing-store
reaping: `gc_after IS NOT NULL AND (user_id IS NULL OR gc_after + interval '24 hours' < now())`.
*(Amendment #92, 2026-09-04:)* the 24h grace exists so a launch can revive a tombstoned home
(`EnsureHome` clears `gc_after`); an **orphaned** home — `user_id IS NULL`, its `users` row
deleted (`ON DELETE SET NULL`, migration 0009) — can never be revived, so it is reapable at
once. The same predicate guards `gc-confirm`, so a row is never offered and then refused. Host-unpinned
(`host_id IS NULL`) tombstones are never returned here — no agent owns them; the control-plane
janitor row-deletes those directly.
**RH05 semantic amendment:** once claim enforcement is active, launch, swap
and local launch never revive a tombstone, including during the 24-hour grace.
The grace remains a minimum delay before agent reaping; its former revival
purpose is superseded. A null-host tombstone remains blocked until audited
repair (#347), because agent `gc-confirm` cannot attest its backing store.
```json
{ "homes": [ { "id": "…", "provider": "volume", "ref": "quasar-home-…" } ] }
```
`provider` is `"volume"` or `"local"`; `ref` is the docker volume name or the absolute host
directory path. The list is a hint, not a lock — an empty list is the steady state.

#### `POST /v1/agent/storage/gc-confirm`
Body: `{ "home_ids": ["…", …] }`. For each id the control plane hard-deletes the row **only**
if it is still a past-grace tombstone on the calling host:
```sql
DELETE FROM user_homes
WHERE id = $1 AND host_id = $callingHost
  AND gc_after IS NOT NULL AND (user_id IS NULL OR gc_after + interval '24 hours' < now())
```
This guard makes a confirm a **no-op** for a home that was *revived* (a launch cleared
`gc_after` between the agent's pull and its confirm) or *relocated* to another host — the
live row survives, and the agent's reap of a now-stale backing store is harmless (its reap is
idempotent). Response:
Under RH05 claim enforcement the revival arm above is unreachable: no launch
may clear `gc_after` after tombstoning. The host/age guard remains for older
in-flight work, and the claim CAS rule below governs ownership release.
```json
{ "deleted": 2 }
```
`deleted` is the count of rows actually removed (≤ `home_ids` length).

---

## Derived tiles (Steam library discovery, Phase 3)

> *Additive amendment (migration 0044), requires Opus + explicit human sign-off — it also carries
> the `AppKind` widening. DDL companion: `schema.md` `apps.parent_app_id` / `origin` /
> `library_provider`, `apps_derived_shape_ck`, `apps_parent_external_uk`. It sits here, beside
> §Storage, because everything that is hard about it is a **storage** question.*

A **derived tile** is an `apps` row with `parent_app_id` set. It carries **identity and
presentation only** and borrows **everything executable** from its parent at launch.

| Lives on the tile | Resolved from the parent at launch |
|---|---|
| `name`, `description`, `kind`, `cover_url` / `hero_url` | `image` / `runtime_spec` / `runtime_preset_id` |
| `external_source`, `external_id`, `origin` | `managed_home`, `home_container_path`, and the user's home |
| `enabled`, `default_profile_id`, `profile_policy` | `default_vram_mb`, `default_encode_slots` |
| favourites, entitlements | `default_width` / `height` / `fps` / `bitrate_kbps`, and the mounts |

> **Amendment 22 — a derived tile also needs its parent's entitlement (#497, part of #484),
> signed off by the operator on #497 (2026-10-09). It changes who can see and launch a tile.**
> A tile's entitlements still live on the tile, but a caller needs an entitlement to the tile
> **and** to its parent provider app, the same way the tile's and the parent's `enabled` are
> ANDed at launch (`parent_app_disabled` below). The rule holds wherever the entitlement
> predicate (§6.3) is read: `GET /v1/apps`, `GET /v1/apps/{id}`, `GET /v1/me/highlights`,
> `PUT /v1/me/favourites/{app_id}`, the launch-profile menu, `POST /v1/sessions` and
> `POST /v1/sessions/{id}/swap`. So restricting the provider app (the entitlement-mode route) or
> revoking a user from it (`DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}`)
> withdraws every tile discovery granted, at once; restoring access brings them back. The tiles'
> own `granted_by='provider'` rows are not touched, and discovery keeps scanning the homes of
> users not entitled to the parent, so their tiles are current when access returns. The refusals
> are the existing ones: absent from the list, `404` on read, `403 forbidden` on favourite,
> launch and swap. An entitlement change, including this parent rule, gates new launches, swaps
> and visibility only: a session already running, and reconnects to it through
> `POST /v1/sessions/{id}/signaling-token`, are not ended by it; an admin stops such a session
> from the session console (`DELETE /v1/sessions/{id}`). *(That sentence is superseded by
> amendment 23, below.)*
> It also adds `409 provider_enabled` to `DELETE /v1/apps/{id}` (§Library).
> Turning library discovery on after the provider app's `library_provider` was cleared still
> creates a fresh provider app open to `all`; the restriction stays on the cleared app. Backed by
> `openapi.yaml` (the `DELETE` `409`); no `schema.md` shape change, no migration.

> **Amendment 23 — a session ends when its owner loses access to its app (#503), signed off by
> the operator 2026-10-10. It changes behaviour; no shape changes.** A session whose owner is
> no longer entitled to the app it runs is stopped: immediately by the admin routes that
> removed the access, and otherwise by the control plane's periodic entitlement sweep, within
> about the sweep interval (30 s).
> - **Immediately:** `DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}`, and the
>   entitlement-mode route with `user` or `none`, stop the sessions they left unentitled before
>   they answer. Through amendment 22's parent rule, either one on a provider app also ends
>   sessions on its derived tiles.
> - **By the sweep:** every other loss of entitlement, whoever removed it. That covers the
>   library sync revoking a provider row (a title uninstalled, an ignore rule), a swap that
>   completes into an app revoked while it was in flight, and anything a route's stop missed.
> - **A swap that never resolves:** while a swap is in flight the session row still names the
>   old app, so the sweep cannot tell what the agent runs. A swap still unresolved after
>   2 minutes, or in flight when the control plane restarted, ends the session with
>   `session_stop` `reason: "error"`, whatever its owner is entitled to.
> - **Who is stopped:** the entitlement predicate (§6.3), keyed on the **session owner** with
>   no role arm, so an admin's own session ends too. A user still covered by another row keeps
>   their session: revoking the `all` row does not stop a user who holds a personal grant. A
>   session whose owner is still entitled is left running.
> - **How:** the session goes `stopping` and the agent gets `session_stop` with
>   `reason: "entitlement_revoked"` (`agent-api.md`); a route does not wait for the ack. A stop
>   the agent did not take is re-sent on its next heartbeat (`agent-api.md` §Reconnection &
>   reconciliation); that holds for every stop reason.
>   *(Amendment 24: the session read carries the reason as `stop_reason`,
>   §`GET /v1/sessions/{id}`.)*
> - **No reconnect:** `POST /v1/sessions/{id}/signaling-token` answers
>   `409 session_not_reconnectable` for the stopped session, as for any other. A token minted
>   earlier can no longer be consumed either: `/v1/signal` refuses a `stopping` session like a
>   terminal one (close `4404`, `signaling.md`).
> - **Audit:** the `app.entitlement.revoke` and `app.entitlement.set_mode` activity rows gain
>   `sessions_stopped` and up to 50 `stopped_session_ids`. A stop made by the sweep has no
>   acting admin and writes no activity row.
> - **If a route's stop fails:** the route still answers its normal `204` / `200`, because the
>   access is removed and a retried request would not sweep again. The activity row carries
>   `sessions_stop_failed: true` and the sweep stops what is left. The flag is also set when a
>   session went `stopping` but its `session_stop` could not be queued for the agent; that
>   session is still counted and listed, and the heartbeat re-send delivers the stop.
> - **What does not trigger it:** mode `all` stops nothing. Disabling an app (`enabled`,
>   `parent_app_disabled`) is not an entitlement change and still gates launches only.
>
> No `openapi.yaml` or `schema.md` change, no migration.

The tile contributes exactly one thing to execution: an environment override,
`STEAM_STARTUP_FLAGS = "-bigpicture -applaunch <external_id>"`, merged over the parent's
`runtime_spec.env` at dispatch. **Merge order is parent first, tile second, tile wins** — the same
rule UI-P3 established for runtime presets. The flag string is composed server-side from a fixed
template and the already-validated `external_id`; it is never concatenated from stored free text,
and the template is not operator-editable.

**The tile's own resource columns are never read.** Admission resolves `default_vram_mb` and
`default_encode_slots` from the **parent**. This is not cosmetic: `cb97bfb` is a live incident in
which omitted create fields zeroed encode slots and bypassed admission entirely, and a tile created
by a background job (Phase 4) is precisely the shape that incident took.

### The rule that must not be broken

**Every guard, lock and placement decision keyed on an app's identity for a STORAGE purpose is
keyed on the tile's home-owning app, not on the tile.** The tile does not own a home; it borrows
its parent's:

```
homeAppID(app) = app.parent_app_id ?? app.id
```

Missing one site is not a cosmetic bug. The single-writer guard exists because **two Steam clients
on one `steamapps` tree is a documented corruption class** — a mid-write Steam death marks the
install unclean and forces a full checksum re-verify on next boot. A guard keyed on the tile
returns "not in use" for a session that is actively writing.

The same substitution applies to the **tombstone** guard on `DELETE /v1/admin/storage/homes/{id}`
(§Storage): its `409 home_in_use` must see a live derived-tile session as using the parent's home,
or an admin can tombstone a home that a running session is writing to. That is a data-destruction
path, and it is the one where a wrong guard fails **silently**.

### Launch behaviour: three `409`s

All three apply to **`POST /v1/sessions` and `POST /v1/sessions/{id}/swap` alike** — a swap is a
launch of a different app into a live session, so a rule that only guarded the launch would be
defeatable in two requests.

**`409 home_in_use`** — *not a new code (P5-01), but it now keys on the home-owning app and its
body carries `session_id`.*

- With a session of the **parent** live, **every** derived tile is refused.
- With **any** derived tile live, the **parent** (the Launcher tile) is refused, as is every
  sibling tile.
- **It is one lock, held by the parent app's home**, and the Launcher tile is simply its most
  visible holder.

```json
// 409
{ "error": { "code": "home_in_use",
             "message": "Steam is already running",
             "session_id": "…" } }
```

`session_id` is **omitted, never emitted empty**, when the guard fired but could not name the
conflicting session — so a client branches on its presence and never renders a link to nowhere.
Nesting an extra field inside the error object is the existing idiom (`live_sessions` on
`restart_required`), not a new envelope shape.

> **The client requirement, and it is not optional polish.** Keeping the Launcher tile visible
> (rather than hiding the provider app after discovery) makes this lock **user-visible for the
> first time**. From the user's side they clicked a *game* and were told a *different app* is in
> the way, so a raw error toast reads as a bug.
>
> 1. Render it as **"Steam is already running — go to your session"**, with a link built from
>    `session_id`. Not a generic launch failure.
> 2. Name the **Launcher tile** — what the user sees in their library — **not** a parent app id.
> 3. While a session backed by the parent home is live, the client *should* mark the rest of that
>    family blocked rather than let the user discover it by clicking. It has what it needs: the
>    live session's `app_id` and each tile's `parent_app_id`. **This is a presentation nicety. The
>    enforcement is this `409`** (invariant #6: a client-side gate is never the access control).
>
> Switching games *inside* a live session is the desirable end state and is future work; it is not
> smuggled in here.

*(Amendment 53, #1001, signed off 2026-10-31.)* The lock also covers a session that mounts the parent's home as a shared home
(§Storage, "A shared Steam library"): while a sharing session is live the whole family is
refused, naming that session, with `reason: steam_library_open_in_desktop`. A client renders it
as "Your Steam library is open in the desktop. Close the desktop first." and, as for a live
family member, may mark the family blocked from `Session.shared_home_app_id`.

**`409 home_not_provisioned`** — *new.*

RH05 canonical claim conflicts, including a tombstoned parent home, take
precedence and return `409 home_conflict`; see the RH05 claim amendment below.

A derived tile **provisions nothing**. The launch path resolves the home read-only: it requires a
live `user_homes` row for `(caller, parent, host)` and **never creates one**. A create-on-miss here
would be the worst possible behaviour — an empty directory is provisioned, the game is not in it,
Steam boots into a library with nothing installed, and the session reaches `running` looking
healthy. The same upsert would also **un-tombstone** a home an admin had just marked for reaping.

```json
// 409
{ "error": { "code": "home_not_provisioned",
             "message": "launch Steam once on a host to create your library, then try again" } }
```

The message names the **parent app**. This is checked **before placement**, and **no `user_homes`
row is written** on this path.

> **On a swap the constraint is narrower, and this is the one place the two endpoints genuinely
> differ.** A swap is pinned to the **live session's host** and has **no placement step**, so
> there is nowhere to re-pin it to: the parent's home must exist **on that host**. A tile whose
> library lives on a *different* host is refused here even though launching it directly would
> succeed, because the launch path resolves the home host and pins there. The remedy is therefore
> "launch it directly", not "try again".
>
> This returned `500 internal` until a review caught it: the sentinel survived the wrap and only
> the mapping was missing, so an ordinary, user-correctable condition was reported as a server
> fault — and the contract documented the code on the launch path only, so **both sides were wrong
> about a reachable state**.

**`409 parent_app_disabled`** — *new, and a behaviour change ruled in at review.*

**A tile's own `enabled` and its parent's `enabled` are ANDed at launch.** Launching or swapping
into a derived tile whose **parent** is disabled is refused, and the message **names the parent**.

> **This deviates from the implementation spec's field table, deliberately, and the contract is
> the durable artifact.** That table lists `enabled` under *"lives on the tile"*, which reads the
> other way. It says which **row** a field is read **from**; it does not say the parent's
> `enabled` is irrelevant. **A derived tile has no independent existence** — image, runtime,
> mounts and home are all the parent's — so launching a tile **is** running the parent, and
> `enabled = false` on an app in this system means *"stop this from running"*. Stated here so
> nobody re-litigates it from the table.

Before the fix this demonstrably did not hold: a reviewer verified empirically that with the
parent `enabled = false` the tiles **still launched** — dispatching the disabled parent's image,
against the disabled parent's home, with no error. An operator taking Steam out of service over a
bad image tag, a mid-upgrade window or an incident would have had every game tile keep running
that exact image, with nothing in any UI warning them, because the tiles are separate rows and
they still look enabled. That is the inverse of a kill switch.

```json
// 409
{ "error": { "code": "parent_app_disabled",
             "message": "this game is launched through \"Steam\", and that app is currently disabled — ask an operator to re-enable it" } }
```

- **The tile is not modified and still appears in the caller's library.** Its own `enabled` is
  untouched and `GET /v1/apps` still lists it, so a client **cannot pre-empt this** from the app
  object. Disabling a parent is not a bulk edit of its children, and re-enabling it restores every
  tile at once — which is the point of a kill switch.
- **Its own code, not the generic `conflict`**, on the same reasoning as `home_not_provisioned`:
  the remedy is an action on a **different app**, by **somebody else**. A client cannot derive
  "ask an operator to re-enable Steam" from a message string it is not allowed to parse, and the
  refusal is emphatically not the caller's fault.
- **The parent's name rides in the `message`, not in a structured field**, and unlike
  `home_in_use`'s `session_id` that asymmetry is deliberate. `session_id` exists because a client
  turns it into a **link** and must branch on its presence; this has no client action attached —
  there is nothing to navigate to. A field nobody consumes is contract surface with no purchase.
  The message is human-readable and forwardable; **it is not a machine-readable channel and must
  not be parsed.**

### Placement: a hard pin, not an affinity

A derived tile is placed with a **hard host constraint** — the host holding the caller's home for
the parent app, resolved pre-schedule and passed through the **existing** pin mechanism, so this
adds no placement machinery. If no such host exists, the launch fails with `home_not_provisioned`
above, **before** placement.

**This is deliberately stricter than the existing locality preference**, which is only a sort key
and loses to a free host. A derived tile cannot fall back to a free host and will refuse where a
normal app would have run. That is the correct trade: **a session that refuses to start is
recoverable in one click; a session that silently creates a second empty Steam library is a
support ticket and a wasted disk.** It also means the pin behaves identically under either
placement policy, so an operator never has to change one to make this correct.

### Shape rules on the write path

`AppWrite` accepts `parent_app_id` (tri-state on patch: absent = unchanged, explicit `null` =
clear, uuid = set) and `library_provider` (absent = default/unchanged, explicit `""` = a deliberate
un-marking). It does **not** accept `origin`.

A row with `parent_app_id` set must satisfy, at the handler and again at the database
(`apps_derived_shape_ck`):

| rule | why |
|---|---|
| `runtime_spec = '{}'` | the merge happens at launch, so a parent edit reaches every tile with no re-sync. A validated lab-host experiment hardcoded a host path into a tile's `runtime_spec.mounts`; the `CHECK` is why that cannot ship |
| `managed_home = false` | the tile borrows a home, it does not declare one. The single-writer guard must read the **parent's** `managed_home`, or it does not fire for derived tiles at all — the exact inverse of its purpose |
| `runtime_preset_id IS NULL` | a preset is container configuration, and the tile contributes none |
| `library_provider = ''` | a tile cannot itself be a provider |
| `external_source <> '' AND external_id <> ''` | the tile is nothing without the title it names, and `external_id` carries the injection grammar |

`parent_app_id` must name an app that is **not itself derived**: one level, never a chain.
`apps_parent_external_uk` makes one tile per `(parent_app_id, external_source, external_id)`
**fleet-wide** — a duplicate is `409 conflict`, and it is what keeps the catalogue bounded by the
union of installed titles rather than by users × titles.

**Deleting a parent that has derived tiles** is refused with `409` listing them, unless the request
explicitly opts in — mirroring the existing in-use `409` pattern. The FK cascade is the integrity
backstop underneath that confirmation, not the primary UX.

**Every one of those rules answers `4xx`, never `500`.** `apps_derived_shape_ck` maps to
`400 validation_failed` and `apps_parent_external_uk` to `409 conflict`, each naming what the
operator can fix. A `CHECK` violation reaching a client as `500 internal` is a lie: the request is
malformed, the server is not.

Two rules the database **cannot** express as a row `CHECK` are enforced at the handler and answer
`400`:

- **`parent_app_id` must name an existing app that is not itself derived.** Home resolution
  substitutes the parent **exactly once**, so a grandchild would resolve its home to a *tile*,
  which owns none.
- **`library_provider` may not be set on a derived tile** — evaluated against the **effective
  patched-or-stored** shape, not the request alone, so a two-request path cannot assemble a state
  that a single request would be refused for.

**`origin` is read-only and is deliberately not on `AppWrite`.** An admin create is `'manual'` by
construction; only a library-discovery sync writes `'discovered'` (**Phase 4's reconciler does, since
migration 0045**), so the write path buys no capability anything needs.

**What settles it is that BOTH relabel directions are footguns under `apps_parent_external_uk`**,
and it is worth stating because the first instinct is that only one of them is:

- Relabelling a discovered tile `'manual'` — the obvious *"stop the reconciler managing this"*
  move — does not stop it. The tile still occupies its `(parent, source, appid)` slot, so a
  reconciler reading it as *"not mine, therefore missing"* **cannot re-create it either**: a
  resurrection loop with no visible cause. The specified way to suppress a tile is the
  `library_appid_rules` Ignore rule, which is durable and idempotent across every sweep.
- Hand-creating a tile pre-labelled `'discovered'` so a sweep adopts it has the **same root cause**
  from the other side.

The field being unwritable removes both. It also matches this API's standing rule for provenance:
`entitlements.granted_by` is likewise never client-settable, and `favourite` is resolved rather
than assertable.

> **The enforcement is `DisallowUnknownFields()`, not a field-specific rejection branch, and the
> error message reflects that.** Because `origin` is simply absent from `AppWrite`, sending
> `{"origin": "discovered"}` to `POST /v1/apps` or `PATCH /v1/apps/{id}` is
> **`400 validation_failed` with the generic malformed-JSON-body message** — the same answer any
> unknown key on this shape gets — rather than a message naming the field. A client author
> debugging a `400` here should look for a stray `origin` in the body, not for a validator. On
> both verbs the request is rejected *whole*: no app row is created, and no stored value is
> touched.

### Deleting a provider app

`DELETE /v1/apps/{id}` gains a **second** refusal, mirroring the existing refuse-if-in-use pattern
and reusing the generic `conflict` code rather than adding one. Deleting an app that has derived
tiles is `409` **unless** the caller opts in with **`?delete_derived=true`**, because
`apps.parent_app_id` **cascades**: the delete would silently take every derived tile with it, and
each tile's `app_artwork` and `user_app_favourites` rows with those.

```json
// 409
{ "error": { "code": "conflict",
             "message": "this app has derived tiles that will be deleted with it — re-send with ?delete_derived=true to confirm",
             "derived_tiles": [ { "id": "…", "name": "Portal 2" }, … ] } }
```

**The body lists the tiles; it does not count them.** The point of a confirmation is that the admin
sees *what* they are about to destroy, and "12 tiles" is not that. The list is capped, and an empty
array means the tiles could not be listed — never that there are none, since otherwise this `409`
would not have been raised. Only the exact string `"true"` opts in, so a typo (`"1"`, `"yes"`,
`"TRUE"`) refuses rather than deletes.

---

## Library discovery (Steam library discovery, Phase 4)

> *Additive amendment (migration 0045), requires sign-off. Seven routes and one settings field;
> no existing shape, status code, endpoint or behaviour changes, and no new error code. DDL
> companion: `schema.md` `library_scans`, `library_observations`, `library_appid_rules`, and
> `instance_settings.library_discovery_enabled`. **`agent-api.md` is byte-identical.** It sits
> here, after §Derived tiles, because everything it produces is a derived tile.*
>
> *Extended by the **force-scan** follow-on (additive, admin-gated, requires sign-off, no
> migration): one route, `POST /v1/admin/library/scan`, plus the on-enable janitor nudge on
> `PATCH /v1/admin/settings` and the agent's 60s poll cadence. **`agent-api.md` is still
> byte-identical.** See the amendment block above.*

Discovery is the job that turns *"this user has Portal 2 installed under their Steam home"* into a
derived tile plus a `granted_by='provider'` entitlement, and back again when they uninstall it.
It runs on a schedule, it publishes automatically, and it is off until an operator turns it on.

### Where it runs, and why it is not a WebSocket message

The control plane never touches a host filesystem (architecture invariant #1) — that is the
reason `/v1/agent/storage/gc-*` exists at all — and on a real deployment the homes root is
bind-mounted only into the node-agent container. **So discovery runs agent-side or it does not
run**, and the only open question was which channel carries it.

It reuses the **#175 pull channel shape**, and therefore **`agent-api.md` is byte-identical**: a
new additive HTTP surface, not a WebSocket-message change. The alternative — a new `agent-api.md`
message — would have cost a frozen-interface sign-off and a `quasar-client` pin bump, and bought
nothing: discovery is not latency-sensitive, it is idempotent, an in-flight scan is a **database
row** rather than state on a socket, and `spawn_gc_reaper` is the existing precedent for exactly
this shape. The pull model survives an agent reconnect for free, because there is nothing to
correlate across the gap.

### The agent pull channel

**Authentication is the node-secret scheme, not a user bearer token** — identical to
§Agent storage GC, and deliberately not a second implementation of it. The agent presents
`Authorization: Bearer {node_secret}` plus `X-Quasar-Node: {node_name}`; the control plane
verifies against `hosts.node_secret_hash` with a constant-time compare, and the resolved
`host_id` scopes every query, so an agent can only ever see and report scans for its own host.
Any failure ⇒ `401 unauthorized`, never distinguishing which. `/v1/agent/` is already exempt
from the HTTPS redirect.

#### `GET /v1/agent/library/scan-pending`
Claims up to 50 pending scans for the calling host (`FOR UPDATE SKIP LOCKED`, so two agents
polling simultaneously get **disjoint** sets rather than blocking on each other) and returns the
job payloads.

```json
{ "scans": [ {
    "scan_id": "…",
    "root_path": "/mnt/user/appdata/quasar/homes/…",
    "relative_roots": [".local/share/Steam/steamapps", ".steam/steam/steamapps"],
    "max_entries": 512,
    "max_manifest_bytes": 1048576
  } ] }
```

`relative_roots` and the two bounds are **control-plane-supplied**, not agent constants, so a
bound can be tightened without an agent release. An empty list is the steady state and is also
what the endpoint returns when the feature is switched off — the switch is re-read **here** as
well as in the scheduler, because the scheduler is what stops rows being *created* and this is
what stops an already-queued row being *handed out* after an operator turned discovery off.

**Poll cadence is not scan cadence, and the contract should not let anyone conflate them again.**
The agent polls this endpoint every **60 seconds** (it shipped at 6h, which was the defect: two
independent six-hour timers stacked into a twelve-hour worst case before a single tile appeared).
A poll is **one indexed query** against `library_scans` scoped to the calling host, returning an
empty list almost always; the expensive half — the filesystem walk over every user's home — is paced
entirely by the control plane's `QUASAR_LIBRARY_SCAN_INTERVAL`, unchanged. Polling faster therefore
buys queue latency and costs nothing that matters, and it is **agent behaviour, not wire shape**:
the payloads, bounds, claim semantics and node-secret auth here are untouched, which is why
**`agent-api.md` remains byte-identical** and no client pin moves. The 60s figure is the current
agent's cadence rather than a wire guarantee — a client must not derive a deadline from it — but
`POST /v1/admin/library/scan` is only useful *because* of it: a "scan now" button in front of a
six-hour poll would have made an operator wait six hours for their own button.

`root_path` is control-plane-supplied and the agent **validates containment against its own
configured homes root before walking it**. A path outside that root is refused and reported as an
error, never walked: the agent does not trust the control plane with a filesystem path any more
than it would trust a client.

#### `POST /v1/agent/library/scan-report`
Body:

```json
{ "scan_id": "…", "ok": true,
  "entries": [ { "external_id": "620", "name": "Portal 2",
                 "install_dir": "Portal 2", "size_on_disk": 0, "state_flags": 4 } ] }
```

`{ "ok": false, "error": "…" }` reports a failure — a refused path, no configured home root, a
walk that could not complete. **A failed scan changes nothing but its own row.** Revocation is
driven by *absence*, and absence is exactly what a transient error looks like, so "reconcile
whatever entries did arrive" would make a partial walk indistinguishable from a user uninstalling
their library. `entries` and `error` are both optional on the wire (the agent omits whichever is
empty); an absent `entries` on an `ok: true` report is a legitimate "this user has nothing
installed" and is reconciled as such. *(Amendment 25, below: over a known library an empty
report removes nothing.)*

Response is `{ "accepted": true }`. `404 not_found` for a scan the calling host does not own —
**indistinguishable from one that does not exist, deliberately**, since a `403` would confirm the
existence of another host's scan id to anyone holding one valid node secret. `409 conflict` for a
scan that is not currently claimed, which is where a duplicate report after a successful
reconcile lands.

Accepting a report runs reconciliation **in one transaction** with marking the scan reported:
observations are upserted, the ones this scan did not list are marked missing and pruned only
once a second scan agrees *(amendment 25, below)*, the suppression ladder
is evaluated **once**, tiles are created for what publishes, tiles are disabled and their provider
entitlements revoked for what suppresses, and the scanning user's provider entitlements are
granted and revoked. Tile creation and the first entitlement commit **together**, because
auto-publish means they are no longer separated by an admin decision and a tile that exists
without its entitlement is a window in which a user sees nothing where the feature just claimed
to add something.

**This is the first thing that ever writes `entitlements.granted_by='provider'`** — a value
Phase 2 put in the `CHECK` and deliberately left unwritten, which is why there is no `ALTER` here
and why revoking one was already a working path the day the first appeared. Phase 2 also left
`source_ref` as free-form provenance "for a Phase 4 grant"; the value it now carries is
**`library:<external_source>:<external_id>`** — e.g. `library:steam:620`. It is provenance for a
human reading a row, not a key anything joins on. `granted_by='admin'` rows are **never** touched
by the sync in either direction: an operator's grant survives an uninstall, because an admin said
so and a filesystem did not.

> **Amendment 25 — a game leaves the library only when a second scan agrees (#521), signed off
> by the operator 2026-10-10. It changes behaviour; no shape changes.** A successful, non-empty,
> uncapped report can still omit an installed game, typically one whose library sits on a mount
> that was away for a moment, and one scan cannot tell that from an uninstall.
> - **One miss changes nothing a user can see.** The observation is marked missing. The tile,
>   the `granted_by='provider'` entitlement and a running session stay as they are.
> - **A second miss removes it.** A later successful scan of the same user, provider app and
>   host that also omits the game, and was queued at least one scan interval after the mark,
>   prunes the observation and revokes the entitlement; amendment 23's sweep then ends a
>   running session of it. The mark is stamped at report time. The following scheduled scan is
>   queued one interval after the marking scan was queued, which is short of the mark by the
>   time the agent took to report, so that scan prunes nothing. The scan queued two intervals
>   after the marking scan qualifies when the interval is unchanged. A scan that falls short
>   deletes nothing and leaves the mark where it is.
> - **A "scan now" pressed sooner does not count.** `POST /v1/admin/library/scan` still
>   bypasses the scheduler's pacing, but a scan it queues less than one interval after the mark
>   neither confirms the mark nor moves it: two scans a second apart would both miss a mount
>   that is away for that second. One queued an interval or more after the mark confirms it
>   like a scheduled scan.
> - **A scan that lists the game again clears the mark**, so a later miss starts over.
> - **A scan that cannot speak for the game does neither.** An `ok:false` report, an empty
>   report over a known library and a report at `max_entries` (for the games it does not list)
>   neither confirm a mark nor clear it.
> - **Cost:** an uninstalled game is marked by the first scan that misses it and leaves on the
>   second scheduled scan after that mark.
> - **Per host:** a user with the game on two hosts keeps it until each host's own scans have
>   confirmed it gone, as before.
> - **What it does not cover:** a library that stays out of the scan's reach across both scans
>   (moved past the discovery depth or behind a symlink) is still read as uninstalled, and so is
>   a mount still away at the confirming scan, about two intervals after the marking scan was
>   queued, on that scan rather than on the miss itself.
>
> No route, status code, field or error code changes: `LibraryStatus.recent_scans[].revoked` is
> counted by the scan that confirms. **`agent-api.md` is untouched**; the agent's report is the
> one it already sends. Backed by `schema.md` (`library_observations.missing_since`, migration
> 0102); `openapi.yaml` changes only the two descriptions that stated the one-scan prune; no
> path, field, status or schema changes.

### The agent never learns a user

**There is no user id, no username and no user-derived field anywhere in either direction.** The
job is a scan id, an opaque path and two bounds; the report is a scan id, a flag and a list of
installed titles. The `scan_id → (user, app, host)` mapping lives in `library_scans` and is
resolved on receipt.

This is `agent-api.md`'s **P2-01 verdict — that per-user concerns never reach the agent** —
honoured literally, and it is a **guarantee of this interface**, not an implementation detail that
happens to hold today. A change to these two payloads that put a user on the wire would be the
wrong change even though the JSON would still validate.

### PII: a key allow-list, and a report shape with nowhere to put a person

Every `appmanifest_*.acf` carries **`LastOwner`, a SteamID64** — a persistent, globally unique,
externally resolvable identifier for a real person's Steam account.

**Rule: `LastOwner` is never read, never logged, never transmitted and never persisted.** The
mechanism is two independent things, and both are part of this contract:

1. the agent parses with a **key allow-list** — `appid`, `name`, `installdir`, `SizeOnDisk`,
   `StateFlags`, everything else discarded at parse time. An allow-list and **not** a denylist,
   because Steam adds keys over time and a denylist leaks every future key by default;
2. the report entry has **exactly those five fields**, so there is nowhere for a sixth value to
   travel even if the parser were wrong.

**Two of the five have no consumer, and this is the place that says so** rather than leaving a
reader to assume they are populated for some other purpose. `install_dir` and `size_on_disk` are
**collected, not used**: `install_dir` existed to feed launch verification, which was dropped, and
`size_on_disk` was never consumed by anything. They stay because narrowing a PII containment
allow-list buys nothing, while widening it later means re-touching the one piece of code whose job
is to touch as little of the manifest as possible. `state_flags` is likewise unread — on the live
capture it was `4` for all five Valve tools **and** for three of the four real games, so nothing
branches on it.

**`name` is retained deliberately** and its importance went *up*, not down: it is the tile title
and it is **half of the denylist key** below, so it is load-bearing for correctness. It is a game
title, not a person.

**The second-order PII, said out loud.** `library_observations` and the provider-written
`entitlements` rows are together **a per-user record of which games a person has installed**. That
is inherent to the feature, admins can see it by design — the entitlement UI and the "Seen, not
published" read both expose it — and it is **new**: nothing in Quasar recorded a per-user game
inventory before this phase. It is only appids and titles, and it cascades away with the user, but
it is worth naming rather than discovering. Note also that observations record **every** appid
including suppressed ones (that is what makes a wrongly-suppressed game recoverable), so the
per-user inventory is complete rather than filtered.

### The suppression ladder

On the live box **5 of 9** manifests were runtimes rather than games (Proton Experimental, Proton
Hotfix, two Steam Linux Runtimes, Steamworks Common Redistributables), and **no structural field
distinguishes a tool from a game** — `StateFlags` was `4` for all of them and for most of the real
games too. So filtering is on the two values the parser must extract anyway, in two layers over
one decision, evaluated per observed appid, **first match wins**:

1. an `allow` rule exists → **publish**;
2. an `ignore` rule exists → **suppress**;
3. the built-in denylist matches the appid **or** a case-insensitive name prefix → **suppress**;
4. otherwise → **publish**. This is the default, and it is what "auto-publish" means;
5. *(only when `QUASAR_STEAM_APPDETAILS_LOOKUP` is on)* Valve's store says this appid's `type` is
   not `game` → **suppress**.

**Rung 1 above rung 3 is what makes a wrongly-denylisted game recoverable without a release**, and
rung 2 above rung 4 is what makes an operator's Ignore stick. **Rung 5 is appended, never
substituted**: it is consulted *only* for appids rungs 1–4 would publish and *never* for one an
operator's rule decided, so turning it on cannot override a rule an admin wrote, and a Valve
outage, a rate-limit or an unrecognised appid degrades to "the denylist alone decided" — which is
the default behaviour anyway. An appid the store does not recognise is **not consulted**, not
"not a game": treating it otherwise would let the opt-in lookup suppress real games, which is the
one thing it must not be able to do.

**Layer 1 is a code constant and updating it is a release.** That is the honest answer to "how
does an operator update the denylist", and it is exactly why layer 2 exists. The residual is
specific and worth stating: a **new Valve runtime the built-in list does not know about
auto-publishes to every user at once**, because every Steam user has Proton installed, so a
denylist miss on a *runtime* is not a per-user annoyance the way a miss on a game would be. The
**name-prefix** half is what mitigates it — a future `Proton 10.0` ships a new appid but keeps the
prefix — and the recovery for what gets through is one Ignore, fleet-wide, immediate.

### Ignore is a hide, never a delete

`PUT …/library/rules/{external_id}` with `rule: "ignore"` does **three** things in one
transaction, and none of them is a `DELETE`:

1. writes the `library_appid_rules` row;
2. sets `enabled = false` on the tile, if one exists;
3. revokes that tile's `granted_by='provider'` entitlements — **fleet-wide**, not just for one
   user, because an Ignore is a fleet decision and a half-revoke would leave the tile live for
   everyone who happens not to be scanned next.

**Why it is not a delete**, plainly: `apps` cascades to `user_app_favourites` and to `app_artwork`,
so deleting a junk tile **destroys every user's favourite of it and its artwork row,
irreversibly** — and the next scan re-creates a bare row anyway, because the appid is still on
disk, at which point the admin reasonably concludes the feature is broken. Delete is the obvious
reflex and the admin app editor already offers it; it is the wrong action here twice over.

Durability comes from **two independent facts, deliberately**, because either alone is a
resurrection bug: the rule row makes the reconciler skip the appid, **and** the reconciler never
modifies an existing tile, so `enabled = false` is never flipped back even if the rule row were
somehow lost.

**`allow` does *not* re-enable an existing disabled tile.** It writes the rule; the **next scan**
republishes the appid through the ladder. That asymmetry is intentional: a tile may be disabled
because an admin disabled it by hand for a reason unrelated to discovery, and an un-ignore must
not override them. `DELETE` on a rule likewise enables and disables nothing by itself — it returns
the appid to whatever layer 1 says about it, and the next scan applies the ladder afresh.

### Admin surfaces

**`{id}` must be a library provider on all four of the `/v1/admin/apps/{id}/library/*` routes,
and the refusal is `400 validation_failed` — deliberately not `404`, and emphatically not `200`.**

**Why not `200`.** Every one of these routes is keyed on
`(parent_app_id, external_source, external_id)`, and the reconciler only ever reads rules whose
parent carries `library_provider='steam'`. So a rule written against an ordinary app **stores
fine, is acknowledged, and is permanently inert** — and the operator most likely to write one is
precisely the operator already hunting for why a rule "isn't working". **A success response for a
request that can never have an effect is worse than a failure**, because it removes the one signal
that would have ended the search.

**Why not `404`.** The app is real. `404` and `400` here are **two different operator mistakes
with two different fixes**: `404` means the app id does not exist, and `400` means the app is fine
and only the marking is missing. Collapsing them would send someone hunting for a missing app that
is sitting right there. The server's message names the remedy — *set Library provider to Steam on
the app first* — so it is **actionable**, and the usual rule still applies: **clients must not
parse it**, only the `code` is contractual.

**The check reads `library_provider` and never `kind`.** §Derived tiles' promise that no server
path may branch on `apps.kind` is load-bearing here in both directions: a provider app an operator
left at `kind='game'` must pass, and an app they styled as a **Launcher** without setting a
provider must **not**. Styling is not configuration. There is a test whose negative case is
deliberately a `kind='launcher'` non-provider app, because this is exactly the check a future
reader could "simplify" in the wrong direction.

`DELETE …/rules/{external_id}` keeps collapsing "no such app" and "no such rule" into one
`404 rule not found` — distinguishing them would confirm the existence of an app id to a request
that named a rule — but a real non-provider app is the `400` above, not that `404`.

**`POST /v1/admin/library/scan` applies the same rule to its optional `app_id`**, even though the
app id rides in the body rather than the path: the mistake is identical, so the answer is identical
rather than a second vocabulary for it. It is not one of the four routes above only because it is
instance-scoped by default — an unscoped force scan names no app at all.

> **No automated gate caught this omission, and that is worth recording rather than filing as a
> near-miss.** `TestOpenAPIDrift` compares **path and method only**, so a route documented with the
> wrong status-code set is invisible to it; and the API-conformance harness validates only the
> responses it actually drives, and it drives none of these four. That is a real and known limit of
> both gates rather than a failure of either — they answer *"does this route exist in both places"*
> and *"is this response well-shaped"*, and neither answers *"is every refusal documented"*. The
> only thing that closes that gap is a reviewer reading the handler, which is what happened here.

#### `GET /v1/admin/library/status`
```json
{ "enabled": false, "storage_provider": "auto", "scan_interval_secs": 21600,
  "appdetails_lookup": false,
  "inert_reason": "library discovery is switched off",
  "scans": { "pending": 0, "claimed": 0, "reported": 0, "failed": 0 } }
```

**`inert_reason` is the reason this endpoint exists**, and it is part of the contract rather than a
nicety. Under auto-publish the only observable signal of a working scan is **tiles appearing**, so
"nothing appeared" and "nothing ran" look identical to an operator. `inert_reason` is `""` when
discovery is live, and otherwise names exactly one of: the switch is off; the interval is `0`
(which disables discovery regardless of the database flag); the instance storage provider is
`volume`; or **no app is marked as a library provider**, so the eligibility query joins against
nothing — the first-run state, reported **last** of the four because the three above it make the
provider question moot. `scan_interval_secs` is the **resolved** interval in seconds, so an
operator can see what their `6h` actually became.

**Clients must not parse `inert_reason`.** It is human-readable prose, rendered verbatim, and the
set above will grow; only its **presence** is contractual.

#### `POST /v1/admin/library/scan` — the operator's "scan now"

> *Additive amendment, admin-gated, requires sign-off. One new route; no migration, no new error
> code, and **`agent-api.md` still byte-identical**. See the force-scan amendment block above.*

Body — **entirely optional, and an empty body is the common case**:

```json
{ "app_id": "<uuid|absent>", "user_id": "<uuid|absent>" }
```

```json
// 200
{ "queued": 3, "skipped": 1, "eligible": 4, "inert_reason": "" }
```

**Why it exists: discovery's pacing is anchored to process boot, not to the operator's decision.**
The janitor's enqueue timer starts when the control plane starts, and the agent polls on its own
cadence on top of that — right for steady state and wrong for the moment an operator *changes*
something and then watches an empty library, unable to tell a working feature from a broken one.
This is a **pull** channel (that is what kept `agent-api.md` untouched), so the control plane cannot
push a scan to an agent; the only thing it can do is queue one immediately and let a **60-second**
poll pick it up.

**It bypasses the pacing and nothing else.** What it drops is the janitor's *"no successful scan for
this triple inside `QUASAR_LIBRARY_SCAN_INTERVAL`"* predicate — the rule that stops a six-hourly
sweep re-walking every home on every pass, and precisely the rule an operator who just installed a
game or just fixed a home mount is overriding on purpose. **Every gate still applies and is still
reported**: the `library_discovery_enabled` switch, `QUASAR_LIBRARY_SCAN_INTERVAL=0`, the `volume`
storage provider, and the per-home `provider='local'` filter — the last enforced inside the enqueue
itself, so a volume-backed home on an otherwise-local instance is never forced into a `pending` row
nothing could claim. *Pacing is the operator's to override; the gates are the operator's own
decisions and are not.* *(Amendment 25, §`POST /v1/agent/library/scan-report`: a scan it queues
less than one scan interval after a game was first missed does not remove that game.)*

**An inert instance is a `200` with `inert_reason`, deliberately not a `409` or a `400`.** It
mirrors `GET /v1/admin/library/status`, whose `inert_reason` was added for exactly this question, so
a client renders **one** code path for "here is what happened" and "here is why nothing did" — and
an admin UI that shows the reason inline needs no second branch. The server computes both surfaces'
reasons through **one shared helper**, so the wording cannot drift between the status panel and the
button; two copies of that switch would diverge the day a fourth gate appears, and the operator
staring at `queued: 0` would be reading a different story from the one the panel tells.

**The response fields, and why `eligible` is one of them:**

- **`queued`** — `pending` rows actually inserted by this call.
- **`skipped`** — triples that already had an **open** scan (`pending` or `claimed`). **Not an error
  count.** `library_scans_open_uk` is partial on those two states, so "already queued" is the
  *correct* answer to "scan now", not a failure; enqueue is `ON CONFLICT DO NOTHING`, which is what
  makes a double-press idempotent — no duplicates, no `409`, no `500`.
- **`eligible`** — `queued + skipped`: the number of `(user, library-provider app, host)` triples the
  request matched **at all**.
- **`inert_reason`** — `""` when the call could do work; otherwise the reason it could not — the
  same four instance-level reasons `GET /v1/admin/library/status` reports, in the same words (one
  shared server-side helper computes both), **plus** the route-specific *"your scope matched
  nothing"* below. The instance-level four are answered first; the `eligible: 0` reason is only
  reached once none of them applies.

**`eligible` is the non-obvious field, and it is here because two zeros mean opposite things.**
`queued: 0` with `eligible > 0` means *everything is already queued — wait for the agent to claim
it*. `queued: 0` with `eligible: 0` means *your scope matched nothing — fix the scope*. One says do
nothing, the other says do something, and **without `eligible` a client cannot tell them apart**.
That is the same ambiguity §Storage-driver limitation exists to close: under auto-publish, silence
is indistinguishable from success, so **no path through this endpoint returns a bare zero** — an
`eligible: 0` also carries an `inert_reason` naming the eligibility rule that matched nothing.

**Scoping.** `app_id` narrows to one **library-provider** app, `user_id` to one user; either, both,
or neither. A **non-provider `app_id` is `400 validation_failed`**, reusing the rule the four
`/v1/admin/apps/{id}/library/*` routes already apply and for the identical reason — a scope naming an
app the reconciler will never read is permanently inert, and the operator most likely to write one
is already hunting for why nothing happens. An `app_id` naming an app that **does not exist at all**
is `404 not_found` — the same two-mistakes-two-fixes split the sibling routes make, applied to a
body field. A malformed UUID in either field is `400`; malformed JSON is `400`; **an absent body is
not an error**, because "everything, now" is what the admin button sends.

**Order of checks, which is observable and therefore contractual: inertness is answered before the
scope is.** A request carrying a non-provider or non-existent `app_id` against an instance where
discovery is switched off (or `volume`-backed, or interval-`0`, or has no library-provider app at
all) is the **`200` with `inert_reason`**, not the `400`/`404`. That is the right order rather than an accident of the code: the instance-level
answer is the one that explains why *nothing at all* can happen, and reporting a scope defect first
would send an operator fixing an app id on a control plane that would have refused any scope. Body
shape — malformed JSON, malformed UUID — is still rejected first, because a request the server
cannot parse has no meaning to report an inert reason *for*.

**Audited as `library.scan.force`**, target type `library`, with identifiers and counts only
(`app_id`, `user_id`, `queued`, `skipped`, `eligible`) and no free text. This is an action that
makes the entire fleet walk every user's home directory on demand, which is exactly the class of
thing an operator later asks *"who did that, and when"* about. The request body is bounded at
**64 KiB**; anything larger fails the decode and is the same `400` as malformed JSON.

> **The same gate limit §Admin surfaces records above applies to this route, and is worth saying
> rather than assuming otherwise.** `TestOpenAPIDrift` compares **path and method only**, so it
> proves this route is documented and not that its status codes or its four response fields are; and
> the API-conformance harness validates only the responses it actually drives, and it does not drive
> this one. Both gates are green for this amendment and neither of them checked the part that
> matters here — which is the reviewer reading the handler against this text.

#### `GET /v1/admin/apps/{id}/library/unpublished` — "Seen, not published"
```json
{ "items": [ { "external_source": "steam", "external_id": "1493710",
               "name": "Proton Experimental", "suppressed_by": "builtin_appid",
               "users": 3, "last_seen_at": "…", "has_tile": false } ] }
```

`400 validation_failed` when `{id}` is a real app that is not a library provider (above);
`404 not_found` when it does not exist at all.

Every appid observed under this provider app that has **no enabled tile**. This read is why
observations record suppressed appids at all: a suppressed appid has no tile, so without it a game
the built-in denylist wrongly caught would be **invisible, with no surface on which an admin could
find it** — let alone `allow` it. It is a read of one table and a button, not a review queue:
nothing waits on it, and the feature is fully correct for an operator who never opens it.

`suppressed_by` is `rule_ignore`, `builtin_appid`, `builtin_prefix`, `appdetails` — or **`other`**,
and that last value is deliberate honesty rather than a gap. `other` means the ladder's first four
rungs **would** have published this appid and yet no enabled tile exists. Exactly two things reach
that state and **neither is knowable from the database**: the opt-in `appdetails` lookup suppressed
it during a scan, or an admin disabled the tile by hand. Guessing between them would be worse than
saying so, and an admin who sees `other` and writes `allow` gets the right outcome in the first
case and no change in the second — which is the correct behaviour for both.

`has_tile` distinguishes "a disabled tile exists" from "nothing was ever created" — the difference
between an Ignore that took effect and an appid nothing has published yet. Both are recoverable;
only the first has favourites and artwork to preserve. `users` is the number of distinct accounts
observed with it installed; `name` is one of the observed names (they can diverge across users on
a torn read or a localised client, and the row is a handle for an admin action, not a catalogue
entry).

#### `GET /v1/admin/apps/{id}/library/rules`
```json
{ "items": [ { "external_source": "steam", "external_id": "1493710", "rule": "ignore",
               "note": "", "created_by": "…", "created_at": "…" } ] }
```
Newest first. `created_by` is the acting admin and is `null` once that account is deleted —
deleting the operator who wrote a rule must not silently un-suppress every appid they ignored.
Same `{id}` rule as the read above: `400` for a real non-provider app, `404` for one that does not
exist.

#### `PUT /v1/admin/apps/{id}/library/rules/{external_id}`
Body `{ "rule": "ignore" | "allow", "note": "…", "external_source": "steam" }`. `note` is optional
and truncated at 512 characters; `external_source` is optional and defaults to `"steam"`, and any
other value is `400 validation_failed` — the vocabulary is provider-shaped so Heroic or RomM slot
in later, but only `steam` exists today.

```json
{ "rule": { "external_source": "steam", "external_id": "1493710", "rule": "ignore",
            "note": "", "created_by": "…", "created_at": "…" },
  "disabled": true, "revoked": 4 }
```

**Note the shape asymmetry, which is real and is recorded rather than smoothed over:** `rule` on
the *request* is the two-value string, and `rule` on the *response* is the whole stored rule
object (whose own `rule` field is that string). `disabled` says whether a tile was disabled by
this call and `revoked` counts the provider entitlements it removed — both `false`/`0` for an
`allow`, which by design changes nothing but the rule row.

**`external_id` is validated at the handler as a bare positive integer** (`^[1-9][0-9]{0,9}$`,
bounded below 2³²) **before** the database `CHECK` sees it. Both are deliberate: this table is
**admin-writable and takes an appid straight from an HTTP body**, and the value ends up in
`STEAM_STARTUP_FLAGS`, which the `quasar-steam` entrypoint word-splits with `read -r -a`. The
handler is what makes a bad value a `400` instead of a `500`; the `CHECK` is the durable guard and
the only one of the two that survives an admin editing the row directly later.

#### `DELETE /v1/admin/apps/{id}/library/rules/{external_id}`
`204` on success, `404 not_found` when no such rule exists. Takes the same optional
`?external_source=` (default `steam`); unlike the `PUT` it does not reject an unknown source with
a `400` — an unknown source simply matches no rule and is therefore the `404` it already is.

### The operator setting, and the two env knobs beside it

**`library_discovery_enabled`** on `GET`/`PATCH /v1/admin/settings` (default **`false`** —
ship-dark, the posture artwork already holds) is the **master switch and the only switch**. Under
operator decision 1 **auto-publish is the behaviour, not a mode**: there is no review queue, so a
second "publish" toggle would only ever select between publishing and a path that was never built,
and a boolean whose `false` branch is unimplemented is precisely the half-built second path that
decision exists to avoid.

It is read **per pass and per request, never cached at boot**. A setting an admin flips in the UI
must take effect without a restart; the artwork provider is the recorded precedent for what
happens otherwise.

**Enabling it now runs a pass promptly, and that is contractual behaviour of `PATCH
/v1/admin/settings` even though the endpoint's shape does not change.** A `PATCH` that moves
`library_discovery_enabled` **false→true** causes the janitor to run a pass without waiting for its
next six-hourly tick. **true→true and false→false do not** — an admin re-saving the settings form to
change the registration mode must not re-walk every home on the fleet, and there is nothing to run
for a disable. Reading the switch per pass was never enough on its own: the pass that read `false`
had already scheduled its successor hours out, so "no restart needed" and "takes effect now" were
two different claims and only the first was true.

**It is the transition that is observed, not the value.** The previous value is read `FOR UPDATE` in
the **same transaction** as the write, so two admins saving concurrently cannot both see false→true
and both trigger a pass. This is stated here because a client author reading only the endpoint's
shape would reasonably assume that enabling discovery is inert until the next tick, and then build
a UI that tells the operator to come back in six hours — which is exactly the expectation this
closes. The nudge changes **when** a pass runs and nothing about what it does: the same code path,
the same re-read of this switch, the same inert reasons.

Two environment knobs sit beside it and **neither is a second switch**:

- **`QUASAR_LIBRARY_SCAN_INTERVAL`** (default `6h`) — how often a scan is enqueued per
  (user, provider app, host). **`0` disables discovery entirely regardless of the database flag**,
  so an operator can guarantee a control plane makes no scan and no third-party call without
  needing database access. Negative or unparseable **fails startup**, rather than silently
  disabling: "I set the knob and nothing was ever scanned" is not a failure anyone finds on their
  own.
- **`QUASAR_STEAM_APPDETAILS_LOOKUP`** (default **off**) — rung 5 of the ladder. **It discloses to
  a third party exactly which Steam appids this instance has installed**, which is the same privacy
  class as artwork hotlinking, and that was rejected for the same reason. Off by default, an
  operator's decision, never a default; bounded per scan; and contained so that enabling it cannot
  override a rule an admin wrote.

With the switch off, **nothing happens**: no scan rows, no agent requests, no third-party calls.

### Storage-driver limitation, stated up front

A `volume`-provider home has **no host path an agent can walk**, so on an instance whose storage
provider is `volume` discovery **enqueues nothing**. The limitation is the same one `bytes_used`
already has, and it is not new information — what is new is that under auto-publish it is
**invisible without help**, which is why surfacing it is part of this contract and not a UI
nicety: `GET /v1/admin/library/status` reports it as `inert_reason`, and the same reason is logged
once for an operator reading logs rather than the admin UI. The scheduler also filters per home,
not only per instance, so a volume-backed home on an otherwise-local instance is never enqueued
into a pending row nothing could ever claim.

---

## Host Runtime Settings (host-runtime-settings-admin)

> *Additive, admin-gated amendment. New endpoints; no change to any existing shape, status
> code, or endpoint. All three endpoints are gated by `RequireAuth → RequireAdmin` — a valid
> non-admin bearer is `403` before any resource lookup, consistent with §Authorization.*

The control plane maintains a **server-side knob catalog** and a **per-host sparse override
table** (`schema.md` `host_settings`). A missing `host_settings` row means the host has **no
overrides**, so every knob is left at the **agent's env value** (`QUASAR_*`).

> **#194 amendment — resolution precedence is `stored-override → agent env → catalog default`.**
> The `config_update` pushed to the agent carries only the **sparse overrides** (see
> `agent-api.md`); the agent overlays them on its env baseline. So clearing an override reverts
> the knob to the **agent's env**, not the catalog default, and an un-overridden knob on a GPU
> host keeps its `QUASAR_ENCODER=nvenc` (it is no longer silently forced to the `openh264`
> catalog default). The `resolved` field below is a **display** view (`catalog-default ←
> overrides`); it does **not** see the agent's env, so on a host whose env differs from the
> catalog default it can differ from what the agent actually runs. Surfacing the agent's true
> effective config in `/admin` is a tracked follow-up.

### `GET /v1/admin/config/catalog` — read the knob catalog
Returns the full typed catalog of all tunable knobs. Used by the admin UI to render controls
generically (bool → toggle, int → number input, enum → select, etc.).
```json
// 200
{
  "knobs": [
    {
      "key": "abr_enabled",
      "type": "bool",
      "default": false,
      "nullable": false,
      "class": "live",
      "env_var": "QUASAR_ABR"
    },
    {
      "key": "abr_floor_kbps",
      "type": "int",
      "default": null,
      "min": 1,
      "nullable": true,
      "class": "live",
      "env_var": "QUASAR_ABR_FLOOR_KBPS"
    },
    {
      "key": "encoder",
      "type": "enum",
      "default": "openh264",
      "enum": ["openh264", "va", "nvenc"],
      "nullable": false,
      "class": "restart",
      "env_var": "QUASAR_ENCODER"
    }
  ]
}
```
Each catalog entry carries:
- **`key`** — the knob identifier used in `overrides` JSONB and `config_update` messages.
- **`type`** — one of `bool`, `int`, `float`, `enum`, `string`.
- **`default`** — the catalog default (equals the env-var default; never `null` for non-nullable knobs).
- **`min` / `max`** — optional numeric bounds (present for `int`/`float` knobs that have them).
- **`enum`** — optional array of valid string values (present when `type = "enum"`).
- **`nullable`** — whether `null` is a valid value (a `null` override **clears** the knob — on the agent it reverts to the env baseline; in the `resolved` display view it falls back to the catalog default; a knob whose default is `null` explicitly accepts it).
- **`class`** — `live` (takes effect on the next session launch, no restart) or `restart` (requires an agent restart; see `agent-api.md`).
- **`env_var`** — the corresponding environment variable on the agent container (informational; displayed in the UI).

### `GET /v1/admin/hosts/{id}/settings` — read a host's settings
Returns the resolved (effective) knob values and the sparse override map for one host.
```json
// 200
{
  "resolved": {
    "abr_enabled": true,
    "abr_floor_kbps": null,
    "abr_floor_ratio": 0.3,
    "gop": 60,
    "encoder": "va"
  },
  "overrides": {
    "abr_enabled": true,
    "encoder": "va"
  },
  "effective": {
    "encoder": "va",
    "render_node": "/dev/dri/renderD128"
  },
  "codecs": ["h264", "h265"],
  "pending_restart": false
}
```
- **`resolved`** — the full set of effective knob values for this host: for each catalog knob,
  the override value if one exists, otherwise the catalog default. **A display view**
  (`catalog-default ← overrides`) — it cannot see the agent's env baseline; for what the agent
  process is actually running with, read `effective`.
- **`effective`** *(NEW, host-observability, additive)* — the agent-reported settings map from
  its latest `capacity` report (`agent-api.md` `effective_settings`): the true
  `env ← overrides` overlay, values stringified, restart-class knobs latched to the running
  process. `null` when the agent has never reported one (pre-amendment agent). A mismatch
  between `resolved` and `effective` on a restart-class knob means a restart is pending, or the
  agent's env differs from the catalog default the display view assumes.
- **`overrides`** — the sparse map of only the knobs that differ from their catalog defaults.
  Empty object when no overrides are set.
- **`codecs`** *(NEW, wizard-v2 §S5, additive)* — the **wire** codec set this host last reported
  it can actually produce (`schema.md` `hosts.codecs`, written from the agent's
  `agent-api.md` `capacity.codecs`): an array subset of `["h264","h265","av1"]`, in the order
  the agent reported it (no ordering meaning — codec *preference* is a launch-profile property,
  not a host one). **Read-only and `GET`-only**: `PATCH` neither accepts nor returns it, because
  it is an agent observation, not an override. `null` when the host has never reported the
  field — a pre-multi-codec agent. `null` is **not** the same statement as `["h264"]` even
  though the launch resolver treats both as H.264-capable-only: "never reported" means the
  control plane does not know, and an operator surface must say so rather than assert an
  H.264-only host. This is why the field is not normalised server-side.
  It lives on this endpoint rather than on the `GET /v1/hosts` host body deliberately: this is
  already the admin-only host-detail surface, so the disclosure stays as narrow as the fact
  needs (the host body is read by non-admin/library surfaces that have no use for it).
- **`pending_restart`** — `true` when a restart-class knob was changed (or the `restart`
  command was sent) and the agent has not yet reconnected reporting the new encoder/device.
  Cleared when the agent's next `register` + `config_update` cycle completes.
- **Errors:** `404 not_found` — no host with that id.

### `PATCH /v1/admin/hosts/{id}/settings` — update per-host overrides
Sets, updates, or clears individual knob overrides for a host. Validates the full override map
against the catalog before persisting. Pushes the new resolved config to the agent immediately
as a `config_update` message (`agent-api.md`).
```json
// request — sparse map; a null value clears that override (restores catalog default)
{
  "overrides": {
    "abr_enabled": true,
    "encoder": "va",
    "abr_floor_kbps": null
  },
  "restart_confirm": false
}
// 200 — new effective state
{
  "resolved": { "abr_enabled": true, "encoder": "va", "abr_floor_kbps": null, "...": "..." },
  "overrides": { "abr_enabled": true, "encoder": "va" },
  "restart_triggered": false
}
```
- **Validation.** Unknown keys → `400 validation_failed`. Wrong type → `400 validation_failed`.
  Out-of-range value (beyond `min`/`max`) → `400 validation_failed`. Only the keys in the
  request `overrides` map are touched; unmentioned keys are unchanged.
- **`null` value.** Setting a key to `null` deletes that override, returning the knob to its
  catalog default on the next resolve. A knob whose catalog default is `null` (nullable) may
  be set to `null` explicitly — this is a valid value, not a deletion marker for those knobs;
  the control plane distinguishes "absent from overrides" from "present as null".
- **Restart-class knobs with live sessions.** When any restart-class knob is changed and the
  host has one or more sessions in `state ∈ {assigned, starting, running, stopping}`:
  - If `restart_confirm` is absent or `false` → **`409 restart_required`** with body
    `{ "error": { "code": "restart_required", "message": "...", "live_sessions": N } }`.
    No override is persisted and the agent is not contacted.
  - If `restart_confirm: true` → the overrides are persisted, `restart_triggered: true` is
    returned, `pending_restart` is set on the host row, the `restart` command is sent to the
    agent (`agent-api.md`), and the agent exits; its container restart policy brings it back.
    Running sessions are **not** forcibly stopped — the restart command races gracefully with
    the container lifecycle; operators should drain first (`POST /v1/hosts/{id}/drain`) if they
    want a clean cut.
- **Live-class knobs.** Overrides are persisted and a `config_update` message is sent to the
  agent immediately (`agent-api.md`). The agent applies new values to the next session build —
  live sessions are unaffected. `restart_triggered` is `false`.
- **`restart_triggered: true`** in the response means the `restart` downstream message was sent
  to the agent this request; `pending_restart` on the host is now `true`. The caller should
  poll `GET /v1/admin/hosts/{id}/settings` to detect when `pending_restart` clears (agent
  reconnected with updated config).
- **Errors:** `404 not_found` — no host with that id; `400 validation_failed` — bad knob key,
  wrong type, or out-of-range value; `409 restart_required` — as above.

**Adaptation knob group (2026-08-16).** `abr_mode` (enum `off|protective|smooth`,
default `smooth`) supersedes the deprecated `abr_enabled` bool, which remains in the
catalog for compatibility (`false` ⇒ `off`; `true` ⇒ defer to `abr_mode`). The
`abr_ladder*` family exposes the SPT-08 ladder: the encoder-speed-bias rung's hysteresis,
and the external-resolution rung's comfort-bitrate exponent, engage/recover fractions and
dwells, minimum step interval and floor height. All are live-class. **Cross-knob
validation:** `PATCH /v1/admin/hosts/{id}/settings` returns `400 validation_failed` when
the RESOLVED configuration would collapse the resolution rung's hysteresis band
(`abr_ladder_res_recover_frac` must exceed `abr_ladder_res_engage_frac` by ≥ 0.05); the
message names **both** keys, because a patch that sets only one can still break the pair.

### `POST /v1/admin/hosts/{id}/restart` — restart a host's agent *(host-observability-2)*
> *Additive, admin-gated. New endpoint; no change to any existing shape.*

Sends the `restart` downstream command (`agent-api.md`) to the host's agent without changing
any override — the standalone lever for applying an already-persisted restart-class change
(e.g. `pending_restart: true`, or `effective` ≠ `resolved` because the env baseline changed).
```json
// request — confirm mirrors PATCH's restart_confirm and is required only with live sessions
{ "confirm": false }
// 200
{ "restart_triggered": true }
```
- **Live-session guard.** Same semantics as the PATCH restart guard: with sessions in
  `state ∈ {assigned, starting, running}` and `confirm` absent/`false` →
  `409 restart_required` with `live_sessions: N`; with `confirm: true` the restart proceeds
  (sessions are not forcibly stopped — drain first for a clean cut).
- Sets `pending_restart` on the host row; it clears when the agent reconnects.
- **Errors:** `404 not_found`; `409 conflict` — host `offline` (agent not connected, nothing
  to restart); `409 restart_required` — as above.

---

## Console mode (CM-01)
> **Amendment — CM-01 (console-mode), additive, requires sign-off.** Adds the admin
> per-host **console-config** surface driving local display + local audio + local input
> ("use the host like a console"). It changes no existing shape. Storage: `schema.md`
> `console_config`. Delivery to the agent: `agent-api.md` `config_update.console_config`
> (additive) + capability enumeration in `capacity.console_capabilities` (additive). The
> node-agent reads this instead of the spike's `QUASAR_LOCAL_DISPLAY` env hardcode.
>
> **Amendment 18 — console access on owned hosts (RH07 #395), additive, requires sign-off (D20,
> as `agent-api.md` amendment 18).** `capabilities` gains the optional `access` object the agent
> reports (`agent-api.md` `capacity.console_capabilities.access`); a PATCH that changes
> `enabled` gains one refusal, `409 conflict`, while a change cannot be accepted; and a failed,
> restored attempt resets the stored `enabled`, so the setting never claims what the host does
> not have. Hosts whose agent reports no `access` behave exactly as before. **Rollout order:**
> the control plane moves before the agents (ADR 0002 on the release path); a developer or
> source apply must keep that order too, because an agent with this amendment under an older
> control plane replaces itself with no placement hold and no reset. **Existing rows:** a stored
> `enabled:true` on an owned host did nothing before this amendment; the first agent with it
> finds `enabled` differing from its access and turns console mode on, which ends the host's
> sessions once, with no separate confirmation.
>
> **Amendment 19 — console sessions drive the display directly (#453; ticket #455), signed off
> by the operator on #453. It removes shapes.** `config` is trimmed to six fields (`enabled`,
> `output_id`, `input_devices`, `auto_start_on_display`, `default_app`, `default_user`);
> `connector`, `mode`, `compositor`, `audio_output`, `stream`, `stream_audio`, `grab`,
> `auto_connect_controller` and `fullscreen` are retired, and a PATCH naming one is
> `400 validation_failed`. `capabilities.audio_sinks` is dropped. The envelope gains two
> fields: `default_apps`, the apps the default-app pick may name (those whose `runtime_spec`
> declares `direct_display: true`), and `readiness`, the console readiness checks the control
> plane evaluates (today `console_default_app`). A stored config's unknown keys are ignored on
> read, so an upgrade never blocks on a console setting (`schema.md` `console_config`, migration
> 0099). The agent-side console checks are in `agent-api.md` §`readiness`, "Console checks".

### `GET /v1/admin/hosts/{id}/console-config` — read a host's console config + capabilities (admin)
`RequireAuth → RequireAdmin`. Returns the resolved config (defaults applied) plus the host's
latest reported capabilities so the UI can populate selectors.
```json
// 200
{
  "config": {
    "enabled": true, "output_id": "card0:DP-4", "input_devices": "auto",
    "auto_start_on_display": true,
    "default_app": "6f1c…", "default_user": "0b2e…"
  },
  "capabilities": {
    "connectors": ["DP-4", "HDMI-A-1"],
    "outputs": [ { "id": "card0:DP-4", "card": "card0", "render_node": "/dev/dri/renderD128",
                   "connector": "DP-4", "connected": true, "active_mode": null, "modes": [] } ],
    "input_devices": [ { "path": "/dev/input/event4", "label": "Keyboard" }, { "path": "/dev/input/event5", "label": "Mouse" } ]
  },
  "default_apps": [ { "id": "6f1c…", "name": "KDE Plasma" }, { "id": "9a07…", "name": "Steam" } ],
  "readiness": [
    { "id": "console_default_app", "status": "pass", "source": "operator",
      "summary": "KDE Plasma can run direct on this host's display.", "remediation": "" }
  ]
}
```
- **`config`** — the resolved console-config object (`schema.md`): every field with its
  override-or-default value. Console mode is **off** (`enabled:false`) by default, `output_id`
  `null` is automatic, and `input_devices` `"auto"` passes every input device. A stored key the
  control plane does not know (a retired one, amendment 19) is ignored, never an error.
- **`capabilities`** — the host's latest `console_capabilities` report (`agent-api.md`
  `capacity`); empty arrays if the agent hasn't reported (older/offline agent) — the UI then
  offers only automatic. *(Amendment 19)* `audio_sinks` is no longer served; the desktop picks
  its own audio output.
- **`default_apps`** *(amendment 19)* — `[{id, name}]`, ordered by name: the enabled apps whose
  effective `runtime_spec` (a derived tile's parent's) declares `direct_display: true`. These
  are the only apps the console page offers as the default app. Empty when there are none.
- **`readiness`** *(amendment 19)* — the console readiness checks the control plane evaluates,
  in the `ReadinessCheck` shape of a host's readiness report, with `source: "operator"` and
  never `blocks`. Today it holds exactly one, **`console_default_app`**: `skip` when no default
  app is set; `pass` when the default app declares `direct_display`; `fail` when the app is gone,
  disabled, or does not declare it, with a `summary` that names the app and says it cannot run
  direct, and a `remediation` that says to pick an app from `default_apps`. While it is not
  `pass`, the control plane does **not** auto-start a console session: the check is the
  explanation, and no launch is attempted. The agent's own console checks (the grants direct
  display needs) stay in the host's readiness report (`agent-api.md` §`readiness`).
- **`capabilities.access`** *(amendment 18, optional)* — the agent's latest console access
  report, passed through as sent (`agent-api.md` `capacity.console_capabilities.access`).
  Absent when the agent reports none. When present, `config.enabled` is the admin's wish and
  `access` is what the host has (**has access**: `state` is `on`, or `restored` with `target`
  false; `agent-api.md`). Console mode reads as **on** only when `enabled` is true and the host
  has access, and never while `access.state` is `applying`; a restored attempt is shown as a
  failure beside the access the host kept.
- **Errors:** `404 not_found` — no such host; `403` for non-admin (precedes lookup).

### `PATCH /v1/admin/hosts/{id}/console-config` — update a host's console config (admin)
`RequireAuth → RequireAdmin`. Partial/sparse update; only present keys change; `null` clears a
key to its default (for `output_id`, `default_app` and `default_user` the default is `null`:
automatic, no app, no owner).
```json
// request — partial
{ "enabled": true, "output_id": "card0:DP-4", "default_app": "<uuid>" }
// 200 — same shape as GET (resolved config + capabilities + default_apps + readiness)
```
- **Validation.** `enabled` and `auto_start_on_display` are booleans; `output_id` must name an
  output in the host's reported `capabilities.outputs` (it need not be connected: it means
  "launch when this connector has a monitor"); `input_devices` is `"auto"` or a list validated
  against the reported input devices (when any are reported); `default_app` FK-checked against
  `apps(id)`; `default_user` FK-checked against `users(id)` (CM-06 — the owner of auto-started
  console sessions; required when `auto_start_on_display` is true). Any other key, a retired one
  included, and any bad value → `400 validation_failed`. A `default_app` that exists but does
  not declare `direct_display` is accepted and reported by the `console_default_app` check
  rather than refused, so the reason is visible in one place.
- **Persist + push.** Upserts `console_config.config`, stamps `updated_by`, and **pushes the
  resolved `console_config` to the agent immediately** via `config_update` (`agent-api.md`).
  Takes effect on the next session build; the agent re-arms its hotplug watcher live. **No
  `restart_confirm`** — console config is not restart-class (it is not `gst::init`-latched).
- **Console access** *(amendment 18)*. On a host whose latest report carries `access`, a PATCH
  that changes `enabled` is refused with `409 conflict` while `access.state` is `applying` (one
  replacement at a time), and a PATCH that changes `enabled` from false to true is refused with
  `409 conflict` while it is `unsupported` (the message carries `access.summary`). Every other key is accepted
  in either state. The admin's confirmation that the host's live sessions end belongs to the
  UI; the control plane does not drain first.
- **Placement** *(amendment 18)*. The control plane places no new session on a host from an
  accepted PATCH that changes `enabled` (on a host that reports `access`) until an `access`
  report that is `applying`, `unsupported`, or already agrees with the stored `enabled` (in the
  has-access sense, so a `restored` report counts), and for
  as long as a report's `state` is `applying`; the host is placeable again once the report
  settles. A stored `access` is cleared by any `capacity`
  without it (`agent-api.md`), so a host whose agent stops reporting it is never held.
- **Restored attempt** *(amendment 18)*. When the agent reports `access.state = restored` with a
  `target` equal to the stored `enabled`, and the control plane has not already handled that
  `request_id`, it sets the stored `enabled` to the opposite of `target`, stamps `updated_by`
  as null (the system, not an admin), records the audit event `console.access.restored`
  (`host_id`, `request_id`, `target`, `reason`), and pushes the resolved `console_config` as
  usual. It records the handled `request_id` with the stored report and **acts at most once
  per `request_id`**, so a report the agent repeats (every `capacity` carries the current
  `access`) never undoes an admin's later "try again", which is an ordinary PATCH.
- **Errors:** `404 not_found` — no such host; `400 validation_failed` — unknown or retired key /
  bad type / unreported output or device / unknown `default_app` or `default_user`; `409 conflict` — the two console access refusals above; `403`
  for non-admin.

---

## Cover artwork (UI-P7)

Populates `apps.cover_url` — present since Phase 1 and **never written until now** — plus a new
`apps.hero_url`. **Additive and admin-gated**; every route below is new, and no existing shape
changes except the two extra read-only fields on `AppListItem`.

### The rule that governs the whole feature: it ships dark

The artwork provider is configured per deployment (`QUASAR_STEAMGRIDDB_API_KEY`, see
`docs/configuration.md`). **With no key set the control plane makes no third-party request,
starts no background sweep, writes no artwork row for a game, and every app keeps
`cover_url`/`hero_url` `null`** — which renders the gradient tile, byte-for-byte the pre-UI-P7
behaviour. `provider_configured: false` on every artwork response is the shipped default, not a
degraded state, and the provider-backed routes answer `409 conflict` rather than `500`: nothing
is broken, the deployment has simply not opted in to a third party.

The **local** half — upload, override, clear, and serving cached images — works regardless,
because none of it contacts anything. That is deliberate: it is what makes an app a games
database will never carry a solved case rather than a permanent gradient.

### Two crops, not one image scaled

`cover_url` is the **TILE** crop for the **2:3 portrait** library-tile frame; `hero_url` is the
**HERO** crop, a much wider banner for the detail/hero panels. They are **different source
assets**. A 2:3 tile stretched into a ~3:1 hero reads as a blown-up thumbnail, which is the
specific failure this split exists to avoid. Either may be null independently; a client falls
back `hero_url` → `cover_url` → the gradient tile.

**The tile was 16:10 until issue #385.** The provider's most common grid dimension is portrait
box art (600×900), which is far more recognisable per pixel, so the tile frame and the provider
query both moved to portrait. This is an **operator-directed deviation** from the signed-off
16:10 mockup, and `design_handoff_quasar/` was updated alongside it. **The hero crop is
unchanged and still wide** — the two-crop split survives the change intact.

### Cached locally, never hotlinked

Every stored URL is a **local** path, `/v1/artwork/<sha256>.<ext>`. Art is fetched once into the
deployment's own storage and served from there forever. Two reasons, both load-bearing: a
self-hosted box must not depend on a third party being reachable at browse time, and a hotlinked
`<img>` would report the deployment's entire library to that third party on every page view.

### Logo and icon *(Amendment 38, #720, signed off 2026-10-16)*

Two more crops of the same provider title: `logo_url`, the title's logo on a transparent
background, which a client draws over the hero in place of the text title, and `icon_url`, a small
square icon for lists. Everything above holds for them unchanged: no key means no request and
both `null`; they are cached locally, served by `GET /v1/artwork/{asset}` (sized variants
included) and never hotlinked; a `desktop` or `launcher` app is never queried. A provider error
on the logo or icon does not hold back the tile and hero: the record is written without them,
and a later sweep asks again.
- They are fetched with the tile and hero, wherever those are: the sweep, a scan's new tiles,
  `rematch`, bulk re-resolve, and a picked `provider_ref`. Only for a title that has a tile or a
  hero: a `none` record stays `none`, whatever logo the provider has.
- **A record without them yet** (made before this amendment, or whose logo or icon request
  failed) gets them on a later sweep, at most the sweep's batch per pass. The record's own provider reference is used, so nothing is matched
  again, and its source, tile, hero and attribution are kept. Only an unlocked `provider` record
  is filled this way: a `locked` record is skipped, as the sweep skips it for everything, and a
  `none` record stays `none`. When the provider has no logo or icon for the title the record
  says it looked, and the sweep does not ask again. Unlike a change to the tile query (#385), this needs
  no re-resolve: it fills what was never fetched and replaces nothing an operator sees.
- No admin route sets or clears a logo or icon on its own. A picked `provider_ref`, `rematch` and
  re-resolve replace all four crops; `tile_url` / `hero_url` and an upload keep the record's logo
  and icon; `DELETE` clears all four. `GET /v1/admin/apps/{id}/artwork` is unchanged.

### `GET /v1/artwork/{asset}` — serve a cached image

**Deliberately unauthenticated.** A browser cannot attach a bearer token to an `<img src>`, so
the URL is a **capability** instead: the path is the lowercase hex SHA-256 of the image bytes,
which is unguessable (256 bits) and reveals nothing about the app, the user or the catalogue.
The name is content-addressed, so the bytes at a given URL can never change and the response is
`immutable`-cached; it also means nothing a remote supplies influences the on-disk path, and
anything not matching `^[0-9a-f]{64}\.(jpg|png|webp)$` is `404`, never `500`. Responses carry
`X-Content-Type-Options: nosniff` — this is the one route that returns bytes a third party
supplied, and the bytes were already verified to sniff as JPEG/PNG/WebP before being stored.

**Sized variants: `?w=<width>`.** *(Amendment 37, #707, signed off 2026-10-16.)* An optional
query parameter asks for a copy for a tile `w` pixels wide. The copy keeps the image's aspect
ratio and is the smallest that still covers a `w` × `1.5w` box, the 2:3 tile frame: a 2:3 cover
comes back exactly `w` wide, and a wider image (a hero standing in for a tile, a 16:10 cover)
keeps enough width to fill the frame, so a 3840×1240 hero at `w=560` comes back about 2600×840.
It is the same crop made smaller, not a third crop, though for now without the original's EXIF
orientation or ICC colour profile (#713). A request whose query names no `w` is unchanged, however
the rest of the query is formed.
- `w` is exactly one of `96`, `320`, `480`, `560`. Any other value, including an empty, repeated or
  non-canonical one (`w=0320`), is `404`, the route's answer for anything it does not serve. So is
  a query that names `w` (a pair, split on `&` or `;`, whose decoded key is `w`) but does not
  parse: `w=320;x` (`;` is not a separator) or `w=%zz`. The fixed set keeps the server's derived
  copies bounded however a client probes it.
- The original bytes are served when no smaller copy would still cover the box (the image is no
  wider than `w` or no taller than `1.5w`), and when the copy would not be smaller in bytes. A
  response is never larger than the original: the saving is in bytes, and the image is not always
  `w` wide.
- `Content-Type` names the bytes actually served. A scaled copy is `image/jpeg` when the image is
  fully opaque and `image/png` when it has transparency, whatever the stored type: a `.png` or
  `.webp` asset can come back as JPEG. A client must not infer the type from the asset's
  extension.
- Everything else is as for the original: unauthenticated (the asset name is still the
  capability; `w` grants nothing), `404` for an asset that is not stored, `nosniff`, and
  `immutable` caching: a scaled copy, and an original served by the rule above, never change at
  one `(asset, w)` URL. If the server fails to make a copy, it serves the original with a short
  `max-age` and without `immutable`, so the original is not kept as the copy.
- Only a `/v1/artwork/{asset}` URL takes `w`. A `cover_url` written directly (see `AppListItem`)
  can point anywhere and is used as is.

The set fits the clients' surfaces at 1× to 3× device pixel ratio: `96` for row thumbnails (26 CSS
px), `320` for library tiles (about 170 CSS px) and rail cards at 1×, `480` for tiles at 2×, `560`
for rail cards (up to 280 CSS px) at 2× and tiles at 3×. Each is below the 600 px width of the
provider's grid covers. Hero and detail images keep the original.

### `GET /v1/admin/apps/{id}/artwork` *(admin)*

Returns `{ artwork, provider_configured, provider_name, provider_origin, provider_problem? }`.
`artwork` is `null` when the app has no record — the gradient-tile state. `artwork.source` is
one of:

| `source` | meaning |
|---|---|
| `provider` | matched and fetched automatically |
| `manual` | an admin picked, supplied or uploaded it |
| `none` | we looked and there is nothing — a **negative cache**, not an error |

`none` is a first-class outcome. **`apps.kind IN ('desktop','launcher')`** is checked **before**
any provider call, so neither is ever queried at all: a games database will not have Blender or
Firefox, and asking costs a request and leaks the app name for a guaranteed miss. **`'launcher'`
joined the set in Steam library discovery Phase 3, and it is a deliberate call rather than an
oversight** — the fuzzy matcher's 7-for-7 failure list on the live catalogue is **headed by
"Steam (Dev)" matching "Steam Dev Days"**, so the Steam client is precisely the app a games
database mis-matches *confidently*. Short-circuiting renders the gradient tile, which the mockups
treat as a deliberate look; an operator who wants a Steam logo uploads one through the existing
manual path. The condition is a **set membership, not a chain of `if`s**, so a fourth `kind` has
to answer the question here rather than reintroduce it elsewhere.

> **This short-circuit is the ONLY server-side read of `apps.kind`, and it stays this narrow.**
> `kind` is presentation-only by contract; this is a presentation decision *about* presentation
> (which tile art to render), not `kind` becoming an input to a decision. Nothing in scheduling,
> admission, placement, profile/codec resolution, discovery or the agent wire may branch on it.

An unmatched *game* records `none` too, so the next sweep does not re-ask. A provider **error**,
by contrast, records nothing — a transient outage must never be cached as "this app has no art".

### Where the provider API key comes from *(2026-07-28 amendment)*

The key is **not** read once at boot. It is resolved on **every use** from the encrypted
secrets store (`artwork.steamgriddb.api_key`, see *Encrypted secrets* above), falling back to
`QUASAR_STEAMGRIDDB_API_KEY`. Consequences worth stating:

- A key set from the admin UI takes effect **with no control-plane restart** — the search
  controls become available on the next request, and the background sweep picks it up on its
  next tick.
- An existing deployment that already set the env var keeps working untouched.
- `provider_origin` (`database` | `environment` | `static` | `none`) says which one is live, so
  an operator never has to guess. `provider_problem` explains a configured-but-unusable key
  (e.g. the master key does not match it) instead of it reading as "no provider configured".
- `QUASAR_ARTWORK_PROVIDER=none` still switches the provider off outright, and a key typed into
  the admin UI does **not** override it.

### `POST /v1/admin/apps/{id}/artwork/search` *(admin)*

Candidate matches for a title (body `{"query"}`, defaulting to the app's own name). An empty
candidate list is a normal result. `409 conflict` when no provider is configured.
`candidates[].thumb_url` is a **remote** preview URL — the one place a provider URL is loaded
directly, and only for an admin who explicitly opened the picker. It is never stored and never
rendered to an end user; the no-hotlinking rule governs the library, and a picker an operator
opened is not the library.

### `PUT /v1/admin/apps/{id}/artwork` — the override *(admin)*

**Fuzzy matching will be wrong sometimes, so this is part of the feature, not a follow-up.**
Exactly one intent per request:

- `{"provider_ref"}` — accept a candidate from the search results.
- `{"tile_url"}` / `{"hero_url"}` — fetch operator-supplied art. Either may be omitted, which
  leaves that crop untouched, so an operator can replace just the hero.
- `{"rematch": true}` — re-run automatic matching now instead of waiting for the sweep. Wanted
  right after a key is first configured, when every app carries a `none` row from before.
- `{"rematch": true, "force": true}` — the same, but past a `locked` record. `force` qualifies
  **only** `rematch`; the other two intents set `locked` themselves and were never blocked by it.

Any override sets `locked: true`, and **the automatic sweep never touches a locked record** — a
correction must not be silently re-broken.

**`rematch` now honours `locked` too *(#385 amendment)*.** It previously cleared the record
unconditionally, so an explicit rematch silently discarded an admin's correction — the one thing
the flag exists to prevent. A `rematch` against a locked record is now `409 conflict`; `force:
true` is the deliberate override.

An operator-supplied URL is **attacker-adjacent input**: an operator pastes what they were sent.
It goes through exactly the same guards as a provider URL, with **no exception for admin
privilege** — `http(s)` only; the *resolved* address must be publicly routable (loopback,
RFC1918, link-local, CGNAT, and cloud-metadata addresses are refused, and the check is re-applied
to every hop so a public URL cannot redirect into the deployment's own network); at most 3
redirects; a byte cap; and the stored bytes must **sniff** as JPEG/PNG/WebP whatever the
`Content-Type` claimed. SVG is refused outright as an executable document format. A blocked or
mislabelled fetch is `400 validation_failed` and stores nothing.

### `POST /v1/admin/apps/{id}/artwork/upload?crop=tile|hero` *(admin)*

Raw image bytes with an `image/*` `Content-Type`. Needs no provider and no network. The body is
capped by the server's own reader — not by the client-declared `Content-Length` — and oversize is
`413`. Sets `locked: true`.

### `DELETE /v1/admin/apps/{id}/artwork` *(admin)*

Clears the record and NULLs both URLs: back to the gradient tile. Cached blobs are
content-addressed and possibly **shared** with another app, so they are deliberately not deleted
here; unreferenced ones are reclaimed by the service's orphan sweep.

### `POST /v1/admin/artwork/reresolve` *(admin)* — bulk re-resolve *(#385)*

Catalogue-wide "fetch it all again". Body `{"force": false}` (optional; absent means `false`).
Returns `{ "total", "resolved", "skipped_locked", "failed" }`.

It exists because a change to the **provider query** cannot reach apps that already have a
record — automatic resolution returns early for those, by design — so the portrait tile change
above would leave existing apps on their old landscape art forever. **Not automatic and not a
migration:** the bytes come from a third party, and spending a deployment's third-party budget
without anyone asking would be the wrong default. It is an explicit operator action.

- **`locked` records are skipped and counted**, never overwritten. `{"force": true}` overrides
  that, and is the only way to replace an operator's manual correction in bulk.
- Per-app failures are counted, logged and stepped over — one unmatchable app never stalls the
  queue. A failed app is left with **no** record, which is exactly the background sweep's own
  work-queue predicate, so it is picked up again on the next tick rather than lost.
- `409 conflict` when no provider is configured, resolved once up front rather than N times.
- Cached blobs the re-resolve orphans are reclaimed by the existing boot-time orphan sweep; this
  route adds no new reclamation path.
- Audited as `app.artwork.reresolve` with counts only — no app names or ids in the payload.

### Authorization

Every route except `GET /v1/artwork/{asset}` is `RequireAuth → RequireAdmin`, enforced by the
middleware at route registration. Hiding the Artwork panel from a non-admin UI is **not** the
access control (invariant #6): a valid non-admin token is `403` on all six admin routes, and a
missing token is `401`.

### The app write shape and `cover_url` (UI-P7 amendment, 2026-07-28)

`AppWrite.cover_url` (`POST /v1/apps`, `PATCH /v1/apps/{id}`) predates this feature and stays a
plain optional string — no schema shape change — but its write semantics are now **enforced**,
closing a gap a review found between this contract and the code:

- **Ownership.** Once an app has an `app_artwork` record (any `source`, including `none`),
  `cover_url` is owned **exclusively** by the routes above. A direct write in the same `PATCH` is
  refused **whole-request** with `409 conflict` — never silently dropped, and never a partial
  update that applies the request's other fields while quietly keeping the old `cover_url`. An app
  with **no** artwork record is unaffected: the pre-existing direct-write allowance (`AppListItem
  .cover_url`'s "honoured only while the app has no artwork record") still works exactly as
  documented there, and this endpoint never touches `app_artwork` — the two write paths cannot
  race each other into a torn state.
- **Format.** A non-null, non-empty direct `cover_url` must be `http`/`https` or a schemeless
  (same-origin) path; anything else (`javascript:`, `data:`, `file:`, ...) is `400
  validation_failed`. This does not change what a *legitimate* direct write looks like — an
  operator was always pointing this at a real browsable URL or their own static asset — it only
  closes a scheme-injection surface the contract left unstated. It is narrower than, and does not
  replace, the SSRF/redirect/content-sniff guard the artwork routes themselves apply to a
  provider-supplied or admin-pasted URL (above): a direct `AppWrite` write is never fetched
  server-side, so there is nothing to dial, only a string the browser later loads as an `<img
  src>` — the "never hotlinked" goal this whole feature exists for (§Cached locally, never
  hotlinked) applies here too, which is why an off-box `http(s)` value remains an admin's own
  choice to make, not one the server can silently launder into a local copy.

---

## Background jobs (jobs framework, 2026-08-12)

> *Additive amendment. Seven new routes (five admin, two agent-internal) over two new tables,
> `jobs` and `job_runs` (`schema.md`, migration `0066`). **Nothing existing changes**: no shape,
> status code, or endpoint above is touched, and `agent-api.md` is **byte-identical** — the agent
> side is an HTTP pull channel, the third in this contract to be chosen over a new WebSocket
> message and for the same reason (§The agent pull channel).*

Before this, background work in Quasar was eighteen independent goroutines and threads on
hand-rolled tickers with **no record anywhere of a job having run** — "when did the artwork
grabber last run" was unanswerable without reading container logs. The framework's single
structural idea is that every property an operator wants of a background job (last run,
duration, result, next run, is it running, may it run at 3pm) is a property of **a record of a
run**, so a run is a durable row and a `pending` row **is** the next run. There is deliberately
no `next_run_at` column: a denormalized next-run timestamp is exactly the derived state that
drifts out of sync with the thing it describes.

**Ownership is split, and the split is load-bearing.** A job's *identity* (`name`,
`description`, `plane`, `scope`, `managed`) is **code-owned** and reconciled at every boot; its
*schedule* (`enabled`, kind, `interval_secs`, the window fields, `timezone`, `history_limit`) is
**admin-owned** and is never overwritten by that reconcile. A boot that clobbered an operator's
`02:00–06:00` window because a developer edited a literal would make the whole surface
untrustworthy.

> **Amendment 28 — `library.discovery` takes its period from the Libraries interval (#536).
> Description-only: no property, status or error code is added.** `library.discovery` does not
> take its period from admin-owned `interval_secs`. The period is the resolved Libraries
> interval (`QUASAR_LIBRARY_SCAN_INTERVAL`, else
> `instance_settings.library_discovery_interval_minutes`), read at every scheduling decision,
> and the jobs read reports that period as `interval_secs`. `locked` is true whenever this
> interval is not writable here. `locked_by` names the authority: the environment variable when
> that override is set, otherwise `instance_settings.library_discovery_interval_minutes`. A
> `PATCH` `interval_secs` equal to the reported value is accepted and not stored. A different
> value is refused like any locked job's: `422 validation_failed` when it is below 60, otherwise
> `409 schedule_locked`. A period saved on the job before this amendment is ignored.
>
> *(Amendment 48, #840: `platform.release_detect` takes its period from
> `instance_settings.release_check` in the same way, under the same `PATCH` rule, with `locked_by`
> naming that setting; §"Platform-release preview channel".)*

> *(Amendment 56, accreleus/quasar#1066: a code-owned host-scoped agent job,
> `compat_tools.converge`, installs and removes compatibility tools; its params, report and trust
> rules are §Compatibility tools. Nothing in the framework changes for it except one rule for
> this job alone: a deferred run's retry carries freshly computed params, never a copy.)*

### Schedule and window semantics

- **`interval` is measured from the END of the previous run**, not from its start and not as a
  wall-clock cadence — the timer-reset-after-pass idiom the artwork sweeper and library janitor
  already used, which makes overlap structurally impossible rather than merely unlikely.
  Minimum 60 s (a `CHECK` **and** a handler guard).
- **`event`** never fires on a clock; a run row is created by an explicit trigger. This
  represents event-driven work **without pretending it is periodic**, while still showing
  last-run and result. **`manual`** only ever runs from an admin trigger.
- **The window snap is FORWARD-ONLY.** When the interval next fires, if that instant falls
  outside the permitted window, the pending run's `scheduled_for` is snapped **forward** to the
  next window open. So `interval_secs=86400` + `02:00–06:00` means "once a day, in the small
  hours", and `interval_secs=3600` + `02:00–06:00` means "hourly, but only four of them land".
- **`window_days` constrains the day the window OPENS** (0 = Sunday … 6 = Saturday; empty =
  every day). A wrapping window on `{5}` therefore runs Friday 22:00 → Saturday 04:00.
- **A wrapping window is legal** (`22:00 → 04:00`). `window_start == window_end` is rejected on
  the write path (`422`): an empty window would never open. A hand-edited row where they are
  equal is interpreted as **24 hours** — of the two failure modes, running the job beats
  silently wedging it forever.
- **The window governs STARTING a run, never stopping one.** A run in flight when the window
  closes is not killed; killing a half-finished dedupe pass or a half-built template is worse
  than overrunning by minutes. A job that must yield is expected to be interruptible **by its
  own design**, through its own abort primitive.
- **Windows are evaluated in `timezone` (IANA); intervals are not.** An interval is a duration
  in absolute time and has no opinion about the clock on the wall, so a DST transition can shift
  *when* a windowed run lands but can never lengthen or shorten an interval. An unknown zone is
  `422`, never silently coerced to UTC.
- **Env overrides stay authoritative.** Where an environment variable already documents itself
  as an *override, not a default* (`QUASAR_ARTWORK_SWEEP_INTERVAL`,
  `QUASAR_LIBRARY_SCAN_INTERVAL`), that does not change: the resolved schedule reports
  `locked: true` + `locked_by: "<VAR>"`, and a `PATCH` of the interval is refused with
  `409 schedule_locked` rather than silently accepted and overruled (for `library.discovery`,
  a value equal to the reported `interval_secs` is accepted and not stored, and a different one
  is `422` below 60, otherwise `409 schedule_locked`: amendment 28, below). This is the same treatment
  `GET /v1/admin/library/status` already gives with `interval_overridden_by_env`, and it exists
  to prevent the "which source is in force" confusion.

**Single-flight is a database invariant, not a convention.** At most one open (`pending` or
`running`) run per `(job, target)`, enforced by a partial unique index (`schema.md`
`job_runs_open_per_target`). "Two dispatchers double-fired" and "Run now while it is already
queued" are therefore impossible at the storage layer.

### `GET /v1/admin/jobs` (admin)

`?cursor=&limit=` (default 50, 1–500; an unparseable value falls back to the default).
`{ "items": [...], "next_cursor": "<opaque|null>" }`, the same envelope as the admin session
list. Three item shapes, discriminated by `managed` and `scope`:

- **managed, `scope: "instance"`** — top-level `running`, `next_run_at`, `last_run`,
  `consecutive_failures`.
- **managed, `scope: "host"`** — `targets[]` **instead**, one entry per host with that host's own
  `running` / `next_run_at` / `last_run`. "Last run" is not a single fact about a host-scoped
  job; it is a fact about the job **on a host**.
- **unmanaged** — neither, plus `unmanaged_note`.

```json
{ "id": "artwork.sweep", "name": "Artwork grabber",
  "description": "Resolves cover and hero art for apps that have no artwork record.",
  "plane": "control", "scope": "instance", "managed": true, "enabled": true,
  "schedule": { "kind": "interval", "interval_secs": 900, "window_start": null,
                "window_end": null, "window_days": [], "timezone": "UTC",
                "locked": true, "locked_by": "QUASAR_ARTWORK_SWEEP_INTERVAL" },
  "running": false, "next_run_at": "2026-08-12T14:15:03Z",
  "last_run": { "id": "8b0d…", "host_id": null, "state": "succeeded", "trigger": "schedule",
                "started_at": "2026-08-12T14:00:03Z", "finished_at": "2026-08-12T14:00:04Z",
                "duration_ms": 1188,
                "summary": {"apps_considered": 412, "artwork_resolved": 3}, "error": null },
  "consecutive_failures": 0, "history_limit": 50 }
```

A **run-derived field is omitted rather than sent as null** when it does not apply or is not
known; a client must read absent as null. `summary` is the runner's own opaque blob (`{}`, never
null, when a run reported nothing) — the framework never interprets it. `consecutive_failures`
is **derived from history**, not stored, so it cannot drift from the rows it describes.

**Unmanaged jobs are listed on purpose.** An unmanaged row is background work that exists in
code on a hard-coded timer, with no schedule, no history and no Run-now, shown so an operator can
*see* it; `unmanaged_note` names the file that hard-codes it. Omitting them would reproduce the
exact problem the page exists to fix — six visible rows next to twelve invisible goroutines — and
the list of unmanaged rows doubles as the adoption backlog.

### `GET /v1/admin/jobs/{job_id}` (admin)

The same item shape, alone. `404 not_found` for an unknown id. Note that `{job_id}` is **not a
UUID**: it is the code-owned dotted identifier (`artwork.sweep`), which is also the `jobs`
primary key and the id in every log line.

### `PATCH /v1/admin/jobs/{job_id}` (admin)

All-optional body — `enabled`, `interval_secs`, `window_start`, `window_end`, `window_days`,
`timezone`, `history_limit` — so "absent" is distinguishable from "zero". `window_start` and
`window_end` move **together**: both strings to set a window, both `null` to clear it. Returns
the updated job. Every accepted `PATCH` writes an `admin_activity` row (`job.update`, details
`{"keys": [...]}`).

| condition | status | code |
|---|---|---|
| malformed JSON, an **unknown key**, or a value of the wrong JSON type | `400` | `validation_failed` |
| `interval_secs` < 60 *(except `library.discovery`'s reported period resent unchanged: amendment 28)*, `interval_secs` on a non-interval job, `window_start == window_end`, a `window_days` value outside 0–6, an unknown IANA zone, `history_limit` outside 1–500 | `422` | `validation_failed` |
| the job is `managed: false` | `409` | `job_unmanaged` |
| an env override is authoritative over the interval; or `library.discovery`'s `interval_secs` of 60 or more differs from the period it reports *(amendment 28)* | `409` | `schedule_locked` |
| no such job | `404` | `not_found` |

**An unknown key is rejected rather than ignored**, deliberately: a typo'd field name accepted
with a `200` is precisely the "did my edit take effect" confusion this framework exists to end.

### `POST /v1/admin/jobs/{job_id}/run` (admin)

Body `{ "host_id": "…" }` — **required** for a host-scoped job, **not allowed** for an
instance-scoped one (either mistake is `400 validation_failed`); an empty body is valid for the
instance case. `202 Accepted`:

```json
{ "run_id": "…", "state": "pending", "scheduled_for": "…",
  "eta_note": "queued; the host claims due jobs about every 60 s" }
```

The run is **queued, not executed inline**. `eta_note` is a human string the UI renders
**verbatim** so Run now does not read as broken for the minute before an agent-plane host polls;
**clients must not parse it**. If a `pending` run already exists it is **pulled forward**, not
duplicated.

**A manual run bypasses the window and never bypasses the job's own safety gates** — the
framework requests, the job decides; a runner that refuses reports `deferred`, which is an
outcome, not an error. Errors: `409 job_already_running`; `409 job_disabled` (**a disabled job
never runs, not even manually** — disabling is the operator's kill switch and must mean it);
`409 job_unmanaged`; `404 not_found`. Audited as `job.run`.

### `GET /v1/admin/jobs/{job_id}/runs` (admin)

`?host_id=&cursor=&limit=` — bounded history, newest first, `{items, next_cursor}`, each item the
`last_run` shape above. `404` for an unknown job.

### The agent pull channel

Two node-secret routes (`Authorization: Bearer <node_secret>` + `X-Quasar-Node`, verified
constant-time against `hosts.node_secret_hash`), identical in scheme to `/v1/agent/storage/*` and
`/v1/agent/library/*`. **This is the third time this contract has weighed a new `AgentMsg` and
chosen a pull channel instead**, and the property that decides it is the same one: a claim is a
**database row**, so an agent reconnect has nothing to correlate and `agent-api.md` stays
byte-identical. An implementer who concludes a new WebSocket message is needed here is
escalating, not patching.

**The agent asks; it is never told.** Nothing pushes a job at a host: the host polls when it is
ready, claims what is due **for itself**, and reports what its own runner decided.

**`GET /v1/agent/jobs/pending`** — claims this host's due agent-plane runs with
`FOR UPDATE … SKIP LOCKED` (so two polls take **disjoint** sets), stamps `claimed_at` +
`state='running'`, and returns:

```json
{ "runs": [ { "run_id": "1f4a…", "job_id": "template.warmup",
              "params": {"image_id": "steam"}, "deadline_secs": 3600 } ] }
```

**RH05 #344 additive claim binding.** A claimed `template.warmup` run offered to
an agent advertising `source_policy_versions.template_publish_permit=1` also
carries `publish_claim_token`, an opaque UUID. The control plane creates it in
the same claim statement that stamps `claimed_at`, and stores the current
database `source_preparation_connection_id` on the run. A re-claim gets a new
token and clears any earlier accepted-at stamp; a reconnect changes the
connection id and invalidates a prior claim's
publication authority. Other jobs and older agents omit this field. No token
appears in logs, public job reads, or diagnostics.

**`POST /v1/agent/jobs/template.warmup/{run_id}/publish-permit`** (RH05 #344):
the existing node-secret job-route authentication applies. Request body is
`{"publish_claim_token":"<uuid>","image_id":"steam", "registry_ref":"<exact digest-pinned ref>","version":"<version>","policy_revision":"<decimal>"}`;
unknown keys or wrong types are `400 validation_failed`. A single SQL statement
at its one READ COMMITTED snapshot checks: this exact `running` claimed run,
its token and unexpired claim deadline; the authenticated host and the run's
stored connection epoch equal the current database host registration epoch;
the host advertises `template_publish_permit=1`, has acknowledged the current
Steam source policy on that epoch, and has the exact ready image; the run
`params` JSON (created by `preparation.Params` with `image_id`, `registry_ref`,
`version`, `policy_revision`) matches every supplied field exactly, including
the full digest, never only a tag; the supplied revision equals both the
current desired policy revision and this connection's acknowledged revision;
the source is currently enabled with that adopted identity;
and an enabled canonical or derived app currently selects that exact identity
on this host. The same conditional SQL statement records
`publish_permit_accepted_at` on the run and returns `200 {"authorized":true}`
only if all predicates held at its statement snapshot. Bad node credentials
return the existing `401 unauthorized`; after successful node authentication,
an unknown run, another host's run, or any stale current predicate returns
the same closed `409 publication_not_authorized` error envelope (with no
run-existence detail); database failure is
`500 internal`. The timestamp records an accepted check, not a reusable
authorization: each call rereads current state, and a replay after re-claim
or reconnect fails token/epoch. A successful run report counts as RH05
verified only if this same claim recorded acceptance. A capable claimed
`template.warmup` agent report carries the optional `publish_claim_token`;
the server compares it to the current run token in the same atomic report
transition for every reported state, and a missing or different token returns
`409` without changing the run. Older agents and other jobs omit it and retain
the existing report behavior. Acceptance alone never
claims a prepared template or a successful run.

The agent calls this endpoint only after sanitization, verification and safe
teardown, immediately before its local policy lease check and atomic template
publication. It uses a short bounded HTTP timeout. Only a well-formed 200
with `authorized:true` permits publication; every timeout, unavailable CP,
non-200, malformed body or false answer discards staging and reports a
deferred/failed optional warmup. No network call, template-content copy, long
scan or retry lies between acceptance and the local atomic rename/symlink
commit; a small metadata write may occur, and post-swap old-version reclaim is
outside the authorization gap. This database snapshot is the authorization
linearization point. A placement removal committed before that snapshot
denies; removal committed afterward is later work and may leave a cached
template. That cache does not become a current selected requirement or confer
launch permission, and #345 owns explicit safe cleanup. Initial home seeding
is a separate launch-time step behind placement, source and existing-home
gates; it is not part of warmup publication and never uses this permit.

Crash examples: death after 200 but before rename leaves only staging for
restart cleanup; death after rename but before the job report leaves a cached
published template while the run follows ordinary claim expiry/retry, never
an invented success report. A pre-capability agent retains existing warmup
and launch behavior through the legacy job claim; the control plane marks its
preparation projection `publication_protection:"limited_protection"`, even if
the template reports ready. Only a capable agent with a successful final
permit may report `publication_protection:"verified"`: the server derives it
from a successful `template.warmup` run on this host with nonnull accepted-at,
the same claim token and exact current adopted digest/version, plus the current
ready template report. Capability alone and acceptance without a successful
run stay `limited_protection`; a failed permit never reports a selected-safe
ready outcome. The endpoint
never makes an optional warmup failure block an otherwise valid cold launch.
The permit accepts a syntactically valid digest-pinned registry ref from any
registry, then matches the exact persisted run params and adopted Steam source
identity. Current Steam adoption remains the official digest-pinned registry
source; this syntax change does not authorize a new source or replace a pin.
Build-input identities for other image types do not use this Steam permit.
When #345 adds the image-operation fence in 0094, an active removing fence
also denies the permit in the same snapshot; #345 owns that check.

Capped at **5 runs per poll**: a host returning from an outage with a dozen jobs due must not
start all of them at once, and the rest are still `pending` because the work is a durable row.
`params` is the opaque per-job blob the control plane stored when it materialized the run
(`{}`, never null); the framework never interprets it. `deadline_secs` is sent so the agent can
bound its own execution rather than discover the abort by racing it — a claim nobody reports is
reaped to `aborted` and re-materialized. An empty list is the steady state, **and is also the
answer when the jobs master switch is off**: the switch is re-read here as well as in the
dispatcher, because the dispatcher is what stops rows being *created* and this is what stops an
already-materialized row being *handed out*.

**`POST /v1/agent/jobs/report`** — `{ "run_id", "state", "summary", "error" }`, `200 {"ok": true}`.

RH05 #344 adds optional `publish_claim_token` for capable `template.warmup`
claims only. The server requires it to match the current run token in the
atomic nonterminal report transition for every state; missing or stale token
is `409` with no transition. Other jobs and older agents retain this shape.

- `state ∈ {succeeded, failed, deferred, skipped}`. **`aborted` is not reportable**: it is the
  reaper's verdict on a host that said nothing, and a host claiming it would be describing a
  decision it does not get to make. Sending it — or any other value — is `400 validation_failed`.
- **The 401-no-oracle rule.** A bad secret, an unknown `run_id`, and a run belonging to **another
  host** are one indistinguishable `401`. Ownership is checked **before anything is written**, and
  the failure is `401` rather than `404` so these routes never become an oracle for run ids. The
  real reason is logged, never returned.
- **The idempotent-report rule.** A report for a run that is **already terminal** is a **no-op
  `200`**, including a repeated token-bearing report, so an agent retrying after a network blip is safe. A `409` the agent cannot act on
  would turn a run that actually succeeded into a permanent error in an operator's face.
- A `deferred` report is a normal outcome (the runner's own gate refused) and the dispatcher
  materializes the retry on a **persisted** backoff ladder — persisted, so a back-off decision
  survives an agent reconnect and a control-plane restart. `409` covers a run that moved under
  the caller or a `summary` that blew the 4096-byte ceiling: **a summary that is too large fails
  the report, never the run.**

> **Amendment (#534, 2026-08-25) — provider apps refuse creation while library discovery is off,
> and reconciler suspension becomes admin-visible. Additive, admin-gated, approved.**
> **(1)** `POST /v1/apps` and `PATCH /v1/apps/{id}` gain a `409` with new code
> **`library_discovery_disabled`**: a write that would produce an *enabled* app with a non-empty
> `library_provider` while `library_discovery_enabled` is false is refused, not accepted and then
> silently suspended by the reconciler (the previous behaviour: `201 enabled:true`, then the app
> reads as a bare `404 app not found` — indistinguishable from deletion, which is the trap this
> amendment exists to close). Refusal, not auto-enable, is deliberate: library discovery walks
> every user's home and is documented fail-closed in both readers, so an app create must never
> flip it as a side effect; this mirrors the existing `409 provider_enabled` refusal on
> `DELETE /v1/admin/images/{id}/install`. The ways out are explicit: clear `library_provider`,
> keep the app disabled (`enabled:false` provider rows are legal and untouched by the
> reconciler), or enable library discovery in Settings.
> **(2)** `AdminApp` gains **`library_discovery_suspended`** (boolean, always serialized,
> read-only — written only by the reconciler; **not** on `App`/`AppListItem`): surfaces
> migration 0060's column so an operator can see *why* a provider app is dark and what reverses
> it. The user-facing posture is unchanged — a suspended app stays absent from the library and
> `404` at launch, because `POST /v1/sessions` is the authorization boundary and must not
> distinguish absent from withheld.
> Backed by `openapi.yaml` (the two `409`s + the `AdminApp` field). No `schema.md` change
> (column 0060 already exists), no new route, `agent-api.md` untouched.

## Provider entitlement mode — the wizard entitlement-mode wire *(#465 amendment, additive)*

> **Amendment (#465, 2026-08-26) — a wire for "who is this provider app for" at enable time.
> Additive, admin-gated, sign-off granted.** Adds one route,
> `POST /v1/admin/library-providers/{provider}/entitlement-mode`. No existing shape, status
> code, endpoint or behaviour changes; a client that has never heard of this route sees `all`
> forever, exactly like today.
>
> **Amendment 21 — a mode requested before the provider app exists is kept (#490, part of
> #484), signed off by the operator on #484 (2026-10-09). It changes a status code.** When no
> provider app exists yet but the image catalog names the provider, this route stores the
> requested mode and answers `202` with `pending_entitlement_mode` instead of `404`.
> `EnsureProviderApp` grants a stored mode in place of `all` when it creates the app, then
> deletes it; so does `POST`/`PATCH /v1/apps` when an admin makes the provider app by hand,
> unless `POST` carries an explicit `entitle`. With nothing stored the create still grants `all`, so a client that never calls
> this route sees what it saw before. `404` now means only that neither an app nor a catalog
> image claims the provider. It also adds two refusals to `POST`/`PATCH /v1/apps`, so the
> provider app this route and `EnsureProviderApp` address is the only one: a second app for a
> provider that already has one is `409 conflict`, and clearing `library_provider` on a
> provider's only app while library discovery is enabled is `409 provider_enabled`. Backed by
> `openapi.yaml` (the `202` and both `409`s) and `schema.md`
> `pending_provider_entitlement_modes` (migration 0100).

**The gap.** `EnsureProviderApp` (`control-plane/internal/images/provider_app.go`) grants
`subject_type='all'` unconditionally on create — the setup wizard's Libraries step
(`web/src/pages/setup/StepLibraries.tsx`) has always rendered that honestly ("Enabling this
provider makes it available to all users") rather than offering a dead control, because there
was no wire field to submit. `PATCH /v1/admin/settings` cannot express who a provider app is
for; it only flips `library_discovery_enabled`, which is a **fleet-wide** switch, not a
per-app one.

**Why this is not a field on the CREATE path.** `EnsureProviderApp`'s own doc comment records
that an earlier draft threaded an `EntitlementMode` parameter through it, and Alice review round
2 (PR #464) rejected the seam: the wizard step runs **after** the settings-enable has already
created the app — a separate request, a separate transaction, often a separate day — so a
create-time-only parameter is never what a later wizard step could call through. That review
named the actual shape: *"a distinct call that CHANGES an existing app's entitlements, not a
mode threaded through the CREATE path."* This amendment is that call.

**Why a new route rather than the existing generic surface.** Phase 2 already ships
`POST`/`DELETE /v1/admin/apps/{id}/entitlements` (above) — genuinely general, and unchanged by
this amendment. It is keyed by **app id**, which the caller does not have: `EnsureLibraryProviders`
runs off the request thread as a side effect of the settings `PATCH` (it must not block that
request), so there is no response carrying an `app_id` for the wizard to key against.
Reconstructing one client-side means listing every admin app, filtering by `library_provider`,
diffing current entitlements against a desired `all`/`user`/`none` **state**, and issuing
multiple non-atomic grant/revoke calls to get there — real complexity for what the operator
experiences as one radio-button choice. This route takes the one thing the caller actually has,
the **provider name**, and applies the whole desired state atomically, server-side.

**`POST /v1/admin/library-providers/{provider}/entitlement-mode`:**
```json
// request
{ "mode": "user" }
// 200
{ "entitlement_mode": {
    "provider": "steam", "app_id": "<uuid>", "mode": "user",
    "items": [ { "subject_type": "user", "subject_id": "<uuid>", ... } ] } }
// 202 (amendment 21): no provider app yet, mode stored
{ "pending_entitlement_mode": { "provider": "steam", "mode": "user" } }
```
- `mode` is `"all" | "user" | "none"` (`ProviderEntitlementMode`, `openapi.yaml`), the same
  vocabulary the server already carries internally (`images.EntitlementMode`). Any other value
  is `400 validation_failed`.
- **`{provider}` is a `library_provider` name (e.g. `"steam"`), not an app id** — matched
  case-insensitively, mirroring `EnsureProviderApp`'s own lower-casing.
- *(Amendment 23)* **`"user"` and `"none"` end the sessions they left unentitled**, on the
  provider app and on its derived tiles, before the `200` (§Derived tiles, amendment 23).
  `"all"` and a `202` stop nothing. Once the mode has committed the answer is `200` even if
  reading the rows back fails; `items` is then empty.
- *(Amendment 21)* **No app yet: `202`, and the mode is kept.** When no app exists with that
  `library_provider` (not enabled yet, or `EnsureLibraryProviders`'s async pass has not landed)
  but an `image_catalog` entry claims it, the mode is stored with the acting admin and the time
  (`schema.md` `pending_provider_entitlement_modes`) and the answer is `202`
  `pending_entitlement_mode`. When `EnsureProviderApp` creates the app it writes the stored
  mode's grants instead of `all`, as that admin (`"user"` entitles them; if their account was
  deleted meanwhile, nobody — never everyone), and deletes the stored row in the same
  transaction. A later call before the app exists replaces the stored mode; a call that finds
  the app applies at once (`200`) and drops any stored mode. The route and the create take the
  same per-provider lock, so a create cannot land between the existence check and the store.
  The caller does not retry a `202`.
- *(Amendment 21)* **A provider app made by hand consumes a stored mode too**, under the same
  lock. `POST /v1/apps` with `library_provider` and no `entitle` grants the stored mode in place
  of the default `all`; an explicit `entitle` wins and drops the stored mode. `PATCH
  /v1/apps/{id}` that sets `library_provider` replaces the app's entitlements with a stored
  mode, as this route would on an existing app; with none stored it leaves them alone. The
  stored mode, the app row, its grants and its `launchable_profile_ids` commit together or not
  at all, on `POST` and `PATCH` alike: a refused `PATCH` changes nothing.
- *(Amendment 21)* **One app per provider.** Under the same lock, `POST /v1/apps` naming a
  `library_provider` that another app already has, or `PATCH` setting it on an app that does
  not already have it, is `409 conflict`; edit that app instead. Apps that share a provider
  from before this rule are left as they are and stay editable. `PATCH` clearing
  `library_provider` (`""`) on a provider's **only** app while library discovery is enabled is
  `409 provider_enabled`: the next reconcile would create a new provider app open to everyone
  and leave this app's restriction behind. Disable library discovery in Settings first; with
  discovery off, or another app still holding the provider, the clear goes through.
- `404 not_found` only when neither an app nor an `image_catalog` entry claims the provider.
- **This is a MODE, not an incremental grant — it REPLACES the app's entire entitlement set.**
  `"all"` writes exactly one `('all', NULL)` row; `"user"` writes exactly one `('user', <the
  acting admin>)` row — **there is no `subject_id` field; "user" always means the caller**,
  matching the wizard's own "only me" framing, not an arbitrary-user picker (that remains the
  generic surface's job); `"none"` writes zero rows. Calling this with `"all"` after an admin
  had hand-granted three specific users **removes those three grants** — the `all` row already
  subsumes them, and a mode control is a radio button, not a checklist. This is the one
  surprising thing about this route next to grant/revoke, and it is intentional: it is called
  "entitlement mode" because it expresses the whole state.
- Grants are written `granted_by: 'admin'`, `granted_by_user: <acting admin>` — same provenance
  rule as the generic grant route. Written to `GET /v1/admin/activity` as
  `app.entitlement.set_mode` (`provider`, `mode`, `item_count` — no subject values, same
  4096-byte-`details` discipline as every other admin mutation). *(Amendment 21)* A stored mode
  is recorded under the same action with `target_type` `library_provider`, `target_id` the
  provider, and `details` `provider`, `mode`, `pending: true`. The later apply at create is
  not a separate activity entry; its grants carry `granted_by_user`.
- `app_id` in the response is deliberately included so a caller that wants finer-grained control
  afterward (add one more specific user) can immediately use the generic entitlements routes
  without a second lookup.

No `schema.md` change (writes the existing `entitlements` table, same shape as every other
writer of it), no `agent-api.md` change, no new column. *(Amendment 21 adds one table,
`pending_provider_entitlement_modes`, migration 0100; `agent-api.md` is still untouched.)*

---

> **Comment-relocation amendment (2026-08-27): consolidated error-code semantics.
> Doc-only, additive, operator-approved.** No request/response shape, status code, or
> endpoint changes. These four facts were only ever written down in control-plane source
> comments (`internal/httpx/respond.go`) and web client source (`web/src/api/client.ts`),
> where a client author does not look. They are restated here, verbatim in meaning, and the
> source now points at this section instead of carrying the prose. Codes already defined
> above (`home_not_provisioned`, `parent_app_disabled`, `library_discovery_disabled`, the
> capture and jobs codes, `capacity_unavailable`, and the rest) are unchanged and are not
> repeated.
>
> **(1) `provider_enabled` (409)** — referenced above under the `#534` amendment but never
> defined. `DELETE /v1/admin/images/{id}/install` refuses when the target is a
> library-provider image and library discovery is currently **enabled**: the uninstall would
> be silently undone by the next successful catalog sync's provider auto-ensure. Not
> retryable as-is; the remedy is named in the message — disable library discovery in
> Settings first, then uninstall. It is the exact mirror of `library_discovery_disabled` on
> the app surface, and the pair is deliberate: each refuses the write whose effect the other
> setting would immediately reverse. *(Amendment 21)* `PATCH /v1/apps/{id}` emits it too, for
> a clear of `library_provider` on a provider's only app while discovery is enabled (§Provider
> entitlement mode); same remedy. *(Amendment 22)* So does `DELETE /v1/apps/{id}`, for a
> provider's only app while discovery is enabled; same remedy.
>
> **(2) `context_unresolved` (409)** — `digest_unresolved`'s template analogue, on the
> template build/install paths. The catalog holds no resolved commit sha for this template's
> build context (`image_catalog.context_sha` empty, because the last sync could not resolve
> it). Same remedy shape as `digest_unresolved`: re-sync the catalog, then retry.
>
> **(3) `managed_preset_image_invalid` (422)** — `PATCH /v1/admin/runtime-presets/{id}`
> refusing an `image` value on a **managed** preset (one with `managed_image_id` set) that
> the adoption pipeline could not itself have produced. `422` rather than `400`/`409`: the
> request is well-formed and the row exists; it is the combination of this value on this
> managed row that is unprocessable. Not retryable — edit a scratch preset instead, or move
> the managed row through adoption. Without this guard an admin can hand-edit a managed row
> and silently repoint a live catalog app at a stale local tag.
>
> **(4) `Retry-After` on `503 capacity_exhausted`** — the launch path MAY send a
> `Retry-After` response **header** (RFC 9110 §10.2.3, delta-seconds form only; the control
> plane never sends the HTTP-date form) so a client can poll on the server's own teardown
> timing instead of guessing. It is a plain HTTP header and is **not** part of the JSON error
> envelope. Absent on every other `503`, including `no_host_available`, which is not on a
> teardown timer. A client must treat a missing, blank, non-numeric, or negative value as
> absent and fall back to its own default delay — note that `Number("")` is `0`, which would
> otherwise read as a valid "retry immediately".

---

## UI v3 console — additive fields and filters *(amendment 2026-08-28, additive)*

> **Amendment (UI v3, 2026-08-28) — seven additive extensions plus one widened enum.
> Admin-gated, sign-off granted by the operator for the whole set.** No route is added or
> removed, no existing field changes type or meaning, no status code changes, and every new
> query parameter defaults to the pre-amendment behaviour. A client that has never heard of
> any of this sees exactly what it saw yesterday.

**Why these seven.** The v3 console asks five questions the API could not answer without
either a fan-out or a lie: *how many sessions are live right now* (unanswerable client-side
past one page), *how full is the fleet* (one call per host), *who did that, and was it bad*
(no actor name, no severity, and half the destructive routes recorded nothing at all), *who
is actually using this instance* (no last-seen, no live-session count per user), and *which
invites still work* (three separate exclusions the client cannot compute for rows it has not
loaded). Each item below is the smallest addition that answers one of them.

### 1. `GET /v1/admin/sessions?state=`

`state ∈ {all, active, ended, failed}`, default `all`.

- **`active` is the non-terminal set** — `pending`, `assigned`, `starting`, `running`,
  `stopping`. It is deliberately one state wider than the reservation-holding set
  (`schema.md`'s availability-sum filter, which excludes `pending` because a queued session
  holds no GPU yet): on an oversight page "live" means "not finished", not "consuming a
  slot". Defined server-side against the state machine rather than enumerated by hand in a
  client, so a future state is covered on the day it exists.
- `ended` is `stopped` only; `failed` is `failed` only. Terminal-but-different are separate
  because an operator reading a session list wants the failures on their own.
- **An unrecognized value is `400 validation_failed` with code `invalid_state`**, never a
  silent fall back to `all`. A filter that quietly stops filtering shows an operator the
  sessions they explicitly asked not to see.
- Absent `state` is byte-for-byte today's response, including ordering, paging and
  `latest_metrics`. The filter composes with `?limit`/`?cursor`.

```
GET /v1/admin/sessions?state=active
{ "items": [ { "id": "…", "state": "running", "username": "devon", … } ], "next_cursor": null }
```

### 2. `Host.capacity` on `GET /v1/hosts` and `GET /v1/hosts/{id}`

```json
"capacity": { "slots_total": 5, "slots_used": 1, "vram_mb_total": 24000,
              "vram_mb_used": 4000, "active_sessions": 1, "gpu_count": 2 }
```

- Summed over the host's **reported, schedulable** GPUs — the same set
  `GET /v1/hosts/{id}/gpus` lists (`gpus.reported` and `capacity_detection = 'ok'`), so the
  roll-up and the detail view can never disagree.
- `slots_used` is the sum of the per-GPU `slots_reserved`; `active_sessions` is the count of
  reservation-holding sessions. Both derive from live sessions, never from a stored counter.
- **`vram_mb_used` is the sum of the LIVE-SAMPLED per-GPU `vram_mb_used`**, over the GPUs
  that carry a sample, and 0 when none does. It is deliberately not the declared
  `vram_mb_reserved` accounting: #383 removed declared VRAM from admission, so that figure is
  permanently 0 for every session created since, and a gauge built on it would read empty on
  a full host. A host whose agent predates live VRAM sampling therefore reports
  `vram_mb_used: 0` — "unsampled", not "idle" — which is why `gpu_count` is on the object:
  a client that wants to distinguish them reads the per-GPU route, where the field is
  explicitly nullable.
- **`null`, not a zeroed object, when there is nothing to sum**: no reported GPUs, or
  `capacity_detection ≠ ok`. "We have no capacity report" and "this host has zero capacity"
  are different facts and a fleet gauge must not draw the first as the second.
- One aggregate query per list, merged in the control plane — the point of the field is to
  delete the 1+N the console would otherwise do.

### 3. Audit coverage — the routes that recorded nothing now do

`admin_activity` gained no columns; these handlers simply take the auditor they were built
without. New actions, all with the existing bounded-`details` discipline (≤4096 bytes,
field **names** and identifiers only, never a value that could be a secret):

| Action | Route | `target_type` / `target_id` | `details` |
|---|---|---|---|
| `user.role_changed` | `PATCH /v1/users/{id}` | `user` / user id | `{"role": "admin"}` |
| `user.disabled` / `user.enabled` | `PATCH /v1/users/{id}` | `user` / user id | `{}` |
| `user.quota_changed` | `PATCH /v1/users/{id}` | `user` / user id | `{"max_concurrent_sessions": 3}` |
| `user.deleted` | `DELETE /v1/users/{id}` | `user` / user id | `{}` |
| `invite.minted` | `POST /v1/admin/invites` | `invite` / invite id | `{"role", "max_uses", "expires_at"}` |
| `invite.revoked` | `DELETE /v1/admin/invites/{id}` | `invite` / invite id | `{}` |
| `instance.settings.updated` | `PATCH /v1/admin/settings` | `instance` / — | `{"keys": ["registration_mode", "allowed_origins"]}` |
| `image.installed` | `POST /v1/admin/images/{id}/install` | `image` / image id | `{"version", "lazy"}` |
| `image.uninstalled` | `DELETE /v1/admin/images/{id}/install` | `image` / image id | `{}` |
| `image.pinned` / `image.unpinned` | `POST`/`DELETE /v1/admin/images/{id}/pin` | `image` / image id | `{}` |
| `image.updated` | `POST /v1/admin/images/{id}/update` | `image` / image id | `{"applied", "version"}` |
| `image.synced` | `POST /v1/admin/images/sync` | `image` / — | `{"images", "sync_error"}` |
| `session.launched` | `POST /v1/sessions` | `session` / session id | `{"app_id", "host_id"}` |
| `session.failed` | *(no route — the coordinator's terminal-failure edge)* | `session` / session id | `{"reason_source", "app_id", "host_id", "state_detail"}`, plus `failure_code` (agent path) or `reason` (control-plane path). `app_id` is additive (#171): a failure names the app it belonged to, as `session.launched` does, so the two rows of one session can be matched from the feed. |

- **`instance.settings.updated` records the CHANGED KEY NAMES and nothing else.** Not the old
  value, not the new one. The settings surface carries `allowed_origins` and will carry more;
  a log that records values is one careless field away from being a place secrets go.
- **`session.failed` has two paths and says which.** `reason_source` is `agent` when the
  agent reported the terminal state, `control_plane` when the control plane declared it (a
  rejected or undeliverable command). **`failure_code` appears on the agent path only** —
  it is the agent's machine-readable classification and the control plane has none to
  offer. The control-plane path instead carries **`reason`**, the fault text, because on
  that path nothing else explains the row; the agent path omits it, since `failure_code`
  plus the session's own `error_message` already do. Both free-text fields are **bounded
  before the write**: `state_detail` to 512 bytes and `reason` to 200. `details` has a
  4096-byte limit, and an over-long string would otherwise cost the feed the one row an
  operator most needs.
- **`session.launched` and `session.failed` are the two rows with a non-admin actor.** A
  launch is recorded against the launching user, admin or not, because "who started this
  session" is the question an operator asks of a session. A failure has **no actor at all** —
  `actor_user_id` is null, and that is what the column's nullability has always been for.
  Neither is a role change: this feed is the instance's operational history, not a list of
  things admins did.
- Actions remain **free strings**, not an enum, in both `schema.md` and this contract. The
  table above is the vocabulary in use as of this amendment, not a closed set; a consumer
  must render an unrecognized action rather than reject it.

### 4. `GET /v1/admin/activity` — filters, `actor_username`, `severity`

Five optional query parameters, ANDed, all composing with `?cursor` so paging a filtered feed
keeps the filter:

| Param | Match | Notes |
|---|---|---|
| `action` | **prefix** | `?action=user.` selects the whole `user.*` family; `?action=user.deleted` selects one. Dotted actions are namespaced by design, so prefix is the query that fits them. |
| `actor_user_id` | exact | Malformed uuid → `400 validation_failed`. Never returns null-actor rows. |
| `target_type` | exact | `user`, `host`, `session`, `app`, `image`, `invite`, `instance`, … |
| `since` | `created_at >= ` | RFC 3339. Unparseable → `400 validation_failed`. |
| `q` | case-insensitive substring | Over `action`, `target_id`, and the joined actor username. |

**Over-length is a `400 validation_failed`, not a truncation.** `action`, `target_type` and
`q` are each capped at **128 characters**; a longer value is refused, naming the parameter.
Silently cutting a substring search would return rows the caller did not ask for and give
no clue why.

**`q` is deliberately not searched over `details`.** That column holds operator-supplied free
text (an invite note, a host name); a substring search across it would let one operator's note
surface unrelated rows, and would make the search's result set depend on what people happened
to type. `%` and `_` in `q` are escaped, so a literal underscore matches a literal underscore.

Two new response fields on every item:

- **`actor_username`** — `users.username` for `actor_user_id`, resolved by a `LEFT JOIN` at
  **read** time, never denormalized into the row. The log is append-only; a later rename must
  show the current name, and copying the name at write time would make the feed a second,
  silently-stale copy of the users table. `null` when the actor row is gone (the audit table
  keeps **no FK** on `actor_user_id` precisely so a deleted admin does not take their history
  with them) and `null` when the event had no actor.
- **`severity`: `info | warn | err`** — **derived from `action`, never stored, never
  client-supplied**, so every consumer colours the same row the same way and a stored value
  can never contradict its action:

  | Rule (evaluated in order) | Severity |
  |---|---|
  | action ends `.failed`, or contains `error` | `err` |
  | action ends `.deleted`, `.delete`, `.revoked`, `.disabled` | `warn` |
  | action is `host.drain`, `session.stop`, `storage.home.tombstone`, or *(amendment 11)* `host.readiness_override.set` | `warn` |
  | anything else | `info` |

  The named exceptions are the destructive-but-not-suffix-marked actions: draining a
  host, force-stopping someone's session, and tombstoning a home all take something away from
  a user — and, since amendment 11, setting a readiness override, which makes a host launch
  against evidence that says it should not. A new action needs no contract change — it lands as
  `info` unless it matches a rule.

```
GET /v1/admin/activity?action=user.&since=2026-08-01T00:00:00Z&q=devon
{ "items": [ { "id": 412, "actor_user_id": "…", "actor_username": "devon",
               "action": "user.deleted", "target_type": "user", "target_id": "…",
               "severity": "warn", "details": {}, "created_at": "2026-08-27T…Z" } ],
  "next_cursor": null }
```

### 5. `AdminUser.last_seen_at` + `active_session_count`

Both on `GET /v1/users`, both always serialized, both aggregated **in the list query** — a
users page must not become one call per row.

- `last_seen_at` is `max(user_devices.last_seen_at)` for the user, `null` with no devices.
  This is **device** activity — a login or a capability probe — not "last request": there is
  no per-request write on the hot path today, and adding one to answer a dashboard would be
  the wrong trade. The console's "active users" KPI is defined as `last_seen_at` within 24 h.
- `active_session_count` counts the user's non-terminal sessions — `pending`, `assigned`,
  `starting`, `running`, `stopping`. That is one state wider than the quota gate, which
  counts `('pending','assigned','starting','running')`; the difference is deliberate on both
  sides. The quota releases at `stopping` so a relaunch is not blocked by a teardown; the
  console counts it because a session being torn down is still that user's session on an
  operator's screen. Read the field as "sessions this user has open", not "quota consumed".

### 6. `Invite.created_by_user_id` + `created_by_username`, and `?state=pending`

- **No migration.** `invites.created_by` has existed and been written since migration 0020
  (LP-SEC-01); it was simply never served. This amendment exposes it as
  `created_by_user_id` and joins the username, exactly as the activity feed does. Both fields
  are nullable on the wire for the same defensive reason, though under the current schema
  `created_by` is `NOT NULL` and `ON DELETE CASCADE`, so an invite never outlives its minter —
  which is a **security** property, not an accident: deleting an admin must invalidate the
  codes they minted, and it does.
- `?state=pending` returns only invites that would still redeem right now: **not revoked, not
  expired, and `used_count < max_uses`**. Those three exclusions are one operator-facing fact
  ("this code no longer works"), and the client cannot compute the third for rows it has not
  loaded. `?state=all` (the default) filters nothing; anything else is `400 validation_failed`
  with code `invalid_state`.

### 7. `AdminApp.sessions_30d`, and migration `0071_ui_v3_indexes`

On `GET /v1/admin/apps`. Sessions created for the app in the last 30 days
(`sessions.created_at >= now() - interval '30 days'`), counted at read time in the same query
as the list. **Every state counts, failures included** — a launch that failed is still a
launch someone attempted, and an admin ranking a catalogue by use wants attempts. Fleet-wide
across all users, which is why it is admin-only and absent from `App`/`AppListItem`.

**Migration `0071_ui_v3_indexes` (the only schema change in this amendment) adds two
read-path indexes and nothing else** — no column, no constraint, no data change:
`sessions_app_created_idx ON sessions (app_id, created_at DESC)` for this count, and the
partial `sessions_user_active_idx ON sessions (user_id) WHERE state IN
('pending','assigned','starting','running','stopping')` for `AdminUser.active_session_count`
(§5). The partial index's predicate is load-bearing text: Postgres only chooses it when the
query repeats the predicate literally. See `schema.md`'s migration ledger. Both counts are
aggregated inside their list query — neither field ever costs a round trip per row.

### 8. `session_overlay.strip_position` gains `left` and `right`

The **v3 session HUD, shipping with this UI pass, renders all four docks**; the enum listed
two, so a user who picked a side dock could not have the choice persisted. The vocabulary is
widened **ahead of** that client so the preference is storable the day the HUD lands —
this is not a claim that some earlier overlay already drew them. Widening an accepted-value
set is additive: no stored value changes meaning, and a client that only ever writes
`top`/`bottom` is unaffected. Out-of-vocabulary values are still a `400`, and still not
clamped (see `GET`/`PATCH /v1/me/ui-preferences`).

---

## Audit-log names — an id never travels alone (amendment 2026-09-10, additive, admin-gated)

**One additive, derived, read-only field on `AdminActivity`. No new endpoint, no new
parameter, no migration, no change to any existing field's shape or meaning.** A server that
predates this amendment simply does not send it.

### The problem it fixes

An audit row stores identifiers. `GET /v1/admin/activity` served them and nothing else, so a
`session.launched` entry read:

```
target_type "session", target_id "85d0b6a9-…"
details     { "app_id": "8b1116c8-…", "host_id": "4daeaa27-…" }
```

Nothing there says *which app* or *which host*. Every consumer that wanted to answer that had
to fan out to `/v1/admin/apps` and `/v1/admin/hosts` and join client-side, per page, or show
uuids to a human. The rule this amendment establishes: **an identifier is never served
without the name of the thing it identifies, and a name never replaces its identifier.** The
ids stay exactly as they are — they are what you paste into a query.

### `names`

```
names: { "<id>": "<display name>" }
```

Always present, never `null`; `{}` when the row references nothing nameable. Keyed by the raw
id **as it appears on the row**, so a consumer looks up `names[target_id]` or
`names[details.app_id]` with no transformation. An id with no resolvable name is simply
**absent** from the map — absence is the miss, there is no sentinel.

`names` covers the row's `target_id` **and** the identifiers inside `details`. Both, because
the ids that matter most in practice are the nested ones, and one map with one rule beats a
`target_name` scalar plus a second mechanism for everything else.

**Derived at read time and never stored**, exactly as `actor_username` and `severity` already
are (§4 above). The log is append-only, so a rename must show the *current* name; a name
copied into the row at write time would make the feed a silently-stale second copy of the
tables it names.

**Except where read time cannot answer.** When the entity has been hard-deleted there is
nothing left to join against, and that is precisely the row an operator most wants to read.
For those actions the emitter has always stamped the name into `details` (`app.delete` writes
`name`, `host.delete` writes `node_name`, `user.deleted` writes `username`,
`storage.home.tombstone` writes `username` and `app_name`), and the server now feeds that
stamped value back in as `names[target_id]` when the lookup misses. So the guarantee a client
can rely on is one sentence: **`names[id]` is the entity's current name, or the name it had
when the event happened, or absent.** A client must not try to distinguish the first two — the
server cannot tell a deleted entity from one that never existed, and neither can it.

The fallback applies to the **target only**. A stamped name is never attributed to some other
identifier on the row: `storage.home.tombstone` stamps both `username` and `app_name`, and
neither of them names the `host_id` sitting beside them.

### What resolves

`target_type` (with `action` where it is ambiguous) and an explicit allowlist of `details`
keys select the table. Both are server-side detail and may grow without an amendment — a new
resolvable kind adds entries to `names`, which changes no existing key.

| Referenced as | Named by |
|---|---|
| `target_type: app`, and `library` (`library.scan.force` records `library` while carrying an app id) | the app's name |
| `target_type: host` | the host's node name |
| `target_type: user` | the username |
| `target_type: session` | `"<app> · <user>"` — a session has no name of its own, and those are the two facts an operator wants |
| `target_type: runtime_preset`, `stream_profile`, `launch_profile`, `image`, `job` | that record's name / display name |
| `target_type: host_enrollment` | its node name, else its operator note |
| `target_type: platform` | the release's version, or a 12-character commit for a build with none. `platform.apply.cancel` targets the **run**, and takes the label of the release that run applies |
| `details.app_id`, `host_id`, `user_id`, `session_id`, `release_id` | as above |
| `details.subject_id` | the user — **only** when the sibling `subject_type` is `user` |
| `details.run_id` | the platform apply run, **only** under `platform.apply.cancel` |

`invite`, `secret` and `instance` are deliberately **not** resolvable. An invite's code is
never recorded (§ Invites), a secret's `target_id` already *is* its name, and `instance` names
the deployment. `entitlement_id`, `attempt_id` and `capture_id` identify rows with no name to
show and are not looked up.

**The allowlist is an allowlist, not "resolve anything uuid-shaped."** The shape does not
determine the table: `run_id` names two different tables depending on the action; `subject_id`
is conditional on a sibling key; three id keys name nothing; and `session.failed` writes
operator-facing prose into `reason` and `state_detail` that can itself contain a uuid. A
shape-driven resolver would query on all of those.

### Cost, and what it is not

Resolution is batched **per page**, one primary-key lookup per referenced kind — never one
query per row. A 100-row page costs at most a dozen index lookups.

**`q` is still not searched over names**, for the same reason it is not searched over
`details` (§4). Adding names to the predicate means an unindexed `ILIKE` across every named
table, and a filter that then disagrees with server-side paging. `names` is a read-side
convenience over the rows a query already returned; it is not a search surface.

**A resolution failure is not an error.** If the lookup fails, the server logs it, serves
`names: {}`, and the rest of the item is unchanged. A name is a convenience beside an id that
is already on the row; failing the request instead would take the whole audit log away over a
cosmetic feature.

---

## Platform releases — identity and the release read surface (amendment 1, #104/#106, additive, admin-gated)

> **Amendment — platform-release identity + release read surface (amendment 1, #104/#106),
> additive, admin-gated, requires sign-off.** Adds two admin **read** endpoints —
> `GET /v1/admin/platform/identity` (what this control plane itself is) and
> `GET /v1/admin/platform/releases` (the release view: installed identities, available releases,
> per-target eligibility, faults) — two fields on the **existing** instance-settings envelope and
> PATCH body (`release_channel`, `release_edge_branch`), four always-serialized identity fields on
> the host body (§Hosts), and the `ReleaseManifest` shape the release asset carries. In
> `agent-api.md`, `register` gains **four OPTIONAL fields** (`source_commit`, `built_at`,
> `install_mode`, `updater_present`), so an older agent registers **byte-identically** and simply
> reads as identity-unknown. **No existing shape, status code, route, or behaviour changes.** The
> channel and the edge branch earn **no route of their own** — they ride `GET`/`PATCH
> /v1/admin/settings`, for the same reason `allowed_origins` does, which is why §Authorization
> gains a note about them rather than rows. Storage: `schema.md` (`hosts` identity columns, the
> `platform_releases` table, `instance_settings.release_channel` / `release_edge_branch`,
> migration 0074).
>
> **This is the READ half, deliberately split off first.** Amendment 2 adds the apply half — the
> downstream apply command, its ack, the upstream apply-state message, fleet apply, per-host
> apply, revert, and apply history. **Nothing here presumes its shape:** every endpoint below is a
> read, no field below is a handle to a future apply, and an eligibility a target reports is a
> statement of fact ("this host could be given a release") that stays true whatever the apply wire
> turns out to look like. Detection ships on this amendment alone; the updater does not gate it.
>
> Vocabulary is `CONTEXT.md` §"Platform releases" — **platform release**, **channel**, **release
> manifest**, **updater**, **install mode** — and this contract uses those words and no synonyms.
> The two load-bearing decisions are **ADR 0001** (a release is trusted by its pinned digest, never
> by a tag or a signature) and **ADR 0002** (releases apply control plane first, and no surface
> ever offers a downgrade).

### Identity, and why `schema_version` is the ordering key

Every Quasar component stamps its identity at build time: a semver `version`, the `source_commit`
it was built from, and `built_at`. The control plane additionally knows **`schema_version`** — the
highest migration version embedded in the running binary (the `0NNN` file number as an integer).

`schema_version` is the ordering key for the whole release surface, not `version` and not
`built_at`, because it is the only one with a **consequence**: the control plane runs its
migrations forward at boot and crash-loops against a database that is ahead of it (ADR 0002,
`docs/upgrading.md`). Semver can be re-cut, a build time can go backwards across a rebuild, and an
edge build has no version at all — but a binary either embeds migration N or it does not.
Everything below that refuses a move, orders a list, or reports a fault does it on
`schema_version` first.

### `GET /v1/admin/platform/identity` — what this control plane is (admin)

`RequireAuth → RequireAdmin`. A read of the running binary's own stamps **and**, since amendment
14 (owner addition on #353), of the identity of the machine it runs on, which that machine's
recovery actor reports (five optional fields — §"RH06 — Quasar-owned installation", "The control
plane's own machine"). It touches no database row and never varies with the channel. The four
fields below are unchanged and still come from the binary alone.

```json
// 200
{ "identity": {
    "version": "0.2.0",
    "source_commit": "1f0c1e0e0c5a9d1b7a2f3e4d5c6b7a8901234567",
    "built_at": "2026-09-04T12:00:00Z",
    "schema_version": 74
} }
```

- **`version`** — the stamped semver, without a leading `v`. **`"dev"`** when the binary was built
  unstamped (a developer `go build`, a source deploy that skipped the linker flags). Never null:
  a build always has *some* answer to "what are you", and `"dev"` is the honest one.
- **`source_commit`** — full 40-character lowercase hex, or **`null`** on an unstamped build.
- **`built_at`** — RFC3339 UTC, or **`null`** on an unstamped build.
- **`schema_version`** — integer, **always known**, because it is derived from the embedded
  migration set rather than from a build flag. An unstamped control plane still orders correctly
  against a release; that is the point of keying on this field.
- Errors: `401`, `403` (before any work, as everywhere in §Authorization). There is no `404` shape
  here — a control plane always has an identity to report.

### `GET /v1/admin/platform/releases` — the release view (admin)

`RequireAuth → RequireAdmin`. One read that answers the whole Releases page: what is installed
across the fleet, what is available on the configured channel, what each target may be moved to,
and what is wrong. **It is a read and only a read** — it applies nothing, writes nothing, and
**never triggers detection**. Detection is a background job on the existing framework
(§Background jobs); "Check now" is `POST /v1/admin/jobs/{job_id}/run`, not this endpoint.

```json
// 200
{
  "channel": "stable",
  "source_repo": "accreleus/quasar",
  "edge_branch": "develop",
  "checked_at": "2026-09-04T02:07:11Z",
  "last_error": null,
  "installed": {
    "control_plane": {
      "version": "0.1.0",
      "source_commit": "0a1b2c3d4e5f60718293a4b5c6d7e8f901234567",
      "built_at": "2026-08-19T09:14:02Z",
      "schema_version": 73
    },
    "hosts": [
      { "host_id": "<uuid>", "node_name": "gpu-host-01", "status": "online",
        "agent_version": "0.1.0",
        "source_commit": "0a1b2c3d4e5f60718293a4b5c6d7e8f901234567",
        "built_at": "2026-08-19T09:14:02Z",
        "install_mode": "registry", "updater_present": true, "identity_known": true },
      { "host_id": "<uuid>", "node_name": "gpu-host-02", "status": "online",
        "agent_version": "0.1.0",
        "source_commit": null, "built_at": null,
        "install_mode": null, "updater_present": null, "identity_known": false }
    ]
  },
  "available": [
    { "id": "<uuid>", "channel": "stable", "version": "0.2.0",
      "source_commit": "1f0c1e0e0c5a9d1b7a2f3e4d5c6b7a8901234567",
      "built_at": "2026-09-04T12:00:00Z", "schema_version": 74, "prerelease": false,
      "notes": "### Fixed\n- Boot race in the node agent (#98)\n",
      "compare_url": null,
      "manifest": { "format_version": 1, "...": "the asset, verbatim" },
      "migrates": false,
      "discovered_at": "2026-09-04T02:07:11Z" }
  ],
  "targets": [
    { "kind": "control_plane", "host_id": null, "node_name": null,
      "eligible": true, "reason": null },
    { "kind": "host", "host_id": "<uuid>", "node_name": "gpu-host-01",
      "eligible": false, "reason": "control_plane_not_first" },
    { "kind": "host", "host_id": "<uuid>", "node_name": "gpu-host-02",
      "eligible": false, "reason": "identity_unknown" }
  ],
  "faults": [
    { "kind": "identity_unknown", "host_id": "<uuid>", "node_name": "gpu-host-02",
      "detail": "agent predates the platform-release identity amendment" }
  ]
}
```

**Top level.**
- `channel` — the instance's channel (`stable` | `beta` | `edge`), read from `instance_settings`.
  Everything in `available` is what it selects; another channel's releases are never mixed in. On
  `beta` the entries themselves report `channel: "stable"` (amendment 3). *(Amendment 48 adds
  `preview`: §"Platform-release preview channel".)*
- `source_repo` — **additive (#104)**: the configured release repository as `owner/name`
  (default `accreleus/quasar`), so a client composes the release, commit and issue links from
  the repository detection actually reads rather than a hard-coded one; `""` when detection is
  switched off, which a client renders as no links rather than falling back to the default.
- `edge_branch` — the branch the edge channel follows. Reported on both channels (so the UI can
  render the control without a second read); it selects nothing while `channel` is `stable`.
- `checked_at` — when detection **last succeeded**, RFC3339, or `null` before the first success.
  It is not "when this response was computed": a view served from a week-old list must say so.
- `last_error` — the last detection failure as operator prose, or `null`. Prose, never parsed —
  the machine-readable run record is the job's (`GET /v1/admin/jobs/{job_id}/runs`). It is cleared
  on the next successful detection, and it is orthogonal to `checked_at`: a stale `checked_at`
  with a non-null `last_error` is the normal shape of "the check has been failing since then".

**`installed`.** `control_plane` is exactly the `GET /v1/admin/platform/identity` body's
`identity` object. `hosts` is one entry per registered host, in the same order the host list uses,
carrying the host's identity as last reported on `register` (§Hosts, `agent-api.md`).
`identity_known` is the derived convenience the whole eligibility model turns on: **true only when
all four of `source_commit`, `built_at`, `install_mode`, `updater_present` are non-null.** A client
must read this field rather than re-deriving it, so "what counts as known" can never disagree
between the server and a client.

**`available`.** Every release the detector has seen that the configured channel selects and that
is still offerable, **newest first: `schema_version` DESC, then `built_at` DESC.** The tiebreak
matters because an edge channel produces many builds at one `schema_version`. On `beta`, SemVer
precedence is inserted between those two keys — see §Platform-release beta channel.

- **A release whose `schema_version` is below the installed control plane's is NEVER listed**, on
  either channel (ADR 0002). This is the rule that makes a downgrade unrepresentable rather than
  merely discouraged: the console cannot offer what the wire does not carry.
- **A prerelease is never listed while `channel` is `stable`.** Prerelease images are published so
  release candidates can be exercised; the stable channel ignores them, and `beta` is the channel
  that does not (amendment 3).
- **`migrates`** — **additive, amendment 6 (#153)**: true when applying this release runs at least
  one migration on this instance, i.e. its `schema_version` is above the installed control plane's.
  It is the ONE thing that decides whether a fleet apply's control-plane step drains the instance
  (§"Platform-release apply"), so it is **derived and served rather than left to a client to
  re-derive**, exactly as `identity_known` is: a client twin of the rule would go on telling an
  operator what they are consenting to after the rule moved. Always present. A client with no
  release to apply should read the cautious answer, `true`.
- **The channel switch is the case this rule exists for.** An instance that ran `edge` for a while
  is on a build whose schema may be ahead of every tagged release; switching back to `stable`
  therefore shows only stable releases at or above it, which is frequently **none**, and an empty
  `available` is the correct answer rather than an offer to move backwards.
- **`held_back`** *(amendment 83, accreleus/quasar#1211, 2026-11-16, additive)*: says why
  `available` is empty when the rule above emptied it. `null`, or
  `{ "channel", "schema_version", "reason": "schema_below_installed" }` for the newest release
  the channel selects that `available` omits **only** because its `schema_version` is below the
  installed control plane's (`channel` and `schema_version` are that release's). `null` whenever
  `available` is non-empty or no such release was detected. Always serialized by a server
  implementing this amendment, absent from an older one. It gates nothing and offers nothing: a
  client may say that a release was held back, never offer to apply it.
- **A stable release whose manifest is missing or invalid is not listed either** — it cannot be
  applied by digest (ADR 0001), so offering it would be offering something unfollowable. It is
  **not a fault in this view** *(amendment 26, #157, below)*: the detection job counts it in its
  own run summary (`platform.release_detect`, §Background jobs), which is how a broken publish
  stops being silent.
  *(Amendment 98, accreleus/quasar#824, signed off 2026-11-27:)* On a machine whose recovery
  actor has release-signature verification on (`verify` or `require`, ADR 0003), a stable release
  whose detached signature (`platform-release-manifest.v2.json.sig`) is not published, or does not
  verify over the published manifest under that actor's trusted keys, counts as invalid in this
  sense: it is not listed, and the detection run counts it. So does one the actor could not be
  asked about on that pass. With verification off, on a machine with no recovery actor, or with an
  actor that predates the check, listing is unchanged. The apply-time gate is unchanged.
  *(Amendment 14 note, #353, as corrected by amendment 26: no shipped control plane ever emitted
  a `manifest_invalid` fault, and amendment 26 removed the kind. So a control plane that predates
  amendment 14 shows **nothing** for a release that publishes no `platform-release-manifest.json`
  (#352 decision 19), not a fault. Amendment 14 does not change what a control plane emits here;
  it relies only on "not listed".)*

Per release:

| field | meaning |
|---|---|
| `id` | the `platform_releases` row id (uuid). Stable across detections; the handle amendment 2's apply will name. |
| `channel` | `stable` \| `edge` \| `preview` (`preview` added by amendment 48) — the channel the row is **stored** on. Equal to the top-level `channel` except on `beta`, which stores no rows and reads `stable`'s, so its entries report `stable` here (amendment 3). |
| `version` | stable semver without a leading `v` (`"0.2.0"`, `"0.2.0-rc.1"`). **`null` on edge**: an edge build is a commit, not a version, and inventing one would be a lie the UI would then render. |
| `source_commit` | full 40-character lowercase hex. The identity, on both channels. |
| `built_at` | RFC3339 UTC. The second ordering key. |
| `schema_version` | integer — the highest migration the release's control-plane image embeds. The first ordering key, and the ADR 0002 gate. |
| `prerelease` | true for a prerelease tag. A `stable` read never lists one (above), a `beta` read does; on `edge` it is reported as found. |
| `notes` | the release notes, **markdown**, verbatim from the GitHub Release's `body` field (which the publish workflow fills from the changelog section). **`""` on edge** — an edge build has no notes, and `compare_url` is what stands in for them. Never null, so a client renders one type. A client MUST sanitize before rendering: this is upstream text. |
| `compare_url` | on `edge`, the GitHub compare link from the installed control plane's `source_commit` to this release's — the diff a human reads when there are no notes. `null` on `stable` (the notes are that), and `null` on edge when the installed commit is unknown, since there is nothing to compare from. |
| `manifest` | the **release manifest** asset verbatim (`ReleaseManifest`, below), as discovered. **`null` on edge**, which publishes no asset. |
| `discovered_at` | when this instance first saw the release. Provenance, not ordering — two instances can legitimately disagree about it. |

**`targets` — eligibility, evaluated for the newest listed release.** One entry per target: the
control plane, then every registered host. **Every entry is evaluated against `available[0]`, the
newest listed release, and against nothing else.** That is stated flatly because it is the one
thing a reader could otherwise assume per-release: this amendment does not carry a per-release
eligibility matrix, and a client must not present one. When `available` is empty, every target is
`eligible: false` with `reason: "no_release"`.

`eligible: true` always carries `reason: null`; `eligible: false` always carries exactly one
non-null `EligibilityReason`. Reasons are **stable identifiers the UI maps to text** — the server
never sends the sentence, so wording can be improved in the client without a contract change, and
a client that meets an unrecognized identifier must render it verbatim rather than drop the row.

The vocabulary is **closed** (`openapi.yaml` `EligibilityReason`):

| reason | produced when |
|---|---|
| `no_release` | `available` is empty — nothing has been detected on this channel, or everything detected is below the control plane's `schema_version`. Applies to every target kind. |
| `identity_unknown` | the target cannot be compared to a release at all: for a **host**, `identity_known` is false (any of the four fields null — an agent predating this amendment, or one that could not determine its own install); for the **control plane**, its `source_commit` is null (an unstamped build). |
| `up_to_date` | the target's `source_commit` already equals the newest listed release's. Not an error, and the UI says so; it is the common case on a current fleet. |
| `install_mode_source` | **host only** — `install_mode` is `"source"`. A source-built host is *told* about the release and shown the manual commands, and is never offered an apply: the images it runs were never pulled, so there is nothing to re-pin (`CONTEXT.md` "Install mode"). |
| `updater_absent` | **host only** — a host whose `updater_present` is false: no recovery actor answers on it (a host not installed with the seed has none). Nothing on that host can replace its containers, so an apply would have no actor. |
| `host_offline` | **host only** — the host's agent is not connected (`status` is `offline`). There is nobody to tell. A `draining` host is **not** in this state: a cordon is exactly the condition an apply wants. |
| `release_above_control_plane` | **host only** — the newest listed release's `schema_version` is strictly **above** the installed control plane's. An agent may never be moved past the control plane (ADR 0002), so this is a ceiling, not a queueing position: it stands until the control plane itself moves. |
| `control_plane_not_first` | **host only** — the release is *not* above the control plane's schema version, but the control plane is not running it yet (equal `schema_version`, different `source_commit` — the ordinary shape of consecutive edge builds, and of a stable release carrying no migration). Ordering, not a ceiling: apply the control plane and this clears (ADR 0002). |

**Precedence is fixed**, so two implementations cannot disagree about which of several true reasons
is reported. Evaluate in this order and report the first that holds:

1. `no_release`
2. `identity_unknown`
3. `up_to_date`
4. `install_mode_source`
5. `updater_absent`
6. `host_offline`
7. `release_above_control_plane`
8. `control_plane_not_first`

*(Platform-release apply, amendment 2 (#104/#114), **appends** `attempt_in_flight` (9) and
`run_active` (10) to this list and inserts nothing into it — see §"Platform-release apply". They
come last because they are the most transient facts on it, which is exactly the rule stated
below.)* *(Amendment 14 (#353) appends `below_floor`, which is produced by the per-host revert
refusal and never on a target entry, so it takes no position in this order; it also reads
"install mode is registry" below as "registry or owned", and `up_to_date` on an owned host as
"agent and recovery actor both on the release" — §"RH06 — Quasar-owned installation".)*

The durable facts outrank the transient ones deliberately: an offline source-built host reports
`install_mode_source`, because reconnecting would not change the answer.

The rule set this table implements, stated once as prose (from the #104 spec): **a host is eligible
when its install mode is registry, its updater is present, its identity is known, and the target
release is not above the control plane's release. An agent above the control plane is a fault. A
release below the installed control plane's schema version is never offered. Switching from edge
back to stable hides any stable release whose schema is behind the running edge build.**

**`faults`.** Everything wrong that is not an ineligibility. A fault never gates this read and never
gates anything else: it is reported so a wrong state is visible instead of silent. `host_id` and
`node_name` are null on an instance-scoped fault. `detail` is operator prose — never parsed, never
branched on. The vocabulary is **closed** (`openapi.yaml` `PlatformReleaseFaultKind`):

| kind | produced when |
|---|---|
| `agent_ahead_of_control_plane` | a host's reported `source_commit` matches a **known release** that orders **above** the installed control plane's release (`schema_version` DESC, then `built_at` DESC — the ordering `available` uses). ADR 0002 says this surface can never *create* that state; this is how it **reports** one an operator produced by hand. An agent on a commit matching no known release cannot be ordered and raises nothing — unrecognized is not ahead. |
| `identity_unknown` | a registered host whose `identity_known` is false, one fault per host. It is both an ineligibility (above) and a fault, deliberately: the target row explains why the button is absent, the fault is what a fleet-level "something needs attention" count reads. |

> **Amendment 26 — the release view has no `manifest_invalid` fault (#157), signed off by the
> operator 2026-10-11. It removes one value from a closed vocabulary; no control plane's
> behaviour changes.** `PlatformReleaseFaultKind` listed a third kind, `manifest_invalid`: a
> discovered release whose manifest asset is missing or fails validation was to be an
> instance-scoped fault whose `detail` names the release. It was specified and never
> implemented, and no shipped control plane has ever emitted it.
> - **Why it is removed, not implemented.** A manifest that fails validation carries no
>   trustworthy `source_commit`, `built_at` or `schema_version`, so the release is never stored
>   and there is no release for a fault to name. The same reason keeps it out of `available`.
> - **Where the condition is reported.** The detection job counts the releases it could not
>   read in its own run summary (`platform.release_detect`, §Background jobs), which an
>   operator reads in the Jobs tab. As shipped the count sits under the key `manifest_invalid`;
>   that is a count in a job summary, not a fault kind. A run summary is the runner's opaque
>   blob, and this amendment freezes nothing in it.
> - **What a client relies on.** A release with a missing or invalid manifest is **not
>   listed**, and that is all this view says about it. `faults` carries
>   `agent_ahead_of_control_plane` and `identity_unknown` only, and both name a host.
> - **Compatibility.** The value never appeared on the wire, so no response any control plane
>   has sent or will send changes. A client that still knows the kind never meets it from a
>   control plane on this amendment; a client on this amendment never meets it from an older
>   control plane. A client needs no change beyond dropping a dead case or label. The native
>   client does not read this admin view and needs none.
> - **What does not change.** `PlatformReleaseFault` keeps its shape: `host_id` and `node_name`
>   stay nullable and still mean an instance-scoped fault when null, though neither remaining
>   kind is one. The vocabulary stays closed.
>
> Backed by `openapi.yaml` (the enum value, and the descriptions that named the fault). The
> passages it corrects here: the not-listed rule and its amendment-14 note above, the fault
> table, `format_version` in §"The release manifest asset", amendment 3's "every rule `stable`
> applies", and two sentences in §"RH06 — Quasar-owned installation". **`agent-api.md`,
> `schema.md` and `signaling.md` are untouched**; no route, field, status or error code changes.

Errors: `401`, `403`. A fleet with no hosts, no releases, and a failing detector is still a `200` —
this endpoint reports posture, and "nothing to report" is posture.

### Channel and edge branch — on `/v1/admin/settings`, not routes of their own

The channel and the edge branch are **instance-wide singleton settings**, exactly like
`registration_mode`, `storage_provider` and `allowed_origins`. They ride the existing settings
envelope and PATCH body; **this amendment adds no new route for them**, which is why §Authorization
gains a note rather than two rows. A separate route would fork the admin settings surface,
duplicate its auth and audit wiring, and make a UI issue two calls to render one form.

```json
// GET /v1/admin/settings — 200 (excerpt; every existing field is unchanged)
{ "settings": { "registration_mode": "closed", "release_channel": "stable",
                "release_edge_branch": "develop", "updated_by": "<uuid|null>", "updated_at": "..." } }
// PATCH /v1/admin/settings — request (partial, as always)
{ "release_channel": "edge", "release_edge_branch": "develop" }
```

- **`release_channel`** — `stable` | `beta` | `edge`, **default `stable`** (`beta` added by
  amendment 3, §Platform-release beta channel). *(Amendment 16: an owned install — a control plane
  running under a recovery actor — starts on `edge` instead, because every release of owned
  installs is an edge build until a stable one ships. Seeded once, at the first boot, and never
  rewritten; `schema.md` `instance_settings.release_channel`.)* Anything else is `400
  validation_failed`. Takes effect immediately, with no redeploy: the next
  `GET /v1/admin/platform/releases` selects a different set of rows. *(Amendment 48 adds
  `preview`, every build of `develop`: §"Platform-release preview channel".)*
- **`release_edge_branch`** — **default `develop`**. Validation: non-empty, at most **255**
  characters, and a valid git ref name component — **no whitespace, no `..`, no leading `-`, no
  control characters**. Anything else is `400 validation_failed`. It is validated (and stored)
  whatever the channel is, and it selects nothing while the channel is `stable`; it is never
  cleared by a channel switch, so switching to edge and back does not lose an operator's branch.
- **Optional-pointer PATCH semantics, exactly like every other settings field: absent = unchanged.**
  This is not a stylistic note. A plain non-pointer decode of an absent `release_channel` would
  read `""` (and of `release_edge_branch`, likewise), so an admin changing the registration mode
  would silently reset the instance's channel — the identical bug the `library_discovery_enabled`
  note above exists to prevent.
- **Neither field triggers detection.** Changing the channel or the branch changes what the next
  read *selects*, not what has been fetched; the detector runs on its schedule, and "check now"
  stays the jobs run-now action. A UI that wants an immediate answer after a channel switch issues
  that run explicitly.
- Audited by the existing `instance.settings.updated` event, whose `keys` array names whichever of
  the two changed. No new audit action.

**Detection's schedule is not part of this amendment.** It rides the existing jobs framework
(§Background jobs) as an ordinary job definition with an admin-editable schedule and a run history;
nothing about it needs a contract change here, and this surface deliberately exposes no schedule
field that would then have two owners. *(Amendment 48: the period now has one owner,
`release_check`; the window keeps its owner, the job. §"Platform-release preview channel".)*

### The release manifest asset

A stable release carries one machine-readable asset, **`platform-release-manifest.json`**, attached
to the GitHub Release and produced by the publish workflow from the same tag as the notes, so the
digests and the prose cannot disagree. Detection reads it; the admin surface serves it back
verbatim as `PlatformRelease.manifest`. Its shape is exactly:

```json
{
  "format_version": 1,
  "version": "0.2.0-rc.1",
  "prerelease": true,
  "source_commit": "<40 lowercase hex>",
  "built_at": "2026-09-04T12:00:00Z",
  "schema_version": 74,
  "components": [
    { "name": "control-plane", "image": "ghcr.io/accreleus/quasar/quasar-control-plane", "digest": "sha256:<64 lowercase hex>" },
    { "name": "node-agent",    "image": "ghcr.io/accreleus/quasar/quasar-node-agent",    "digest": "sha256:<64 lowercase hex>" }
  ]
}
```

- **`format_version` and `schema_version` are different things, and the names are worth reading
  twice.** `format_version` is the version of *this document's format* (`1` today; a consumer that
  meets a `format_version` it does not know treats the manifest as invalid rather than guessing:
  the release is not listed, and no fault is raised — amendment 26). `schema_version` is the
  **database migration version** the release's control-plane image embeds — the ADR 0002
  ordering key used everywhere above.
- **`image` is a registry reference with no tag and no digest** — the repository name alone —
  and `digest` is the `sha256:…` form beside it. Consumers compose `image@digest`. **A tag is
  never an identity** (ADR 0001): the manifest names the only form that cannot be moved under a
  running fleet, and it names it in exactly one place, so an `image` that already carried a tag
  or a digest could only disagree with the field that is authoritative.
- **Exactly two components, in this order: `control-plane`, then `node-agent`.** The order is
  **normative, not presentational** — the publish workflow's validator (#108) emits and checks
  exactly this sequence, so a consumer validates positionally rather than searching by name, and
  a reordered manifest is invalid rather than quietly accepted. They are the platform release
  (`CONTEXT.md` "Platform release"): the control plane, which carries the web client, and the node
  agent. App catalog images have their own version and push machinery and never appear here.
- `version` is the semver without a leading `v`; `prerelease` mirrors the tag's prerelease status,
  and is what keeps a release candidate off the stable channel.
- **Naming note:** `scripts/release/release-manifest.json` in the `quasar` superproject is a
  **different file** — the release-preflight input set — and predates this. The asset is named
  `platform-release-manifest.json` precisely so the two never collide in a directory, a log line,
  or a conversation.
- *(Amendment 14, #353:)* an RH06-era release also carries **`platform-release-manifest.v2.json`**,
  format 2, with a third component (`recovery-actor`) and a `floor`. Nothing above changes for this
  asset or for a consumer that reads only it; format 2 lives under its own name precisely so that
  holds. See §"RH06 — Quasar-owned installation", "Release manifest format 2".

---

## Platform-release apply (amendment 2, #104/#114, additive, admin-gated)

> **Amendment — platform-release apply (amendment 2, #104/#114), additive, requires sign-off
> (pre-authorised by the operator 2026-09-05).** The write half of the platform-release feature.
> Adds **seven admin endpoints** — fleet apply, its runs, its cancel, per-host apply, per-host
> revert, and apply history — and **one optional field on `PlatformReleaseView`** (`active_apply`).
> **Additive throughout:** no existing shape, status code, route, or behaviour changes; amendment
> 1's two reads are untouched; `EligibilityReason` gains two values at the **end** of its
> precedence order (which amendment 1 already told clients to expect by requiring that an
> unrecognised identifier be rendered verbatim). Persisted in `schema.md`
> `platform_apply_runs` / `platform_apply_attempts` (migration 0075, **provisional**). The wire to
> a host is `agent-api.md` §`release_apply` / §`release_state`.
>
> **Every operation below is `RequireAuth → RequireAdmin`, server-enforced**, and enumerated in
> §Authorization. **Every one is authored ahead of the server** and carries
> `x-unimplemented: true` in `openapi.yaml` until #116 (per-host apply), #117 (fleet apply) and
> #118 (revert) register it.
>
> **Why one extra field on the view rather than a new one per target.** The Releases page must be
> able to show an apply that is in flight, including a **standalone** per-host apply that belongs
> to no fleet run. A per-target `waiting_on_sessions` field would cover only half of that and would
> put the same attempt in two places in one response, where the two can disagree. One nullable
> `active_apply` object — the active run, if any, plus **every open attempt** — covers both cases,
> is a single field, and lets a client join attempts to `targets` by `host_id` (`null` = the
> control plane). That is the smaller change, and it is the one made.

### The shape of an apply, once, before the endpoints

**A target is the control plane or one host, and an attempt is one target's move to one digest
set.** `POST /v1/admin/platform/apply` starts a **fleet run** over every target in ADR 0002 order;
`POST /v1/admin/platform/hosts/{id}/apply` starts a **standalone attempt** with no run. Both
produce `platform_apply_attempts` rows and both appear in the history; a run is fleet ordering, not
a different kind of work.

**The control-plane target does not use `agent-api.md`.** The control plane is applied by the
**recovery actor** on its own machine, over that machine's control socket — not over an agent
WebSocket, and never by asking a node agent (`agent-api.md` §`release_apply` states the same rule
from the other side). Consequences a client must know:

- The control plane **cannot report its own success**: applying it kills the process holding the
  request. It persists `platform_apply_attempts.updater_request_id` **before** calling the updater,
  and on boot it **polls that id until terminal**. Reading the result once at boot is wrong — the
  new container is up while the executor is still in `recreating` (#113 prototype finding 2) — and
  the binary's own liveness on the new build is the real evidence. An attempt whose requested
  control-plane digest matches the release the booted binary reports (`GET
  /v1/admin/platform/identity`) is `succeeded`, whatever a late result file says.
- **A fleet run survives the restart it causes.** The run row, its state, its `current_target` and
  its `cancel_requested` flag are all in Postgres, so the control plane that boots on the new image
  resumes the run at the next target. This is why cancel is a persisted flag and not an in-memory
  signal.
- **One automatic restore exists, and only one.** If the new control-plane container **never
  started** (`State.StartedAt` zero — `agent-api.md` reason `never_started`), the updater restores
  the previous digests **itself**, because no migration can have run (ADR 0002 holds) and there is
  no console left for an operator to press Revert in. If it started and then failed, it is left
  failed: it ran, so assume it did whatever it does, and the attempt's `previous_digests` plus
  `output` are the copy-paste manual recipe. *(Amended by amendment 9, #185/#188: a **host**
  whose new agent container fails its health wait IS restored, by its updater, and the control
  plane records the restore as a `kind: auto_revert` attempt — §"Self-update hardening". The
  control-plane rule above is unchanged: a started control plane may have migrated.)* The
  operator's own `POST /v1/admin/platform/hosts/{id}/revert` remains for every other case.
  *(Amendment 14, #353: on an **owned** machine the control-plane target is applied by the
  **recovery actor** on that machine over its control socket, possibly moving the actor first, and
  the ADR 0004 amendment widens the automatic restore to a control plane that never passed a health
  check on a release that does not migrate; a migrating failure is never restored automatically and
  names the pre-update dump and the `restore` command instead — §"RH06 — Quasar-owned
  installation".)*

**The control-plane attempt drains the whole fleet first only when the release carries a
migration** (amendment 6, #153) — that is, when the release's `migrates` is true, its
`schema_version` being above the control plane's. A recreate on its own no longer ends a `running`
session: the agent holds it and the client re-attaches signalling in place rather than rebuilding a
media path that is still carrying the stream (`signaling.md`, #128).

- **A migrating attempt behaves as it did before this amendment.** It reports
  `state:"waiting_sessions"` with `sessions_remaining` as the **instance-wide** non-terminal
  session count and waits for zero. The reason is no longer the restart: a held session's row is
  read back by a binary that has just migrated the database underneath it, and every migration in
  this schema was authored under "no session is live while I run". Nothing verifies a migration
  against a live row and the sequencer cannot read the SQL, so it does not gamble.
- **`force: true` on a migrating attempt STOPS those sessions** rather than skipping the wait.
  It keeps its meaning — the operator is agreeing to end N live sessions — but it is now
  discharged rather than assumed: the run `session_stop`s every host it cordoned and then still
  waits for the count to reach zero before the release is sent, which takes seconds instead of
  however long a player stays. A forced attempt that cannot reach zero before the apply deadline
  fails `timeout` rather than migrating over the sessions anyway.
- **A NON-migrating attempt drains nothing and reports no `sessions_remaining`.** It goes
  `queued` → `pending`; `sessions_remaining` stays `null`, because no `running` session is being
  waited on or lost, and `force` has no such wait to skip. It does briefly let **in-flight**
  sessions — non-terminal but not yet `running` — settle before the recreate, since those have no
  owner left afterwards and the agent fails them on reconnect. That wait is bounded, is skipped by
  `force`, never enters `waiting_sessions`, and expiring does not fail the attempt: at stake is a
  launch that was going to fail regardless, never a live stream.
- **A release the control plane cannot read is treated as migrating**, and drains. An unnecessary
  drain costs sessions visibly; a missing one runs a migration under live sessions and nothing
  sees it.

**Either way the run cordons every host for its duration**, because every host in the run is about
to be recreated at its own step and a session that lands mid-run is one the run would end.
*(Amendment 39, #759: when it cordons, it stops every parked session on those hosts, and so does a
host attempt, §Warm Steam, "Drains and platform applies".)* The
cordons the run imposed are released when it reaches a terminal state, and a host it found already
cordoned stays cordoned. **Host attempts are unchanged** by this amendment: recreating an agent
does end that host's sessions, so a host attempt drains exactly as documented below.

**A run may be started by the schedule rather than by an admin** (amendment 8, #122). With
`platform_auto_apply` on, a successful `platform.release_detect` pass may start a fleet run itself;
that run reports `unattended: true`, and a client should say so, because an admin finding a fleet
run they did not start is owed the explanation. It is the SAME run in every other respect — same
sequencer, same ordering, same cordons, same drain decision, same ADR 0002 rules. Four things
constrain it, and each is a refusal rather than a setting:

- **A release whose `migrates` is true is NEVER applied unattended.** It is still detected, still
  listed, still banners; it waits for a person. A migrating attempt drains the whole instance by
  design, and ending every live session with nobody watching is not something to do on a schedule.
  A non-migrating one costs no `running` session anything, which is what makes the rest of this
  safe.
- **An unattended run never carries `force`.** `force` is the operator agreeing to end N live
  sessions, and there is no operator; on a migrating release it now also stops those sessions
  (above), which this path cannot reach anyway.
- **There is no window of its own.** The pass runs from the detection job, so that job's schedule is
  the window — one schedule, already editable in the Jobs tab, that cannot disagree with itself.
- **A failed unattended run suppresses THAT RELEASE, not the feature.** It is not retried on the
  next pass; a newer release is still tried, and an admin applying the failed one themselves clears
  the suppression. A single flaky host must not end automatic updates for an instance.

Whether a pass acted, and why it did not, is recorded in the detection job's run summary
(§Background jobs) — there is no new endpoint and no new state.

**A host attempt drains first, and the agent never does session logic.** Before sending
`release_apply` the control plane cordons the host and waits for zero non-terminal sessions,
reporting `state:"waiting_sessions"` with `sessions_remaining` while it waits. `force: true` skips
the wait and stops the sessions that are running — **and the UI must say how many**, because that
count is exactly what the operator is agreeing to lose. Either way, **recreating the agent kills
every session on the host** (#113 prototype finding 3); the agent is told which decision was made
and acts identically on both, and the drain exists so the usual case loses nothing.

**Success for a host attempt is the new agent's `register`.** As with the control plane, the
process that would have reported `succeeded` is the process being replaced. The control plane
resolves a host attempt `succeeded` when that host registers, after the attempt started, reporting
the requested release's `source_commit` in amendment 1's identity fields. A `release_state`
carrying `succeeded` is corroboration, not the gate.

**Deadlines and the silent old agent.** The `release_apply` **ack timeout is 10 s**; a silent agent
predates the amendment, so the attempt is recorded `failed` with reason `unsupported`, is **not**
retried, and the endpoint answers `501 apply_unsupported`. The host is treated as not supporting
apply **until its next `register`** — a `register` is the only evidence the build changed. After an
accepted ack, an attempt that has not reached a terminal state within the **apply deadline of 15
minutes** is recorded `failed` with reason `timeout`; the deadline is generous because a cold pull
of a platform image on a slow link legitimately takes minutes, and it exists so a run can never
wedge forever on one target.

### States and reasons — one vocabulary, shared with the wire

**`ApplyRunState`** — `pending` | `running` | `succeeded` | `failed` | `cancelled`, plus amendment
9's appended **`succeeded_partial`** (§"Self-update hardening"). A run `succeeded` only when
**every** target it reached succeeded and it passed over nothing that was behind. **A run stops at
its first failed target**: past a failed control plane, continuing would move agents onto a release
the control plane is not on (ADR 0002), and past a failed host, continuing would be marching a
known-bad digest set across the fleet. So a **`failed` run has no partial variant** — it may well
have succeeded targets behind it, and the per-target `attempts` are where that is read.
`succeeded_partial` is the other case: nothing failed, but a host was skipped that was not
`up_to_date`, and the fleet is on mixed versions.

**`ApplyAttemptState`** — `queued` | `waiting_sessions` | `pending` | `pulling` | `recreating` |
`verifying` | `succeeded` | `failed` | `cancelled`. The six middle values are exactly
`agent-api.md` `release_state.state`, relayed unchanged. The two before them are control-plane-only
and precede the wire: `queued` (a run target not yet reached; the command has not been sent) and
`waiting_sessions` (draining, with `sessions_remaining`). `cancelled` applies **only** to an
attempt a cancel caught in one of those two states — **cancel never interrupts an attempt that has
been sent.**

**`ApplyFailureReason`** — the closed vocabulary is `agent-api.md` §`release_state`'s, verbatim, so
one client-side mapping serves the wire, this API and the history: `updater_absent`, `busy`,
`invalid`, `namespace_rejected`, `digest_malformed`, `pull_failed`, `recreate_failed`,
`never_started`, `unhealthy`, `updater_unreachable`, `timeout`, plus the control-plane-only
**`unsupported`** (no ack within the ack timeout), plus amendment 5's two appended signature
refusals **`signature_missing`** and **`signature_invalid`** (#120). `reason` is non-null exactly
when the state is `failed`. The two signature values are **appended**, so no existing identifier
moves. Signature verification is **on by default** (`verify`, ADR 0003 as amended by accreleus/quasar#621, amendment 94), so
both occur on a stock instance: `signature_missing` when a request names a release version that
publishes no signature, `signature_invalid` when a signature does not verify or cannot be
fetched. A client meeting an unrecognized value still renders it verbatim.
*(Amendment 14, #353, appends `recipe_unsupported`, `owner_conflict`, `backup_failed`,
`backup_unconfirmed` and `interrupted` after them, produced only by an owned machine —
§"RH06 — Quasar-owned installation", "Failure reasons".)*

**`EligibilityReason` gains two values, appended to amendment 1's fixed precedence.** They are
appended rather than inserted, so no existing evaluation changes:

| reason | produced when |
|---|---|
| `attempt_in_flight` | this target already has an open `platform_apply_attempts` row. More specific than `run_active` — it is about *this* target — so it is evaluated first. |
| `run_active` | a fleet run is `pending` or `running` on this instance, so no standalone apply may start. Applies to every target kind. |

Full precedence, evaluate in order and report the first that holds:
`no_release` → `identity_unknown` → `up_to_date` → `install_mode_source` → `updater_absent` →
`host_offline` → `release_above_control_plane` → `control_plane_not_first` →
**`attempt_in_flight`** → **`run_active`**. The two new ones come last because they are the most
transient facts on the list, and amendment 1's rule that durable reasons outrank transient ones is
what fixes their position.

### `POST /v1/admin/platform/apply` — fleet apply of one release (admin)

`RequireAuth → RequireAdmin`. Applies one release across the instance: **the control plane first,
then every eligible host, in sequence** (ADR 0002). Returns immediately with the run; the work is
asynchronous and is watched through the run endpoints or through `active_apply` on the release
view.

```json
// request
{ "release_id": "<uuid>", "force": false }
// 202 Accepted
{ "run": { "id": "<uuid>", "release_id": "<uuid>", "state": "pending", "force": false,
           "requested_by": "<uuid>", "cancel_requested": false,
           "current_target": null, "current_host_id": null, "error": null,
           "skipped": [],
           "created_at": "...", "started_at": null, "finished_at": null,
           "attempts": [] } }
```

- **`release_id`** *(uuid, required)* — a `platform_releases` row id, as served in
  `GET /v1/admin/platform/releases` `available[].id`.
- **`force`** *(boolean, optional, default `false`)* — applies to **every target in this run, the
  control plane included**: skip the zero-sessions wait and stop whatever is running. It exists on
  the fleet body, and not only on the per-host one, because a fleet run whose every target waits
  for a natural drain can otherwise stall indefinitely with no way to say "go now" short of
  cancelling and applying host by host.
- **`external_backup_confirmed`** *(boolean, optional, default `false`; amendment 14, #353)* — the
  operator's confirmation that a current backup of an **operator-supplied** database exists. Read
  only when the release migrates and the control plane's machine is owned with an external
  database; without it that control-plane step fails `backup_unconfirmed` before anything stops.
  Ignored everywhere else. See §"RH06 — Quasar-owned installation", "Migrating updates".
- **Which hosts are targets** is decided **when each target is reached**, not when the run is
  created, and by exactly amendment 1's eligibility rule (`identity_known`, `install_mode` is
  `registry`, `updater_present`, not above the control plane's release, host not offline). A host
  that is ineligible at its turn is **skipped and produces no attempt row** — an ineligibility is
  not a failure, and a run must not go `failed` because a host happened to be offline. Skips are
  reported on the run as `skipped: [{host_id, node_name, reason}]`, carrying amendment 1's
  `EligibilityReason`, so "why did my host not move" is answered by the run itself rather than only
  by a later re-read of the release view. A run over a fleet in which nothing is eligible is a
  `202` whose run reaches `succeeded` with an empty `attempts` list — "there was nothing to do" is
  a legitimate outcome, not a refusal.
- **Errors.** `404 not_found` — no such release. **`422 release_below_schema_version`** — the
  release's `schema_version` is below the installed control plane's; this can never become true, so
  it is unprocessable rather than a conflict (ADR 0002). **`409 release_not_offered`** — the
  release is not in the current release view's `available` for any other reason (it is on the other
  channel, it is a prerelease while the channel is `stable`, or its manifest is missing or invalid
  and there is nothing to pin it by — ADR 0001); a channel switch or a re-detection can change
  this, which is why it is a conflict. **`409 run_active`** — a fleet run is already `pending` or
  `running`; the refusal is the database's (`platform_apply_runs_active_uk`), not a code check, so
  two simultaneous requests cannot both win. **`409 attempt_in_flight`** — a standalone attempt is
  open on some target. `401` / `403` as everywhere.
- Audited as **`platform.apply.run`**, target type `platform`, with the release id, its
  `source_commit` and `force` — identifiers only, no digests-as-prose and no notes — and, since
  amendment 14, `external_backup_confirmed`.

### `GET /v1/admin/platform/apply/runs` — fleet runs (admin)

`RequireAuth → RequireAdmin`. Newest first (`created_at DESC, id DESC`). `limit` 1–200, default 20.
Each run carries its attempts; an active run is first by construction, and there is at most one.

```json
// 200
{ "runs": [ { "id": "<uuid>", "release_id": "<uuid>", "state": "running", "...": "...",
              "attempts": [ { "...": "one ApplyAttempt per target reached" } ] } ] }
```

### `GET /v1/admin/platform/apply/runs/{id}` — one run (admin)

`RequireAuth → RequireAdmin`. The run with its **full** per-target attempts, in the order the run
reached them (control plane first). `404 not_found`.

### `POST /v1/admin/platform/apply/runs/{id}/cancel` — stop before the next target (admin)

`RequireAuth → RequireAdmin`. Sets the run's cancel flag.

```json
// 200 — the run as it stands; state is still "running" if an attempt is in flight
{ "run": { "id": "<uuid>", "state": "running", "cancel_requested": true,
           "cancel_requested_at": "...", "...": "..." } }
```

- **It stops the run before its next target and never interrupts an in-flight attempt.** A pull or
  a recreate that is already running finishes; the run goes `cancelled` when that attempt
  terminates. Interrupting a recreate is how a stack is left with no container at all (#113
  prototype finding 5), so this endpoint deliberately cannot do it.
- An attempt still `queued` or `waiting_sessions` becomes `cancelled` at once — nothing was sent.
- **Idempotent.** Cancelling an already-cancelling run is a `200` no-op.
- **The flag is persisted**, so a cancel issued while the run's control-plane target is restarting
  the control plane is still honoured by the binary that boots.
- **Errors:** `404 not_found`; **`409 run_not_active`** — the run is already terminal, and there is
  nothing to stop. Audited as **`platform.apply.cancel`**.

### `POST /v1/admin/platform/hosts/{id}/apply` — apply one release to one host (admin)

`RequireAuth → RequireAdmin`. A **standalone attempt**: no run, no fleet ordering. This is the
operator fixing or moving one box, and it is refused while a fleet run is active.

```json
// request
{ "release_id": "<uuid>", "force": false }
// 202 Accepted
{ "attempt": { "id": "<uuid>", "run_id": null, "kind": "apply", "target": "host",
               "host_id": "<uuid>", "node_name": "gpu-host-01", "release_id": "<uuid>",
               "requested_digests": [ { "name": "node-agent",
                                        "image": "ghcr.io/accreleus/quasar/quasar-node-agent",
                                        "digest": "sha256:<64 hex>" } ],
               "previous_digests": [], "state": "waiting_sessions",
               "reason": null, "sessions_remaining": 2, "force": false,
               "output": "", "requested_by": "<uuid>",
               "created_at": "...", "started_at": null, "finished_at": null } }
```

- **`release_id`** *(uuid, required)*. **`force`** *(boolean, optional, default `false`)* —
  **skip the zero-sessions wait and stop the N sessions running on this host.** The count is
  reported as `sessions_remaining` on the attempt before the apply is sent, and a client MUST show
  it in the confirmation: `force` is the operator agreeing to end N live sessions, and a
  confirmation that does not name N is not informed consent. With `force: false` the host is
  cordoned and the attempt sits in `waiting_sessions` until the count reaches zero (or the apply
  deadline expires, giving `failed` / `timeout`).
- **Only the node-agent image is sent.** `requested_digests` is the release manifest's `node-agent`
  component and nothing else; the control-plane component is never sent to a host
  (`agent-api.md` §`release_apply`). *(Amendment 14, #353: on an **owned** host the release's
  `recovery-actor` component is sent too, first, when the host's actor is not on the release —
  §"RH06 — Quasar-owned installation", "Components of an apply on an owned machine". The
  control-plane component is still never sent to a host.)*
- **The host is cordoned for the duration and uncordoned afterwards**, whatever the outcome — a
  host left `draining` by a failed apply would silently drop out of scheduling. A host an admin had
  **already** cordoned stays cordoned: the apply restores the cordon state it found, it does not
  impose one.
- **Errors.** `404 not_found` (no such host, or no such release). `422
  release_below_schema_version`. `409 release_not_offered`. **`409 host_not_eligible`** — the host
  is not eligible for this release; the body carries `reason`, one amendment-1 `EligibilityReason`
  (`identity_unknown`, `install_mode_source`, `updater_absent`, `host_offline`,
  `release_above_control_plane`, `control_plane_not_first`, `up_to_date`). Reusing that closed
  vocabulary rather than minting refusal identifiers means the button's absence and the endpoint's
  refusal are explained by the same string. **`409 attempt_in_flight`** (this host already has an
  open attempt — the database's `platform_apply_attempts_open_target_uk`, not a code check).
  **`409 run_active`** (a fleet run owns the fleet right now). **`501 apply_unsupported`** — the
  agent never acked within 10 s, so it predates the amendment; the attempt is recorded `failed` /
  `unsupported` and is not retried until that host registers again. Audited as
  **`platform.apply.host`**.

### `POST /v1/admin/platform/hosts/{id}/revert` — put a host back on its previous digests (admin)

`RequireAuth → RequireAdmin`. **A revert is an apply with an older digest set.** It uses the same
`agent-api.md` `release_apply` message, the same states and the same reasons; the only thing that
distinguishes it is `kind: "revert"` on the attempt, which exists so the history can say which
button was pressed. There is deliberately **no revert message on the wire** — a second message
that did the same thing would be a second implementation of it.

```json
// request — force is optional, exactly as for apply
{ "force": false }
// 202 Accepted
{ "attempt": { "id": "<uuid>", "run_id": null, "kind": "revert", "target": "host",
               "host_id": "<uuid>", "release_id": "<uuid|null>",
               "requested_digests": [ { "name": "node-agent", "image": "...", "digest": "sha256:<64 hex>" } ],
               "state": "waiting_sessions", "...": "..." } }
```

- **The target digests are the `previous_digests` recorded on that host's last `succeeded`
  attempt**, and nothing else. Not "the previous release", not a version the admin picks: a digest
  set that was observed running on **this** host. `release_id` on the resulting attempt is the
  `platform_releases` row those digests belong to **when one is still known**, and `null` otherwise
  — the digests are the authority, the release row is provenance (`schema.md`).
- **There is no revert to an arbitrary release, and no version picker.** ADR 0002: the UI never
  offers a downgrade, and the one exception is this — going back to the digests a host was
  demonstrably on a moment ago. Reverting the **control plane** is not offered at all, at any
  depth: it carries migrations, and rolling it below the database's applied version is the
  crash-loop this whole design is shaped to prevent. Revert exists for agents, which carry no
  migrations.
- **Bounded by ADR 0002 all the same.** If the previous digest set orders **above** the control
  plane's current release, the revert is refused with `409 host_not_eligible` and
  `reason: "release_above_control_plane"`. That is only reachable when the control plane itself was
  moved backwards by hand, and it is refused rather than performed because "put the agent back" is
  never worth creating an agent-ahead-of-control-plane fault.
- *(Amendment 14, #353.)* On an **owned** host the revert also puts the **recovery actor** back when
  the previous digest set names it, ordered `[node-agent, recovery-actor]`, and it is bounded by the
  installed control plane's **floor** as well as by its release: a revert from, or to, an agent or
  recovery actor below the floor is refused `409 host_not_eligible` with `reason: "below_floor"`
  (§"RH06 — Quasar-owned installation", "`below_floor`").
- **Errors.** `404 not_found`. **`409 nothing_to_revert`** — this host has no succeeded attempt, or
  its last succeeded attempt recorded no previous digests (`previous_digests` is `[]`, e.g. the
  updater could not determine them). `409 host_not_eligible` (with `reason`), `409
  attempt_in_flight`, `409 run_active`, `501 apply_unsupported` — all exactly as for apply. Audited
  as **`platform.revert.host`**.

### `GET /v1/admin/platform/attempts` — apply history (admin)

`RequireAuth → RequireAdmin`. Every attempt this instance has made, **newest first**
(`created_at DESC, id DESC`), **including control-plane attempts and reverts** — the one place an
operator can read "what has this instance done to itself".

```
GET /v1/admin/platform/attempts?host_id=<uuid>&limit=50
```

- **`host_id`** *(uuid, optional)* — narrow to one host. Omitted, the response spans the whole
  instance, control-plane attempts included (those have `host_id: null`). There is deliberately no
  `target=control_plane` filter: `host_id` absent already means "everything", and a second, partly
  overlapping filter is how two clients come to disagree about what a list contains.
- **`limit`** *(integer, optional)* — 1–200, default 50. Out of range is `400 validation_failed`.
- Every attempt carries its `kind` (`apply` | `revert`), `target` (`control_plane` | `host`),
  `run_id` (`null` for a standalone action), the digests it requested and the digests it replaced,
  its state, its `reason` if it failed, and its bounded `output`.

```json
// 200
{ "attempts": [ { "id": "<uuid>", "run_id": null, "kind": "revert", "target": "host",
                  "host_id": "<uuid>", "node_name": "gpu-host-01", "release_id": null,
                  "requested_digests": [ { "name": "node-agent", "image": "...", "digest": "sha256:<64 hex>" } ],
                  "previous_digests": [ { "name": "node-agent", "digest": "sha256:<64 hex>" } ],
                  "state": "succeeded", "reason": null, "sessions_remaining": null,
                  "force": true, "output": "", "requested_by": "<uuid>",
                  "created_at": "...", "started_at": "...", "finished_at": "..." } ] }
```

- `404` is not a shape here — an unknown `host_id` yields an empty list, since "this host has no
  history" and "this host is gone" are the same answer to the question being asked.
- Errors: `400 validation_failed` (a `limit` out of range, a `host_id` that is not a uuid), `401`,
  `403`.

### `GET /v1/admin/platform/releases` gains `active_apply` (additive)

The release view (amendment 1) gains **one optional field**, `active_apply`. Everything else in
that response is unchanged, and a server that predates this amendment simply does not send it.

```json
{
  "channel": "stable", "...": "every amendment-1 field, unchanged",
  "active_apply": {
    "run": { "id": "<uuid>", "release_id": "<uuid>", "state": "running", "...": "..." },
    "attempts": [
      { "id": "<uuid>", "target": "host", "host_id": "<uuid>", "kind": "apply",
        "state": "waiting_sessions", "sessions_remaining": 2, "...": "..." }
    ]
  }
}
```

- **`active_apply`** is `null` when nothing is in flight, and is **always serialized** by a server
  implementing this amendment (`null` is the answer, not the absence of one).
- **`run`** is the active fleet run or `null` — there is at most one
  (`platform_apply_runs_active_uk`).
- **`attempts`** is **every open attempt on the instance**, whether it belongs to that run or is a
  standalone per-host apply or revert. A client renders "waiting on N sessions" for a target by
  finding the attempt whose `host_id` matches the `targets` entry (`null` = the control plane) and
  reading `state` and `sessions_remaining`.
- **`targets` gains no field.** The same attempt in two places in one response is a way for the two
  to disagree; the join by `host_id` costs a client one line and cannot.

---

## Platform-release beta channel (amendment 3, #121, additive, admin-gated)

> **Amendment — beta release channel (#121), additive, admin-gated, requires sign-off.** Widens
> **one enum**: `release_channel` on the instance-settings envelope and PATCH body, and `channel`
> on `PlatformReleaseView`, gain the value **`beta`**. Nothing else changes — no route, no field,
> no status code, no message. `PlatformRelease.channel` is deliberately **not** widened.
> Storage: `schema.md` `instance_settings.release_channel`, migration 0079 (one widened `CHECK`).
> Vocabulary is `CONTEXT.md` §"Channel". ADR 0001 and ADR 0002 are unchanged and unweakened.

### What `beta` is

`beta` offers the releases `stable` offers **and the prereleases among them**. That is the whole
of the feature: a release candidate is already published, already carries a
`platform-release-manifest.json`, and is already detected and cached — the stable channel simply
declines to list it. `beta` is the channel that lists it.

**It stores nothing of its own.** Detection records every GitHub Release, prerelease or not, as a
`platform_releases` row on channel `stable` carrying its `prerelease` flag. `beta` selects those
same rows. Three consequences a client and an operator can rely on:

- **Switching to or from `beta` re-detects nothing and writes nothing.** It changes which rows the
  next read selects, exactly as the `stable`/`edge` switch already does.
- **`PlatformRelease.channel` reads `stable` while the instance is on `beta`.** The row reports
  where it is stored; the view's top-level `channel` reports what the instance follows. This is the
  one place the two differ, and it is why `PlatformRelease.channel` keeps the enum it had.
- **`beta` is a GitHub-Releases channel, not a branch channel.** `release_edge_branch` selects
  nothing on it, exactly as on `stable`, and is still stored and still never cleared.

Every rule `stable` applies still applies: a release below the installed control plane's
`schema_version` is not listed (ADR 0002), and a release with a missing or invalid manifest is not
listed either (ADR 0001; it raises no fault — amendment 26 removed the `manifest_invalid` kind
this sentence named). The **only** rule `beta` drops is the one that hides prereleases.

### Ordering: SemVer precedence, between the two existing keys

`available` on `beta` orders by **`schema_version` DESC, then SemVer 2.0.0 §11 precedence DESC,
then `built_at` DESC, then `id`**. `schema_version` stays first: it is the key with a consequence
(ADR 0002).

Precedence is not string order and not publication order:

```
0.2.0-rc.1  <  0.2.0-rc.2  <  0.2.0  <  0.2.1-rc.1  <  0.2.1  <  0.3.0-rc.1
0.3.0-rc.9  <  0.3.0-rc.10                      (numeric identifiers compare numerically)
```

`beta` is the only channel that needs this, and the reason is publication order. A release
candidate is cut from the development branch while a patch is cut from the release branch, so
`0.3.0-rc.1` can be **built before** the `0.2.5` that orders below it; ordering by `built_at`
alone would then put `0.2.5` first and offer an instance running `0.3.0-rc.1` a move backwards.
`stable` versions are cut monotonically, and an `edge` build has no version at all, so both keep
the ordering they had.

A version that does not parse as SemVer is ordered strictly **below** every release whose version
does, with `built_at` breaking ties inside each group (amendment 7, #121). Consulting SemVer only
for a pair where BOTH versions parse is **not a total order** — mix one unparseable row in and the
comparison cycles, leaving the database's scan order to decide which release is headlined. Ranking
the unorderable rows beneath the orderable ones is the smallest rule that is total and still gives
an invented order to nothing. No release the sanctioned publishing lane can produce reaches this
case at all: a manifest whose version does not parse is now rejected outright, as is one whose
`prerelease` flag disagrees with its version string.

### Switching back to `stable` — the instance waits, it is never rolled back

**No channel offers a build that orders below the one installed.** Concretely: when the running
control plane's `version` is a **prerelease**, a release at the same `schema_version` whose version
orders below it is **not listed in `available`** on any channel.

This is what a switch from `beta` back to `stable` runs into, and it is deliberate. An instance
that took `0.3.0-rc.1` from `beta` and then switches to `stable` sees:

- **`0.3.0` published** → listed, offered, applied normally. The switch is complete.
- **`0.3.0` not yet published, newest stable is `0.2.5`** → `available` is **empty**, and every
  target reports `no_release`. The instance stays on `0.3.0-rc.1` until `stable` passes it.

`available` is empty and `no_release` is the answer, rather than a new eligibility reason: the
`EligibilityReason` vocabulary is closed, and this is the same shape as the `edge`-to-`stable`
switch already documented above, where an instance ahead of every tagged release is correctly
offered nothing. **A downgrade is made unrepresentable rather than merely refused** — the release
is not in `available`, so no target is evaluated against it and no apply can name it (`POST
/v1/admin/platform/apply/*` rejects a release that is not listed, amendment 2).

An operator who genuinely wants to go backwards has the manual path the console already shows for
an ineligible target: it is a redeploy, and it is subject to ADR 0002 — a control-plane binary is
never rolled back below the database's applied migration version (`docs/upgrading.md`).

### What a client does

Render the third option and nothing else. There is no new endpoint, no new reason identifier, no
new fault kind, and no new field; a client that already renders `stable` and `edge` renders `beta`
by adding it to the channel control. A client that predates this amendment and meets
`"channel": "beta"` should render the value verbatim rather than failing — the same rule the
closed vocabularies above carry.

---

## Platform-release preview channel (amendment 48, #840, additive, admin-gated)

> **Amendment 48 — the `preview` release channel, its commit list, and a daily or weekly check
> (#840), signed off by the operator 2026-10-27. Additive: one enum value, one optional
> manifest field, one release field and one setting; no existing shape, route, status or error
> code changes.** `release_channel` on the instance-settings envelope and PATCH body,
> `PlatformReleaseView.channel` and `PlatformRelease.channel` gain **`preview`**; a preview
> manifest may carry **`commits`**; `PlatformRelease` gains **`new_commit_count`**; the settings
> envelope and PATCH body gain **`release_check`**. Storage: `schema.md`
> `instance_settings.release_channel` and `release_check`, `platform_releases.channel`, migration
> 0107. `agent-api.md` and `signaling.md` are untouched; ADR 0001, 0002 and 0003
> are unchanged.

### What `preview` is

`preview` offers **every build of `develop`**: the images workflow publishes one for each landing.
It is a branch channel like `edge`, and **every rule this contract states for an edge build holds
for a preview build**: the ordering (`schema_version` DESC, then `built_at` DESC), ADR 0002's
rules, `version` `null`, `notes` `""`, `compare_url`, one commit for every image, and the apply,
which carries `release.version` `null` as an edge apply does (so ADR 0003's `require` refuses it).
Three things differ:

- **Where it is read.** From the preview manifest below, not from branch tags. Its rows are stored
  on channel `preview`, and `PlatformRelease.manifest` serves the document verbatim.
  `release_edge_branch` and the view's `edge_branch` select nothing on `preview`.
- **Its notes are a commit list** carried in that manifest, and the release view says which of
  its entries are newer than the installed control plane (`new_commit_count`).
- **Its check defaults to daily** (`release_check`).

`edge` is unchanged: an on-demand build of `release_edge_branch`. A client that predates this
amendment and meets `"channel": "preview"` renders the value verbatim, as amendment 3 asked for
`beta`.

### The preview manifest

Each preview build publishes **one** document at the tag `preview` of `quasar-release-manifest`,
in the registry and repository the edge channel reads (by default
`ghcr.io/accreleus/quasar/quasar-release-manifest:preview`). It is an OCI image manifest with
**exactly one layer**, and that layer's bytes are the document. The workflow moves the tag to each
new build, and only after every image the document names is published.

The document is a format-2 manifest (§"Release manifest format 2") with these differences, and
one that differs in any other way is invalid:

```json
{
  "format_version": 2,
  "version": null,
  "prerelease": false,
  "source_commit": "<40 lowercase hex>",
  "built_at": "2026-10-27T12:00:00Z",
  "schema_version": 106,
  "components": [ "the three format-2 components, unchanged" ],
  "floor": [ "the two format-2 floor entries, unchanged" ],
  "commits": [
    { "commit": "<40 lowercase hex>", "subject": "#875 Classic layout marked deprecated" }
  ]
}
```

- **`version` is `null` and `prerelease` is `false`**: a preview build is a commit, not a
  version. The floor's "no floor version may order above `version`" has nothing to compare
  against and is not applied; each floor entry keeps its grammar.
- **One commit for every image.** Every component was built from `source_commit`, as on edge. A
  build never names an image carried forward from an earlier commit: `up_to_date`,
  `control_plane_not_first` and the post-apply `register` all match on this one commit.
- **`commits`** (optional): the build's first-parent history, newest first, from `source_commit`
  itself back to, and not including, the newest stable release tag reachable from it. At most
  **500** entries; a longer history is cut to the newest 500. Each entry is exactly `commit` (40
  lowercase hex) and `subject`: one line of at most 200 characters, `#<number> <title>` for a
  pull-request merge and the commit's subject line for any other commit. A subject is upstream
  text: a client renders it as plain text, never as markdown or HTML.
- **A preview manifest without `commits` is valid.** Its release is listed and applied as any
  other, and its `new_commit_count` is `null`.
- **Only a preview manifest may carry `commits`.** A release asset that carries it is invalid, so
  a stable release stays readable by a control plane that predates this amendment, which rejects
  an unknown key.
- **Detection reads the tag only while the channel is `preview`**, as it reads the edge branch
  only on `edge`, and keeps one row per `source_commit`. It calls only the registry: preview adds
  no call to the release repository's API. An unreachable registry fails the run (the view's
  `last_error`); a tag not yet published lists nothing; an invalid document is not listed and is
  counted in the run summary, as an invalid release asset is (amendment 26).

### `new_commit_count` — the commits newer than what is installed

`PlatformRelease` gains **`new_commit_count`**, always serialized by a server implementing this
amendment. On a preview release whose manifest carries `commits`, it is how many leading entries
the installed control plane does not run: the entries before the one whose `commit` equals the
installed control plane's `source_commit`, or all of them when none does (the installed build is
a stable release, an edge build, unstamped, or older than the list). `null` on every other
release. A client shows the first `new_commit_count` entries of `manifest.commits` as the commits
newer than what is installed. *(Amendment 83, accreleus/quasar#1211, 2026-11-16.)* It is `0` when
the installed control plane is newer than the release by the edge ordering rule: the same
`schema_version`, and the installed control plane's `built_at` is later than the release's. It is derived and served, like `migrates`, so the server and a
client cannot disagree about what counts as new.

### Daily or weekly — `release_check`

The settings envelope and PATCH body gain **`release_check`**: `"daily"` | `"weekly"` | `null`.
**`null`, the default, follows the channel: daily on `preview`, weekly on every other channel.**
PATCH: absent = unchanged, explicit `null` = follow the channel again, any other value is `400
validation_failed`. A channel switch never changes it. Audited by the existing
`instance.settings.updated` event.

`platform.release_detect` takes its period from it, one day or seven, read at every scheduling
decision, as `library.discovery` takes its period from the Libraries interval (amendment 28). The
jobs read reports that period as `interval_secs`, with `locked: true` and `locked_by`
`instance_settings.release_check`; a `PATCH` of `interval_secs` follows amendment 28's rule. The
window stays the Jobs tab's: `window_start`, `window_end` and `timezone` apply as before, and on
daily the window opens every day, whatever `window_days` holds.
`QUASAR_PLATFORM_RELEASE_DETECT_INTERVAL` stays authoritative when set, and is then what
`locked_by` names. A period saved on the job before this amendment is ignored, as amendment 28
did for `library.discovery`.

---

## Release notifications (amendment 4, #123, additive, admin-gated)

Amendments 1 and 2 gave the console a banner and an apply button. Both require someone to be
*looking at the console*. This amendment adds the one thing that reaches an operator who is not:
a **webhook**, POSTed once when the detector finds a release this instance could move to.

**A webhook and not email.** Email needs SMTP credentials, a sender identity, deliverability and a
bounce story before it delivers anything; a webhook is a URL and a POST, and it composes with
Slack, Discord, ntfy or a five-line script. Nothing here forecloses email later — the delivery
step is one function behind the same dedupe record.

### Four rules the delivery obeys

1. **It never breaks detection.** Notification runs *after* a successful detection pass, and no
   outcome of it can fail that pass or hold back the banner. A refused webhook is a line in the
   job's run summary (`notify`, `notify_reason`, `notify_status_code`), never a failed run.
2. **It is contained.** The URL is admin-supplied, so it is less hostile than catalog data, but it
   is still egress the server performs on someone else's say-so. Delivery is **https only**, sends
   **no credential in the URL**, **follows no redirect**, **refuses at dial any host that resolves
   to a loopback, private, link-local, multicast or unspecified address**, and **bounds the
   response body**. This is the same containment the image-digest resolver uses
   (§"Digest pinning"); the allowlist for one delivery is that URL's own host, so a webhook can
   reach exactly the place it names and nothing else. `QUASAR_PLATFORM_WEBHOOK_HOSTS` narrows it
   further for an operator who wants the destination pinned independently of whoever holds an
   admin token. **A LAN or loopback receiver is therefore not reachable, by design.**
3. **The same release never notifies twice.** Detection runs weekly *and* on demand, so a
   watermark or "it was new this pass" would either re-announce or silently swallow. The record is
   keyed on the **release** (schema.md `platform_release_notifications`): a delivered release is
   never announced again, a failed one is retried on the next pass, and after the attempt cap it
   is left un-notified rather than retried forever. **A fresh install announces at most the one
   release it could move to, never its whole back catalogue** — the trigger is the same
   "an update is available" the banner uses, not "a row was inserted".
4. **The URL is a credential.** A Slack or Discord webhook URL authenticates by being known. It is
   admin-readable (like every field on the admin settings envelope) but it never appears in a log
   line, an audit record or a delivery error.

### Configuration — on `/v1/admin/settings`, not routes of its own

As with the channel and the edge branch, these are instance-wide singleton settings and add no
route:

```json
// GET /v1/admin/settings — 200 (excerpt)
{ "settings": { "release_webhook_enabled": false, "release_webhook_url": "" } }
// PATCH /v1/admin/settings — request (partial, as always)
{ "release_webhook_url": "https://hooks.example.com/services/T000/B000/XXXX",
  "release_webhook_enabled": true }
```

- **`release_webhook_url`** — an absolute **https** URL with **no userinfo**, at most **2048**
  characters. Anything else is `400 validation_failed`; `http`, a credential in the URL and a
  relative reference are each refused. An explicitly-sent `""` **clears it and sets
  `release_webhook_enabled` false in the same write**.
- **`release_webhook_enabled`** — default `false`. Setting it `true` is `400 validation_failed`
  whenever the URL this request *leaves behind* is empty — nothing stored and none supplied, or
  an explicit `""` in the same body. A switch that silently does nothing is worse than a refusal,
  and there is no state where notifications are on with nowhere to send.
- Both follow the optional-pointer rule every settings field follows: **absent = unchanged**.
- Audited by the existing `instance.settings.updated` event, whose `keys` array names whichever
  changed. **Key names only, never values** — which is what keeps the URL out of the audit log.

### The optional signing secret

The shared secret is **not** a settings field and **not** a column of its own. It is an
`instance_secrets` row, `platform.release_webhook.secret`, read and written through the existing
encrypted-secrets surface (§"Encrypted secrets"), so it is encrypted at rest under a key that is
not in the database and the wire is write-only. Its environment fallback is
`QUASAR_PLATFORM_RELEASE_WEBHOOK_SECRET`.

**Signing is optional.** Slack, Discord and ntfy authenticate by URL and need none; a custom
receiver that wants proof gets it. With a secret configured every delivery carries:

```
X-Quasar-Event:         platform.release.detected | platform.release.test
X-Quasar-Delivery:      <32 hex, one per NOTIFICATION and repeated across its retries —
                         which is what makes deduplicating on it work (amendment 7, #123)>
X-Quasar-Timestamp:     <unix seconds>
X-Quasar-Signature-256: sha256=<hex HMAC-SHA256(secret, "<timestamp>.<raw body>")>
```

The timestamp is inside the signed material, so a captured delivery cannot be replayed under a new
one. A receiver verifies by recomputing over the **raw** body it received, and comparing in
constant time.

### The body

```json
{
  "event": "platform.release.detected",
  "sent_at": "2026-09-08T02:00:11Z",
  "text":    "Quasar 0.2.4 is available. This instance is on 0.2.3 — open Fleet ▸ Releases to apply it.",
  "content": "Quasar 0.2.4 is available. This instance is on 0.2.3 — open Fleet ▸ Releases to apply it.",
  "instance": { "version": "0.2.3", "source_commit": "abc1234…", "schema_version": 78,
                "channel": "stable" },
  "release":  { "id": "<uuid>", "channel": "stable", "version": "0.2.4",
                "source_commit": "def5678…", "built_at": "2026-09-07T18:02:00Z",
                "schema_version": 79, "prerelease": false,
                "compare_url": null, "notes_excerpt": "### Added\n- …" }
}
```

- **`text` and `content` carry the same sentence** under the two field names Slack and Discord
  read. That is why a Slack or Discord incoming webhook renders this body with no adapter in
  between, while everything structured sits beside them for a receiver that wants it.
- **`release` is `null` on a test send** — there may be no release to describe.
- **`notes_excerpt`** is bounded. The release body may be 64 KiB and a webhook receiver is not
  where it belongs; the full notes are on `GET /v1/admin/platform/releases`.
- The `event` vocabulary is closed: `platform.release.detected` | `platform.release.test`.

### `POST /v1/admin/platform/release-webhook/test` — send a test (admin)

The one new route. It sends a body of the real shape, with the real signature and
`event: platform.release.test`, to the configured URL.

```json
// 200
{ "delivery": { "ok": false, "status_code": 404, "error": "the webhook receiver answered 404 Not Found", "duration_ms": 214 } }
```

- **It ignores `release_webhook_enabled`** — testing a URL before switching it on is the point.
- **It records nothing.** A test can never consume a release's dedupe record and suppress the real
  notification for it.
- **A refused delivery is `200` with `ok: false`**, not a `5xx`: the request succeeded, and the
  receiver's answer is the payload. Only a test with nowhere to send is a `400`
  (`webhook_not_configured`).
- `error` is bounded prose and **never contains the URL**.

### `GET /v1/admin/platform/releases` gains `release_webhook` (additive)

The release view gains **one optional field** so the console renders the whole page from one read,
exactly as `channel` and `edge_branch` already ride it:

```json
{
  "channel": "stable", "...": "every amendment-1 and -2 field, unchanged",
  "release_webhook": {
    "enabled": true,
    "url": "https://hooks.example.com/services/T000/B000/XXXX",
    "secret_configured": false,
    "last_delivery": { "release_id": "<uuid>", "release_version": "0.2.4", "status": "failed",
                       "attempts": 2, "attempted_at": "...", "status_code": 500,
                       "error": "the webhook receiver answered 500 Internal Server Error" }
  }
}
```

- **`secret_configured` is a boolean and never the value.**
- **`last_delivery`** is the most recent attempt on the instance, or `null`. `status` is
  `delivered` (terminal) or `failed` (retried next pass, up to the cap). `attempts` counts
  detection **passes**, not HTTP requests — the retries within one pass are the server's business.
- `status_code` is `null` when the request never got one: DNS, TLS, a refused dial and the egress
  allowlist are different failures from a receiver saying no, and an operator needs to tell them
  apart.
- **`null`** on a server that does not serve this surface.

---

## Self-update hardening — preflight, automatic agent restore, partial fleet outcome (amendment 9, #185, additive, admin-gated)

> **Amendment 9 (#185 with sub-issues #186–#190), additive, requires sign-off.** Nothing here
> redesigns the apply path shipped under #104; every piece makes an incident that was discovered
> mid-run, on a host, as "down", into a message on the release card before the run starts or
> instead of an outage. Four surfaces move, all additive: **one new object on every target**
> (`preflight`), **one inserted eligibility reason** (`preflight_blocked`), **one appended run
> state** (`succeeded_partial`) with **one nullable field on the run** (`retry_of`), and **one
> appended attempt kind** (`auto_revert`) whose wire twin is `agent-api.md` `release_state`'s
> optional `restored`. Persisted by migration **0083** (`schema.md`). No existing shape, status
> code, route or behaviour changes for a target whose preflight is `ok` and a run that skips no
> host — which is every fleet that was working before.

### Preflight — is this target *shaped* so an apply can be carried out?

Eligibility (amendment 1) answers *may this target take the release*. **Preflight answers whether
it *can*** — whether the stack around the target is the shape the updater needs — and the two are
kept apart because they fail for different people: an ineligible target is waiting on a release or
on a decision, a blocked one is waiting on an operator with a shell. Every target on
`GET /v1/admin/platform/releases` carries:

```json
{ "kind": "host", "host_id": "<uuid>", "node_name": "gpu-host-01",
  "eligible": false, "reason": "preflight_blocked",
  "preflight": {
    "state": "blocked",
    "checked_at": "2026-09-11T09:12:44Z",
    "checks": [
      { "id": "agent_connected",      "status": "pass", "detail": "the agent is connected" },
      { "id": "updater_socket",       "status": "pass", "detail": "Recovery actor 0.5.0 answered on /run/quasar-recovery/agent.sock" },
      { "id": "health_addr_bindable", "status": "fail", "detail": "127.0.0.1:9091 is answered by node gpu-host-01 pid 4121, not this agent (pid 3980) — free the port (ss -ltnp | grep 9091) or set QUASAR_HEALTH_ADDR to a free address and recreate the agent" },
      { "id": "image_resolvable",     "status": "pass", "detail": "both component manifests resolve at ghcr.io" }
    ] } }
```

- **`state`** — `ok` (every check passed), `blocked` (at least one failed), `unknown` (none failed,
  at least one could not be evaluated). **`blocked` is what produces the `preflight_blocked`
  eligibility reason; `unknown` never blocks anything** — a fleet of agents that predate the
  checks must keep updating, or nobody could ever install the build that adds them. A client
  renders `unknown` as a warning, never as a stop.
- **`checked_at`** — when the facts were gathered: for a host, when its agent last reported
  readiness (every 15 s while connected); for the control plane, when its updater was last asked
  (cached 30 s). `null` when nothing was gathered.
- **`checks`** — every check the target has, in the vocabulary's order, each `{id, status,
  detail}`. `status` is `pass` | `fail` | `unknown` and, like `ReadinessCheck.status`, **not an
  enum**: a consumer passes an unrecognised value through. `detail` is operator prose that, on a
  `fail`, **names the fix**; it is never parsed.

**The check vocabulary (`PreflightCheckId`, closed).** The three a host's agent can answer about
itself are also that agent's **readiness check ids** (`agent-api.md` `readiness`), so the Hosts
tab and the Releases tab say the same words about the same fact, and preflight for a host is a
read of its stored readiness rather than a second probe.

| id | target | passes when | a `fail` detail names |
|---|---|---|---|
| `updater_socket` | both | the target's recovery actor answers on its socket (the control socket for the control plane, the agent socket for a host) | the socket and the error, and where to look (the recovery actor's container and its log); no Compose command. A control plane with no recovery actor fails it, naming that; a host with none reports it not applicable, and `updater_absent` makes it ineligible. |
| `image_resolvable` | both | every component manifest of `available[0]` resolves at the registry **as seen from the control plane** (a `GET` of the manifest by digest, no pull; an edge release resolves its commit tag) | the component and the registry's answer. `unknown` with no release listed. This is an instance-wide fact copied onto every target — it says the digests exist where every host will pull from, not that a given host can reach the registry; a host that cannot still fails `pull_failed` at its step. |
| `agent_connected` | host | the host's agent has a live socket to this control plane right now (#169's `AgentConnected`) | nothing beyond the fact — `host_offline` already makes the target ineligible; the check is here so the card lists every fact in one place |
| `health_addr_bindable` | host | the address in the agent's `QUASAR_HEALTH_ADDR` is answered by **this** agent (`/health` carries `node` and `pid`, #152) | the address and who answered instead, with `ss -ltnp` and the variable to change. `skip`/`unknown` when the endpoint is disabled. A squatter can only take the port while the agent is down, so on a running post-#152 agent this passes by construction; its value is on an older, tolerant agent (which reports the squatter) and on the *next* start, which is exactly when an apply recreates the agent. |

*(Amendment 14, #353: the vocabulary appends `owner_conflict` and `backup_space`, carried only by
an owned target; `updater_stack_dir` and `updater_overlays` retired with the RH06 contract step,
RH06-15 (#367): no target evaluates or emits them, and both stay reserved — neither id is ever
reused; `updater_socket` checks the recovery actor's socket — §"RH06 — Quasar-owned
installation", "Preflight".)*

**`preflight_blocked` — where it sits.** Inserted into `EligibilityReason` after
`control_plane_not_first` and before `attempt_in_flight`:
`no_release` → `identity_unknown` → `up_to_date` → `install_mode_source` → `updater_absent` →
`host_offline` → `release_above_control_plane` → `control_plane_not_first` →
**`preflight_blocked`** → `attempt_in_flight` → `run_active`. A stack shape is a durable fact and
amendment 1's rule that durable reasons outrank transient ones is what fixes the position; the
only target whose answer changes is one that is both blocked and mid-apply. Because it is an
eligibility reason and not a parallel gate, everything downstream needs no new rule:

- **The fleet run skips a blocked host at its turn** exactly as it skips an offline one — reported
  in `skipped` with this reason — and the run then ends `succeeded_partial` (below).
- **`POST /v1/admin/platform/apply` refuses `409 preflight_blocked`** when the *control-plane*
  target is blocked, since nothing moves before it; the message names the failing check and its
  fix. A run started by the schedule (amendment 8) is refused the same way in its summary
  (`not_eligible` with `preflight_blocked` as the detail).
- **`POST /v1/admin/platform/hosts/{id}/apply` answers `409 host_not_eligible` with
  `reason: preflight_blocked`** — no new code, the existing refusal carries it.
- **The console** disables Update while the control plane is blocked (the existing
  control-plane-blocker rule), shows the failing check's detail beside the target, and in the fleet
  confirmation lists the hosts that will be skipped and why, so consent names the partial outcome
  before it happens.

**Staleness.** A host's facts are as fresh as its last readiness report; the control plane's are
re-read on every view (30 s cache) and **the apply endpoints re-read before deciding**, so a
stale `ok` cannot authorise a run and "Check now" refreshes the image check.

### `succeeded_partial` — a run that skipped a host is not a clean success

**`ApplyRunState` gains `succeeded_partial`**, appended, terminal. A run reaches it when it got to
the end of its host list with **nothing failed** but **passed over at least one host for a reason
other than `up_to_date`** — offline, blocked, source-built, no updater, or an attempt already in
flight. The fleet is then on mixed versions, and before this amendment the run said `succeeded`
and the banner said the release was applied; an external reporter read exactly that as "the
control plane updated but it can't find the agent".

- `up_to_date` is the one skip that does not make a run partial: a host already on the release
  was not passed over, it was done.
- **It is not a failure.** It does not suppress an unattended release (amendment 8's rule keys on
  `failed` and only `failed`), and the next unattended pass picks the host up on its own once it
  can take the release — that was already how `PlanAutoApply` behaves for a host that is behind.
- **`skipped` is now persisted** (`schema.md` 0083), because the state is decided from it and a
  partial run whose explanation was lost on a crash would be a state with no reason.
- A `failed` run is unchanged and still has no partial variant.

**"Retry skipped hosts" is a plain fleet apply.** `PlatformApplyRequest` gains an optional
**`retry_of`** (uuid): the `succeeded_partial` run this apply is finishing. It changes nothing
about what the run does — the control plane reads `up_to_date` and is skipped, every updated host
reads `up_to_date` and is skipped, and only the hosts that are behind move — so there is
deliberately **no host filter**: a second way of choosing targets would be a second place for the
answer to "what will this run touch" to live. The new run serves `retry_of`; `404 not_found`
when no such run exists. A client links the two in both directions from the run list.

### `auto_revert` — the updater put the host back, and the history says so

**`PlatformApplyAttempt.kind` gains `auto_revert`**, appended. When a node-agent apply's new
container **fails its health wait** — `never_started`, `recreate_failed` or `unhealthy` — the
host's **recovery actor restores the previous container itself**, records
the failed container's last log lines in `output` (which is where `health-bind-failed` lands, the
#152 field case), and reports the failure with `restored: true` (`agent-api.md` `release_state`).
The restored agent replays that result on its reconnect (#193), and the control plane then:

1. records the apply attempt `failed` with the updater's reason and output, as before;
2. **inserts one `kind: auto_revert` attempt beside it, already `succeeded`** — with the failed
   apply's `previous_digests` as its `requested_digests` and vice versa, so a history reader sees
   both steps. A restore that itself failed produces no row: `restored` is only ever `true` for a
   restore that came up, and both failures are in the failed apply's `output`, with `previous` as
   the manual recipe. Both revert-target derivations skip `auto_revert` rows (below);
3. finishes a fleet run that was on that host `failed` (the stop rule is unchanged: a second host
   failing the same way is likely the same cause).

Why the recovery actor and not the control plane: the agent that would carry a control-plane-issued
revert is the one that is down. The recovery actor already keeps the old container and the
previous digests, and already does exactly this for a never-started control plane. The old rule — "a node-agent
apply is never auto-restored, because a silent revert hides the failure" — is superseded because
the revert is not silent: `restored`, the log tail, and the `auto_revert` row are the record
(ADR 0004). **The control-plane rule is unchanged**: a started control plane may have migrated,
and is never restored automatically.

**One automatic restore per attempt, no retry.** If the restore fails, both failures are surfaced
(`output` carries both) and the host is where a failed `recreate_failed` always left it — stopped,
with `previous` as the recipe. The operator's `POST .../revert` is unchanged for every other case.

---

## How the client uses this (end-to-end)
```
register ─▶ login ─▶ GET /v1/apps ─▶ POST /v1/sessions {app_id}
                                          │  returns signaling.url + single-use token
                                          ▼
            connect  wss://…/v1/signal?token=…   (signaling.md — control plane validates+consumes,
                                                   bridges to the node agent over agent-api.md)
                                          ▼
            WebRTC offer/answer/ICE, then media + input DataChannel flow (signaling.md / input.md)
                                          ▼
            poll GET /v1/sessions/{id} for state; DELETE to stop
```
The client only ever talks to the control plane; the node agent is reached transparently via the
signaling relay. This is the architecture's split, made literal at the API boundary.


## Steam preparation administration (2026-09-06, Quasar #145)

Operator-approved additive extension; the operator explicitly waived the separate
Opus review requirement for this change. Existing administrator authorization,
PATCH merge semantics, audit logging and image-list coverage remain in effect.

`GET /v1/admin/settings` and successful PATCH responses add
`steam_preparation_enabled` (boolean, default true on fresh and upgraded installs)
and `steam_preparation_revision` (positive canonical decimal string, read-only).
`PATCH /v1/admin/settings` accepts the boolean; omission preserves the saved value,
null is invalid, and a client-supplied revision is rejected. A no-op PATCH does not
advance revision. Change policy/revision in one transaction, then deliver the
snapshot and reconcile after commit. Missing/unreadable persisted policy is an
error, not an invented enabled policy sent to agents.

The setting belongs under **Settings → Library → Sources → Steam**, labelled
**Prepare Steam for faster first launch**. It independently controls automatic
Steam template production and use by new empty homes. It does not enable/disable
Steam library discovery, imports, ordinary launches or unrelated images. The
source switch off cancels background preparation and stops seeding, preserving
existing homes, templates and running sessions. Explicit host opt-outs remain
effective and visible. See `agent-api.md` for enforcement and legacy behavior.

The shared `ImageHostState` in administrator image responses adds nullable
`steam_preparation` with these fields:

| Field | Type / semantics |
| --- | --- |
| `eligible`, `supported` | Booleans: explicitly supported image and capable agent, respectively. |
| `desired_enabled` | Saved source policy boolean, not proof of effective host behavior. |
| `desired_revision` | Current policy revision as a decimal string. |
| `applied_revision` | Last applied revision string or null. |
| `policy_pending` | True while the desired revision is unacknowledged or host is disconnected. |
| `preparation_enabled`, `consumption_enabled` | Effective booleans; null when unobserved/legacy. |
| `publication_protection` | Always `verified` or `limited_protection`. `verified` requires a successful capable claimed run with an accepted final publication permit for the exact current adopted digest/version and a matching ready report. Every older agent, unknown report, stale identity, or incomplete attempt is `limited_protection`, even when an older agent reports a ready template. This is a protection claim, not image or session readiness. |
| `state`, `reason` | Typed state/reason vocabulary below; never parse human text for logic. |
| `template` | Null or `{registry_ref,version}` identifying an observed published template. |
| `clone_mode`, `clone_reason` | Null when unobserved; otherwise measured `reflink`/`copy` and explanation. |
| `reported_at` | Control-plane receipt timestamp or null, not an agent clock. |
| `detail` | Bounded actionable explanation of preparation failures or deferral, without secrets or user paths. |

The projection includes agent states from `agent-api.md` plus `unsupported`,
`unknown`, `pending_policy`. An ineligible image reports `unsupported` /
`unsupported_image` and false effective booleans, regardless of HOME metadata.
A legacy agent reports `unknown` / `agent_upgrade_required`, `supported:false`
and null effective booleans. A capable agent awaiting acknowledgement reports
`pending_policy`; disconnected reports remain explicitly last-observed, pending,
and timestamped. Retain the previous effective report while a newer desired policy
is pending rather than rendering the desired boolean as applied.

Only a matching published template establishes preparation readiness. Keep raw
image installation state separate. Reflink versus copy is a measured filesystem
result; copy fallback must not be represented as reflink acceleration. Do not add
artificial ready host-image rows merely to display policy. Unsupported agents
must have visible upgrade guidance beside the source setting because they cannot
reliably enforce source-off consumption.

Canonical field shapes and nullability are defined in `openapi.yaml`. This
extension introduces no new endpoint and changes no session or discovery contract.

## Evidence-gated readiness — what may block a launch, `host_not_ready`, readiness overrides (amendment 11, #260, requires sign-off)

> **Amendment 11 (#260, under #210/#211; decision record: `quasar` ADR 0005 "only evidence gates a
> launch").** This is **not purely additive**: it withdraws one sentence the contract used to
> state absolutely — that host readiness *never* gates admission or scheduling. Everything else
> is additive: **three optional fields and one status** on a readiness check (`agent-api.md`
> `readiness`), **two always-serialized fields on the host body** (`readiness_gate`,
> `readiness_overrides`), **one retryable launch refusal** (`503 host_not_ready`), and **two
> admin-gated routes** (the readiness override). Persisted by migration **0085** (`schema.md`).
> A host whose agent predates this amendment sends no `blocks`, so nothing about it can block and
> its behaviour is exactly what it was.

### The rule

Registration is never gated: a host with every check failing still registers, because that is
what lets the console say why. A launch is affected by readiness in exactly one way:

> **A readiness check blocks only when it carries `blocks` and its `status` is `fail`.**

`blocks` is put there by the agent only on a check that rests on **evidence** — a host probe that
exercised the real path, or a definitive local observation (container runtime unreachable, homes
root unwritable). A **proxy** check (a file exists, a firewall rule parses) never carries it, so it
can never block, for the reason the original rule gave: refusing sessions on a false negative is
worse than a red card. `warn`, `skip`, `provisioning`, `unknown`, `unsupported` *(amendment 12
addendum, #311)* and any unrecognized status never block, whatever else the check carries. An unrecognized `blocks.scope` never blocks.

| `blocks.scope` | What a failing check excludes from admission |
|---|---|
| `host` | every launch on the host |
| `homes` | every launch on the host that would mount a managed home |
| `gpu` | every launch that would be placed on the host's GPU whose index is `blocks.gpu_index` |

### The gate

The verdict is computed by the control plane **once per stored readiness report and once per
override change**, by a pure function of (the report, the host's overrides), and persisted as
derived scheduling columns (`schema.md`). Admission's **candidate and recheck** queries read those
columns through the one filter they already share, beside the live free-VRAM veto, so a pick and
its recheck cannot disagree. The filter is deliberately **not** part of the totals probe, which
stays the "would anything have qualified on capacity alone" question — the same arrangement as
the free-VRAM veto, and what makes `host_not_ready` distinguishable (below).

Several failing checks may name the same scope. The derived columns collapse them: a scope stays
blocked until **every** unoverridden failing check naming it is gone, so overriding one of two
failing `host` checks changes `overridden` on that entry and nothing else.

**The gate abstains — nothing is excluded — when** the host has never reported readiness, or its
`readiness_reported_at` is older than the staleness window (implementation-defined, default
**60 s**, four missed 15-second reports; the control plane's knob is
`QUASAR_READINESS_STALE_SECS`). It fails open exactly as the free-VRAM veto does: a host that has
gone quiet is already excluded by not being `online`, and stale evidence must not strand a fleet.
`readiness_reported_at` is stamped on every real report, which is what makes this well-defined.

- **Freshness is the report's age, never a check's `observed_at`.** A retained definitive `fail`
  keeps blocking for as long as the agent keeps reporting it, however old its `observed_at` —
  by design, since an indeterminate probe never clears a block. `observed_at` is provenance for
  the console only.
- A `capacity` message that **omits** `readiness` is keep-if-absent and does **not** refresh
  `readiness_reported_at`, so an agent that stops sending readiness drifts to `abstaining` after
  the window while staying online. That is the intended fail-open.
- An explicit **`[]`** is a real, fresh report: the gate is `active`, nothing blocks, every stored
  override becomes `inert`, and nothing lapses.

A check with `enforced_by: "agent"` is excluded from placement like any other block, so a launch
is refused cleanly instead of failing on the host — but the agent refuses those launches itself
regardless, and no override lifts them.

### `503 host_not_ready` — retryable

Returned by `POST /v1/sessions` when **the candidate query finds nothing, and the same query with
only the readiness filter removed would have found a GPU** — readiness is then the sole reason
the launch cannot be placed. It is diagnosed by a second query in the position of the free-VRAM
veto's diagnostic, never by the totals probe. In every other case the existing classification
stands unchanged: nothing online or nothing that could ever serve the request is
`no_host_available`; a ready host that is full, or vetoed on VRAM, is `capacity_exhausted` — also
when some *other* host is blocked by readiness, because the caller's remedy is then still to
retry. Uniform error body, no session row persists, same `503` rationale as its two siblings, and
**no `Retry-After`**: the condition clears when an admin acts, not on a timer.

**Swap is not readiness-gated.** `POST /v1/sessions/{id}/swap` places nothing — it reuses the
running session's host — and the gate is a placement filter. A swap on a host whose gate blocks
is allowed and never returns `host_not_ready`; the agent's own `enforced_by: "agent"` safety
states still refuse at the host. The message tells a user the host needs its
administrator's attention and **never names a check** — check detail is admin-only and lives on the
host body. It is retryable because the condition clears without any change to the request.

### Host body additions — both always serialized

`GET /v1/hosts`, `GET /v1/hosts/{id}` and the host list gain:

```json
"readiness_gate": {
  "state": "active",
  "blocking": [
    { "check_id": "media_probe_gpu0", "scope": "gpu", "gpu_index": 0,
      "enforced_by": "control_plane", "overridden": false }
  ]
},
"readiness_overrides": [
  { "check_id": "audio_probe", "created_by": "<uuid|null>", "created_by_username": "alice",
    "created_at": "2026-09-19T10:00:00Z", "inert": false }
]
```

- **`readiness_gate.state`** — `active` (the gate is reading this host's report) or `abstaining`
  (never reported, or stale). Open string.
- **`readiness_gate.blocking`** — one entry per check that currently carries `blocks` with status
  `fail`, **including overridden ones** (`overridden: true` means it is excluded from the verdict;
  it is listed so the console never hides a failing check behind an override). `gpu_index` is
  `null` unless `scope` is `gpu`. Empty array when nothing blocks. Computed at read time by the
  same function that writes the scheduling columns. It is populated from the stored report
  **whatever `state` is**: while `abstaining` the entries are facts for the console and nothing is
  excluded from admission. (Named `blocking`, an array, so it is not confused with a check's own
  `blocks` object.)
- **`readiness_overrides`** — every override stored for the host. `inert: true` means the host's
  current report has no check with that `check_id` (check ids are agent-owned and may be renamed):
  the override excludes nothing and is shown so an admin can withdraw it. `created_by_username`
  follows the invites / host-enrolment precedent: resolved by a join at read time, and `null`
  together with `created_by` once the user row is gone.

The per-check optional fields (`observed_at`, `source`, `blocks`) reach the console inside
`readiness[]` unchanged — the control plane stores and serves the agent's report verbatim, as
before.

### Readiness override — admin

An admin's recorded decision to launch on one host despite **one named failing check**. It never
hides the check, applies to that `check_id` on that host only, and ends when the check next passes.

`PUT /v1/admin/hosts/{id}/readiness-overrides/{check_id}` — no body. **`200`** with the override
object (the shape above), idempotent: repeating it returns the existing override and writes no
second audit row. **`404`** unknown host. **`409 conflict`** when the host's current report has no
check with that id carrying `blocks` and status `fail`, or when that check's
`enforced_by` is `agent` — an override that would exclude nothing, or that the agent would ignore,
is refused rather than stored. The message says which. **`400 validation_failed`** for a
malformed `check_id`: it is one URL path segment, percent-decoded once, 1–128 bytes, characters
`[A-Za-z0-9._:-]` only. Check ids are agent-owned and an agent may report one outside that set;
it is stored and rendered like any other, it simply cannot be overridden.

The `PUT` and the `DELETE` lock the host row, re-read its stored `readiness`, evaluate the
precondition, write, and **recompute the verdict in the same transaction** — the same transaction
shape as storing a readiness report, so an override and a report serialise and the derived
columns can never be left describing the state before either.

`DELETE /v1/admin/hosts/{id}/readiness-overrides/{check_id}` — **`204`**, idempotent (`204` when
none exists). **`404`** unknown host.

**Lapse.** When a stored report shows an overridden `check_id` with status `pass`, the control
plane deletes that override in the same transaction that recomputes the verdict, so an override
cannot mask a later regression. `unknown`, `warn`, `skip`, `unsupported` *(amendment 12 addendum,
#311)* and a vanished id do **not** lapse it (the first four are not a pass; the last is `inert`).

**Audit.** `host.readiness_override.set` (severity `warn` — see the severity table: it makes a
host launch against evidence that says it should not), `host.readiness_override.cleared` (an
admin's `DELETE` that removed a row) and `host.readiness_override.lapsed` (actor null — the
system); the last two restore the default and stay `info`. Each carries `node_name` and
`check_id` in `detail`. An idempotent repeat writes no row.

**Authorization** is the standing rule: `RequireAuth → RequireAdmin` at route registration; a
non-admin bearer is `403` before any lookup.

### What does not change

Release **preflight** (amendment 9) keeps reading `hosts.readiness` exactly as before. It already
maps an unrecognized status to its own `unknown` and never blocks on it, so the new `unknown`
status needs no change there, and `PreflightCheckId` stays closed and untouched. (Preflight's
`unknown` means "not reported / cannot tell from here"; a readiness check's `unknown` means "a
host probe was inconclusive". They are separate vocabularies that agree on the one thing that
matters: neither blocks.) Cordon/drain
stays a separate, operator-driven axis. Host readiness remains **host-local**: no readiness check
claims that a browser can reach the host, and nothing here is evidence of it.

## RH05 — desired host policy and selected apps (amendment 13)

> Owner approval and explicit override of the Opus `CHANGES REQUIRED` verdict were
> given 2026-09-23 for #334. Sol addressed the review findings in the matching
> `quasar` proposal. This amendment adds typed admin resources. The RH05-agent
> behavior of the existing settings PATCH changes **semantically** as stated
> below; do not describe that part as additive.

All new routes use `RequireAuth → RequireAdmin`; a non-admin bearer receives
`403` before lookup. Configuration applied, app prepared and readiness are
distinct observations. Save/receipt/legacy effective map does not prove applied.
Browser reachability remains outside host readiness.

### Typed host policy

`GET /v1/admin/hosts/{id}/policy` returns `404 not_found` for an unknown host or
`200` with decimal-string `revision`, `choices` keyed by catalog setting, and
per-atomic-group `desired_revision`, `applied_revision`, `desired_digest`,
`scope` (`next_session|restart`), `status` (`pending|applied|failed|upgrade_required|uncertain`),
resolved value/source, evidence time/freshness and actionable reason/remedy.
**RH05 #346 additive field.** Each group also carries `saved` (boolean): `true`
when the host has a persisted group record (an operator-saved revision, or the
server-written install-time hardware record); `false` when the server projects
the group because no record exists. A projected group's `status`, `remedy` and
`approval_preview` follow the existing rules unchanged; `saved:false` only lets a
client present a projected next-session group as current deployment behaviour
rather than pending work. Clients treat an absent field as `true`. No other shape
or meaning changes.
For each restart group, `approval_preview` supplies a server-derived reviewed
candidate: availability/remedy, desired revision, content digest, exact resolved
values, the sorted prerequisite facts and digest, the current
`approval_boot_incarnation`, and a server-issued `approval_review_id`. A
candidate is unavailable until complete authenticated current-connection
journal inventory reconciles.
The inventory's active snapshot for this restart group is persisted only as
an internal current-connection projection when the complete gate opens. A
missing projection leaves approval unavailable. Its `seeded` or `verified`
kind and digest enter the reviewed prerequisites as
`seeded_group_digest` or `last_verified_group_digest`; a changed snapshot
supersedes only a relevant unstarted approval and rotates review IDs under the
host lock. A seed never claims application.
The review ID stays stable when a grant is
created and while it remains waiting or offered. All restart-group review IDs
on this host rotate when an approval exits `approved` or `offered` for
`cancel_pending` or a terminal state, or exits `cancel_pending` for a terminal state,
an accepted restart attempt reaches a terminal outcome, an unresolved disruptive
admission hold resolves, connection or
journal authority changes, or complete authenticated inventory reconciliation
opens disruptive availability. Each rotation issues a fresh random UUID never reused
for that host and group within the same boot. Every rotation commits in the same
transaction as its triggering change. UUIDv4 generation checks
durable issued IDs and retries a collision. The approval transaction locks all
restart-group review-token rows in `group_key` order before comparing the token and inserting the grant, and
rechecks availability under that lock. A fresh operator read can reapprove
unchanged saved intent. It is null for
next-session groups. The operator sends this tuple to idle apply with a chosen
expiry; the server rechecks it under the approval transaction. A stale preview
returns a conflict, never approval of changed facts. The preview is an
observation, not a grant or proof that the configuration has applied.
Preparation and readiness are separate fields. `source` is
`automatic|deployment|explicit`; only explicit carries a typed `value`.
Deployment preserves the agent's existing environment/device-detection baseline.
For a deployment choice, the resolved value and offer digest come only from the
agent's valid, typed `capacity.deployment_settings` on the authenticated current
connection (`agent-api.md`). A saved offline deployment choice remains pending
with `desired_digest:null` until that report arrives; the settings choice,
revision and reconcile obligation are still durable. The legacy effective map
and catalog display defaults cannot fill a missing baseline. A missing,
incomplete or stale report yields a
`baseline_unavailable` reason/remedy in the typed view; it is neither a failed
application nor `upgrade_required` when the agent advertises the separate
`deployment_baseline:1` capability. A connected agent without that capability
shows `upgrade_required` for a deployment-source group. The
`baseline_unavailable` remedy requests a fresh agent capacity report or
reconnect when a stale matching report was invalidated after a rejection.
A valid new baseline whose resolved digest matches the stored desired digest leaves the status
unchanged. Losing baseline evidence on disconnect blocks new offers/previews
but does not erase an already resolved digest or change the last verified
status by itself. On a new agent connection, `applied` remains a historical
status until complete authenticated journal inventory reports the durable
active snapshot; a differing digest moves the group to pending, while a
matching **verified** active snapshot restores `applied` for the current
revision and digest. A seed never counts as applied proof.
A valid new baseline recomputes the candidate digest; if it differs from the last verified applied
digest, a group in `applied`, `pending` or `failed` becomes pending only when
no started nonterminal attempt owns it, and a relevant unstarted approval is
superseded. `uncertain` and `upgrade_required` retain their protective/remedy
status until their own reconciliation completes.
If the baseline changes back so that desired digest again equals the last
verified active digest, `applied` is restored only after a current-connection
verified active readback. It needs no idle approval merely to prove a value
already active; a matching seed cannot take this path.
The approved candidate binds only the needed deployment-source keys' typed
baseline digest as a prerequisite. `resolved_settings` may contain JSON `null`
only for a catalog-nullable key whose baseline is genuinely unset. An
indeterminate or invalid needed value leaves the candidate unresolved.
Each deployment choice resolves to exactly its reported baseline value, even
when another group key is explicit. A combination that violates existing
cross-key validation is rejected as `400 validation_failed`; neither side
silently recalculates a deployment value from a sibling's explicit choice.
Automatic is supported only for the encoder/render-node hardware group and needs
accessible-device plus passing host-probe evidence. The current 39-key
source/effect/evidence matrix is `quasar/docs/design/rh05-contract-proposal.md`;
new catalog keys declare those properties before typed policy accepts them.
For this group, the control plane uses only the internal `host_hardware_evidence`
projection of **one** authenticated current-connection `capacity` report
containing both GPU inventory and readiness checks. Its write takes the host
lock, checks the journal gate's connection incarnation, and refuses a stale
socket; the database `received_at` must be at or after
`hosts.last_registered_at`. Generic retained `gpus` and `hosts.readiness`
columns are not Automatic approval authority. A selected GPU must be reported
with `encode_slots_total > 0` and a nonempty `render_node`; its
`media_probe_gpu<N>` check must have `source=host_probe`, `status=pass`
and a nonempty `observed_at`. The current connection's journal gate must
also be complete. A device path merely
seen in sysfs or a previous connection's report never qualifies. The exact
`media_probe_gpu<N>` ID is reserved for this RH05 Automatic fact: `<N>` is the
selected `capacity.gpus[].index`, and any `blocks.gpu_index` must agree.
Codec-probe IDs with a suffix do not qualify; missing or renamed media-floor
checks leave Automatic unresolved. Missing driver identity
leaves Automatic unresolved. Multiple eligible GPUs are ambiguous unless an
explicit render node selects exactly one of them. Existing encoder preference maps NVIDIA
and AMD to `vulkan`, Intel to `va`; an unrecognized vendor is unresolved.
Automatic render-node resolution chooses only that one probed accessible
node. Explicit `render_node` must match the selected probed node when paired
with Automatic encoder. A deployment choice still uses only its reported
pre-policy baseline, even when another hardware key is Automatic.
Within one connection, a repeated passing probe on the same device keeps
the same `host_probe_result` fact. An inconclusive later attempt retains the
last definitive pass and its original observation time; a subsequently
reported non-pass result removes availability. On a relevant device/probe fact or availability change,
the control plane supersedes a waiting approval, rotates host restart review
IDs under the host lock, and moves an offered approval to `cancel_pending`
with its restriction intact until authenticated nonacceptance. An agent
rejection of an offered grant likewise settles as `revoked_unstarted` only
after durable nonacceptance proof. Existing media probes run at startup and
on relevant device, driver, settings or failure triggers; an unchanged
passing result does not churn waiting approval.

`PATCH /v1/admin/hosts/{id}/policy` takes
`{"expected_revision":"12","changes":{"gop":{"source":"explicit","value":90}}}`.
Omission leaves a key unchanged. The whole request validates before persistence;
invalid key/type/source/dependent combination returns `400 validation_failed` with
no partial write. Stale revision returns `409 stale_revision` with the current
view and changed keys. Success commits choices, monotone revision and durable
reconcile obligation in one transaction, returns `200` with the new typed view,
and reports offline work pending. Independent groups succeed/fail separately
at application time; a multi-group PATCH is atomic at persistence time.
Only an authenticated current connection observation matching group, revision
**and** content digest can advance applied status. Older agents retain supported
legacy settings but RH05-only choices show `upgrade_required`.
Any host without a confirmed accepted typed advertisement, online or offline, rejects
typed edits with `409 upgrade_required` and writes nothing; saved RH05-only
choices on such a host display `upgrade_required`. On a version 2 agent, typed
policy edits for groups absent from its confirmed accepted
`config_policy_groups` return `409 upgrade_required` without persistence; those
keys remain available through the legacy settings endpoint until a later agent
advertises and negotiates their typed group. A request mixing owned and unowned
groups fails as a whole without a partial write. Until the current agent
acknowledges its provisional echo in an authenticated capacity report after
fsyncing sticky ownership markers, typed dispatch and admission stay gated;
the provisional echo is not applied proof. An offline host uses its last
confirmed accepted group set for this decision and remains pending for an owned typed group;
one with no known typed advertisement does not accept a typed edit. The legacy
writer continues carrying each unowned key during this staged rollout.
On every version 2 connection, the dedicated 0087 settings gate also holds
all new session admission until complete authenticated journal inventory is
reconciled and the agent's current-connection capacity echoes the exact
`settings_delivery_id` of the full legacy-owned settings map after durable
application. GPU `capacity_detection` continues to mean GPU detection only.
While the gate is closed, a changed complete map replaces the pending
delivery ID under the host lock; only the latest acknowledgement clears it.
The same map and ID may be retransmitted after a bounded wait, or the
connection closed to renegotiate. An absent, stale or mismatched echo keeps admission gated; later capacity
omission after a successful echo does not close the gate again.
For a never-owned group edited through legacy PATCH, choice, revision and
reconcile obligation are durable, but the obligation is parked and no typed
offer is sent. Its typed status is `upgrade_required` with a remedy explaining
that the legacy writer remains active and RH05 proof requires an agent upgrade.
When the group becomes confirmed owned, its parked obligation is reconciled
and becomes pending; no legacy effective report is promoted to applied proof.
If a pre-RH05, version 1 or unknown typed-version agent reconnects after any group became durably typed-owned,
the host remains unavailable for new sessions and that group shows
`upgrade_required` with a re-upgrade or explicit repair remedy. The control
plane never sends its pending desired value through the legacy map; that
older agent cannot restore a typed active snapshot.

`POST /v1/admin/hosts/{id}/policy/retry` takes `{"group":"<key>"}` and re-arms
one next-session group whose transient retry budget is exhausted: its `status`
is `failed` and the code before the first `:` in its `remedy` is exactly
`retry_exhausted`. The status check and budget reset are one transaction; two
concurrent requests cannot each reset the budget. Success is
`200` with the typed view, the group `pending` again at the current desired
revision with a fresh bounded backoff budget. Retry grants no approval and
proves no application. Besides the standard admin `401` and `403`, its other
responses are: `400 validation_failed` for a malformed body or a `group` that
is not a catalog policy group; `404 not_found` for an unknown host; and
`409 conflict` for a
group not waiting for Retry, meaning status `pending`, `applied`,
`upgrade_required` or `uncertain`, status `failed` with any other remedy code
(the host rejecting invalid intent is `validation_failed`), or any
restart-scope group whatever its status. Every non-`200` response writes
nothing. Invalid intent is never retried; change the setting instead. A
restart-scope group is never re-armed by Retry; it proceeds only through a
fresh scoped approval via `POST /v1/admin/hosts/{id}/idle-apply`.

Across the typed policy routes, group remedy codes and route errors include
`unsupported_source`, `upgrade_required`, `group_execution_unavailable`,
`attempt_conflict`, `retry_exhausted` and `recovery_uncertain`. Retry returns
none of these as a response; `retry_exhausted` is the remedy code that makes
a group eligible for Retry.

### Existing settings PATCH and restart: explicit behavior amendment

The existing catalog and settings GET response shapes are unchanged. Legacy
`resolved` remains a display projection. Legacy PATCH null removes a sparse
override for **any** key and selects deployment, never Automatic;
`abr_floor_kbps:null` is a clear, not a stored explicit JSON null. This corrects
the conflicting nullable-null prose in the older PATCH section above. For a
typed-owned group, this legacy null clear follows the same
pending-until-current-baseline rule as a typed deployment-source edit. An
unowned group clears through the legacy settings map immediately.

For a group **owned by the RH05 typed writer** according to the current
provisional or confirmed echo **or** durable ever-owned union on an online
connection (confirmed echo or ever-owned union while offline), a
valid restart-class legacy PATCH serializes
through the policy revision and returns the old `200` shape with
`restart_triggered:false`, regardless of live sessions. `restart_confirm` is
accepted for compatibility but grants no idle-apply approval and sends no
restart. The old `409 restart_required` guard does not apply to this PATCH while
the group is typed-owned. The typed group is pending, and `pending_restart`
remains false until an approved restart starts. An ever-owned group omitted
by a smaller echo stores the edit but sends neither its legacy value nor a
restart; its typed view shows `upgrade_required` until ownership is
reconciled. A newly provisional group also stores the edit without a legacy
value or restart while admission is gated; typed reconciliation begins only
after its current-connection ownership acknowledgement. For a **never-owned group on an older or version 2 agent**, the old
`409 restart_required`/`restart_confirm`/immediate-restart behavior remains; it
provides no RH05 applied proof. This is a frozen-endpoint semantic amendment.
For an unowned restart-class key, that legacy restart is refused with
`409 attempt_conflict` while any started nonterminal or `uncertain` RH05
attempt of **either scope** is open **or the host's journal reconciliation
gate is incomplete**; the
legacy edit has no partial write in that case. A mixed legacy PATCH uses this
guard only for its unowned restart-class keys and commits all or none. A
refused restart never sets `pending_restart` or reports
`restart_triggered:true`. It can be
retried after the operation is resolved.

Standalone `POST /v1/admin/hosts/{id}/restart` retains its existing response,
offline `409 conflict` and live-session `409 restart_required`/`confirm` guard.
It also returns `409 attempt_conflict` while a started nonterminal or
`uncertain` RH05 attempt of either scope is open, or while the host's journal reconciliation gate (0087 before 0089, then the 0089 row) is
incomplete, before sending a restart command. A refused restart never sets
`pending_restart` or reports `restart_triggered:true`.
On an RH05 agent it retains the last verified or durably seeded active snapshot for each
typed-owned group, never activating an unapproved typed candidate. Legacy-owned
keys continue their established restart resolution. Pending typed policy remains
pending.
`pending_restart` reflects an actual restart in flight and clears on verified
reconnect; it is not configuration-applied status.

### Idle apply, cancellation and recovery

`POST /v1/admin/hosts/{id}/idle-apply` takes a group key, reviewed decimal-string
revision, content digest, prerequisite digest and the preview's
`approval_boot_incarnation` and `approval_review_id`. The server compares both
under the approval transaction; a delayed pre-restart or pre-attempt request
cannot create a fresh grant from an unchanged policy digest. A boot-token or
review-ID mismatch for a new grant is `409 approval_superseded` and writes
nothing. The server checks the boot token and request expiry first. An identical
replay in `waiting` or `offered` returns `202` with the same attempt; replay in
`cancel_pending` or `revoked_unstarted` returns `409 approval_superseded`;
any other open disruptive phase returns `409 attempt_conflict` with the current
attempt. Replay after `applied`, `recovered`, resolved `uncertain` or terminal
`failed` returns `409 approval_superseded`. Only a new grant reaches the review-ID check; the transaction locks
all restart-group review-token rows in ascending `group_key` before that comparison, rechecks availability, and inserts
the grant atomically. Each process boot generates a new token even after a stopped-stack
restore; this version supports one active control-plane approval authority. A
request whose expiry has passed is
`409 approval_superseded`. A new grant returns `202` with a stable
`attempt_id` in `waiting`; identical replay returns `202` with that attempt's
current `waiting` or `offered` phase. Mismatched review or another open disruptive
attempt is `409 approval_superseded|attempt_conflict`. Approval binds only the
reviewed disruptive group, its resolved values and relevant facts. An unrelated
safe edit preserves it; a relevant edit supersedes it before durable acceptance.
Every control-plane boot expires unstarted approval. A grant from an old boot
or agent connection is rejected.

The approval row's `id` is the public `attempt_id` while waiting and after an
unstarted terminal outcome. At offer, one host-locked transaction inserts
`host_config_attempts.id = host_config_approvals.id` in phase `offered` and moves
the approval to `offered`; it commits **before** sending any bytes to the agent.
Authenticated durable acceptance moves both rows to `accepted` in one
host-locked transaction. Confirmed nonacceptance moves an offered attempt to
`revoked_unstarted` with `terminal_at` and terminalizes the approval in that
same transaction. If a restored approval has a matching accepted agent record
but its attempt row is missing, reconciliation recreates that row under the
approval ID before releasing the inventory gate. The approval row decides the
public GET/replay phase until acceptance or terminal nonacceptance; after
acceptance the attempt row decides it. A resolved terminal `uncertain` attempt
replay is `409 approval_superseded`.
The host-wide approval and restart-attempt uniqueness fences overlap through
this handoff. Cancel and offer take the same host lock. `approved` projects as
`waiting`. If nonacceptance is uncertain, an invalidated approval physically
stays `cancel_pending`, covered by the host-wide live index and its admission
hold. Only after proof may it become terminal `superseded`, `expired` or
`revoked_unstarted`, each projected as `revoked_unstarted`. A request with the
current review ID but different body while a live approval exists returns
`409 attempt_conflict` with that attempt. Both host-wide unique-index conflicts
map to that response. A new grant also rejects a terminal `uncertain` attempt
whose protective restriction remains unresolved. A live grant makes the
preview unavailable for a second grant. A host disruptive lifecycle change
rotates review IDs for **all** restart groups on that host: an approval exits
`approved` or `offered` for `cancel_pending` or a terminal state, or exits
`cancel_pending` for a terminal state; an accepted restart attempt reaches a terminal outcome; an
unresolved disruptive admission hold resolves, connection/journal authority
changes, or complete authenticated inventory reconciliation opens disruptive
availability. Rotation commits with that change. An unrelated safe next-session
edit, ordinary session activity or unrelated owner hold leaves the IDs stable.
An ID observed while a disruptive preview was unavailable cannot later become
a new grant merely because host disruptive availability returned. An existing
approval remains governed by its reviewed facts, expiry, boot and connection;
rotation alone does not revoke it.

After a control-plane boot, even an approval restored as `approved` may have
been offered and accepted after the database snapshot. It becomes
`cancel_pending` and keeps its own restriction until complete authenticated
current-connection journal inventory proves its ID absent; a found journal
record is reconciled as accepted work: the restored `cancel_pending` approval
becomes `accepted`, while its matching attempt takes the authenticated journal
phase and sequence (`accepted` or later), in the same transaction. A same-boot reconnect may revoke an
`approved` row locally because offer always commits first; an `offered` row
becomes `cancel_pending` until journal proof. Boot and reconnect rotate the
review ID in the same transaction as those transitions.

Requesting idle apply acquires only its own admission restriction. It waits for
assigned, starting, running and stopping sessions (including local sessions),
plus conflicting preparation and confirmed cleanup. Unknown inventory is never
idle. No waiting deadline kills sessions. The agent's fsynced `accepted` journal
record is the exact execution start; delivery and ack are not. A post-start
edit is subsequent work.
The `waiting` attempt's `remedy` reports why it is waiting using current
authenticated heartbeat inventory plus persisted assigned/starting/running/
stopping rows, including local-only console sessions with control-plane rows.
Agent-reported IDs absent from those active rows are untracked managed
sessions: existing orphan-stop behavior applies, and they remain idle
blockers until the agent confirms absence. Missing,
stale (over 30 seconds), offline or older-agent heartbeat inventory is
reported as unknown. Current source-preparation states `queued`, `preparing`,
`waiting_image`, `deferred` and `failed`, and pending/running host jobs show
conflicting preparation or cleanup. A current `ready` or `disabled` report
after terminal cleanup clears that reported blocker; absent current
preparation evidence is unknown. Even an observed empty inventory does not make #338 execute:
the later executor rechecks under admission and with the agent before any
durable acceptance. An operator may cancel the waiting approval at any time.

`POST /v1/admin/hosts/{id}/idle-apply/{attempt_id}/cancel` returns `200
cancelled` only after confirmed agent nonacceptance. A lost revocation response
returns `202 cancelling` and retains protection. After acceptance it returns
`409 cancel_too_late` with the current phase, then waits for safe completion or
recovery. Completion releases only this attempt's restriction. Failure permits
one authorized recovery to the last verified group, retaining the original
failure. Uncertain recovery keeps admission protected with a remedy. After a
control-plane boot or supported stopped-stack restore, the full authenticated
agent journal (including orphan attempts) is reconciled before an RH05 host can
take assignments.

`GET /v1/admin/hosts/{id}/idle-apply/{attempt_id}` is an admin read of the
current or terminal `IdleApplyAttempt` for that host. It returns `404` when the
attempt does not belong to the host. It has no admission or execution side
effect and lets the console refresh phase, started and restriction status after
reload. An unswept expiry can still read as `waiting` with its hold; approval
replay and dispatch check expiry synchronously and refuse it. A sweep settles
the durable state without ever treating time expiry as agent nonacceptance for
an offered or restored approval.

### Releasing a recovery hold (amendment 51, #656)

`POST /v1/admin/hosts/{id}/idle-apply/{attempt_id}/release-recovery` is the
explicit repair of an `uncertain` restart attempt and its `recovery` admission
hold. Admin only. The body is exactly `{"acknowledge":"unverified"}`: the
administrator states that the host's configuration was never verified. Any other
body, a missing or different `acknowledge`, an unknown field, trailing data, or a
malformed host or attempt UUID is `400 validation_failed` and writes nothing. An
attempt that is not a restart attempt of that host is `404 not_found`; one that
is neither `uncertain` nor `released` is `409 attempt_not_uncertain`. Neither
writes anything.

The request lifts nothing by itself. For an `uncertain` attempt the control
plane durably records the request (`schema.md` 0109; repeating it keeps the first
time), writes the audit event `host.recovery.release` (target the host, details
`attempt_id` and `acknowledge`) for the first request only, and answers `202`
with the `IdleApplyAttempt` (`200` if the agent's `released` report has already
been recorded). It sends `config_policy_release` (`agent-api.md`)
whenever the host's current connection has a reconciled journal and advertised
`recovery_release`: at once, after every later reconciliation, and again on a
repeated request. For an attempt already `released` it answers `200` with the
attempt and sends nothing.

`IdleApplyAttempt` gains `recovery_release`: `null` unless a release was
requested or the attempt is `released`; otherwise
`{"state":"pending"|"released","requested_at":<time|null>,"waiting_for":<code|null>}`.
`requested_at` is null only for an attempt reconciled as `released` from an agent
journal the database had no request for (a restored database). While pending,
`waiting_for` is `agent_connection` (no connected agent that holds the
`hardware` restart grant with a reconciled journal; nothing is sent to one
without the grant), `agent_upgrade` (the connected agent did not advertise
`recovery_release`; the release waits for an agent that does), or
`agent_report` (sent, not yet reported); it is null once released. The phase
enum gains `released`.

While the release is pending, everything an `uncertain` attempt holds stays as
it is: its `recovery` restriction, its setting group's `uncertain` status, and
every refusal keyed on either (new restart approvals, the legacy restart guard,
conflicting jobs). The host stays `draining`.

Only the agent's report of the attempt as `released`, live or in a complete
journal inventory, ends it. In the transaction that records that phase, the
control plane:

1. deletes that attempt's `recovery` (and any `idle_apply`) restriction row;
2. moves the attempt's setting group from `uncertain` to `failed` when its
   desired revision and digest are still the attempt's, so the group can be
   reviewed and approved again (a fresh preview and approval; nothing is offered
   by the release itself);
3. recomputes `hosts.status` as every owner-scoped release does: `draining` while
   any other restriction remains, which turns an `online` host `draining`;
   otherwise a `draining` host becomes `online` if the agent is connected and no
   disconnect is recorded, else `offline`; any other status is unchanged;
4. rotates the host's approval review IDs, since an unresolved disruptive hold
   resolved.

A journal replay accepts `uncertain` → `released` for that attempt at a higher
sequence, the one move out of a final phase; an exact replay of `released`
changes nothing. A `released` entry for an attempt the database still holds as
`uncertain` without a request (a database restored from before the request) is
accepted the same way, because the agent writes it only on this command and a
quarantine would leave that host held with no repair. The agent is trusted to
report `released`, as it is trusted for every other phase of its own journal;
`release_requested_at` is a retry and durability aid, not an authorization check.
The release sends nothing else to the agent and changes nothing on the host
machine.

*(Amendment 86, accreleus/quasar#968, 2026-11-16.)* **An `applied` attempt without its proof.**
A complete journal inventory that replays an `applied` restart attempt releases its admission
hold only when the inventory's active snapshot for the group is `verified` with the attempt's
digest: a historical result proves nothing about what runs now. When it keeps the hold, the
control plane converts that attempt's `idle_apply` row to `recovery`
(`configuration_recovery`) in the same transaction, so this route can end it. It converts an
existing row only and never inserts one. A later complete inventory that carries the matching
verified snapshot still deletes it. A live `applied` report on the current connection is itself
that verification and releases the hold as before.

For an attempt that is `applied` and holds a `recovery` restriction, this route accepts the same
body. The agent takes no part: its journal holds a final `applied` record, which holds nothing.
In one transaction the control plane records the request (`release_requested_at`), writes the
audit event as above for the first request, deletes the attempt's `recovery` restriction, and
does steps 3 and 4 above. The attempt stays `applied` and its setting group is unchanged. It
answers `200` with the attempt, its `recovery_release`
`{"state":"released","requested_at":<time>,"waiting_for":null}`; a repeated request answers the
same and writes nothing. An `applied` attempt with neither a `recovery` restriction nor a
recorded release is still `409 attempt_not_uncertain`. Nothing is sent to the agent, so this
works with an agent of any version.

### Active admission reasons on the existing Host response

`Host.admission_restrictions` is an always-present array on existing Host
reads, empty only when no owner-scoped admission hold exists. The journal
inventory gate acquires a reconciliation hold in the same transaction that
makes the gate pending, so no RH05 admission block exists outside this array.
Each item has `owner_kind` (`manual|legacy|platform|idle_apply|recovery|
reconciliation`), a stable safe `reason` (`manual_drain|legacy_drain|
platform_apply|idle_configuration|configuration_recovery|
journal_reconciliation|journal_quarantine`) and `created_at`. The server
derives these codes from owner kind and reconciliation gate state; it never
forwards free-form database reason text. No owner IDs, host addresses or user
data appear. Manual, legacy, platform, idle and recovery owners map to their
same-named reason; reconciliation uses `journal_reconciliation` while pending
and `journal_quarantine` if inventory cannot be matched.

The array sorts by owner kind alphabetically, then `created_at` ascending,
then internal owner ID ascending as a stable tie-break; the ID is never served.
Clients render unknown future codes as a generic admission hold; a new server
code requires a contract amendment. Backfilled legacy `created_at` is
the migration time, not the original cordon time, and the console labels it
accordingly. `status` retains its existing liveness/compatibility meaning:
`draining` while restricted, otherwise online/offline according to connection
state. An empty restriction array never makes an offline host schedulable.
For migration 0088, every host still `draining` receives a visible
`legacy_drain` restriction even if an in-flight platform run also owns it.
Releasing that run never releases the legacy hold; an operator reviews and
uncordons it explicitly. A platform apply that delivers 0088 can leave every
host it cordoned with this legacy hold after the run completes. The older
platform restore promise to directly write `hosts.status` and put back
`was_cordoned=true` drains is superseded for runs reconciled after 0088:
restore releases only the run's own restriction rows, recomputes the `status`
projection from remaining rows and connection state, then records completion
in the same transaction.
The old status cannot distinguish a later administrator drain from the run's
drain, so this conservative result is visible rather than silently reopened.

**Existing drain/uncordon endpoint semantic amendment:** A successful drain
acquires the fixed manual owner even when the host is already `draining` for
a platform, idle or recovery hold; repeated manual drain remains idempotent.
`force:true` retains its existing session-stop behavior. An admin
`POST /v1/hosts/{id}/uncordon` releases only manual/legacy owners. It returns
HTTP 200 with `status:"draining"` if another owner remains, `status:"online"`
if no hold remains and the agent is connected, or `status:"offline"` if no
hold remains and the agent is absent. A host whose agent is disconnected and
has no manual/legacy hold retains its existing `409` refusal. Neither a 200
response nor an empty
restriction array claims an offline host can accept sessions. The console
refreshes the Host read after drain/uncordon and shows remaining reasons.
The existing response envelope is unchanged; the older single-status prose
above is superseded for RH05 owner-scoped admission.

### App placement, homes and explicit image cleanup

`GET /v1/admin/apps/{id}/placement` returns decimal-string `revision`, `mode`
(`all_eligible|fixed`), `host_ids`, inherited parent if derived, and distinct
selected/prepared/readiness states. `PATCH` takes
`{"expected_revision":"3","mode":"fixed","host_ids":["<host-uuid>"]}`;
invalid selection is `400 validation_failed`, stale edit `409 stale_revision`
with current view, and a derived tile is `409 inherited_placement` naming its
parent. Dynamic all-eligible includes newly eligible hosts. Removal immediately
excludes new reservations while existing sessions finish and homes/images stay.
Session launch, swap and local launch enforce canonical placement/home locality;
an existing home is a hard host constraint, and conflicting/unknown locations
return repair-required `home_conflict` without exposing another user's data.

`GET /v1/admin/storage/home-claims` is an admin-only, paginated diagnosis of
canonical `(user, parent app)` ownership, including reserved or conflicting
claims with no current `user_homes` row. Exact optional filters are `user_id`,
`app_id` (a derived tile ID resolves to its canonical parent), `host_id`
(the claim owner only), and `state`; unknown well-formed IDs return an empty
page. `limit` defaults to 50 and accepts 1–100. Invalid UUID, state, limit or
cursor returns `400 validation_failed`. Rows sort ascending by
`(user_id,canonical_app_id)`; an opaque cursor resumes exclusively after that
pair and is bound to the exact filter set, so using it with different filters
returns 400. `next_cursor` is null at the end. The admin item contains those
IDs, nullable resolved names, nullable owner host ID/name, claim state,
`materialized_at`, a stable safe `conflict_reason` code or null, and sorted
distinct `recorded_host_ids` from known `user_homes` rows, including tombstones.
The admin item never includes provider, ref or mount path. Recorded IDs are
bookkeeping, **not** proof of physical presence or absence. `GET
/v1/admin/storage/homes` keeps its existing rows and pagination behavior.
The OpenAPI route entry is staged with the handler so route drift remains green.

Each claim item also includes `pending_home_operation: boolean`. `true` means an
unresolved original assignment or managed-home swap may have mounted this
canonical target, even if
the corresponding session is now terminal or absent. It is not proof that a
mount exists. The flag is read from the durable claim hold; it is never inferred
from `state_detail` or a heartbeat. The admin read does not expose the hold's
session ID, token, time, mount, provider or ref. Existing filters, ordering,
cursor, `state`, `conflict_reason`, and the legacy homes endpoint are unchanged.
Older clients ignoring this additive item field retain their existing reads.
`home_cleanup_capability` is `supported` only while the claim owner has a
current authenticated connection advertising `terminal_home_cleanup_v1`,
`unsupported` while a current connection omits or denies it, and `unknown`
while offline or the owner is NULL. It is current capability, **not** past
cleanup proof. `legacy_unprotected_dispatch` is a sticky boolean: true for
legacy-backfilled claims or managed-home dispatch on an unsupported connection,
even after the host upgrades. False only means no such dispatch is recorded,
not that data is absent or cleanup proved. Both are admin-only and expose no
hold/session identity. Older agents continue signed managed-home launch and
relaunch behavior without a new RH05 hold; their cleanup capability is visibly
`unsupported` or `unknown`, and their dispatches set the sticky warning.
The #341 admin claim console SHOULD show the flag and direct the operator to
the audited repair workflow in #347 when it remains after a reconnect or
synthetic reap; any rendering follows `design_handoff_v3/` and is visually
verified. The API field remains authoritative even if that UI work is deferred.

> **Amendment 15 (#379, the first slice of #347), additive and admin-gated.**
> `POST /v1/admin/storage/home-claims/release` is the audited repair for a claim that
> cannot be repaired any other way because the machine that held the home is gone.
> Body: `{"user_id":"<uuid>","app_id":"<uuid>","expected_state":"conflict",
> "expected_conflict_reason":"claim_owner_missing","attestation":"<1–500 characters>"}`.
> `app_id` may name a derived tile; it resolves to the canonical parent, as in the read.
> The request is a compare-and-swap: `expected_state` and `expected_conflict_reason`
> must equal the stored claim, otherwise `409 conflict` and nothing changes. A claim is
> releasable only when all of these hold under the claim lock:
> - its state is `conflict`;
> - it has no owner host (`host_id` is NULL);
> - no `user_homes` row for it names a host that still exists;
> - it holds no pending home operation, and no non-terminal session exists for that
>   user and canonical app (otherwise `409 home_in_use`).
>
> Any other claim is `409 claim_not_releasable`: a claim with a live location keeps
> waiting for the rest of #347's repair workflow. On success the claim row and the
> claim's host-less `user_homes` rows are deleted in one transaction, and the response
> is `204`. These rows are bookkeeping for a backing store no agent can reach; no file
> is moved or deleted anywhere. The next launch creates a claim and a home as for a
> first launch. On a machine that comes back under the same home root, that home
> resolves to the same path, so data left there is reattached rather than recreated.
> The audit record carries the actor, the claim identity, the previous state and
> reason, the number of rows removed and the attestation text. The attestation is the
> admin's statement of what they checked; the server stores it and does not interpret it.

`legacy_location_uncertain` means legacy rows are divergent, null-host or
otherwise cannot establish one owner; `claim_owner_missing` means the claimed
host was deleted; `location_mismatch` means a later known row names a host
other than the claim owner; `gc_pending` means a known backing-store row is
tombstoned but agent reaping has not been confirmed. These are stored safe
codes, never raw paths or free-form details. `legacy_location_uncertain` or
`location_mismatch` takes precedence over `claim_owner_missing`, which takes
precedence over `gc_pending`; a tombstone cannot hide divergence. A unique legacy bookkeeping
location backfills as `reserved`, since a row is not physical-home proof.
An authenticated `session_state=running` for a session whose assigned host,
canonical app and managed-home mount match the claim and a live `user_homes`
row advances it to `materialized` and stamps `materialized_at`; this proves
that the mount was used, not what data it contains. On later conflict, the
timestamp is retained as historical use evidence, not current-location proof.
The control plane persists the exact dispatch binding (`sessions.managed_home_id`
and a digest of the managed-home mount object) before sending the assignment.
The first accepted nonterminal-to-running transition counts as materialization
evidence in the same transaction as that session state change, only when the
authenticated reporting host is `sessions.host_id` and,
under the session and claim locks, the immutable dispatch binding matches the
same non-NULL user, canonical parent app, host, live `user_homes` row and
resolved mount target. The claim must still be `reserved`; this transition
never inserts or revives one. `session_swap_app` leaves the original binding
unchanged, so a swap target stays reserved even if a later callback says
`running` (including a rollback callback). Swaps start from `running` and
return to `running`, never the first transition into that state. Late,
rejected, terminal-session,
heartbeat and reconnect running reports are not evidence. A missing binding,
a host other than `sessions.host_id`, a deleted home row, or a mount mismatch
leaves the claim reserved or conflicted. Neither `sessions.managed_home_id` nor
`managed_home_mount_sha256` appears in any API resource, event, trace, log line
or diagnostic export; the unsalted digest must not reveal another user's ref.
A failed/stopped session
never clears a committed claim, since it may have created data before failing.

For launch, swap and local launch, `409 home_conflict` returns the ordinary
`ErrorEnvelope` with fixed message `Managed home for <caller-visible canonical
app name> needs operator review`. It includes no conflict reason, host IDs or
names, claim state, recorded locations, path, another user's identity or
session ID. When the pinned home host is eligible but currently lacks capacity,
existing `503 capacity_exhausted` is returned generically without identifying
whose work occupies it. Ranking, totals and refusal classification use the
same home constraint and cannot leak another user's session details.
Under RH05 claim enforcement, a canonical claim in `conflict` (including
`gc_pending`) returns `home_conflict` **before** the derived-tile
`home_not_provisioned` check, for ordinary launch, swap and local launch.
Otherwise `home_not_provisioned` keeps its existing per-endpoint meaning:
no live parent home on any host for a derived-tile ordinary launch, or no
live home on the pinned host for swap and local launch. A tombstoned row is
known even though
it is not live.

A tombstoned known home is never revived by an RH05 launch, swap or local
launch, at any point inside or after the 24-hour grace: the request returns
`home_conflict` and a uniquely owned claim becomes
`conflict/gc_pending` until the exact backing store is confirmed reaped or an
explicit operator repair. Agent-authenticated `gc-confirm` removes its exact
past-grace tombstoned `user_homes` row; in the **same transaction**, the
control plane may compare-and-swap delete the matching claim only when it is
still `conflict/gc_pending` on the calling host, the exact tombstoned row was
confirmed reaped, and no other known rows or active/pending
sessions exist for the canonical `(user,app)`, and no divergent/uncertain
location remains. Otherwise the claim persists for review. A GC confirm is
negative evidence for that exact reaped backing store only, never proof that
another host has no copy. A reservation that rolled back before commit left no
persisted claim to release. After commit, no automatic release on failure;
without an agent home-absence signal, a claim-only uncertain reservation
requires manual inspection and repair. An operator repair workflow is deferred
to accreleus/quasar#347; RH05 never chooses or deletes a conflicting
copy automatically.

The 0090 pending-home hold, created only for a command dispatched on a
cleanup-capable authenticated connection epoch, independently blocks a new session's launch, swap
or local launch of that canonical target, plus its tombstone, GC pull, GC
confirmation and claim release. A swap by the **same** session into an
already-held canonical target may reuse the existing hold without replacing
its token; rejection of that later command does not release the earlier hold.
`home_conflict` keeps its fixed message and reveals neither hold nor session
identity to the caller. A successful swap or rollback callback cannot clear a
hold because the current callback does not identify the operation. Only a
terminal report on the claim-owner host's authenticated connection with
`terminal_home_cleanup_v1` may clear that historical session's holds, including
after a synthetic reap; a late such report changes no public session state,
event, reservation or materialization. Timeout, lost ack, heartbeat omission,
reconnect reaper or host deletion leaves an existing hold for #347 audited
repair. An older agent does not create a new RH05 hold; its signed behavior
and known synthetic-reap risk continue with `legacy_unprotected_dispatch=true`.
After each cleanup-capable registration and periodically at a capped interval
while that connection epoch stays active, the control plane rescans held
claims on that owner host with a terminal or missing session row and sends one
`session_stop` per distinct historical session ID on that epoch. Thus a
running row that becomes synthetically terminal after the registration scan,
including on the first heartbeat, enters the next same-connection scan. It
retries while the hold remains regardless of ack and repeats on later capable
reconnects. The capable agent returns a qualified terminal even if
the ID is already retired or was never recorded; only that terminal clears
the hold. The stop ack and synthetic session state never do. If the agent
still has a runner for a synthetically terminal row, this stop tears it down;
it is never sent for a control-plane running session merely to release a hold.
The signed admin
host-delete path may tombstone a held home but retains a null-host conflict
claim and hold; the null-host janitor never deletes that claim.

`DELETE /v1/users/{id}` and `DELETE /v1/apps/{id}` return HTTP `409` with
`ErrorEnvelope.error.code="conflict"` and fixed message
`Managed home cleanup is pending`
when deleting the user or canonical parent would cascade a held claim. An
expired ephemeral-user reaper prefilters held users, skips each one, and
handles a racing `QH001` in a per-user transaction or savepoint so other
users continue.
Neither deletion may erase the hold; derived-tile-only deletion keeps the
canonical parent claim and its existing active-session guard. Direct SQL
deletion raises named SQLSTATE `QH001` instead of silently skipping a cascade.
The HTTP delete transaction locks affected sessions in ascending ID, then
claims in ascending `(user_id,canonical_app_id)` order, checks holds, and only
then tombstones homes and deletes the user/app. A refused delete commits no
partial tombstone. Direct SQL may deadlock against a callback; PostgreSQL
aborts one transaction for retry without partial deletion.
No legacy homes endpoint request or response changes.

`GET /v1/admin/hosts/{id}/images/cleanup` previews each managed image/version
with its protected reason and fence generation. `POST` takes exact image/version
and preview generation. Required apps, any container, pending launch/image/
template work, and the previous successfully prepared version block removal
with `409` and a current reason. Stale preview and unknown/offline inventory
never authorize removal. Runtime inventory confirms success; duplicate requests
are idempotent. A newly required image during removal stays pending and must be
re-ensured before launch reports it ready. Cleanup never deletes a user home.

**RH05 #345 exact cleanup responses (proposed amendment).** GET returns `200 HostImageCleanupView` even when a host is offline or inventory is incomplete. Its top-level `inventory_status` is `current`, `unknown`, or `offline`, with nullable `observed_at` and a safe `remedy`; an empty `images` array under non-current status means no conclusion about cache contents. Historical or unverified rows are omitted from `images` under non-current status; top-level status/remedy communicates uncertainty, so an empty array is never evidence of absence. Candidates are ineligible with `offline` or `unknown_inventory` and a remedy. It lists only exact versions whose ref and daemon image ID were verified in the current authenticated `image_cleanup_v1` inventory. Retained history without that evidence blocks cleanup; it never invents a candidate. Blocker codes are `required`, `container_reference`, `pending_launch`, `pending_image_operation`, `pending_template_work`, `retained_previous_success`, `unknown_inventory`, `offline`, and `removing`. For a present exact version, `container_reference` applies when a managed `running` or `stopping` session references the exact image ref **or** current authenticated agent inventory reports `container_referenced: true`, including stopped containers outside managed sessions. An omitted field on a `present` entry gives that candidate `unknown_inventory` rather than eligibility, with the candidate remedy `Upgrade the node agent to report container references, then refresh image inventory`; a 409 in this case reuses the frozen unknown-inventory message and supplies that upgrade remedy. `false` describes only the last complete scan. A change of this point-in-time reference evidence does not advance the cleanup fence generation. POST uses the latest current-connection snapshot while holding the fence row lock; `true` returns the existing `container_reference` 409, and omission returns the existing `unknown_inventory` 409. POST still depends on the agent's locked all-container recheck; a container created after preview can produce a durable `failed/reference_in_use` attempt without deleting the image. `retained_previous_success` means the exact `(previous_version, previous_identity)` pair from `host_image_success_history` on that host, populated only after a different adopted version reached ready; the retained identity is frozen and is not inferred from the current catalog. An eligible row has no blockers. The generation is a canonical decimal string from 0094; requirement/reference writers advance it.

POST requires exact image/version, frozen adopted ref, daemon image ID, and preview generation. A changed exact identity rejects as a stale preview even when the version label is unchanged. It rechecks all blockers under the fence row lock, increments the fence generation, creates a durable attempt with that post-increment generation, and commits `removing` before network dispatch. A new attempt returns `202 HostImageCleanupAttempt`. Before checking stale generation or blockers, POST looks for an attempt matching host, image, version, frozen ref and daemon ID whose persisted `generation = expected_generation + 1`; an active `removing`/`unknown` match returns that same attempt with `202`, and the latest retained terminal `removed` match returns it with `200`. All other stale generations or blockers return `409`. Stale generation, blocker or competing attempt returns `409 conflict` with a current blocker and remedy. Offline/incomplete inventory returns `409` without dispatch. Unknown host or image with no catalog, durable fence/history, or authenticated managed-version inventory identity is `404 not_found`; a catalog-pruned image still appears in a current verified agent inventory and can be explicitly cleaned using its durable exact identity. Selected app exact-ref requirements, containers, pending work, and frozen previous-success history continue to protect it. Malformed input is `400 validation_failed`. Frozen safe 409 messages are `Image cleanup preview is stale; refresh and try again`, `Image is required by an app`, `Image is used by a container`, `Image has pending launch, image or template work`, `Image is retained for recovery`, `Image inventory is unknown; reconnect the host`, `Host is offline; retry after reconnect`, and `Image cleanup is already in progress`. The conflict body includes the current candidate when available.

`GET /v1/admin/hosts/{id}/images/cleanup/attempts/{attempt_id}` is an admin-only read of one durable attempt, using the existing `HostImageCleanupAttempt` response with exact image/version/ref/daemon ID, generation, persisted `removing|unknown|removed|failed` state, and nullable safe operator reason code. The attempt must belong to the requested host; an absent, pruned, or other-host attempt returns `404` without revealing another host's state. A malformed host or attempt UUID is `400 validation_failed`; standard `401`/`403` apply. This read does not contact the agent, infer absence from a preview, replay a command, or change the attempt. `removing` means pending, `unknown` means the outcome is uncertain and requires reconnect/journal reconciliation, `failed` exposes its safe reason for an actionable retry after refreshing the preview, and only `removed` proves completion. Polling can stop only on a terminal state, `removed` or `failed`; `unknown` is not terminal. Offline or incomplete inventory never rewrites a terminal attempt. A fresh UI visit without an attempt ID cannot treat a missing preview candidate as confirmed removal. Attempts in `removing` or `unknown` are never pruned, and neither is the latest terminal attempt for each host/image/version/ref/daemon-ID identity. The control plane may prune an older terminal attempt only after a newer terminal attempt for that same identity exists. After pruning, this read returns `404` and the UI must say the prior outcome is unavailable. `reason` is `null` or exactly one of `identity_mismatch`, `inventory_unknown`, `reference_in_use`, `operation_busy`, `unsupported`, `image_still_present`. The control plane persists only these values; it stores any other agent-supplied reason as `null` and never forwards it. `retired_attempt` is never a persisted reason. `image_still_present` covers terminal failure after removal was attempted or fresh complete inventory proves the exact ref remains. No reason exposes raw daemon text, a path, a credential, or a diagnostic blob.

Attempt/fence transitions are exhaustive. POST commits `removing` with its post-increment generation. A matching terminal `removed` plus current complete daemon evidence changes attempt to `removed` and fence to `idle`. A first definite `ack{ok:false}` backed by a durable terminal refusal other than `retired_attempt` (which promises no delete began for this attempt), a matching terminal `failed` carrying that same first-refusal code, or terminal `failed` with current complete inventory proving the ref still present changes attempt to `failed` and fence to `idle`; the host's previous ready row is demoted and any current requirement is re-ensured. A lost ack, disconnected agent, uncertain terminal or incomplete inventory changes/keeps attempt `unknown` and fence `removing`. `ack{ok:false,error:"retired_attempt"}` is a duplicate answer only: it never terminates an attempt or proves its physical outcome. The attempt stays `removing`/`unknown` until a matching terminal report or the explicit retired-ID plus fresh complete inventory reconciliation resolves it. The control plane may retry delivery only while that persisted attempt is unresolved and only with the **same** attempt ID, generation, image/version/ref and daemon ID to recover lost acceptance; it never starts a second physical delete for a terminal attempt. The agent deduplicates that resend against its durable journal or retired tombstone, so one attempt executes at most one physical deletion. On reconnect or repeated identical POST, the control plane requests the complete attempt journal and fresh daemon inventory. A journal entry still `removing` keeps the fence removing even if the ref is present; physical removal may be in progress. Exact ref absence after the agent reports terminal and rechecks containers resolves to `removed`. Exact presence resolves to `failed` only after a terminal failure or a complete journal proves there is no live operation for that attempt. A complete journal that omits the attempt is authoritative only from a new/current authenticated connection after the agent has durably retired that requested missing attempt ID under cross-epoch cleanup serialization and reported the resulting snapshot; socket closure alone is not proof that an old handler cannot still run. Omission proves no live attempt only when that exact ID was listed in the request, appears in `retired_attempt_ids` from the fresh complete cross-epoch snapshot, and the agent acknowledged durable retirement; a generic empty journal snapshot is not enough. With a fresh complete `image_versions_state` snapshot from the same current authenticated connection whose exact target entry is `absent` (attesting a complete daemon ref and all-container scan with no container using the target runtime image ID), no live attempt and a retired journal ID, the exact ref absence resolves to `removed`/fence `idle` with an `image.cleanup.reconciled` audit event; any current requirement is re-ensured. Exact ref still present resolves to `failed`/fence `idle` and re-ensures any requirement. This also covers a command lost before journal write or lost agent state after deletion. Missing/stale journal, incomplete inventory, identity ambiguity or inability to prove old delivery closed remains `unknown`/fence `removing`; the operator remedy is to restore the capable agent's durable journal or repair its managed-image classification, reconnect, and rerun verification. The status never asserts success before those proofs. After persisting a matching terminal result, the control plane sends `image_cleanup_state_ack` to stop terminal re-reporting. Only a proven terminal state releases the fence. There is no `pending` or `cancelled` state.

The control plane sends only `image_cleanup` to a capable current connection. It confirms `removed` only from a matching terminal attempt/generation and current daemon evidence; ack and stale reports cannot confirm success. Lost ack or process restart recovers the persisted attempt and waits for agent journal reconciliation; any acceptance retry uses only the identical attempt ID, generation and identity and never creates another physical deletion. A new requirement during removal stays pending; ready/launch are blocked until re-ensure verifies the new identity. *(Amendment 36, #658, signed off 2026-10-15.)* Uninstall never removes an image from a host: it drops the adoption, and the cached image stays until this cleanup removes it. It never deletes homes.

**RH05 #343 selected managed-image preparation and Retry.** The placement
read always includes `managed_image_id` (catalog image ID or null) matched
against the **frozen adopted** registry ref or local tag for the canonical
app's effective image: `runtime_spec.image` when nonempty, otherwise its
linked runtime preset's `image`, exactly as session launch resolves it. Null
means no matching adopted managed image; an app
with a nonempty image ref is then unmanaged. A derived tile returns its
canonical parent's effective image. This avoids classifying a pinned adopted
older digest by the mutable catalog's current digest. Older clients ignore
the additive field; existing placement fields and revision semantics do not
change. `hosts[].reason` is a safe open code: `unmanaged_image`, `no_image`,
`on_demand`, `not_required`, `awaiting_preparation`, `preparing`,
`preparation_failed`, `inventory_unknown`, or, once 0094 fences exist,
`removing`; unknown future codes render generically. `prepared` on an
unselected host is an observation only, not a requirement. An absent image
report gives false; no current inventory gives null. `preparation_failed`
applies to a current selected non-lazy adoption with a matching failed report
and permits Retry. `on_demand` is intentional lazy behavior, not a failure.
This narrows the pre-RH05 P3 "ensure-everywhere" wording for non-lazy adopted images: the
existing Ensurer prepares the immutable adopted version only on hosts selected
by at least one enabled app using that exact adopted image reference. Enabled
means both a derived tile and its canonical parent are enabled. Dynamic
`all_eligible` selection includes every enrolled host, offline hosts included
as durable intent for reconnect. An adopted image with no enabled app is not
pre-pulled, including a fresh install before any app exists or a suspended
provider app. The
requirement is the union across canonical apps and derived tiles (tiles inherit
their parent's host selection), including custom apps that share an adopted
managed image. A custom image with no matching adoption remains unmanaged and
retains its existing placement/launch behavior. `lazy:true` retains its
on-demand first-launch behavior: selection controls where, lazy controls when.
Its placement reason is `on_demand`; a missing image is not an eager failure.
Adoption, pinning, and manual/notify/auto
catalog update policy are unchanged; preparing cannot re-adopt a new version.
Saving placement or receiving an ensure ack does not prove preparation. A
matching authenticated ready inventory report does. Failure of one required
image leaves other image work independent. Removing the last requirement stops
new preparation and leaves the cached image; only explicit cleanup may remove
it. Placement, adoption and enrollment edits, reconnect, and bounded periodic
reconciliation re-read current requirements. A delayed dispatch rechecks the
current requirement and adopted identity before sending anything. A
`pulling`/`building` report is in-progress evidence only for the current
authenticated connection. Registration demotes an omitted old in-progress
row to absent and re-dispatches if still required; old agents with no wholesale
inventory also get an idempotent ensure for such stale progress. A current
`failed` row is not rearmed by periodic scans or a control-plane restart;
only a new adopted version, a fresh authenticated `absent` report, or explicit
Retry resumes it. Re-selecting the same failed version alone does not clear
the failure. An untouched upgrade keeps each enabled canonical app's
`all_eligible` placement, so existing selected hosts receive the same old
`image_ensure`/`image_build`/`image_state` messages; agents need no new image
wire capability. `host_image_success_history` advances only after matching
ready evidence for a newly adopted version. Update/auto adoption compare
versions, so a digest-only catalog sync cannot alias that retention history.
0092 stores each retained version together with the frozen adopted identity
(registry ref or template build inputs). A reinstall at the same version with
a different identity cannot advance history from a version-only ready report;
if history's `current_version` matches the adopted version but its
`current_identity` differs from the adopted identity, cleanup removes nothing
for that host and image until a different version verifies. On that advance,
the previous pair comes from the retained current pair, not the unverified
same-version adoption. Catalog sync never rewrites retained identities.
The P3 uninstall is also an explicit image-removal path; its best-effort
removal must obey #345's pending/reference/retention fence once 0094 lands.

`POST /v1/admin/hosts/{id}/images/{image_id}/retry` is admin-only and returns
`202` with no body after scheduling one retry through the existing Ensurer
(pull or template build). It requires an online host, a current selected
non-lazy adopted image and `host_images.state=failed` at that adopted version;
an empty legacy reported version matches the current adopted version, as in
placement. It resets only that host/image's bounded retry budget and writes
an admin activity `image.retry` row with image and host IDs, never the ref or
failure detail. Repeated concurrent Retry requests return `202` merged into
the pending host/image operation; they do not start another budget. `202`
means scheduled, never prepared; the
operator reads `GET /v1/admin/images` and the app placement view for progress.
Unknown host or catalog image is `404 not_found`; catalog image not adopted is
`404 not_installed`. Malformed host UUID or image ID outside 1–128 characters
is `400 validation_failed`. `409 conflict` has fixed safe messages: `Host is
offline; retry after reconnect`, `Image is not required on this host`, `Lazy
image downloads at first launch`, `Image is not failed for the adopted version`,
or `Image cleanup is in progress; retry after it finishes`. A current
`pulling`/`building` report gives the not-failed message. Once 0094 exists,
Retry takes the shared image-operation fence and refuses `removing`; delayed
dispatch rechecks the same fence. Every non-202 response writes nothing.
The scheduled Retry and automatic backoff timer are process-local, not durable:
a control-plane restart before dispatch loses them and leaves the reported
failure; the operator can Retry again. A started pull is reconciled from agent
inventory at reconnect. This deliberate bound prevents a failed current
version from looping across restarts. Removing placement or re-adopting before
delayed execution suppresses stale work. Legacy clients ignore this additive
endpoint and keep their existing image read/launch behavior.

## RH06 — Quasar-owned installation, updates and recovery (amendment 14, #353, additive, admin-gated)

> **Amendment 14 (#353; specification #352, Implementation Decision 24), EXPAND step,
> additive, requires sign-off** — the owner's standing approval on #352, conditional on an Opus
> APPROVED verdict. A machine installed the RH06 way is **owned**: one Quasar-owned **recovery
> actor** per machine creates and replaces its platform services (control plane, node agent,
> itself) through the Engine API, with no Compose file, `.env` or Compose label (`CONTEXT.md`
> §"Deployment ownership"). This amendment is what the control plane's admin surface needs to
> drive such machines. **Everything below is additive and optional for an existing consumer**:
> every new field is optional in `openapi.yaml`, every new identifier is appended to a vocabulary
> whose consumers already render an unrecognised value verbatim, a `registry` or `source` host and a
> format-1 release behave exactly as before, and two admin routes are added
> (`POST /v1/admin/platform/hosts/{id}/remove`, and the owner-added
> `POST /v1/admin/platform/developer-apply`) while none is removed or renamed. The
> **contract** step (§"RH06 contract step" below) is **in force** since RH06-15 (#367). The wire twin is `agent-api.md` amendment 14; storage is `schema.md`
> amendment 14. Decisions: **ADR 0007** (the seed interface), **ADR 0008** (compiled recipes; the
> recovery actor moves first; the A1 exception), and the **ADR 0004 amendment** (automatic restore
> of the recovery actor and of a non-migrating control plane that never passed a health check).
> ADRs 0001–0003, 0005 and 0006 hold unchanged.
>
> Every operation touched here keeps `RequireAuth → RequireAdmin`, server-enforced. §Authorization
> gains exactly two rows, one per new route, under the same gate.
>
> **Scope note.** Items 1–11 below implement #352 Implementation Decision 24. Items 12–14 were
> **added by owner decision on #353 (2026-09-25), beyond Decision 24**, and follow the same
> additive rules.

What this amendment adds, in one list:

1. **Release manifest format 2** under a new asset name, with a third component and a **floor**
   (§"Release manifest format 2").
2. **`install_mode: "owned"`** and three optional recovery-actor and seed identity fields on the
   host body (§"Owned hosts on the host body and the release view").
3. **Apply components may name `recovery-actor`**, in a significant order (§"Components of an
   apply on an owned machine").
4. **`EligibilityReason`** appends **`below_floor`** (§"`below_floor`").
5. **`ApplyFailureReason`** appends **`recipe_unsupported`**, **`owner_conflict`**,
   **`backup_failed`**, **`backup_unconfirmed`** and **`interrupted`**, and confirms amendment 5's
   `signature_missing` / `signature_invalid` (§"Failure reasons").
6. **`PreflightCheckId`** appends **`owner_conflict`** and **`backup_space`**, and marks
   `updater_stack_dir` and `updater_overlays` for retirement (§"Preflight").
7. **`PlatformApplyRequest`** gains the optional **`external_backup_confirmed`**
   (§"Migrating updates: the pre-update dump and the external-backup confirmation").
8. **`PlatformApplyAttempt`** gains the optional **`pre_update_dump`** (same section).
9. **The control-plane target's automatic restore** is widened by the ADR 0004 amendment
   (§"Automatic restore on an owned machine").
10. **The static `ENROLLMENT_TOKEN` is deprecated** (§"Enrollment").
11. **Removing an owned GPU host**: one admin route, `POST /v1/admin/platform/hosts/{id}/remove`,
    which sends `agent-api.md` `host_remove` (§"Removing an owned GPU host").
12. *(Owner addition, #353, 2026-09-25.)* **`PlatformHostIdentity.below_floor`**, a server-derived
    boolean read signal for the floor (§"`below_floor`", "The read signal").
13. *(Owner addition, #353, 2026-09-25.)* **Developer apply**: one admin route,
    `POST /v1/admin/platform/developer-apply`, with one appended attempt kind,
    **`developer_apply`** (§"Developer apply").
14. *(Owner addition, #353, 2026-09-25; widened by #361.)* **The control plane's own machine
    identity**: optional `install_mode`, `recovery_actor_version`, `recovery_actor_source_commit`,
    `seed_version`, **`database_mode`**, **`machine_role`** and **`machine_node_name`** on
    `PlatformIdentity` (§"The control plane's own machine").

### Release manifest format 2

An RH06-era release carries a second machine-readable asset, **`platform-release-manifest.v2.json`**,
produced by the same publish workflow from the same tag as the notes and the format-1 asset:

```json
{
  "format_version": 2,
  "version": "0.4.0",
  "prerelease": false,
  "source_commit": "<40 lowercase hex>",
  "built_at": "2026-10-01T12:00:00Z",
  "schema_version": 96,
  "components": [
    { "name": "control-plane",  "image": "ghcr.io/accreleus/quasar/quasar-control-plane",  "digest": "sha256:<64 lowercase hex>" },
    { "name": "node-agent",     "image": "ghcr.io/accreleus/quasar/quasar-node-agent",     "digest": "sha256:<64 lowercase hex>" },
    { "name": "recovery-actor", "image": "ghcr.io/accreleus/quasar/quasar-recovery-actor", "digest": "sha256:<64 lowercase hex>" }
  ],
  "floor": [
    { "name": "node-agent",     "version": "0.3.0" },
    { "name": "recovery-actor", "version": "0.3.0" }
  ]
}
```

- **Every format-1 field keeps its name, grammar and meaning** (§"The release manifest asset"):
  `version`, `prerelease`, `source_commit`, `built_at`, `schema_version`, and `image` / `digest` on
  each component. One commit, one `built_at`, one `schema_version` for the whole release. The
  repository names in the example are illustrative: the manifest carries whatever repositories
  the release publishes, and the namespace allowlist decides what a machine will pull.
- **Exactly three components, in this order: `control-plane`, `node-agent`, `recovery-actor`.**
  The order is normative, as in format 1, and is validated positionally. The recovery actor is a
  component because it is part of every release and is replaced by it; **the seed and Postgres are
  not components** — the seed is the operator's manager's to update (ADR 0007), and a Quasar-created
  Postgres is created once and never replaced in RH06.
- **`floor`** — exactly two entries, in this order: `node-agent`, then `recovery-actor`. Each names
  the **oldest release of that component this release's control plane still manages** (#352
  decision 13; `CONTEXT.md` "Floor"). `version` has exactly the grammar of the top-level `version`
  (semver without a leading `v`) and must not order above it by SemVer precedence. A control plane
  running a release declares the same floor its build carries; publishing it in the manifest is what
  lets the release-time check (ADR 0008) and an operator read it before the release is applied.
- **No other keys, at either level**, exactly as format 1: an unknown key is invalid.
  *(Amendment 48: a preview manifest may also carry `commits`; a release asset may not.)*
- **Signature.** A release that is signed carries **`platform-release-manifest.v2.json.sig`**, a
  detached signature over the v2 asset's exact bytes in the format ADR 0003 defines. An actor that
  verifies signatures fetches the v2 pair; nothing about the signature format, the trust
  configuration or the two signature reasons changes. The Go **updater** on a `registry` host
  fetches only `platform-release-manifest.json` and its `.sig`: set to `require`, it would fail a
  release that published only the v2 pair `signature_missing`. That cannot arise, because the
  format-1 pair keeps being published until the updater has retired (the ordering constraint in
  §"RH06 contract step", item 4).
- **Format-1 consumers are unaffected.** A control plane that predates this amendment fetches only
  `platform-release-manifest.json` and never sees a format-2 document. While the expand step is in
  force a release that publishes the v2 asset publishes the format-1 asset **beside** it (the
  ordering constraint in §"RH06 contract step", item 4); the format-1 asset keeps its exact two-component
  shape and names the same control-plane and node-agent digests as the format-2 one. A control
  plane implementing this amendment reads the v2 asset when a release publishes one and the
  format-1 asset otherwise; a release read from format 1 has no recovery-actor component and no
  floor, and its applies never name `recovery-actor`.
- `PlatformRelease.manifest` serves whichever asset was read, **verbatim**; a client tells them apart
  by `format_version`. A v2 asset that fails validation — an unknown `format_version`, a component
  missing or out of order, a `floor` entry missing, out of order, malformed or above `version`, an
  unknown key — is handled exactly as an invalid format-1 asset: the release is not listed, and
  no fault is raised (amendment 26, §"Platform releases", removed the `manifest_invalid` kind).
- **Edge publishes no manifest**, in either format, so nothing above applies to an edge build. Its
  `recovery-actor` image is resolved for the build's commit exactly as the edge channel resolves
  that commit's control-plane and node-agent images (the edge tag family is release tooling, not
  this contract). An edge build is **one commit for every image**, so it names a `recovery-actor`
  component whenever one was published for that commit. **The floor never comes from a manifest at
  apply time**: `below_floor` is judged against the installed control plane's own build (§"`below_floor`"),
  so it holds on edge too.
- The contract step stops publishing the format-1 asset (§"RH06 contract step").

### Owned hosts on the host body and the release view

- **`install_mode` gains `"owned"`** on the host body (§Hosts), on `PlatformHostIdentity` in the
  release view, and in storage (`schema.md` `hosts.install_mode`). It is reported by the agent
  (`agent-api.md` §`register`). An owned host takes platform releases exactly like a `registry`
  host: where this document says "install mode is registry" as an eligibility condition, it now
  reads "**registry or owned**". `install_mode_source` is unchanged. An older control plane reads an
  owned host's mode as absent, so the host is identity-unknown there and is never applied to.
- **`updater_present`** keeps its name and its NULL-is-not-false rule. On an owned host it says
  whether the recovery actor answered on the agent's socket, and `updater_absent` /
  `updater_unreachable` mean "no recovery actor socket" / "the recovery actor did not answer".
- **The host body gains three fields** (`GET /v1/hosts`, `GET /v1/hosts/{id}` and the host list),
  sourced from `register` and stored on `hosts`:
  - **`recovery_actor_version`** — semver of the recovery actor serving the host's machine;
  - **`recovery_actor_source_commit`** — 7–40 lowercase hex, the commit that actor was built from;
  - **`seed_version`** — opaque, the seed the recovery actor last saw on the machine.

  Each is **null** until an owned host reports it, and null on every host that is not owned. A
  server implementing this amendment **always serializes** all three; they are optional in
  `openapi.yaml` so a client written against it still accepts an older server, and a client reads
  an absent field as null. They follow amendment 1's **wholesale-replace** rule (absent ⇒ null on
  every `register`). They are **not** part of `identity_known`, which stays the four amendment-1
  fields.
- **`up_to_date` on an owned host** requires both halves of the host to be on the release: the
  agent's `source_commit` equals the release's **and**, when the release names a `recovery-actor`
  component, so does `recovery_actor_source_commit`. A stable release names one when it was read
  from a format-2 asset; an edge build names one when a recovery-actor image was published for its
  commit (above); a release read from a format-1 asset never does. An owned host whose actor commit
  is null is not up to date against a release that names one. A `registry` host is judged as before.

### Components of an apply on an owned machine

`requested_digests` (and `previous_digests`) may now name **`recovery-actor`** beside
`control-plane` and `node-agent`, and on an owned machine **their order is the order of
replacement**: each component is replaced and verified before the next, and the first failure
stops the sequence (`agent-api.md` §`release_apply`). The planner builds the list; the recovery
actor never reorders it.

- **A host target** on an owned host is `[recovery-actor, node-agent]` when the host's actor is not on
  the release, `[node-agent]` when it is, and `[recovery-actor]` when only the actor is behind. A
  revert is `[node-agent, recovery-actor]` — the agent first, put back by the newer actor, then the
  actor handing itself back — built from the `previous_digests` of the host's last succeeded
  attempt, as every revert is. A `registry` host is `[node-agent]`, unchanged.
- **The control-plane target** on an owned machine is `[recovery-actor, control-plane]` when that
  machine's actor is not on the release, else `[control-plane]`. It is carried out by the recovery
  actor on the control plane's own machine over that machine's **control socket**, not over any
  agent connection; the socket is not frozen (`schema.md`). On a combined host the actor therefore
  moves in the control-plane step, and that host's own host step names only `node-agent`.
- **The one place an actor may lead the control plane (ADR 0008, decision A1).** On the control
  plane's own machine the recovery actor may be one release ahead of the control plane while a
  control-plane replacement is in flight, or after one failed and was restored. Nowhere else:
  eligibility and revert targets still never put an agent or an actor above the control plane
  (ADR 0002).
- **Success evidence** is unchanged in kind: a host attempt succeeds on the new agent's `register`
  reporting the release's commit — and, when the request named `recovery-actor`, the same commit as
  `recovery_actor_source_commit` — or, for a `[recovery-actor]` request, on the relayed terminal
  `release_state`. A control-plane attempt succeeds when the booted binary reports the release, as
  today.
- **Drain and cordon rules are unchanged.** A migrating control-plane step still drains the
  instance; a host step still drains its host, because replacing the agent ends its sessions. A
  `[recovery-actor]` host step ends no session, but it still runs inside the ordinary host step and
  its drain: this amendment does not add a session-preserving path.
- **Unattended apply is unchanged**: it never applies a migrating release, and it covers agent,
  recovery-actor and non-migrating control-plane steps alike, because all three are ordinary steps
  of the same run.

### `below_floor`

**`EligibilityReason` appends `below_floor`**, after `run_active`. It means: **the host's agent or
recovery actor would be, or already is, older than the floor the installed control plane
declares** — the oldest node-agent and recovery-actor release it still manages (#352 decision 13,
ADR 0002 unchanged). A host below the floor is not failed: it is offered **only an update**.

- **Comparison.** SemVer precedence of the host's reported `agent_version` and
  `recovery_actor_version` against the floor's `version` for that component. A version that is
  absent or is not `MAJOR.MINOR.PATCH[-prerelease]` (an unstamped developer build) is **never**
  below the floor — the floor judges only what it can order, the posture `agent_ahead_of_control_plane`
  takes for an unrecognised commit.
- **Where it is produced.** `POST /v1/admin/platform/hosts/{id}/revert` answers **`409
  host_not_eligible` with `reason: "below_floor"`** when the host's own agent or recovery actor is
  already below the floor, or when the digest set the revert would restore belongs to a release
  this instance knows whose version is below the floor. The same refusal applies to a revert that
  would put the recovery actor above the control plane, which reads
  `release_above_control_plane` exactly as for the agent.
- **Where it is not.** A `targets` entry is eligibility for an **update to `available[0]`**, which
  is never older than the installed control plane and so never below its floor. An update is
  precisely what a below-floor host is offered, so the target entry for such a host is evaluated by
  the existing precedence, unchanged, and `below_floor` takes no position in it.
- A client meeting `below_floor` renders it; one that predates it renders the identifier verbatim.

#### The read signal *(owner addition, #353, 2026-09-25)*

**`PlatformHostIdentity` gains `below_floor`** *(boolean, server-derived)* on the release view's
`installed.hosts[]`: **true** when the host's reported `agent_version` **or** `recovery_actor_version`
orders below the installed control plane's floor, by the comparison above (SemVer precedence; an
absent or unparseable version is never below). It is **derived and served rather than left to a
client**, in the same posture as `identity_known` and `migrates`: a client reads it and never
re-derives it, so "below the floor" cannot mean two things. It is what lets the console say
"must update before it can be managed" and offer that host only an update.

- It **changes no eligibility**: the host's `targets` entry is evaluated exactly as before, and
  "`eligible: true` always carries `reason: null`" is untouched. The revert refusal's `below_floor`
  reason is unchanged.
- A server implementing this amendment **always serializes** it; it is optional in `openapi.yaml`,
  and a client reads an absent field as `false`. An older control plane does not send it and an
  older web client ignores it, so neither is affected.

### Failure reasons

**`ApplyFailureReason` appends five identifiers**, after `signature_invalid`, so no existing value
moves. Full meanings are `agent-api.md` §`release_state`; in one line each:

| reason | target | meaning |
|---|---|---|
| `recipe_unsupported` | both | the recovery actor does not carry the recipe revision a requested image declares (ADR 0008); found after the pull, before anything stopped — nothing changed |
| `owner_conflict` | both | a Quasar-looking container on the machine lacks this installation's labels; the actor refuses to act — nothing changed |
| `backup_failed` | control plane | a migrating release on a Quasar-owned database, and the pre-update dump could not be taken; refused before the old control plane stopped — nothing changed |
| `backup_unconfirmed` | control plane | a migrating release on an operator-supplied database, applied without `external_backup_confirmed: true`; refused at admission — nothing changed |
| `interrupted` | both | the actor, the engine or the machine restarted before the old container was taken out of service; settled as nothing changed, never retried on its own |

Only an owned machine produces them. `interrupted` is a `failed` attempt with this reason; the
state vocabulary is unchanged. *(Clarification, #362.)* In a request naming several components, `interrupted` describes the component being replaced when the restart came: that component was not changed and later ones were never touched, while components earlier in the list that were already replaced and verified stay on their new digests (ADR 0004 amendment, "one service per failure"), and `output` names them. For the recovery actor's own component, its old container counts as taken out of service once the running actor has released the machine's lease to its successor. **`signature_missing` and `signature_invalid`** are confirmed as
members — already in the enum since amendment 5 (#120); on an owned machine the recovery actor
performs ADR 0003's check, unchanged. A client meeting any unrecognised identifier renders it
verbatim, as the vocabulary has always required.

### Preflight

**`PreflightCheckId` appends two ids**, and two ids are marked for retirement:

| id | target | passes when | a `fail` detail names |
|---|---|---|---|
| `owner_conflict` | both, **owned only** | the machine's recovery actor reports no container that looks like a Quasar platform service without this installation's labels | each conflicting container and the fix (remove it, or remove the manager definition that recreates it). For a host this is also the agent's readiness check id `owner_conflict`, which **never carries `blocks`**: a conflict stops a replacement, not a launch |
| `backup_space` | control plane, **owned with a Quasar-owned database only** | `available[0]` does not migrate, or the machine has enough free space for the pre-update dump | the space the dump needs and the space free. `unknown` when the recovery actor did not answer |

- A failing `owner_conflict` or `backup_space` makes the target `blocked`, so it produces the
  existing **`preflight_blocked`** eligibility reason, and everything downstream follows the
  amendment-9 rules unchanged (the fleet run skips a blocked host; a blocked control plane refuses
  `409 preflight_blocked`). No new refusal code.
- **`updater_stack_dir` and `updater_overlays` retired with RH06-15 (#367)** (the contract step):
  they described a Compose stack, and no target carries them. `updater_socket` keeps its id; on an owned target it checks the
  recovery actor's socket (the control socket for the control plane, the agent socket for a host),
  and its `detail` names no Compose command.
- The facts come from the recovery actor's status on the target's machine, read the way amendment 9
  reads the updater's; nothing about freshness or caching changes.

### Migrating updates: the pre-update dump and the external-backup confirmation

A release **migrates** when its `schema_version` exceeds the installed control plane's (`migrates`,
amendment 6). On an owned control-plane machine, a migrating control-plane step additionally
requires a way back:

- **A Quasar-owned database** — the recovery actor takes a **pre-update dump** of the database into
  its machine-state volume before it stops the old control plane, and refuses the step
  `backup_failed` if it cannot. It keeps the last three pre-update dumps, each with its schema
  version.
- **An operator-supplied (external) database** — Quasar never dumps, restores or resets it. The step
  requires the operator's confirmation that a current backup exists, and is refused
  `backup_unconfirmed` without it.

**`PlatformApplyRequest` gains `external_backup_confirmed`** *(boolean, optional, default `false`)* —
"I have a current backup of my own database". It is read **only** when the release migrates and the
control plane's database is external; everywhere else it is ignored (a Quasar-owned database gets
the dump, a non-migrating release needs nothing). The control plane hands it to its recovery actor
with the control-plane step. It is recorded in the `platform.apply.run` audit event beside `force`.
It is **not** stored on the run: a run whose control-plane step is started by a control plane that
did not receive it (one restarted between accepting the run and starting its first step) fails that
step `backup_unconfirmed`, before anything is stopped, and the operator applies again. An unattended
run never migrates and never carries it; the per-host apply has no such field, because a host
carries no schema.

**`PlatformApplyAttempt` gains `pre_update_dump`** *(string or null)* — the name of the pre-update
dump the recovery actor took for this control-plane attempt, exactly as the operator passes it to the
recovery actor's `restore` command. **Null** on every host attempt, on a non-migrating control-plane
attempt, on an external database and on a `registry` control plane. Opaque: a client displays it and
never parses it. A server implementing this amendment always serializes it; it is optional in
`openapi.yaml` for the same reason as the host fields.

**A migrating control-plane step that fails is never restored automatically.** The attempt ends
`failed`, `pre_update_dump` names the dump, and `output` ends with the **one-line `restore` command**
the operator runs on that machine: it loads the dump into a stopped database and starts the matching
control plane — the version the dump was taken from. Quasar never runs an older control plane against
a newer schema (ADR 0002). The command's syntax belongs to the recovery actor and is not frozen here;
a client shows `output` as it arrives.

### Automatic restore on an owned machine

The ADR 0004 amendment, as it reaches this surface:

- **Node agent and recovery actor** — restored automatically by the recovery actor when the new
  container fails verification. The host attempt is recorded `failed` with the actor's reason, and
  the `kind: auto_revert` row is inserted beside it exactly as amendment 9 describes, naming **only
  the restored component** (in a multi-component request, earlier verified components stay on their
  new digests).
- **Control plane** — restored automatically only when the new control plane **never passed a health
  check** (its container's own healthcheck never reported healthy) **and** the release does not
  migrate. It is recorded as today's never-started restore is: the attempt ends `failed` and `output`
  says the previous control plane came back. A migrating step is never restored automatically
  (above).
- **A `registry` machine is unchanged**: the updater's rules of amendments 2 and 9 still apply there.

### Enrollment

- **The static `ENROLLMENT_TOKEN` is retired** by the contract step (in force since RH06-15,
  #367): it is not read, and redemption matches minted tokens and a machine's single-use local
  token only (§Host enrollment tokens).
- An owned machine never used it. A GPU host enrolls with an admin-minted token, as today; the
  recovery actor passes the enrollment string to the agent it creates. A combined or control-only
  machine's own agent enrolls with a **single-use local enrollment token** the recovery actor
  generates at install and mounts into both containers; the control plane redeems it through the
  same hashed, single-use `host_enrollments` path as a minted token. No route or wire shape changes.
- **Security note: the local enrollment token never expires** (`expires_at` NULL, `schema.md`
  `host_enrollments`). That is acceptable because it is single-use, bound to one node name, only
  ever present on its own machine, and — like every enrollment — refused against a node name whose
  agent is live, so it cannot be used to take over a running host.

### Removing an owned GPU host

An owned GPU host's platform services are removed by `agent-api.md` **`host_remove`**, relayed to its
recovery actor, which removes the node agent and then itself. This amendment adds **one** admin
route that sends it. A removal is not a platform-release attempt and writes no
`platform_apply_attempts` row.

#### `POST /v1/admin/platform/hosts/{id}/remove` — remove an owned GPU host's platform services (admin)

`RequireAuth → RequireAdmin`, server-enforced, listed in §Authorization. The console's "remove host"
(#352 decision 18). It stops and removes the host's node agent and recovery actor; it does **not**
forget the host — once the host is offline, the existing `DELETE /v1/hosts/{id}` does that,
unchanged (it still refuses an online host).

```json
// request — the body is optional; force defaults to false
{ "force": false }
// 202 Accepted — the recovery actor accepted the removal; the host as it stands (cordoned)
{ "host": { "id": "<uuid>", "node_name": "gpu-host-01", "status": "draining", "...": "..." } }
```

- **`force`** *(boolean, optional, default `false`)* — the same meaning as on the per-host apply:
  the operator agreeing to end the host's live sessions. With `force: false` a host that holds any
  non-terminal session is refused `409 conflict` — drain it first (`POST /v1/hosts/{id}/drain`) and
  ask again once it is empty. With `force: true` the control plane sends `session_stop`
  (`reason: "host_draining"`) to each of them and then proceeds without waiting: removing the agent
  ends them regardless, and the stops give them a clean terminal state. A client MUST name the
  number of sessions in its confirmation, as for apply.
- **What it does, in order.**
  1. **Validate**, changing nothing: the pre-send checks below, in their order.
  2. **Cordon** the host exactly as a per-host apply does.
  3. **Check sessions** — only now, so no session can be placed between the check and the cordon.
     With `force: false` and any non-terminal session on the host, restore the cordon and refuse
     `409 conflict`. With `force: true`, stop them.
  4. **Send** `host_remove` with a freshly minted `request_id` and wait for the ack (the 10 s ack
     timeout). `ack{ok:true}` answers `202`. The host's connection then closes when its agent is
     removed and the host reads `offline`; nothing further is reported (`agent-api.md`
     §`host_remove`).
- **A refusal from step 3 on** puts the host's cordon state back as it was found, as a failed apply
  does. Sessions a `force` request already stopped are not brought back. So a forced request that is
  then refused at the ack — `busy`, `updater_unreachable`, or no ack at all — has ended the host's
  sessions and removed nothing. That is inherent rather than a gap: the sessions must be stopped
  before the command is sent, and the ack is the first point at which the recovery actor answers
  for itself; every check the control plane can make from what it already knows runs in step 1.
- **The control plane's own machine is never removable here.** An agent that shares the control
  plane's machine (a combined host) is taken apart with the recovery actor's operator `uninstall`
  command on that machine, never by this route (#352 decision 18: remove host is for GPU hosts).
  The control plane knows which registered host that is from its own machine's recovery actor,
  which reports its machine's agent over the local control socket (not frozen, `schema.md`), and it
  refuses such a host during validation — before any cordon or session stop. The agent's own
  `invalid` for a combined host (`agent-api.md` §`host_remove`) is only a backstop.
- **Errors.** Pre-send, checked in this order, each changing nothing:
  - `404 not_found` — no such host.
  - `409 run_active` — a fleet run is active; `409 attempt_in_flight` — this host has an open
    platform-apply attempt. Both exactly as for the per-host apply.
  - `409 host_not_eligible` with `reason: "host_offline"` (the host's agent is not connected; there
    is nobody to tell) or `reason: "updater_absent"` (`updater_present` is false: no recovery actor
    answered) — amendment 1's `EligibilityReason` values, reused.
  - **`409 host_not_removable`** — the host's `install_mode` is not `owned`, or its agent is the one
    on the control plane's own machine, or *(amendment 89)* the control plane cannot tell which
    host is its own (above).
  - `409 conflict` — non-terminal sessions remain and `force` is false (step 3; the cordon taken in
    step 2 is restored).

  Ack outcomes, after the command was sent (the cordon is restored on each):
  - **`409 host_not_removable`** — the ack carried a rejection (`invalid`, `busy`, `updater_absent`,
    `updater_unreachable`); the error message names the ack's identifier.
  - `501 apply_unsupported` — no ack within the ack timeout: the agent predates amendment 14 and
    nothing was removed. Reused from the per-host apply.
- **Audited** as **`platform.remove.host`**, target type `host`, with the host id, its `node_name`
  and `force`.
- **Authored ahead of the server**: the operation carries `x-unimplemented: true` in `openapi.yaml`
  until the RH06 slice that implements it registers the route and removes the marker.

### Developer apply *(owner addition, #353, 2026-09-25)*

> Added by owner decision on #353, beyond #352 Implementation Decision 24. It implements #352
> decisions 15 and 22: the **product lane**, in which a contributor's branch build reaches an owned
> install by digest without being published as a release, using ADR 0001's digest and namespace
> trust unchanged.

#### `POST /v1/admin/platform/developer-apply` — apply an arbitrary digest set to one owned target (admin)

`RequireAuth → RequireAdmin`, server-enforced, listed in §Authorization. A **standalone attempt**
on one target, exactly like a per-host apply, except that the digests come from the request rather
than from a release row.

```json
// request
{ "target": "host", "host_id": "<uuid>",
  "components": [
    { "name": "recovery-actor", "image": "ghcr.io/accreleus/quasar/quasar-recovery-actor", "digest": "sha256:<64 hex>" },
    { "name": "node-agent",     "image": "ghcr.io/accreleus/quasar/quasar-node-agent",     "digest": "sha256:<64 hex>" }
  ],
  "force": false, "external_backup_confirmed": false }
// 202 Accepted
{ "attempt": { "id": "<uuid>", "run_id": null, "kind": "developer_apply", "target": "host",
               "host_id": "<uuid>", "release_id": null, "requested_digests": [ "..." ],
               "state": "waiting_sessions", "...": "..." } }
```

- **`target`** *(required)* — `control_plane` or `host`; **`host_id`** *(uuid)* — required when
  `target` is `host`, absent otherwise. One target per request: a developer apply across a fleet is
  the control-plane request first, then each host's (ADR 0002).
- **`components`** *(required, non-empty)* — `{name, image, digest}` exactly as `ApplyComponentDigest`:
  `image` a repository reference with **no tag and no digest**, `digest` `sha256:` + 64 lowercase hex
  (ADR 0001). Each name at most once. A `control_plane` target may name `control-plane` and
  `recovery-actor`, but **names `recovery-actor` only together with `control-plane`** — an actor-only
  request against the control plane's machine would leave that actor ahead of the control plane with
  no control-plane replacement in flight, which A1 does not allow — otherwise `400
  validation_failed`. A `host` target may name `node-agent` and `recovery-actor`, except that a
  request for the agent on the control plane's own machine (a combined host, known as for the
  remove route) names **only `node-agent`**, because that machine's actor moves in the
  control-plane step; otherwise `400 validation_failed`. `control-plane` is never sent to a host.
  **The order in the request is not significant**: the control plane orders the list with the rule
  it uses for every apply — `recovery-actor` first (ADR 0008).
- **`force`**, **`external_backup_confirmed`** *(optional, default `false`)* — the same meanings as on
  the per-host apply and the fleet apply.
- **Owned targets only.** It is the product lane (#352 decision 15): a `source` or Compose (`registry`)
  target is never given a developer apply, and neither is a host whose install mode is unknown. For
  the control-plane target the control plane's own `install_mode` (§"The control plane's own
  machine") must be `owned`.
- **Trust is ADR 0001's, unchanged.** Every image must be under the registry namespace allowlist.
  The control plane checks this **up front** against the allowlist it is configured with, with the
  same rules the recovery actor applies; the **recovery actor's own allowlist remains the
  enforcement**, and a digest it refuses fails the attempt `namespace_rejected` as for any apply.
- **ADR 0002 still holds.** The control plane reads each requested image's build identity from the
  registry — `org.quasar.source.commit` on every image and `org.quasar.schema.version` on the
  control-plane image, the labels the edge channel already reads — and every requested image must
  carry the same commit.
  - A **control-plane** digest whose schema version is **below** the installed control plane's is
    refused `422 release_below_schema_version`; one **above** it **migrates**.
  - **Any request that does not name `control-plane`**, whatever its target, is allowed only when its commit is the installed control plane's own, or the commit of a release
    this instance knows that orders at or below it; any other commit cannot be shown not to be ahead
    of the control plane and is refused `409 host_not_eligible` with
    `reason: "release_above_control_plane"` (fail closed). It is refused `reason: "below_floor"`
    when that known release is below the floor.
  - **A1 with a branch build.** When a control-plane request names both components, the machine's
    actor moves first and may lead the control plane by a **branch commit** rather than by one
    release, while that replacement is in flight or after it failed and was restored — the same
    situation A1 allows, and within its intent (ADR 0008).
- **A migrating control-plane digest follows #352 decision 14 exactly as a migrating release
  does**: the instance is drained first (with `force`, its sessions stopped), and then either the
  Quasar-owned database's pre-update dump is taken (`backup_failed` if it cannot be) or, on an
  external database, `external_backup_confirmed: true` is required (`backup_unconfirmed`
  otherwise). A non-migrating one lets live sessions ride through, as a non-migrating release does.
  The control-plane target otherwise behaves as a fleet run's control-plane step: it cordons every
  host for its duration and restores those cordons when it ends; success is the booted binary
  reporting the requested commit.
- **Signatures (ADR 0003).** A developer apply names no release, so its `release_apply` carries
  `release.id` `""`, `release.version` `null` and, as `release.source_commit`, the commit the images
  carry — the value the success rule matches. With verification set to **`require`** the recovery
  actor therefore refuses it **`signature_missing`**; under **`verify`** it applies unsigned and
  logs the WARN that ADR 0003 requires for every unverified apply. Off, nothing changes.
- **Never offered, never unattended.** A developer apply writes no `platform_releases` row, never
  appears in `available`, raises no release notification and is never started by the unattended
  pass.
- **History.** It creates an ordinary `platform_apply_attempts` row with **`kind:
  "developer_apply"`** (appended after `auto_revert`) and `release_id` null, with the same states,
  reasons, drain, single-flight and success rules as a per-host apply. A succeeded developer apply
  is an ordinary revert source: the per-host revert puts the host back on the digests it had before.
- **Errors**, reusing the apply routes' codes: `400 validation_failed` (a malformed body: an unknown
  or repeated component, a component the target may not take, an `image` carrying a tag or digest, a
  malformed `digest`, `host_id` missing or present against the `target`); `404 not_found` (no such
  host); `409 run_active`; `409 attempt_in_flight`; `409 host_not_eligible` with the host's
  `EligibilityReason` (`identity_unknown`, `install_mode_source`, `updater_absent`, `host_offline`,
  `release_above_control_plane`, `below_floor`, `preflight_blocked`); `409 preflight_blocked` (the
  control-plane target is blocked); `422 release_below_schema_version`; `501 apply_unsupported`. Two
  are new to this route: **`409 target_not_owned`** — the target is not an owned install (a
  registry or source host, or a control plane whose own `install_mode` is not `owned`); **`409
  image_unresolvable`** — a requested digest does not resolve at the registry as seen from the
  control plane, or carries no readable build identity, or the images disagree on their commit.
  An image outside the allowlist is **`409 namespace_rejected`**, the failure identifier reused as
  the refusal.
- **Audited** as **`platform.apply.developer`**, target type `platform` or `host`, with the target,
  every component's `name` and `digest`, `force` and `external_backup_confirmed`.
- **Authored ahead of the server**: the operation carries `x-unimplemented: true` in `openapi.yaml`
  until the RH06 slice that implements it registers the route and removes the marker.

### The control plane's own machine *(owner addition, #353, 2026-09-25)*

> Added by owner decision on #353, beyond #352 Implementation Decision 24.

**`PlatformIdentity`** — the body of `GET /v1/admin/platform/identity`, and therefore also the
release view's `installed.control_plane` — gains seven **optional** fields describing the machine
the control plane runs on. No route is added. Both routes are admin-only.

```json
{ "identity": {
    "version": "0.4.0", "source_commit": "<40 hex>", "built_at": "...", "schema_version": 96,
    "install_mode": "owned",
    "recovery_actor_version": "0.4.0",
    "recovery_actor_source_commit": "<40 hex>",
    "seed_version": "0.4.0",
    "database_mode": "owned",
    "machine_role": "combined",
    "machine_node_name": "living-room-pc"
} }
```

- **Source.** They come from the control plane's **own machine's recovery actor**, read over its
  local control socket (not frozen, `schema.md`) on the same cadence as the control plane's
  preflight facts. The four existing fields are unchanged and still come from the running binary;
  these five are the one part of the identity read that consults something other than the binary.
  *(#361:)* `machine_role` and `machine_node_name` are the exception: the recovery actor sets them
  in the control plane's own configuration when it creates the control plane, and the control plane
  serves them from there, so they are known whether or not the actor is answering.
- **`install_mode`** — `owned` when the machine's recovery actor answered; otherwise **null**. The
  enum is the host's (`registry`, `source`, `owned`) so the two read alike, but this amendment defines
  only when the control plane reports `owned`. A **transient** failure to reach the machine's recovery
  actor therefore also reads null, and a developer apply to the control-plane target is then refused
  `409 target_not_owned` — the safe answer — until the actor answers again. The control-plane
  target's `updater_socket` preflight check is what surfaces that condition to the operator.
- **`recovery_actor_version`**, **`recovery_actor_source_commit`**, **`seed_version`** — exactly the
  host fields of the same names (§"Owned hosts on the host body and the release view"), for the
  control plane's machine, including the rule that an unparseable version is null.
- **`database_mode`** — **`owned`** (Quasar created the database and takes its pre-update dump) or
  **`external`** (the operator's own database: Quasar only uses it, and a migrating update needs
  `external_backup_confirmed`). There is no third value: an owned control-plane machine always has a
  database. It is what lets a client show the external-backup confirmation, and `backup_space`, only
  where they apply.
- **`machine_role`** *(#361)* — `combined` (this machine also runs a node agent) or `control_only`
  (it runs none). **Non-null exactly when a recovery actor created this control plane**, whether or
  not the actor is answering (`install_mode` alone reads null then). Null on a Compose or source
  control plane, and from an older server. A client meeting an unknown value shows the shape as
  unknown and treats no host as this machine's.
- **`machine_node_name`** *(#361)* — non-null exactly when `machine_role` is. On `combined`, the node
  name the machine's own agent registers under. A client identifies the control plane's own host
  **only** when `machine_role` is `combined` and the host's `node_name` equals it; it never matches on
  `control_only`, where a GPU host could share the name.
- **Absent or null means unknown** — a control plane that predates this amendment, a machine that is
  not owned, or a recovery actor that did not answer (the last never for the two #361 fields). An older consumer ignores the new fields and is
  unaffected; a client meeting an unrecognised `install_mode` or `database_mode` shows it as unknown.

### Unknown identifiers, restated for every appended vocabulary

- **`EligibilityReason`** (`below_floor`), **`ApplyFailureReason`** (the five above) and
  **`PreflightCheckId`** (`owner_conflict`, `backup_space`) — a client meeting a value it does not
  know renders it **verbatim** and never drops the row, the attempt or the check.
- **`install_mode`** (`owned`) — an older control plane stores an unrecognised mode as absent, so the
  host is identity-unknown there; an older client shows an unrecognised mode as unknown.
- **`PlatformApplyAttempt.kind`** (`developer_apply`, owner addition) — a client meeting a kind it
  does not know renders it verbatim, as it does for `auto_revert`.
- **`database_mode`** (`owned`, `external`, owner addition) — a client meeting a value it does not
  know shows it as unknown.
- **`machine_role`** (`combined`, `control_only`, #361) — a client meeting a value it does not know
  shows the machine's shape as unknown and treats no host as this machine's.
- **Component names** (`recovery-actor`) — an agent that does not know a name rejects the command
  `invalid`, so it is never half-applied; a client lists a component name it does not know verbatim.
- **`format_version`** — a consumer that meets one it does not know, under either asset name, treats
  the manifest as invalid and does not list the release.

### RH06 contract step — in force (RH06-15, #367)

> Written beside the expand step so the whole change was reviewed and signed once (#352, owner
> decision 1). **In force** since the change that retired the Go updater (RH06-15, #367), which
> made these edits in the same change as the code.

1. **`updater_stack_dir` and `updater_overlays` retire.** No target evaluates or emits them. They are
   removed from `PreflightCheckId` in `openapi.yaml` and from the amendment-9 table, and stay
   **reserved**: neither id is ever reused.
2. **Compose wording retires** from §"Self-update hardening" and §"Platform-release apply": the
   `updater_socket` fail details that name `docker compose` commands, "the updater sitting beside it
   on its own host" for the control-plane target (it reads "the recovery actor"), and the Compose
   descriptions of `recreating` and `recreate_failed` (`agent-api.md` contract step). The identifiers
   `updater_absent`, `updater_unreachable` and the field `updater_present` keep their names, and mean
   the recovery actor.
3. **The static enrollment token retires.** `ENROLLMENT_TOKEN` is no longer read; §Host enrollment
   tokens loses its static-token paragraphs, and redemption matches minted tokens and a machine's
   single-use local token only.
4. **Format-1 publication stops.** From the first release that ships without the Go updater, releases
   publish `platform-release-manifest.v2.json` (and, when signed, its `.sig`) and **no**
   `platform-release-manifest.json`, so a control plane that predates this amendment is never offered
   an in-place update onto an owned install: it finds no asset it can read and lists no such
   release. It raises no fault either — no shipped control plane ever emitted `manifest_invalid`,
   and amendment 26 removed the kind (§"Platform releases") — so it shows nothing, as #352
   decision 19 intends. A control plane implementing this amendment stops falling back to
   format 1. The `ReleaseManifest` (format 1) shape stays documented, because releases already
   published carry it.
   **Ordering constraint.** The generator change that stops emitting the format-1 asset is RH06-13
   (#365), but no release may be published without the format-1 pair until the Go updater has
   retired (RH06-15, #367): until then a `registry` host's updater still verifies signatures against
   `platform-release-manifest.json.sig` (Signature bullet above). Releases are cut from this work
   only after the initiative merges, which is after both.
5. Nothing else is removed: no route, no field, no enum value other than the two preflight ids.
   `POST /v1/admin/platform/hosts/{id}/remove` and `POST /v1/admin/platform/developer-apply` are
   part of the expand step and stay.
