# P1-C — Postgres schema (FROZEN)

> **Amendment — P2-01 (resource-governance + admission-control), additive, requires sign-off.**
> Adds one column, `users.max_concurrent_sessions` (`INT NOT NULL DEFAULT 3 CHECK (>= 0)`),
> via migration `0002_user_session_quota`. This is the per-user concurrent-session quota the
> Phase-2 launch path enforces (`control-api.md` `session_quota_exceeded`). It is **purely
> additive** — a new defaulted column, no change to any existing column, type, constraint, or
> to the frozen `0001` migration — so it falls under the documented `control-api.md
> §Authorization` additive-extension exception. No other table changes. The schema's resource
> model (`gpus` derived availability, `sessions` reservation columns) is **unchanged**: P2-01
> defines the *enforcement semantics* over the existing columns, it does not add reservation
> storage. See `docs/phase2/P2-01-contract-resource-governance.md`.

> **Amendment — P2-02 (launcher↔game swap), no DDL change.** The app-swap operation
> (`control-api.md` `POST /v1/sessions/{id}/swap`) introduces **no new column and no new session
> state**. A swap rides **within** the `running` state as `state_detail = 'swapping'` (a
> convention over the existing free-text `sessions.state_detail` column — the `state` CHECK set is
> untouched), because a swap does not change the session's scheduled/reserved status, so no reader
> should have to handle a new top-level state. On a successful swap the control plane updates the
> existing `sessions.app_id` column to the new app (a row write, not a schema change); a failed
> swap that rolled back leaves `app_id` unchanged. The swap must fit within the existing
> `reserved_vram_mb` / `reserved_encode_slots` (no reservation resize in Phase 2). See
> `docs/phase2/P2-02-contract-app-swap.md`.

> **Amendment — P3-01 (host-lifecycle + multi-host scheduling), additive, requires sign-off.**
> **No DDL.** Defines the **host status state machine** (the transitions over the existing
> `hosts.status` `{online,offline,draining}` column — the value `draining` was provisioned in `0001`
> for exactly this), and a new `sessions.state_detail` convention **`host_lost`** the offline reaper
> stamps when a host disconnect fails its sessions (a free-text value over the existing column,
> exactly like P2-02's `swapping` — the `state` CHECK set is untouched). No new column, type,
> constraint, or migration. See `docs/completed/phase3/P3-01-contract-host-lifecycle.md`.

> **Amendment — P9-01 (native-client prelude), additive, requires sign-off.** Widens the
> `session_metrics.source` `CHECK` to `('agent','browser','native')` so the first-party
> native client's per-session telemetry (`control-api.md` `POST /v1/sessions/{id}/stats`
> with `client: "native"`) persists as a distinct reporter — via **migration 0014**, a plain
> `CHECK` swap (the enum convention below; the prior values are unchanged). This is the
> **only** schema change for Phase 9's contract prelude: the version-handshake fields are
> login req/resp only (no storage), and the native capability report rides the existing
> `user_devices.capabilities` JSONB (no DDL). No new table, column, or type; no other
> constraint changes. The migration itself **lands in P9-07** (the native producer), not the
> contract ticket. See `docs/phase9/P9-01-contract-prelude.md`.

> **Amendment — ST-01 (Observability v2 — session trace), additive, requires sign-off.** Adds two
> new append/one-row-per-session tables via **migration 0016**: `session_trace_events` (discrete
> per-session markers — ABR retarget, source swap, encoder drop, webrtc state, playout change,
> freeze, visibility — `source ∈ {agent, browser}`) and `session_trace_clock` (one optional row per
> session carrying `client_offset_ms` + `uncertainty_ms`; **absence of the row means unmeasured,
> never offset 0**). It complements the periodic `session_metrics` samples (migration 0003): the
> diagnostic bundle reads `session_metrics` JSONB **joined with** these events — **no new samples
> table, no second sample write path**. Plain Postgres only (no `CREATE EXTENSION`, no
> `create_hypertable`); bounded by the same retention model as `session_metrics` (rolling per-session
> window + terminal prune; FK `ON DELETE CASCADE` reaps on session delete). **Purely additive** — no
> existing table, column, type, constraint, or the session state machine changes. Telemetry is
> observability, never access control and never a session-state authority. See
> `docs/session-trace/contract-amendment.md` §A and `docs/session-trace/trace-format.md`.

> **Amendment — SPT-05 (Stream Perf Tuning Phase C — encoder certification), additive, requires
> sign-off.** Adds one new table via **migration 0018**: `host_encoder_certification` — the measured
> sustainable encode envelope per `(host, GPU, encoder, profile, bench-bitrate)` (`encode_ms`
> percentiles, `output_fps`, `drop_rate`, `live_write_stable`, and a `verdict ∈ {ok, capped, unsafe}`)
> so the scheduler can avoid default-starting a profile a host cannot hold in real time (e.g. Renoir
> `1080p60` → `unsafe`). It is **scheduling input, not telemetry**: **upsert-latest** (one current
> verdict per configuration, `UNIQUE (host_id, gpu_index, encoder, profile_id, bitrate_kbps)`), **not**
> append-only, and **not** on the `session_metrics` retention prune — a durable capability fact that
> survives across sessions. **Purely additive** — no existing table, column, type, constraint, or the
> session state machine changes; never access control, never a session-state authority. Two related
> pieces need **no schema change**: SPT-07 consumes the existing `user_devices.capabilities` JSONB as a
> session envelope, and `abr_mode` (`QUASAR_ABR_MODE`) is node-agent config, not a schema column. Also
> records the pre-existing **migration 0017** (`stream_profile_policy.updated_by → ON DELETE SET NULL`,
> the #154 admin-delete follow-up). See `docs/stream-perf/contract-amendment.md` §A.

> **Amendment — LP-SEC-01 (W1 security wave — invites + device binding), additive, requires
> sign-off.** Adds, via **migration 0020**: (0) one new **singleton** table `instance_settings`
> holding the global `registration_mode` (`closed` **default** | `invite_only` | `open`) — the
> invitation system is **off by default** and is turned on by an admin at runtime (persisted,
> UI-settable via `control-api.md` `PATCH /v1/admin/settings`; the `REGISTRATION_MODE` env only
> **seeds** the row on first boot, thereafter the persisted value is authoritative); (1) one new
> table `invites` — admin-minted, single-or-multi-use redemption codes stored **hashed**
> (SHA-256 hex, like `auth_tokens`), never plaintext-at-rest, delivered as **magic one-time
> links**; (2) two additive columns on `user_devices` — `name TEXT NULL` (user-set display
> label) and `trusted BOOLEAN NOT NULL DEFAULT false` (advisory trust posture, **not** an
> authorization input in W1); (3) one additive column `auth_tokens.device_id UUID NULL →
> user_devices(id) ON DELETE SET NULL` — the **token↔device binding** that makes device
> revocation real (a token minted before the migration, or a login that declares no
> `device_key`, keeps `device_id = NULL`; backfill NULL, stamped at login going forward); (4)
> one optional additive column `sessions.device_id UUID NULL → user_devices(id) ON DELETE SET
> NULL` so a device's **live** session can be shown/ended (reuses P2 teardown, **no agent-wire
> change**). **Purely additive** — no existing table, column, type, constraint, or the session
> state machine changes; the frozen `0001`–`0019` migrations are untouched. Invites are
> **account provisioning, never session authority**; device rows are **owner-scoped**, never an
> access-control flag (enforcement is the token binding + the server role gate + the persisted
> `registration_mode`, never a UI field). See `docs/w1-security/LP-SEC-01-contract.md`.

> **Amendment — multi-codec (HEVC/AV1), additive, requires sign-off (signed off 2026-07-25).** Adds
> a codec dimension to four places, all ship-dark (zero behaviour change until an admin flips a
> profile's codec status to launchable). Via **migration 0031** (`0031_multi_codec`): (1) one new
> column **`sessions.codec TEXT NOT NULL DEFAULT 'h264' CHECK (codec IN ('h264','h265','av1'))`** (the
> wire codec resolved server-side at launch and sent to the agent in `session_assign.stream.codec`,
> `agent-api.md`); (2) one new column **`stream_profiles.codecs JSONB NULL`** (a per-profile ordered
> codec-preference list `[{codec, status}]` in the **catalog** vocabulary `h264|hevc|av1`; NULL means
> the in-code default of h264-launchable, hevc/av1-future, so existing rows need no backfill; the
> admin `/v1/admin/stream-profiles` write path materialises it when an operator enables a codec); (3)
> one new column **`hosts.codecs JSONB NULL`** (the last-reported **wire** codec set the host's active
> encoder path can produce, from the `capacity` report; NULL means the control plane assumes
> `['h264']`, so old agents keep working). Via **migration 0032** (`0032_codec_scoped_history`): (4)
> one new column **`user_device_profile_history.codec TEXT NOT NULL DEFAULT '' CHECK (codec IN
> ('','h264','h265','av1'))`** with its uniqueness key widened from `(user_id, device_key, profile_id)`
> to `(user_id, device_key, profile_id, codec)`, making a decode-failure verdict codec-scoped (`''` =
> a profile-level verdict, the meaning of every pre-0032 row). Both migrations are **purely additive**
> (new defaulted columns, one widened unique key over a new column); no existing column, type,
> constraint, or the session state machine changes; the frozen `0001` migration is untouched.
> `stream_profiles` and `user_device_profile_history` have no dedicated prose section in this
> contract (the profile catalog is in-code and the history table is AS10-08 detail), so only their
> migration-ledger lines below carry the amendment; the `sessions` and `hosts` column rows are added
> to their tables. The `h264_profile` machinery is unchanged and applies to the `h264` codec only.
> §3.4 semantics of the codec-scoped history are documented at the migration-ledger line for 0032.
> See `docs/design/plans/2026-07-22-multi-codec-hevc-av1-spec.md` §3/§3.4.

> **Amendment — UI-P1 (app classification + per-user favourites), additive, signed off
> 2026-07-27.** Via **migration 0034** (`0034_app_kind_favourites`): (1) one new column
> **`apps.kind TEXT NOT NULL DEFAULT 'game' CHECK (kind IN ('game','desktop'))`**
> *(the `CHECK` was widened to add `'launcher'` by Steam library discovery Phase 3, migration 0044
> — see that amendment and the `apps.kind` row; this line records what 0034 shipped)* — a
> **presentation-only** library classification (`control-api.md` `AppListItem.kind`). Nothing in
> scheduling, admission, profile/codec resolution, or the agent wire reads it; the default makes
> every existing row valid with **no backfill**. (2) one new table **`user_app_favourites`** — a
> per-(user, app) join carrying no payload beyond `created_at`, whose composite primary key
> `(user_id, app_id)` is both the uniqueness constraint and the idempotency key for
> `PUT /v1/me/favourites/{app_id}`. **Purely additive** — a new defaulted column and a new table;
> no existing table, column, type, constraint, or the session state machine changes. A favourite
> is **presentation state, never access control and never a session authority**: it does not
> affect what a user may launch, and `control-api.md`'s server-side role/ownership gates are
> untouched. The breaking half of UI-P1 (`GET /v1/apps` becoming `RequireAuth`) is an API-surface
> change with **no schema component** — see `control-api.md`. `agent-api.md`, `signaling.md`,
> `input.md`, `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 1".

> **Amendment — UI-P3 (runtime presets), additive, signed off 2026-07-27.** Via **migration
> 0035** (`0035_runtime_presets`): (1) one new table **`runtime_presets`** — a reusable container
> configuration (image, launch arguments, environment, mounts, and the managed-home storage
> defaults) that many apps inherit instead of repeating; (2) one new nullable column
> **`apps.runtime_preset_id UUID NULL REFERENCES runtime_presets(id) ON DELETE RESTRICT`**.
> **`NULL` means the app carries everything itself, which is exactly the pre-UI-P3 behaviour**, so
> every existing row is unchanged and **no backfill** is needed. **Purely additive** — a new table
> and a new nullable column; no existing table, column, type, constraint, default, or the session
> state machine changes.
> **The name is deliberate and not interchangeable.** A *runtime preset* configures **what
> container runs**. UI-P4's *launch profiles* (an ordered chain of *stream profiles*) configure
> **how the stream is encoded**. Three distinct nouns; blurring them in a column name, an API
> field or UI copy is the specific mistake this naming exists to avoid.
> **The preset is merged into the app SERVER-SIDE AT LAUNCH, never flattened on save** — that is
> what makes editing a preset reach every app already using it. The merge rules (env: app wins on
> a conflicting key; mounts: appended, preset first, **no dedupe**; args: appended, preset first;
> image: app overrides, blank inherits; managed_home/home_container_path: preset default, app may
> override) live in `control-api.md` §Runtime presets and are implemented in the control plane's
> launch-time app resolution. **`agent-api.md` is unchanged**: the agent still receives one
> opaque, already-flattened `app` object, and an app with no preset dispatches a `runtime_spec`
> **byte-identical** to before. `signaling.md`, `input.md`, `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 3" and
> `docs/design/plans/2026-07-27-admin-mockup-implementation-notes.md` §12.

> **Amendment — UI-P4 (stream profiles + launch profiles). NOT purely additive. Requires Opus +
> explicit human sign-off.** Via **migration 0036** (`0036_launch_profiles`, the *expand* half of an
> expand/contract pair). The model splits one object into two: a **stream profile** is now one
> encode **rung** (one codec at one resolution, frame rate and bitrate), and a **launch profile** is
> an **ordered list of rungs**. A user picks a launch profile; the launch walks its rungs and takes
> the first the placed host can encode and the client can decode.
> **(1)** Two new tables, **`launch_profiles`** and **`launch_profile_rungs`** (ordered, see their
> sections below).
> **(2)** One new column **`stream_profiles.codec TEXT NULL CHECK (codec IN ('h264','hevc','av1'))`**
> — the catalog vocabulary, matching `stream_profiles.codecs`, not the wire `h265`. NULL on every
> pre-0036 row, non-NULL on every rung row created by the fan-out.
> **(3)** One new column **`sessions.stream_profile_id TEXT NULL REFERENCES stream_profiles(id)`** —
> the **rung** the launch resolved to. `sessions.profile_id` is unchanged and continues to hold the
> **user's pick**, which is now a launch profile id.
> **(4) Three foreign keys are repointed** from `stream_profiles(id)` to `launch_profiles(id)`:
> `stream_profile_policy.global_default_profile_id`, `apps.default_profile_id`, and
> **`user_profile_preferences.default_profile_id`**. The third is easy to miss and fails in the
> worst possible way: it has 0 rows, so the migration passes and the tests stay green, and then the
> first user preference set against a genuinely new launch profile is a 500 from an FK violation.
> All three are repointed together.
> **(5) `apps.profile_policy` loses the value `custom`**; the `CHECK` narrows to
> `('inherit','prefer','force')`. **The up migration first asserts that no app is using it and
> FAILS, naming the offending apps, if any is.** `custom` cannot be converted behaviour-neutrally: a
> `custom` app resolves no profile and lands on the legacy tier path, where its effective settings
> are `min(tier from the user's probe, the app defaults)` and *not* simply the app defaults, so no
> automatic conversion reproduces it. A refused deploy is the correct outcome; the operator converts
> those apps deliberately.
> **(6) Ids are preserved as LAUNCH PROFILE ids.** `1080p60` stays `1080p60` and becomes a launch
> profile; rungs get new ids `<launch-profile-id>-<codec>`. This keeps `sessions.profile_id` (676
> rows on the lab host), `user_device_profile_history.profile_id` (147) and
> `host_encoder_certification.profile_id` (3) — all **un-FK'd `TEXT`**, none of which would have
> failed loudly — pointing at an object that still exists and still means what it meant.
> **(7) `user_device_profile_history` is not migrated.** Its rows keep their launch-profile-shaped
> `profile_id`; a pre-0036 row with a non-empty `codec` bans every rung of that launch profile using
> that codec, which is exactly its old meaning. Rows written from UI-P4 onward key decode-side
> failures by **rung id**. No DDL change to that table.
> **What 0036 deliberately does NOT do**, because it is the *expand* half: it does **not** drop
> `stream_profiles.codecs`, does **not** delete the legacy `stream_profiles` rows, does **not** make
> `stream_profiles.codec` NOT NULL, and does **not** give
> `stream_profile_policy.global_default_profile_id` a value (it is NULL today, and setting it would
> change the effective resolution of every `inherit` app for every user in one invisible step). A
> separate **contract migration**, after a lab-host soak, does the first three. The split is what lets
> a bad *code* deploy on top of a good migration be recovered in one step, and what lets the
> migration rehearsal diff before and after **in one database**.
> **The down migration is a snapshot restore, not a computed collapse.** The fan-out is lossy in two
> directions (a single h264 rung cannot be distinguished from "`codecs` was NULL" versus "the
> default list was stored explicitly", and `future`/`unsupported` entries leave no trace in the
> rungs), so `up` first copies the affected tables into `_backup_0036_*` tables and `down` restores
> them verbatim. Two honesty clauses live in the migration header: **admin writes made after `up`
> are lost by `down`**, and **launch profiles created after `up` are dropped with a `NOTICE`**
> rather than lossily collapsed. Proof obligation: `pg_dump --data-only` of the affected tables
> before `up` and after `down` must be byte-identical, run against a **lab-host snapshot**, not an
> empty database. Behaviour neutrality is a **separate** test from that round trip.
> **`agent-api.md` is unchanged** — the agent receives a resolved `stream` block and a `codec` and
> has never known what a profile is. `signaling.md`, `input.md`, `native-client.md` are unchanged.
> See `docs/design/plans/2026-07-28-phase4-profile-restructure-respec.md` and `control-api.md`
> §Stream profiles and launch profiles.

> **Amendment — UI-P5 (per-app launchable launch profiles), additive, requires sign-off.** Via
> **migration 0037** (`0037_app_launch_profiles`): **one new join table `app_launch_profiles`**
> (`app_id`, `launch_profile_id`), which constrains **which launch profiles a user may pick** for
> an app. **No existing table, column, type, constraint, default, or the session state machine
> changes.** In particular it does **not** disturb UI-P4's expand/contract state:
> `stream_profiles.codecs` and the legacy (non-rung) `stream_profiles` rows stay exactly where
> migration 0036 left them, awaiting the separate contract migration.
> **A TABLE, NOT A COLUMN**, for the reason the whole schema prefers one: a `jsonb`/`text[]` column
> would carry no referential integrity, so an entry could name a launch profile that no longer
> exists and nothing would notice until a menu offered something that resolves to nothing.
> **Empty set = today's behaviour** (any launch profile the device is eligible for) — the state of
> every existing app, so no backfill and no behaviour change on upgrade. Non-empty **intersects**
> with eligibility; it can only narrow, never widen.
> **The app's default is implicitly always included and is NOT stored here.** It is
> `apps.default_profile_id` one table over, and a stored copy would need syncing on every default
> change.
> **Only meaningful for `profile_policy IN ('inherit','prefer')`.** `force` pins the app's profile
> outright, so no allow-list can apply. That is enforced in the **write path** (which refuses to
> store a list for a `force` app and clears any existing one), not by a `CHECK` — the rule spans two
> tables, the same reason the H.264 floor rule is a write-time rule.
> **Both foreign keys are `ON DELETE CASCADE`, and the launch-profile side is the one that had a
> real choice.** `RESTRICT` would have made retiring a launch profile harder the more carefully an
> operator had curated their apps; `DELETE /v1/admin/launch-profiles/{id}` already refuses (`409`)
> for the three references that would otherwise leave something pointing at nothing
> (`apps.default_profile_id`, the global default, a user preference), and an allow-list entry is not
> one of those. **The cost is stated rather than discovered:** a cascade that empties an app's list
> turns it back into "unrestricted", so a delete can *widen* a menu. That is bounded — the widened
> set is still only what the device is eligible for, which is the pre-UI-P5 behaviour, and this list
> is stream-quality curation and never an authorization boundary — and the affected apps are written
> into the admin activity log so it is recorded.
> **The enforcement is at launch, not in the UI.** `POST /v1/sessions` rejects a `profile_id`
> outside the list with `409 conflict` (`control-api.md` §Sessions); the filtered read
> `GET /v1/me/profiles?app_id=…` is a convenience. **`agent-api.md` is unchanged** — the agent
> receives one resolved `stream` block and has never known what a profile is. `signaling.md`,
> `input.md`, `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-27-ui-implementation-spec.md` §"Phase 5" and
> `docs/design/plans/2026-07-27-admin-mockup-implementation-notes.md` §3.

> **Amendment — Steam library discovery, Phase 1 (`apps` external ref), additive, requires
> sign-off.** Via **migration 0042** (`0042_app_external_ref`): **two new columns** —
> **`apps.external_source TEXT NOT NULL DEFAULT '' CHECK (external_source IN ('', 'steam'))`** and
> **`apps.external_id TEXT NOT NULL DEFAULT '' CHECK (external_id = '' OR external_id ~
> '^[1-9][0-9]{0,9}$')`** — plus the **partial index `apps_external_ref_idx ON apps
> (external_source, external_id) WHERE external_id <> ''`**. Together they say *"this app **is**
> provider X's title Y"*, today only `('steam', <appid>)`, surfaced as `control-api.md`
> `AppListItem.external_source` / `.external_id`. **Purely additive** — two new defaulted columns
> and one new index; no existing table, column, type, constraint, default, or the session state
> machine changes. **`''` on both means "this app is not a provider title"**, which is every
> existing row, so **no backfill** and no behaviour change on upgrade.
> **Only one thing reads them, and it is artwork resolution** (`control-api.md` §Cover artwork): an
> app carrying an appid resolves its two crops **by id** and never enters the fuzzy title matcher —
> an exact id beats a fuzzy title match by construction. **Nothing in scheduling, admission,
> profile/codec resolution, or the agent wire reads either column.** The `app_artwork` shape is
> untouched; `provider_ref` simply now carries the appid for a tagged app.
> **`apps_external_id_ck` IS A SECURITY CONTROL, not a tidiness constraint** (spec §10): the value
> is eventually rendered into `STEAM_STARTUP_FLAGS`, which the `quasar-steam` entrypoint
> word-splits with `read -r -a`, so anything stored here is read by a shell-adjacent consumer as
> **arguments**. The appid is validated at four independent points and this is the one that also
> covers **an admin editing the column later**, which a handler guard cannot — the same reason
> `apps.kind` carries a `CHECK` behind its handler gate, applied to a value that has real teeth.
> **SCOPE — this is Phase 1 of a five-column plan and deliberately lands two.** Spec §4.1 also
> defines `parent_app_id`, `origin`, `library_provider`, the derived-tile shape `CHECK` and the
> `(parent_app_id, external_source, external_id)` unique index; **all five of those are Phase 3**
> and are not in 0042. Phase 1 ships only what it reads.
> **The down migration drops both columns**, so which apps were tagged with an appid is lost and a
> re-apply leaves every app back on the fuzzy title path until an admin re-tags them. The
> `app_artwork` rows themselves are keyed on `app_id` and survive, so the casualty is a *tagging*,
> not a cache. **`agent-api.md` is byte-identical** — the whole Steam library discovery spec
> deliberately avoids touching the agent contract (spec §14). `signaling.md`, `input.md`,
> `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §4.1, §10, §12 and §13 "Phase 1".

> **Amendment — Steam library discovery, Phase 2 (`entitlements`). NOT ADDITIVE at the API, and
> requires Opus + explicit human sign-off.** The *schema* half is one new table
> (**migration 0043**, `0043_entitlements`) and touches no existing table, column, type,
> constraint, default, or the session state machine. What is not additive is what reads it:
> `control-api.md`'s `GET /v1/apps` becomes entitlement-filtered for **every role**, and
> `POST /v1/sessions` / `POST /v1/sessions/{id}/swap` gain a terminal `403`. Read that amendment
> for the blast radius; this one is the storage contract behind it.
> **An entitlement is one fact: "this subject may see and launch this app."** Presence of the row
> is the fact — no `revoked` boolean, no soft delete. `subject_type`/`subject_id` is deliberately
> **wider than the Steam use case** (the roadmap's library-provider object, not a narrower
> parallel mechanism): an admin grant, "everyone", and a future `group` are all expressible
> without a retrofit. Phase 2 ships only `('user','all')`; `'group'` is additive when it comes —
> a new `CHECK` value and a third partial unique index, no shape change.
> **TWO PARTIAL UNIQUE INDEXES, NOT ONE PLAIN `UNIQUE`, and that is a correctness requirement.**
> Postgres does not treat `NULL`s as equal in a `UNIQUE` constraint, so a single
> `UNIQUE (subject_type, subject_id, app_id)` would consider every `('all', NULL, <app>)` row
> distinct from every other and **silently permit unlimited duplicate `all` rows for one app**.
> Not merely untidy: the read predicate is `EXISTS`, so duplicates would not corrupt the library
> list and nothing would fail loudly — but a revoke that deletes *"the"* row would leave the app
> still visible, and a grant's `ON CONFLICT` idempotency would have nothing to conflict on.
> Splitting by shape gives each shape a real uniqueness key. (Postgres 15+ `NULLS NOT DISTINCT`
> would also work; two partial indexes are used because they additionally serve as the lookup
> indexes for the two halves of the filter predicate and carry no version floor.)
> **THE BACKFILL IS IN THE SAME TRANSACTION AS THE `CREATE TABLE`, and it is the single most
> load-bearing statement in the migration.** Filtering goes live in the same deploy that creates
> the table, and against an empty table that filter returns nothing — **every user's library goes
> blank on every existing deployment, simultaneously.** And it would ship: the migration applies
> cleanly, the control plane boots, `go-test-db` passes (the tests create their own entitlements)
> and the web build passes. **There is no automated gate between "empty table" and "every library
> is empty" other than this `INSERT`.** Granting `('all', granted_by='migration')` for every app
> that exists makes Phase 2's day-one behaviour change **exactly zero** — every user sees
> precisely the apps they saw before, because "no entitlements" is what universal visibility
> meant before this table existed — and every subsequent narrowing is then a deliberate admin
> action measured against a visible baseline.
> **Disabled apps are backfilled too.** The filter is ANDed with `apps.enabled = true`, so a
> disabled app is invisible either way today — but skipping it would mean re-enabling an app
> silently failed to bring it back, months later, with nothing to point at. The backfill is over
> the **catalogue**, not over what is currently visible.
> **The down migration drops the table**, which drops the backfill *and every grant an admin has
> made since*. Re-applying 0043 re-runs the backfill, so the catalogue comes back **fully open**
> rather than at whatever narrower state the operator had configured: a **widening**, so it fails
> safe for availability and **unsafe for confidentiality**. Dump `entitlements` before rolling
> back any deployment where access has actually been restricted. Note this is for a deliberate,
> operator-run down migration — never for "deploy `main` over the phase branch", which the
> one-way migration rule in `CLAUDE.md` already forbids.
> **`agent-api.md` is byte-identical** — the whole Steam library discovery spec deliberately
> avoids touching the agent contract (spec §14). `signaling.md`, `input.md`, `native-client.md`
> are unchanged. See `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §6 and §13
> "Phase 2". *(Numbering note: the spec calls this migration 0042 throughout, written when
> Phases 1 and 2 shared one. Phase 1 shipped first and took 0042; §13's "0042 continued, or 0043
> if Phase 2 shipped separately" is the clause that applies.)*

> **Amendment — Steam library discovery, Phase 3 (derived tiles + the `launcher` kind). Additive,
> and requires Opus + explicit human sign-off on TWO counts** — it widens a **frozen enum**
> (`control-api.md` `AppKind`) and it adds an app shape whose rules are a database `CHECK` rather
> than a convention. **Migration 0044.** It touches one existing constraint and adds three columns,
> three constraints and one unique index to `apps`; it creates no table and changes no other
> table, no type, no default, and not the session state machine.
> **(1) `apps.kind`'s `CHECK` is widened to `('game','desktop','launcher')`.** Widening is
> **data-safe in itself** — no existing row can violate a strictly larger allow-list, so there is
> no backfill and no validation scan, and the recreate is deliberately **not** `NOT VALID`.
> **THE TRAP IS THE CONSTRAINT NAME, NOT THE DATA.** `apps.kind` was declared by migration 0034 as
> an **inline, unnamed** column `CHECK`, so it carries a **server-generated** name — conventionally
> `apps_kind_check`, but that convention is not a guarantee. Widening is a drop-and-recreate, and
> a `DROP CONSTRAINT` naming a constraint that does not exist **fails the migration on boot**,
> which is the control-plane crash-loop class `CLAUDE.md` warns about. **Verify the real name
> against the live database** (`\d apps`, or `pg_constraint` filtered on `conrelid`) before writing
> the migration, and rehearse on a production snapshot.
> **`kind` REMAINS PRESENTATION-ONLY AND THAT IS NOW A LOAD-BEARING PROMISE.** A third value
> invites `AND kind = 'launcher'` in a scan or launch query. **Nothing in scheduling, admission,
> placement, profile/codec resolution, discovery or the agent wire reads this column.** The
> discovery trigger is `library_provider`, below, and gating it on `kind` would let an operator
> stop a background job by changing a presentation dropdown. The single reader anywhere is artwork
> resolution, which short-circuits `'desktop'` **and** `'launcher'` — presentation deciding
> presentation.
> **(2) Three columns on `apps`: `parent_app_id`, `origin`, `library_provider`**, plus
> `apps_derived_shape_ck`, `apps_origin_ck`, `apps_library_provider_ck` and
> `apps_parent_external_uk`. Every default (`NULL`, `'manual'`, `''`) makes every pre-0044 row
> valid with no backfill, and a catalogue with no derived tiles behaves exactly as it does today.
> **`apps_derived_shape_ck` IS THE POINT OF THE PHASE, NOT A TIDINESS CONSTRAINT.** A derived tile
> stores **no runtime of its own** so that the merge happens at *launch* rather than being
> flattened at *save* — which is what makes an edit to the parent (an image bump, a new GPU flag,
> a new mount) reach **every** derived tile with no re-sync and no stale copies. It is a database
> `CHECK` and not a handler rule because **a validated lab-host experiment hardcoded a host path into
> a tile's `runtime_spec.mounts`**, and because `runtime_spec` has no schema validation anywhere on
> the control-plane write path (raw JSONB in, `json.RawMessage` through, opaque on the wire) — so
> there is no existing validation layer for it to live in, and only a constraint survives an admin
> editing the row later.
> **This completes the five-column plan Phase 1 deliberately split** (see the Phase 1 amendment's
> SCOPE note above): 0042 landed `external_source` / `external_id` because artwork read them; 0044
> lands the other three.
> **The down migration narrows `kind` back to `('game','desktop')`, and it must `UPDATE apps SET
> kind='game' WHERE kind='launcher'` FIRST.** A narrowing `CHECK` is validated against existing
> rows on creation, so any row left at `'launcher'` would abort the migration — and a down
> migration that cannot apply is not a down migration. The rewrite is lossy (the operator's
> Launcher classification is gone, and re-applying 0044 does not restore it) but the loss is
> **cosmetic by this contract's own promise**: `kind` is presentation-only and nothing reads it.
> Dropping `parent_app_id` **does not delete the derived tiles** — deliberately, and it is the same
> call suppression makes: they become ordinary apps with `runtime_spec = '{}'` and no image, so
> they are **unlaunchable rows** still carrying their appid, their artwork and their users'
> favourites. A `DELETE` would cascade `user_app_favourites` and `app_artwork` irreversibly, and an
> operator who rolls forward again wants those back. Clearing them out is an operator decision
> taken with that in hand, not something a down migration makes for them.
> **One Phase 3 rule is deliberately NOT in the schema, and a reader should not go looking for a
> constraint that carries it:** a derived tile's own `enabled` and its parent's are **`AND`ed at
> launch** (`409 parent_app_disabled`, ruled in at review). It is a **launch-path** rule, not a
> stored one — disabling a parent writes nothing to its tiles, so their `enabled` stays `true`,
> they keep appearing in the library, and re-enabling the parent restores them all at once. See
> the `apps.enabled` row.
> **The new constraints answer `4xx`, never `500`.** `apps_derived_shape_ck` maps to
> `400 validation_failed` and `apps_parent_external_uk` to `409 conflict`, each naming what the
> operator can fix — a `CHECK` violation reaching a client as `500 internal` is a lie, because the
> request is malformed and the server is not. Two rules the database cannot express as a row
> `CHECK` are enforced at the handler: `parent_app_id` must name an app that is **not itself
> derived** (home resolution substitutes the parent exactly once, so a grandchild would resolve
> its home to a tile that owns none), and `library_provider` may not be set on a derived tile.
> **`agent-api.md` is byte-identical** — a derived tile is invisible from the agent side by
> construction, exactly as a runtime preset is: the agent receives one opaque, already-merged
> `app` object. `signaling.md`, `input.md`, `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §1–§5, §4.5 and §13 "Phase 3".

> **Amendment — Steam library discovery, Phase 4 (discovery, the denylist, and the operator
> setting). Additive, requires sign-off. Migration 0045.** Creates **three tables** —
> `library_scans`, `library_observations`, `library_appid_rules` — and adds **one column**,
> `instance_settings.library_discovery_enabled` (`BOOLEAN NOT NULL DEFAULT false`). It changes no
> existing table, no existing column, no type, no default, no constraint, and not the session
> state machine. Every pre-0045 row stays valid with no backfill, and a deployment that never
> turns the switch on behaves byte-for-byte as it did before.
>
> **Unlike Phase 2, this really is additive at the API too.** Phase 2's table was additive while
> *what read it* was not; here the new tables have new readers and the existing readers are
> untouched. What Phase 4 starts doing is **writing** the `granted_by='provider'` entitlement rows
> 0043 put in the `CHECK` and deliberately left unwritten — a value the schema already permitted,
> so there is no `ALTER` and revoking one was already a working path the day the first appeared.
>
> **`library_scans` is the whole reason the agent never learns a user.** `agent-api.md` records the
> P2-01 verdict that per-user concerns never reach the agent, and the pull channel honours it
> literally: the agent is handed a scan id and an opaque path, and the `(user_id, app_id, host_id)`
> mapping is resolved **here**, on receipt of the report. There is no user id, no username and no
> user-derived field in either direction on the wire. **`agent-api.md` is byte-identical.**
>
> **`library_observations` is a per-user record of which games a person has installed, and that is
> said out loud rather than left implicit.** It is inherent to the feature, admins can see it by
> design, it is **new** (nothing in Quasar recorded a per-user game inventory before), and it
> cascades away with the user. What it does **not** contain is `LastOwner`, the SteamID64 in every
> manifest: the agent parses with a key **allow-list** and the report struct has no field capable
> of holding it. It records **every** observed appid including suppressed ones — deliberately,
> because that is the only record of what discovery chose not to publish, and without it a game the
> built-in denylist wrongly caught would be invisible with no way for an admin to find it.
>
> **The `external_id` `CHECK` on both new appid-bearing tables is argument-injection containment**,
> the same regex as `apps_external_id_ck`, and it matters **more** on `library_appid_rules` because
> that table is **admin-writable from an HTTP body** while `library_observations` is only ever
> written by the reconciler. The appid is eventually rendered into `STEAM_STARTUP_FLAGS`, which the
> `quasar-steam` entrypoint word-splits with `read -r -a`; the `CHECK` is the one validation point
> that survives an admin editing the row directly later.
>
> **`library_discovery_enabled` is the master switch and the ONLY switch.** An earlier draft carried
> a second `library_auto_publish` column beside it; under operator decision 1 auto-publish **is** the
> behaviour, so a second toggle would only select between publishing and a review path that does not
> exist — a boolean whose `false` branch is unimplemented. Default `false` is ship-dark, and it is
> read **per pass**, never at boot.
>
> **Migration numbering:** the spec says 0044 for this phase throughout, written when Phases 1–3
> were expected to share fewer migrations; 0042/0043/0044 are taken, so Phase 4 lands at **0045**.
> A migration whose number is already taken fails on boot — the control-plane crash-loop class
> `CLAUDE.md` warns about. `control-api.md` carries the API half. `signaling.md`, `input.md`,
> `native-client.md` are unchanged. See
> `docs/design/plans/2026-07-29-steam-library-discovery-spec.md` §7, §8, §9, §10, §11 and §13
> "Phase 4".

> **Amendment — image management P1+P2 (catalog + ensure), additive, requires sign-off (signed
> off 2026-08-08).** Records the P1 catalog DDL retroactively and adds the P2 ensure tables.
> **P1 (migration 0054, shipped in quasar PR #437):** creates **`image_catalog`** (the synced
> read-model of `quasar-manifest.json`: `id TEXT PK`, `name`, `description`, `version`,
> `registry_ref`, `kind CHECK (kind IN ('prebuilt','template'))`, `runtime_preset JSONB`,
> `artwork JSONB`, `synced_at`) and two `instance_settings` columns:
> `image_update_policy TEXT NOT NULL DEFAULT 'manual'` and
> `image_catalog_ref TEXT NOT NULL DEFAULT 'stable'`. **P2 (migration 0055):** creates
> **`host_images`** (per-host image presence: PK `(host_id, image_id)`, FKs `hosts(id)` and
> `image_catalog(id)` both `ON DELETE CASCADE`, `state CHECK (state IN
> ('absent','pulling','building','ready','failed'))` — `building` reserved for the template
> phase, `error`, `bytes`, `version`, `updated_at`) and **`installed_images`** (the
> per-instance adoption set: `image_id TEXT PK REFERENCES image_catalog(id) ON DELETE
> CASCADE`, `version`, `registry_ref` — the immutable ref captured **at adoption**, so an
> ensure always sends a `(version, registry_ref)` pair that belong together even after a later
> catalog sync moves `image_catalog.registry_ref` ahead (review 2026-08-08: resolving the ref
> from the live catalog silently split the fleet across builds under one version label) —
> `lazy BOOLEAN NOT NULL DEFAULT false`, `installed_at`). It changes no
> existing table, column, type, default, or constraint, and not the session state machine.
> `host_images` is written only from the agent's `image_state`/`register.images` reports
> (`agent-api.md` image-management amendment) and read by launch placement. See
> `docs/design/plans/2026-08-08-image-management-p2-spec.md` in the quasar repo.

> **Amendment — image management P3 (install/pin/update + digest pinning), additive,
> requires sign-off per §Authorization's documented exception (delegated sign-off
> 2026-08-08 overnight campaign, flagged for review).** **Migration 0056:**
> `installed_images` ADD `pinned BOOLEAN NOT NULL DEFAULT false` (freezes the row against
> every update path — `auto` policy and explicit `.../update`, `control-api.md`);
> `image_catalog` ADD `registry_digest TEXT NOT NULL DEFAULT ''` (the content-digest form,
> `name@sha256:<64hex>`, resolved at sync from `registry_ref`'s tag — #440; empty when the
> last sync could not resolve it, which also refuses install of that image); and
> `instance_settings` ADD `image_sync_error TEXT NOT NULL DEFAULT ''` +
> `image_synced_at TIMESTAMPTZ` (persists the `GET /v1/admin/images` `sync_error` /
> `fetched_at` pair that P1 kept only in-process, so a control-plane restart no longer
> forgets the last sync's outcome — invariant #5 cleanup deferred from P1/P2). It changes no
> existing table, column, type, default, or constraint. `installed_images.registry_ref`
> (P2, unchanged type) now holds the **digest form** at adoption time, not the mutable tag —
> a semantic note on an existing column, not a DDL change. See
> `docs/design/plans/2026-08-08-image-management-p3-spec.md` in the quasar repo.

> **Amendment — image management P4 (template builds), additive, requires sign-off per
> §Authorization's documented exception (delegated sign-off 2026-08-08 overnight campaign,
> flagged for review).** **Migration 0057:** `image_catalog` ADD `context_sha TEXT NOT NULL
> DEFAULT ''` (the resolved commit sha the template's build context is pinned to, populated at
> sync alongside the P3 digest resolution for prebuilts — the deterministic analogue of
> `registry_digest`, sent to the agent as the pinned ref inside `image_build.context_url`,
> `agent-api.md`; empty when the last sync could not resolve it, which also refuses install of
> that template); and `installed_images` ADD `local_tag TEXT NOT NULL DEFAULT ''` (the
> CP-assigned build tag `quasar-local/<image_id>:<version>`, captured **at adoption** — the
> template analogue of the P3 rule that `registry_ref` holds the immutable ref captured at
> adoption). `installed_images` **also** ADD `context_repo TEXT NOT NULL DEFAULT ''`,
> `context_sha TEXT NOT NULL DEFAULT ''`, `dockerfile TEXT NOT NULL DEFAULT ''`, and
> `build_args JSONB NOT NULL DEFAULT '{}'::jsonb` — **every build-defining input frozen at
> adoption** (review 2026-08-08: reading them live from `image_catalog` at dispatch was the
> template twin of the #440 fleet-split bug — a later catalog sync could rebuild different bits
> under the adopted version, or blank `context_sha` and make an adopted template
> un-dispatchable). Dispatch reads these frozen `installed_images` columns, never the live
> catalog; an admin `update` re-snapshots them transactionally with `version`/`local_tag`. The
> catalog's own `context_sha` remains the sync-time resolution (gates install), but is never the
> dispatch source once adopted. A template's `installed_images.registry_ref` stays empty and its `local_tag`
> carries the build tag; a prebuilt's `local_tag` stays empty and its `registry_ref` carries the
> ref — dispatch and launch placement match an app's image against whichever of the two is
> populated. It changes no existing table, column, type, default, or constraint, and not the
> session state machine. **No new tables** — `host_images` already models `building` in its
> `state` CHECK (reserved by the P1+P2 amendment above) and is reused as-is. See
> `docs/design/plans/2026-08-08-image-management-p4-spec.md` in the quasar repo.

> **Amendment — image management P5 (library-provider auto-ensure + runtime-preset
> materialization), additive, requires sign-off per §Authorization's documented exception
> (delegated sign-off 2026-08-08 overnight campaign, flagged for review).** **Migration 0058:**
> `installed_images` ADD `runtime_preset_id UUID REFERENCES runtime_presets(id) ON DELETE SET
> NULL` (the managed preset materialized from the image's manifest `runtime` block at install —
> the missing link that makes an installed image launchable; nulled if the preset row is later
> deleted, never blocking the delete); and `runtime_presets` ADD `managed_image_id TEXT
> REFERENCES image_catalog(id) ON DELETE SET NULL` (marks a preset as image-managed vs.
> admin-authored, so P5 only ever updates the presets it owns and **never clobbers a hand-made
> admin preset** — NULL for admin presets). Both new FKs are **`ON DELETE SET NULL`** (FK
> discipline). It changes no existing table, column, type, default, or constraint, and not the
> session state machine. The manifest runtime→columns mapping is unchanged (MANIFEST.md: the
> `no_new_privileges` knob rides `apps.runtime_spec`, not `runtime_presets` — #432; `network`
> deliberately rides the opposite way — see below). Enabling
> `instance_settings.library_discovery_enabled` auto-installs every catalog image with a
> non-null `library_provider` (idempotent, via the P3 install path) — a **control-plane
> behaviour, no DDL** beyond the two columns above. See
> `docs/design/plans/2026-08-08-image-management-p5-spec.md` in the quasar repo.

> **Amendment 14 — RH06 Quasar-owned installation (#353; specification #352, Implementation
> Decision 24), EXPAND step, purely additive, requires sign-off.** Three **nullable** columns on
> `hosts` for the recovery actor's and the seed's identity (`recovery_actor_version`,
> `recovery_actor_source_commit`, `seed_version`), the `hosts.install_mode` `CHECK` widened to
> admit `owned`, and one **nullable** dump reference on `platform_apply_attempts`
> (`pre_update_dump`); and, **added by owner decision on #353 (2026-09-25) beyond Decision 24**,
> the `platform_apply_attempts.kind` `CHECK` widened to admit `developer_apply`. No new table, no
> default, no backfill, no existing column, type or constraint narrowed. The control plane's own
> machine identity and `below_floor` (also owner additions) are derived or read live and add no
> column. Authored as one additive migration by the implementing slice; its number is
> assigned when it integrates, so it is not fixed here. The recovery actor's sockets, journal and
> machine state stay outside this contract (§"Not frozen: the updater's local socket", widened by
> this amendment). The contract step (§"RH06 — amendment 14" at the end of this document) drops
> nothing from the schema. See `control-api.md` §"RH06 — Quasar-owned installation" and
> `agent-api.md` amendment 14.

> **Amendment 17 — RH07 engine facts (#393; specification #390), purely additive, requires
> sign-off.** Three **nullable** columns on `hosts` naming the host's container engine, its version
> and its engine mode (`engine`, `engine_version`, `engine_mode`), wholesale-replaced on every
> `register` like amendment 1's identity columns and informational only. No new table, default or
> backfill; nothing existing narrowed. See §"RH07 — amendment 17" at the end of this document,
> `agent-api.md` amendment 17 and `control-api.md` §Hosts.

The persistence model for the control plane. This **replaces Wolf's TOML-based state**:
all durable control-plane state lives in Postgres (architecture invariant #5 — *State
is external*). The node agent holds no durable state; everything authoritative is here.

This contract is **frozen**: implementation tickets (P1-1, P1-2, P1-3, P1-6, P1-8) build
against it freely, but changing a column, type, or constraint requires Opus + explicit
human sign-off (see `CLAUDE.md`). It co-defines, and must stay consistent with,
`agent-api.md` (P1-A), `control-api.md` (P1-B) and `signaling.md` (P1-D). The session
state machine and the resource model defined here are the single source of truth those
documents refer back to.

## Design stance (end-state at N=1)
Phase 1 runs one host, one GPU, one concurrent session, with generous limits. The schema
is nonetheless shaped for the end state (multi-user, multi-host, multi-GPU, K8s,
resource-governed). Concretely:
- **Hosts and GPUs are first-class rows**, not config. N=1 is just one `hosts` row with one
  `gpus` row. Multi-host (Phase 3) and the K8s DaemonSet model (Phase 4) add rows, not tables.
- **Capacity is per-GPU**, because the real limits are per-GPU: concurrent encode-session
  count (the NVENC/VCN cap) and VRAM. A session reserves against a *specific* GPU. Multi-GPU
  topology (encode on iGPU, render on dGPU — architecture §"Resource governance") is therefore
  expressible from day one.
- **A session is a scheduled, resource-reserved unit.** It carries the host + GPU it was placed
  on and the resources it reserved, even though at N=1 the scheduler's choice is forced.
- **Tokens, never passwords, on the wire** (P1-2). Password hashes (argon2id) and bearer/
  signaling tokens are stored **hashed**; plaintext is never persisted.

## Conventions
- **Postgres ≥ 14.** Primary keys are `UUID` defaulted with `gen_random_uuid()` (core since
  PG13 — no `pgcrypto`/`uuid-ossp` extension needed). **No extensions are required** by this
  schema, to keep the dev/deploy image minimal.
- All timestamps are `TIMESTAMPTZ`, UTC. Audit columns `created_at` / `updated_at` default to
  `now()`; `updated_at` is maintained by the application (or a trigger — see migration 0001).
- **Enums are `TEXT` + `CHECK`**, not Postgres `ENUM` types. Rationale: adding/retiring a
  permitted value is a plain migration (`CHECK` swap) rather than a fragile `ALTER TYPE`; this
  keeps the frozen state machine evolvable through the proper sign-off path without table
  rewrites.
- Money/quantities are integers in explicit units (`*_mb`, `*_kbps`, `*_slots`) — never floats.
- Soft state that the agent reports (capacity, heartbeat) is stored as **last-reported**
  values; it is a cache of node truth, authoritative only for scheduling decisions between
  reports.

## Entity overview
```
users ──< auth_tokens                users 1─< sessions >─1 apps
  │                                    sessions >─1 hosts ─< gpus
  └──< sessions                        sessions >─1 gpus
hosts 1─< gpus
```
Six tables: `users`, `auth_tokens`, `apps`, `hosts`, `gpus`, `sessions`.
*(P4-01 adds two observability tables: `session_metrics` and `user_devices`.)*

---

## `users`
Accounts. Login is by email; `username` is the display handle.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `email` | `TEXT` NOT NULL | unique via `UNIQUE INDEX ON (lower(email))` (case-insensitive, no `citext` extension) |
| `username` | `TEXT` NOT NULL UNIQUE | display handle |
| `password_hash` | `TEXT` NOT NULL | full argon2id PHC string (`$argon2id$v=19$m=...,t=...,p=...$salt$hash`); params live in the string. Never the password. |
| `role` | `TEXT` NOT NULL DEFAULT `'user'` | `CHECK (role IN ('user','admin'))`. Multi-user authz (Phase 2) and admin CRUD (P1-3) need this from the start. |
| `disabled_at` | `TIMESTAMPTZ` NULL | non-null = account deactivated; login + token mint refused. |
| `max_concurrent_sessions` | `INT` NOT NULL DEFAULT `3` | *(P2-01, migration 0002)* per-user cap on simultaneously-active sessions, admin-settable. `CHECK (max_concurrent_sessions >= 0)`; `0` blocks all launches for the user (without disabling the account). Enforced at launch (`control-api.md` `session_quota_exceeded`); "active" = `state ∈ {pending, assigned, starting, running}`, parked sessions not counted. *(Amendment 39, #759: this listed `stopping` too, which the code has not counted since at least the public move; see the note below.)* |
| `steam_warm_suppressed` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 39, #759, migration 0105)* set when a launch or swap into an app outside the user's parked Steam family stopped their parked session while `instance_settings.steam_warm_rewarm = 'next_steam_launch'`; cleared by the user's next launch of a Steam parent app or derived tile. While it is `true` the library heartbeat creates no parked session (`control-api.md` §Warm Steam). Not served. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

> **Per-user quota — design choice (P2-01).** A per-user column (option (a) in the ticket),
> not a single server-wide config default (option (b)), because per-user governance is the
> end-state shape (an admin raises a power user's limit, sets a guest's to a lower value, or
> sets `0` to suspend launching) — it costs one defaulted column now and avoids a migration
> later. The default of `3` is a generous single-host starting point; the real hard limit on a
> busy host is the **per-GPU capacity governor** (encode slots / VRAM), not this per-user
> fairness cap. The quota's "active" set **includes `pending`** (a not-yet-placed launch counts
> against you, so a user cannot evade the cap by spamming launches faster than the scheduler
> places them). *(Amendment 39, #759: this said the set also **includes `stopping`**, because
> teardown still owns the app home and GPU resources. The code counts `{pending, assigned,
> starting, running}` and has since at least the public move. A same-home relaunch still waits
> for the terminal callback, through the managed-home guard (`control-api.md` `409 home_in_use`),
> and the stopping session's GPU room stays reserved until then (the reservation sum below); both
> count `stopping`. A parked session, `kind = 'parked'`, is not counted either.)* Terminal states
> are excluded.
> This set differs from the **reservation**-holding set
> `{assigned, starting, running, stopping}` used for GPU availability — quota counts the in-flight
> `pending` row, GPU reservation does not (nothing is reserved until `assigned`), and the
> reservation counts `stopping` and parked sessions, the quota does not.

## `auth_tokens`
Opaque bearer tokens issued at login (P1-B `/auth/login`). The control plane is
horizontally scalable (architecture §"Control plane"); rather than per-instance session
state, tokens are **opaque random strings stored hashed** and validated against Postgres on
each request — the shared state is the DB, so any instance can authenticate any request, and
tokens are **revocable** (unlike a bare JWT). The plaintext token is returned to the client
exactly once at mint time.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | |
| `user_id` | `UUID` NOT NULL → `users(id)` ON DELETE CASCADE | |
| `token_hash` | `TEXT` NOT NULL UNIQUE | SHA-256 (hex) of the opaque token. Lookup key. |
| `expires_at` | `TIMESTAMPTZ` NOT NULL | |
| `revoked_at` | `TIMESTAMPTZ` NULL | set by `/auth/logout`; non-null = invalid. |
| `last_used_at` | `TIMESTAMPTZ` NULL | touched on use (best-effort; not on the hot path's critical section). |
| `user_agent` | `TEXT` NULL | for the user's "active sessions" view later. |
| `device_id` | `UUID` NULL → `user_devices(id)` ON DELETE SET NULL | *(LP-SEC-01, migration 0020)* the device this token was minted for — the **token↔device binding** that makes device revocation real. **NULL** for tokens minted before 0020 and for logins that declare no `device_key` (legacy/native): those are not device-revocable until re-login (backfill caveat). Stamped at login from the caller's declared `device_key` (`control-api.md` `POST /v1/auth/login`). `ON DELETE SET NULL` so deleting a device row never orphans/cascades a token — revocation is an explicit token expire/revoke, not a row delete. |
| `via_device_sign_in` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 102, accreleus/quasar-protocol#78, migration 0120)* `true` when the token was minted by a device sign-in poll (`control-api.md` §Device sign-in), `false` for every other mint path and every existing row. Read where `RequireAuth` builds the request identity, which gives a token minted this way effective role `user` for every authorization decision (so `RequireAdmin` answers `403 forbidden` and owner-or-admin checks grant only owner access), and by the device sign-in look-up, approve and deny, which refuse it too (`403 reauthentication_required`), so a device signed in by a code has no admin power and cannot approve another device. Any token minted on the strength of a token with `true` inherits `true`. *(Amendment 103, migration 0121)* Also `true` for a token minted by a pairing poll (`control-api.md` §Reverse QR sign-in); such a token cannot start a pairing either. Not served. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

Index: `(user_id)` for listing/revoking a user's tokens; `(device_id) WHERE device_id IS NOT NULL` for revoke-by-device *(LP-SEC-01)*.
A token is valid iff `revoked_at IS NULL AND expires_at > now()`.

## `instance_settings` (LP-SEC-01)
> *Additive amendment (migration 0020). A new **singleton** table (one global row) holding
> instance-wide, admin-settable config — the home for `registration_mode` and future global
> settings. Follows the `stream_profile_policy` singleton precedent (migration 0015). It changes
> no existing table. Enforcement reads this row, never a client flag.*

| column | type | notes |
|---|---|---|
| `id` | `BOOLEAN` PK DEFAULT `true` | `CHECK (id)` — the singleton idiom (only one row can exist). |
| `registration_mode` | `TEXT` NOT NULL DEFAULT `'closed'` | `CHECK (registration_mode IN ('closed','invite_only','open'))`. **Default `closed`** — the invitation system is **off** on a fresh install; nobody self-registers until an admin turns it on (`control-api.md` `PATCH /v1/admin/settings`). |
| `storage_provider` | `TEXT` NOT NULL DEFAULT `'auto'` | *(storage-config amendment, migration 0030, additive)* `CHECK (storage_provider IN ('auto','local','volume'))`. Managed-home (P5) backing store: `local` = host directories under the effective home root; `volume` = named docker volumes; **`auto`** = `local` when the session host has an effective home root, `volume` otherwise. Admin-settable via `PATCH /v1/admin/settings`; affects **new** homes only (existing `user_homes` rows keep their recorded provider/ref — refs are sticky). |
| `library_discovery_enabled` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Steam library discovery Phase 4, migration 0045, additive)* **The discovery master switch, and the only switch.** With it `false` the scheduler returns before its first query and the agent pull answers an empty list: no scan rows, no agent work, no third-party calls. Under operator decision 1 **auto-publish is the behaviour, not a mode** — there is no review queue — so there is deliberately **no** second `library_auto_publish` column: a boolean whose `false` branch selects a path that was never built is the half-built second path that decision exists to avoid. Admin-settable via `PATCH /v1/admin/settings`, and **read per pass rather than at boot**, so flipping it in the UI takes effect without a restart (the artwork provider is the recorded precedent for what happens otherwise). Default `false` is ship-dark: a feature that walks user home directories never fails open, and a missing singleton row is read as `false` too. |
| `mic_capture_enabled` | `BOOLEAN` NOT NULL DEFAULT `false` | *(microphone capture amendment, migration 0049, additive)* Instance-wide gate for client microphone capture (`control-api.md` `POST /v1/sessions` `mic`). **Default `false` — ship-dark.** Read at launch; a mic request against a `false` gate launches normally with no microphone (not an error). Admin-settable via `PATCH /v1/admin/settings`; affects subsequent launches only. A missing singleton row reads as `false`. |
| `allowed_origins` | `TEXT[]` NOT NULL DEFAULT `'{}'` | *(first-run wizard v2 §S6e, migration 0064, additive)* The signaling origin allow-list, stored **normalized** (scheme + lowercased host) so the saved value is exactly what `/v1/signal` compares against. Admin-settable via `PATCH /v1/admin/settings`, **read per handshake** (behind a 2s TTL) so an admin adding their proxy's public origin needs no restart. **`QUASAR_ALLOWED_ORIGINS` is an OVERRIDE, not a default:** when the variable is *set* — including to the empty string, which is how a hardened deployment pins the list off — it wins outright and this column is not consulted, which is what makes the migration a behavioural no-op on upgrade. **An empty array is not "deny all"**: `/v1/signal` still admits a same-origin request and one carrying no `Origin` at all, so a fresh instance works with nothing configured. `'*'` is refused by the PATCH handler — a wildcard is indistinguishable from having no list. `text[]` rather than a comma-joined string because the value is a set and a joined string would invite splitting on a character an entry could contain. |
| `release_channel` | `TEXT` NOT NULL DEFAULT `'stable'` | *(platform-release amendment 1, migration 0074, additive; `beta` added by amendment 3, #121, migration 0079; `preview` added by amendment 48, #840, migration 0107)* `CHECK (release_channel IN ('stable','edge','beta','preview'))`. `preview` = every build of `develop`, read from the preview manifest, with its rows on `'preview'` (`control-api.md` §"Platform-release preview channel"). Which platform releases the admin console is shown (`CONTEXT.md` "Channel"): `stable` = tagged, noted releases; `beta` = those **and the prereleases among them**; `edge` = whatever was last published from `release_edge_branch`, with no notes. An instance follows **one** channel at a time. **`beta` stores no rows of its own** — it selects the `stable` rows in `platform_releases` and keeps the prereleases among them, which is why that table's `channel` CHECK has no `'beta'` (below). Admin-settable via `PATCH /v1/admin/settings`, read per request rather than at boot, so a switch takes effect with no restart. **Default `stable`** — an instance that has never been configured must not be shown branch builds. *(Amendment 16, owner sign-off 2026-09-28: **an owned install's first boot seeds `edge`**. The column default stays `'stable'`; the control plane writes `edge` only when it inserts the singleton row itself, and only when it runs under a recovery actor (its control socket is configured). Every release of owned installs is an edge build until a stable one ships, so on `stable` a new owned install would be shown nothing, ever. A later boot never rewrites the value, an existing row is never touched, and a Compose or source install still seeds `stable`. The seed is withdrawn, in code, when the first stable release of owned installs is cut.)* Switching channels never deletes a `platform_releases` row; it changes which rows the release view selects, and the never-below-the-control-plane rule (ADR 0002) is what makes switching back from `edge` safe. |
| `release_edge_branch` | `TEXT` NOT NULL DEFAULT `'develop'` | *(platform-release amendment 1, migration 0074, additive)* the branch the **edge** channel follows. Validated by the PATCH handler (not by a CHECK, which cannot express it): non-empty, ≤ 255 characters, and a valid git ref name component — no whitespace, no `..`, no leading `-`, no control characters; `400 validation_failed` otherwise. Stored and validated whatever the channel is, and **never cleared by a channel switch**, so an operator who visits `stable` and comes back keeps their branch. Selects nothing while `release_channel` is `'stable'` or `'beta'`, both of which read GitHub Releases. |
| `release_check` | `TEXT` NULL | *(amendment 48, #840, migration 0107, additive)* `CHECK (release_check IN ('daily','weekly'))`. How often `platform.release_detect` runs. **NULL, the default, follows `release_channel`**: daily on `'preview'`, weekly on every other channel, so the migration is a behavioural no-op on upgrade for an install that kept the job's default period (a period saved on the job is ignored from now on). Admin-settable via `PATCH /v1/admin/settings` (explicit `null` = follow the channel again), never changed by a channel switch. The job reads it as its period at every scheduling decision; the job's window columns keep their owner (`control-api.md` §"Platform-release preview channel"). |
| `release_webhook_enabled` | `BOOLEAN` NOT NULL DEFAULT `false` | *(release notifications, amendment 4, migration 0080, additive)* whether a detected platform release is POSTed to `release_webhook_url`. **Default `false`** — an instance that has never been configured announces nothing, so the migration is a behavioural no-op on upgrade. Admin-settable via `PATCH /v1/admin/settings`, which refuses `true` with no URL: a switch that silently does nothing is worse than a refusal. Read per pass, not at boot, so switching it off stops delivery with no restart. |
| `platform_auto_apply` | `BOOLEAN` NOT NULL DEFAULT `false` | *(unattended apply, amendment 8, migration 0081, additive)* whether a detected platform release is applied **without a click**. **Default `false`**, so the migration is a behavioural no-op on upgrade. Admin-settable via `PATCH /v1/admin/settings`; unlike `release_webhook_enabled` it refuses nothing, because it depends on nothing else being configured first — with nothing to apply it applies nothing and records why in the detection run's summary. **There is deliberately no window column beside it**: an unattended pass runs from a successful `platform.release_detect` job, so that job's schedule IS the window, and a second time model here could disagree with it. Read per pass, not at boot. |
| `release_webhook_url` | `TEXT` NOT NULL DEFAULT `''` | *(release notifications, amendment 4, migration 0080, additive)* where one release notification is POSTed; `''` = none configured. **No CHECK**: a CHECK cannot express "https, no userinfo, a host we are willing to dial", and half of that rule in SQL would read as the whole rule. The PATCH handler validates it (absolute `https`, no userinfo, ≤ 2048 characters) and the delivery path re-checks it, so a row edited by hand still cannot become an unguarded request. **Treated as a credential** — a Slack or Discord webhook URL authenticates by being known — so it never reaches a log line, an audit record or a delivery error. **The signing secret is NOT here**: it is an `instance_secrets` row, `platform.release_webhook.secret`, encrypted under a key that is not in the database. |
| `steam_warm_enabled` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 39, #759, migration 0105)* the warm-Steam master switch (`control-api.md` §Warm Steam). **Default `false` — ship-dark**: a parked session holds a full GPU reservation while nobody watches it. Admin-settable via `PATCH /v1/admin/settings`, read per request. With it `false` no parked session is created, and the `session.parked_expire` job stops existing ones. A missing singleton row reads as `false`. |
| `steam_warm_rewarm` | `TEXT` NOT NULL DEFAULT `'library_open'` | *(Amendment 39, #759, migration 0105)* `CHECK (steam_warm_rewarm IN ('library_open','next_steam_launch'))`. After a non-Steam launch stopped a user's parked session: `library_open` = a later heartbeat warms Steam again; `next_steam_launch` = sets `users.steam_warm_suppressed` until the user's next Steam launch. |
| `steam_warm_idle_minutes` | `INT` NOT NULL DEFAULT `10` | *(Amendment 39, #759, migration 0105)* `CHECK (steam_warm_idle_minutes BETWEEN 1 AND 60)`. Each heartbeat, and a park on exit, sets `sessions.parked_until` to now plus this many minutes. |
| `default_timezone` | `TEXT` NOT NULL DEFAULT `'UTC'` | *(Amendment 49, #845, migration 0108)* the install's timezone for a user who has not picked one and whose browser reported none (`control-api.md` §Region and Input settings). An IANA name, validated by the PATCH handler against the control plane's tz database, not by a CHECK. |
| `default_language` | `TEXT` NOT NULL DEFAULT `'en-US'` | *(Amendment 49, #845, migration 0108)* `CHECK (default_language ~ '^[a-z]{2,3}-[A-Z]{2}$')`. The install's language for a user who has not picked one and whose browser reported none. |
| `default_region_format` | `TEXT` NULL | *(Amendment 49, #845, migration 0108)* the CHECK of `default_language` when set. `NULL` = the same as the language. |
| `default_keyboard_layout` | `TEXT` NOT NULL DEFAULT `'us'` | *(Amendment 49, #845, migration 0108)* `CHECK (default_keyboard_layout ~ '^[A-Za-z0-9_-]{1,32}$')`. One xkeyboard-config layout name. |
| `default_keyboard_variant` | `TEXT` NOT NULL DEFAULT `''` | *(Amendment 49, #845, migration 0108)* `CHECK (default_keyboard_variant ~ '^[A-Za-z0-9_-]{0,64}$')`. `''` = the layout's basic variant. Served with the layout as `default_keyboard`. |
| `default_match_cursor` | `TEXT` NOT NULL DEFAULT `'auto'` | *(Amendment 49, #845, migration 0108)* `CHECK (default_match_cursor IN ('auto','on','off'))`. |
| `default_mouse_sensitivity` | `DOUBLE PRECISION` NOT NULL DEFAULT `1` | *(Amendment 49, #845, migration 0108)* `CHECK (default_mouse_sensitivity BETWEEN 0.25 AND 4)`. |
| `default_raw_mouse` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 49, #845, migration 0108)* |
| `default_flip_scroll` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 49, #845, migration 0108)* |
| `default_nintendo_layout` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 49, #845, migration 0108)* |
| `updated_by` | `UUID` NULL → `users(id)` ON DELETE SET NULL | last admin who changed it. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `compat_tool_default_id` | `UUID` NULL → `compat_tools(id)` **ON DELETE RESTRICT** | *(Amendment 56, accreleus/quasar#1066, migration 0113, pre-approved 2026-11-06.)* The fleet default compatibility tool, an enabled tool at write time; NULL (the default) = Steam's own default, as before. Sent to Steam-family sessions as appid `0` (`control-api.md` §Compatibility tools). |
| `pyrowave_max_per_gpu` | `INT` NOT NULL DEFAULT `1` | *(Amendment 58, accreleus/quasar#1059, pre-approved 2026-11-07; PyroWave's migration, 0114 or above.)* `CHECK (pyrowave_max_per_gpu BETWEEN 1 AND 4)`. How many sessions on one GPU may hold a PyroWave slot (`sessions.pyrowave_slot`; `control-api.md` §The PyroWave ceiling). Lowering it ends no session; it only refuses new slots. |
| `default_transport` | `TEXT` NOT NULL DEFAULT `'webrtc'` | *(Amendment 61, accreleus/quasar#1217, migration 0116, signed off 2026-11-08.)* `CHECK (default_transport IN ('webrtc','webtransport'))`. The transport of every launch profile whose `transport` is `default` (`control-api.md` §Transport ▸ The instance default). Read once per launch; a change never alters a running session's transport. |
| `home_layout` | `JSONB` NULL | *(Amendment 101, accreleus/quasar#1701, migration 0119)* the admin default Home layout, `{"sections": [ … ]}` as `PUT /v1/admin/home` validated it (`control-api.md` §Home layout). `NULL`, the default, = the built-in layout. Writing it sets `updated_by`. |
| `compat_tools_max_enabled` | `INT` NOT NULL DEFAULT `8` | *(Amendment 56, migration 0113.)* `CHECK (compat_tools_max_enabled BETWEEN 1 AND 32)`. How many GE tools may be enabled at once (`409 compat_tool_limit`). Lowering it below the current count refuses no existing tool; it only refuses new enables. |
| `compat_tools_disk_reserve_gib` | `INT` NOT NULL DEFAULT `10` | *(Amendment 56, migration 0113.)* `CHECK (compat_tools_disk_reserve_gib BETWEEN 1 AND 1024)`. Free space, in GiB, an install must leave on a host's tools filesystem beyond the asset and the 4 GiB unpacked cap (trust rule T7); sent in the job params as `reserve_bytes`. |

**Seeding.** On first boot the control plane inserts the singleton, taking `registration_mode`
from the `REGISTRATION_MODE` env var **if set**, else `'closed'` — a one-time seed (idempotent,
like bootstrap-admin). **After** the row exists the admin UI / `PATCH /v1/admin/settings` is
authoritative and the env var is ignored. This is what makes "enable invites in the UI" a
persisted runtime change, not a redeploy.

## `instance_secrets` (encrypted-secrets facility, 2026-07-28)
> *Additive amendment (migration 0040). A new table; it changes no existing table. This is the
> reusable home for operator credentials that must persist but must not be readable from a
> database dump. Cover artwork's provider key is consumer #1, not the design centre.*

One row per named secret. **Instance-wide, not scoped:** everything here is a single
operator-set credential for the whole control plane — the same custody model as
`instance_settings` — so a `(scope, name)` composite key would be structure with no consumer.
Grouping lives in the **name** by convention (`artwork.steamgriddb.api_key`), which gives the
same effect for free and leaves an additive `scope` column available if a future feature ever
genuinely needs one.

| column | type | notes |
|---|---|---|
| `name` | `TEXT` PK | Stable identifier the code asks for, e.g. `artwork.steamgriddb.api_key`. Only names the build **declares** are settable through the API (an undeclared name is `404`); the column itself is unconstrained so a new secret needs no migration. |
| `ciphertext` | `BYTEA` NOT NULL | AES-256-GCM ciphertext (includes the GCM tag). The row's `name` is bound in as **additional authenticated data**, so a ciphertext copied onto a different name fails to decrypt rather than silently becoming that other secret. |
| `nonce` | `BYTEA` NOT NULL | 12 fresh random bytes per encryption, never reused. Stored because GCM needs it to decrypt; a nonce is not secret. Two writes of the same plaintext therefore differ in **both** byte columns — a correctness requirement, not a coincidence. |
| `key_version` | `INT` NOT NULL | `CHECK (key_version >= 1)`. Which master key encrypted this row. Rotation is not implemented but is deliberately not designed out: older keys can be supplied decrypt-only, and a re-encrypt sweep needs no schema change. |
| `hint` | `TEXT` NOT NULL DEFAULT `''` | Last **4** characters of the plaintext, and **empty** for a value short enough that 4 characters would be a meaningful fraction of it. Stored so the admin UI can say "a key ending `3f9a` is configured" **without** the master key being present or correct — which is exactly the situation an operator needs help diagnosing. |
| `updated_by` | `UUID` NULL → `users(id)` ON DELETE SET NULL | Last admin who set it. `SET NULL` so deleting that admin does not delete the secret and take the feature down with them. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | Maintained by the shared `set_updated_at()` trigger. |

**The master key is not in this table and must never be.** It comes from `QUASAR_SECRET_KEY`
(base64, exactly 32 bytes, optionally `"<version>:"`-prefixed), with
`QUASAR_SECRET_KEY_PREVIOUS` supplying decrypt-only predecessors. Unset is a **supported
state and the default**: the control plane boots normally and secret-backed features report
themselves unavailable. A key is never generated and persisted on first boot — that would
diverge across a multi-node deployment and make a backup unrestorable. **Losing the master key
makes every row here unrecoverable**; they must be re-entered. See `docs/configuration.md`.

## `invites` (LP-SEC-01)
> *Additive amendment (migration 0020). A new table; it changes no existing table. Codes are
> stored **hashed** (never plaintext-at-rest), admin-minted, delivered as **magic one-time
> links**. Invites are account provisioning, never session authority.*

One row per minted invite code. Redemption is atomic single-use (or bounded multi-use).

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `code_hash` | `TEXT` NOT NULL UNIQUE | SHA-256 (hex) of the opaque code (≥128-bit entropy). Lookup key. **Plaintext is shown to the admin exactly once at mint, never stored** — same custody model as `auth_tokens.token_hash`. |
| `created_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | the admin who minted it; NULL once that account is gone. *(0073 — it was NOT NULL / CASCADE in 0072.)* **The row must outlive its minter:** a token minted by an ephemeral DX admin identity (`users.ephemeral_expires_at`, #399) was cascaded away mid-enrollment when the reaper deleted that identity, destroying a credential a host was in the middle of using. The admin list already `LEFT JOIN`s `users` and `control-api.md` already models `created_by_user_id` as nullable, so nothing above the database changed. |
| `role` | `TEXT` NOT NULL DEFAULT `'user'` | `CHECK (role IN ('user','admin'))`. The role the redeemed account is created with. **Admin-minted only** — the role is *never* claimable from the register wire; it rides the (admin-created) invite. |
| `max_uses` | `INT` NOT NULL DEFAULT `1` | `CHECK (max_uses >= 1)`. `1` = single-use (the magic-link default). |
| `used_count` | `INT` NOT NULL DEFAULT `0` | `CHECK (used_count >= 0 AND used_count <= max_uses)`. Bumped atomically on redemption. |
| `expires_at` | `TIMESTAMPTZ` NULL | NULL = no expiry. Redemption refused when `now() >= expires_at`. |
| `revoked_at` | `TIMESTAMPTZ` NULL | admin-revoked; non-null = unusable. |
| `note` | `TEXT` NULL | admin free-text ("for Bob"). |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

An invite is **redeemable** iff `revoked_at IS NULL AND used_count < max_uses AND (expires_at
IS NULL OR expires_at > now())`. **Atomic single-use consumption** (prevents two accounts on
one code under a race): `UPDATE invites SET used_count = used_count + 1 WHERE code_hash = $1 AND
revoked_at IS NULL AND used_count < max_uses AND (expires_at IS NULL OR expires_at > now())
RETURNING id, role` — zero rows ⇒ invalid/exhausted/expired/revoked, all indistinguishable to
the caller (`control-api.md` generic `400 invalid_invite`, no oracle). The `used_count` bump is
rolled back if the subsequent account create hits a `409` duplicate (so a `409` never burns a
single-use invite). Index: `(created_by)` for the admin list view.

## `device_sign_ins` *(Amendment 102, accreleus/quasar-protocol#78, migration 0120)*
> *Additive amendment. A new table; the only other change is `auth_tokens.via_device_sign_in`.
> A row is a short-lived request by a device to be signed in (`control-api.md` §Device sign-in).
> It never holds a token and never creates an account.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()`. The `target_id` of the row's audit records. |
| `device_code_hash` | `TEXT` NOT NULL UNIQUE | SHA-256 (hex) of the `device_code` (32 random bytes, base64url). Lookup key for the poll. **The plaintext is returned to the device once, by start, and never stored or logged** — the custody model of `auth_tokens.token_hash`. |
| `user_code` | `TEXT` NOT NULL UNIQUE (inserted with `ON CONFLICT (user_code) DO NOTHING`, drawing again on no row) | the 8-character code from `BCDFGHJKLMNPQRSTVWXZ`, stored normalised (upper case, no hyphen). `CHECK (user_code ~ '^[BCDFGHJKLMNPQRSTVWXZ]{8}$')`. Stored in plaintext: at about 34.5 bits a hash would not stand up to an offline search, and the code is worthless without a fresh session and dies in 10 minutes. |
| `state` | `TEXT` NOT NULL DEFAULT `'pending'` | `CHECK (state IN ('pending','approved','denied','expired','issued'))`. Every written transition is one conditional `UPDATE … WHERE state = <from> AND expires_at > now()`; `control-api.md` §Device sign-in, "States". A `pending` or `approved` row past `expires_at` is read as `expired`; that `expired` is derived and never written. The only writer of `'expired'` is the password-change sweep, which moves the user's `approved` rows. |
| `device_key` | `TEXT` NOT NULL | as the device sent it to start; on issue, the key of the `(user_id, device_key)` `user_devices` upsert, as at login. |
| `stated_device_name` | `TEXT` NOT NULL | as the device states it, unverified. `CHECK (char_length(stated_device_name) BETWEEN 1 AND 64)`. The start handler also refuses Unicode categories `Cc`, `Cf`, `Zl`, `Zp`, `Co` and `Cn`, which a CHECK cannot express. |
| `stated_platform` | `TEXT` NOT NULL | as the device states it, unverified. `CHECK (stated_platform ~ '^[a-z0-9._-]{1,32}$')`. |
| `stated_client_version` | `TEXT` NULL | the start request's `client_version`, when sent. `CHECK (stated_client_version IS NULL OR stated_client_version ~ '^[0-9]{1,9}\.[0-9]{1,9}\.[0-9]{1,9}$')`. |
| `requested_ip` | `INET` NOT NULL | the start request's full source address, resolved as the login limiter resolves it. Shown to the approver. (The start limit keys an IPv6 address on its /64; this column keeps the whole address.) |
| `requested_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `expires_at` | `TIMESTAMPTZ` NOT NULL | `requested_at` + 600 s. Never moved. |
| `interval_secs` | `INT` NOT NULL DEFAULT `5` | the poll interval now in force for this row. `CHECK (interval_secs BETWEEN 5 AND 60)`. Each `slow_down` adds 5. |
| `last_polled_at` | `TIMESTAMPTZ` NULL | the last poll that was not `slow_down`, set by the database's `now()` in the poll's conditional throttle write. NULL until the first. |
| `user_id` | `UUID` NULL → `users(id)` ON DELETE CASCADE | the user who approved or denied. NULL while `pending` or when it expired from `pending`. CASCADE: a deleted user's sign-ins go with them, and the device's next poll is `expired_token`. Keeps the approving user when the poll moves `approved` → `denied` for a disabled account. `CHECK (state NOT IN ('approved','denied','issued') OR user_id IS NOT NULL)` — an approved, denied or issued row always names its user. |
| `decided_at` | `TIMESTAMPTZ` NULL | when it was approved or denied. |
| `issued_at` | `TIMESTAMPTZ` NULL | when the poll minted the token. The token itself is an `auth_tokens` row, found as any other is; this table keeps no link to it. |

Indexes: `(state, expires_at)` for the janitor and the instance-wide count of live pending rows (`state = 'pending' AND expires_at > now()`); `(user_id)
WHERE state = 'approved'` for the password-change sweep. **Janitor**: deletes rows whose
`expires_at` is more than 1 hour past. It writes no state. The audit record (`admin_activity`) outlives the row.

## `device_pairings` *(Amendment 103, accreleus/quasar-protocol#80, migration 0121)*
> *Additive amendment. A new table; nothing else changes. A row is a short-lived pairing that a
> signed-in screen starts for its own account and a phone redeems (`control-api.md` §Reverse QR
> sign-in). It never holds a token and never creates an account.*

**A sibling of `device_sign_ins`, not a `kind` column on it.** The two flows fill their rows in
the opposite order. A device sign-in knows the device at insert and the user only at approval; a
pairing knows the user and the starting token at insert and the device only at redeem. A pairing
also has a second, rotating secret, an extra state (`redeemed`) and a contest record. One table
would turn `device_sign_ins`' NOT NULL columns (`user_code`, the stated fields) into
per-kind conditionals and weaken every CHECK on it. What the two share lives outside both
tables: the token mint, `auth_tokens.via_device_sign_in`, the poll route and the validation
rules.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()`. Served as the pairing `id`, and the `target_id` of its audit records. |
| `user_id` | `UUID` NOT NULL → `users(id)` ON DELETE CASCADE | the owner, the user who started it. The device is signed into this account only. |
| `started_by_token_id` | `UUID` NOT NULL → `auth_tokens(id)` ON DELETE CASCADE | the bearer token that started it, "the screen that showed the code". Only this token can read, refresh, approve or deny the pairing. |
| `state` | `TEXT` NOT NULL DEFAULT `'pending'` | `CHECK (state IN ('pending','redeemed','approved','denied','expired','issued'))`. Every written transition is one conditional `UPDATE`; `control-api.md` §Reverse QR sign-in, "States". A row is **live** when `state IN ('pending','redeemed','approved') AND expires_at > now()` and its `started_by_token_id` token is unrevoked and unexpired (`control-api.md` §Reverse QR sign-in, "States", the one predicate every read, conditional write and the per-user cap use). A row in a live state that is not live is read as `expired`; that `expired` is derived and never written. A disabled account does not end liveness; the phone's poll denies its pairing (`account_disabled`). The only writer of `'expired'` is the password-change sweep. |
| `qr_secret_hash` | `TEXT` NOT NULL UNIQUE | SHA-256 (hex) of the current `pairing_secret` (32 random bytes, base64url). Lookup key for the redeem. Replaced by a refresh. **Kept after the redeem**, so a second redeem of the same secret is recognised and contests the pairing. The plaintext is returned only to the screen and never stored or logged. |
| `qr_issued_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | start or the last refresh. A refresh needs `now() >= qr_issued_at + 10 s`. |
| `qr_expires_at` | `TIMESTAMPTZ` NOT NULL | `least(qr_issued_at + 60 s, expires_at)`. A redeem needs `qr_expires_at > now()`. |
| `device_code_hash` | `TEXT` NULL UNIQUE | SHA-256 (hex) of the phone's `device_code`, set at the redeem. Lookup key for the phone's poll, which also searches `device_sign_ins.device_code_hash`; both are 256-bit random values, so the two never collide in practice. |
| `device_key` | `TEXT` NULL | as the phone sent it to redeem; on issue, the key of the `(user_id, device_key)` `user_devices` upsert. |
| `stated_device_name` | `TEXT` NULL | as the phone states it, unverified. `CHECK (stated_device_name IS NULL OR char_length(stated_device_name) BETWEEN 1 AND 64)`. The redeem handler also refuses Unicode categories `Cc`, `Cf`, `Zl`, `Zp`, `Co` and `Cn`. |
| `stated_platform` | `TEXT` NULL | as the phone states it, unverified. `CHECK (stated_platform IS NULL OR stated_platform ~ '^[a-z0-9._-]{1,32}$')`. |
| `stated_client_version` | `TEXT` NULL | the redeem's `client_version`, when sent. `CHECK (stated_client_version IS NULL OR stated_client_version ~ '^[0-9]{1,9}\.[0-9]{1,9}\.[0-9]{1,9}$')`. |
| `requested_ip` | `INET` NULL | the redeem request's full source address. Shown to the owner. |
| `match_code` | `TEXT` NULL | 4 digits from a CSPRNG, set at the redeem and returned only to the phone. The owner types it on the starting screen and approve compares it in constant time; it is **never served to the screen**. `CHECK (match_code IS NULL OR match_code ~ '^[0-9]{4}$')`. Short-lived and bounded by `match_attempts`, so stored in plaintext. |
| `match_attempts` | `INT` NOT NULL DEFAULT `0` | wrong match codes sent to approve. `CHECK (match_attempts BETWEEN 0 AND 3)`. The write that makes it 3 also moves the row to `denied` with `match_failed`. |
| `redeemed_at` | `TIMESTAMPTZ` NULL | |
| `decided_at` | `TIMESTAMPTZ` NULL | when it was approved or denied. |
| `issued_at` | `TIMESTAMPTZ` NULL | when the poll minted the token. The token is an ordinary `auth_tokens` row; this table keeps no link to it. |
| `issued_device_id` | `UUID` NULL → `user_devices(id)` ON DELETE SET NULL | the device row the token was bound to, set with `issued_at`. Served so the screen can offer Revoke when a contest arrives after the issue. |
| `interval_secs` | `INT` NOT NULL DEFAULT `5` | the phone's poll interval now in force, as `device_sign_ins.interval_secs`. `CHECK (interval_secs BETWEEN 5 AND 60)`. |
| `last_polled_at` | `TIMESTAMPTZ` NULL | the phone's last poll that was not `slow_down`, as `device_sign_ins.last_polled_at`. |
| `denied_reason` | `TEXT` NULL | `CHECK (denied_reason IN ('owner','contested','match_failed','account_disabled'))`, and `CHECK ((state = 'denied') = (denied_reason IS NOT NULL))`. |
| `contested_at` | `TIMESTAMPTZ` NULL | the first redeem of this secret after the row was redeemed. Only a row with `redeemed_at IS NOT NULL` is ever contested: `CHECK (contested_at IS NULL OR redeemed_at IS NOT NULL)`. |
| `contest` | `JSONB` NULL | that redeem's `{ "stated_device_name", "stated_platform", "requested_ip" }`, validated as a redeem's fields are. `CHECK ((contested_at IS NULL) = (contest IS NULL))`, and `CHECK (octet_length(contest::text) <= 1024)`. Written once. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `expires_at` | `TIMESTAMPTZ` NOT NULL | `created_at` + 600 s. Never moved. |

`CHECK (state NOT IN ('redeemed','approved','issued') OR (device_code_hash IS NOT NULL AND
device_key IS NOT NULL AND stated_device_name IS NOT NULL AND stated_platform IS NOT NULL AND
requested_ip IS NOT NULL AND match_code IS NOT NULL AND redeemed_at IS NOT NULL))`: a redeemed
pairing always names its device.

Indexes: `(user_id) WHERE state IN ('pending','redeemed','approved')` for the per-user cap (which then applies the full live predicate) and the
password-change sweep; `(expires_at)` for the janitor. **Janitor**: deletes rows whose
`expires_at` is more than 1 hour past. It writes no state. The audit record outlives the row.

## `host_enrollments` (#12/#96)
> *Additive amendment (migrations 0072 + 0073), signed off 2026-09-03. A new table; it changes
> no existing table. Per-host enrollment tokens stored **hashed**, admin-minted, single-use by
> default, expiring, optionally bound to one `node_name`. Replaces the fleet-wide static
> `ENROLLMENT_TOKEN` as the primary join path; the static value keeps working as a fallback.
> Same custody model as `invites`.*
>
> *Amendment 14 (#353), no DDL: the static value is **retired** by the RH06 contract step (in
> force since RH06-15, #367): the control plane no longer reads it. A combined or control-only machine's single-use **local
> enrollment token** is an ordinary row of this table, hashed, single-use and redeemed exactly
> like a minted token: `max_uses = 1`; `created_by` NULL (no admin minted it); `node_name` bound
> to the node name the recovery actor gives the machine's own agent, so the token can enroll only
> that agent; `expires_at` NULL, because it is only ever present on that machine and is spent by
> its one use; `note` naming it the local enrollment token. The control plane inserts it at boot
> **once**: a row with the same `token_hash` already present is left exactly as it is
> (`ON CONFLICT (token_hash) DO NOTHING`), so a restart neither duplicates it nor revives a spent
> one.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `token_hash` | `TEXT` NOT NULL UNIQUE | SHA-256 (hex) of the opaque token (256-bit entropy). Lookup key. Plaintext shown to the admin exactly once at mint, never stored. |
| `created_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | the admin who minted it; NULL once that account is gone, or *(amendment 14)* when no admin minted it at all — a machine's local enrollment token (above). *(0073 — it was NOT NULL / CASCADE in 0072.)* **The row must outlive its minter:** a token minted by an ephemeral DX admin identity (`users.ephemeral_expires_at`, #399) was cascaded away mid-enrollment when the reaper deleted that identity, destroying a credential a host was in the middle of using. The admin list already `LEFT JOIN`s `users` and `control-api.md` already models `created_by_user_id` as nullable, so nothing above the database changed. |
| `node_name` | `TEXT` NULL | NULL = usable by any **new** `node_name` (amendment 20: re-enrolling an existing host needs a bound token); set = usable only by exactly this one — what stops a leaked token becoming a host it was not minted for. |
| `max_uses` | `INT` NOT NULL DEFAULT `1` | `CHECK (max_uses >= 1)`. |
| `used_count` | `INT` NOT NULL DEFAULT `0` | `CHECK (used_count >= 0 AND used_count <= max_uses)`. Bumped atomically on redemption. |
| `expires_at` | `TIMESTAMPTZ` NULL | NULL = no expiry; the mint endpoint defaults it to one hour. |
| `revoked_at` | `TIMESTAMPTZ` NULL | admin-revoked; non-null = unusable. |
| `note` | `TEXT` NULL | admin free-text. |
| `last_used_at` | `TIMESTAMPTZ` NULL | stamped on each redemption. |
| `used_by_node_name` | `TEXT` NULL | *(0073)* the `node_name` presented at the most recent redemption; NULL until first redeemed. `last_used_at` records **that** a token was redeemed without recording by whom, which is the fact an operator needs when a token turns out to have been used by a machine they did not expect. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

A token is **redeemable** iff `revoked_at IS NULL AND used_count < max_uses AND (expires_at
IS NULL OR expires_at > now()) AND (node_name IS NULL OR node_name = <presented>)`. Consumed
by a single `UPDATE … RETURNING` under the row lock, **inside the enrollment transaction**,
so a failed host upsert — or a refused takeover (`control-api.md` §Redemption) — rolls the use
back. Index: `(created_by)` for provenance lookups by minter; the admin list itself is
instance-wide, newest first.

## `apps`
The library. **Replaces Wolf's per-app TOML.** An app is a launchable container plus the
defaults the scheduler and pipeline need.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | |
| `name` | `TEXT` NOT NULL | display name |
| `description` | `TEXT` NOT NULL DEFAULT `''` | |
| `cover_url` | `TEXT` NULL | library art — the **TILE crop** (**2:3 portrait**, the frame the library grid renders; 16:10 before issue #385, whose move to portrait box art is an operator-directed deviation from the signed-off mockup — the hero crop stays wide, and no column or shape changed with it). *(UI-P7, migration 0039)* Present since 0001 but **never written until UI-P7**; the artwork service now owns it for any app carrying an `app_artwork` row. `NULL` = no artwork = the gradient tile, which is a deliberate design, not an error state. Stores a **local** path (`/v1/artwork/<sha256>.<ext>`), never a third-party URL: a self-hosted deployment must not depend on a third party at browse time, and a hotlinked `<img>` would report the whole library to that third party on every page view. |
| `hero_url` | `TEXT` NULL | *(UI-P7, migration 0039)* the **HERO crop** — a much wider banner for the detail/hero panels. A **different source asset**, not `cover_url` scaled: a 2:3 portrait tile stretched into a ~3:1 hero reads as a blown-up thumbnail — the two crops are further apart in shape since #385, so the split matters more, not less. Null independently of `cover_url` (a title may have one crop and not the other); the client falls back `hero_url` → `cover_url` → gradient. Same local-path rule. Read-only on the API write shape — the artwork service is the only writer, together with the `app_artwork` row, in one transaction, so the render URLs and the provenance can never disagree. |
| `kind` | `TEXT` NOT NULL DEFAULT `'game'` | *(UI-P1, migration 0034; **enum widened by Steam library discovery Phase 3, migration 0044**)* `CHECK (kind IN ('game','desktop','launcher'))`. **Presentation-only** library classification, surfaced as `control-api.md` `AppListItem.kind` so the client can split/filter the library. **Nothing in scheduling, admission, profile/codec resolution, or the agent wire reads it** — it is not an input to any decision, and Phase 3 makes that promise load-bearing rather than incidental: **discovery is triggered by `library_provider` below and never by this column**, so an operator changing a presentation dropdown can never stop a background job. The single reader anywhere is artwork resolution, which short-circuits `'desktop'` **and** `'launcher'` (`control-api.md` §Cover artwork) — presentation deciding presentation. `'launcher'` is the category the Steam **provider app** is filed under once it has derived children. The default makes every existing row valid with no backfill, and so does the widening (no row can violate a strictly larger allow-list). Optional on the write shape, where **absent means "default on create, unchanged on patch" — never a zero value** (`control-api.md`); the `CHECK` here is the backstop, not the primary gate. **The 0034 declaration was an inline, unnamed column `CHECK`, so it carries a server-generated name (conventionally `apps_kind_check`) — verify it against the live database before any further widening, because a `DROP CONSTRAINT` on a wrong name fails the migration on boot.** |
| `parent_app_id` | `UUID` NULL → `apps(id)` **ON DELETE CASCADE** | *(Steam library discovery Phase 3, migration 0044)* the app this row is **derived** from; `NULL` = a normal app, which is every pre-0044 row. A derived tile carries **identity and presentation only** and borrows everything executable — `image` / `runtime_spec` / `runtime_preset_id`, `managed_home` / `home_container_path`, the user's home, the resource defaults and the mounts — from its parent **at launch**. Surfaced on `control-api.md` `AppListItem` (the public read shape), unlike `origin` and `library_provider`, because the client needs it to mark the siblings of a live session blocked. **Self-referential and one level deep: a parent may not itself be derived.** `CASCADE` so the database can never hold an orphan tile, but it is the **integrity backstop under an application-layer confirmation**, not the primary UX — deleting a parent with derived tiles is `409` **listing them** (`error.derived_tiles`, a list and not a count — the point of a confirmation is that the admin sees what they will destroy) unless the request explicitly opts in with `?delete_derived=true`. **EVERY STORAGE-KEYED GUARD MUST SUBSTITUTE `parent_app_id ?? id`** — the single-writer launch guard, the swap guard, the home-tombstone in-use guard, home resolution, `last_used_at` touch, `bytes_used` reporting, and the placement locality lookup. A guard keyed on the tile silently reports "not in use" for a session that is actively writing, and two Steam clients on one `steamapps` tree is a documented corruption class. Indexed by `apps_parent_app_id_idx` (partial, `WHERE parent_app_id IS NOT NULL`) — Postgres does not auto-index the referencing side of an FK, and `apps_parent_external_uk` below leads on the same column but cannot serve the plain *"which tiles belong to this parent"* lookup that the delete guard and the launch-time family check both make. |
| `origin` | `TEXT` NOT NULL DEFAULT `'manual'` | *(Steam library discovery Phase 3, migration 0044)* `CHECK (origin IN ('manual','discovered'))`. **Provenance, not authority** — both launch identically. `'manual'` = an operator created it, which is every pre-0044 row and every app an admin creates. `'discovered'` = a library-discovery sync created it — **written since Phase 4 (migration 0045)** by the scan reconciler. It was in the `CHECK` from 0044 so Phase 4 needed no `ALTER`. Surfaced on `control-api.md` `AdminApp` and **read-only there — deliberately not on `AppWrite`**: an admin create is `'manual'` by construction, and letting an operator declare a hand-made tile `'discovered'` would lie to the reconciler, which keys its create/suppress decisions off provenance. **Both** relabel directions are footguns under `apps_parent_external_uk` below, which is what settles it: a tile relabelled `'manual'` still occupies its `(parent, source, appid)` slot, so a reconciler reading it as *"not mine, therefore missing"* cannot re-create it either — a resurrection loop with no visible cause — and hand-creating a tile pre-labelled `'discovered'` so a sweep adopts it has the same root cause. Same posture as `entitlements.granted_by`, which is provenance and likewise never client-settable. The `TEXT` + `CHECK` convention as elsewhere in this schema. |
| `library_provider` | `TEXT` NOT NULL DEFAULT `''` | *(Steam library discovery Phase 3, migration 0044)* `CHECK (library_provider IN ('', 'steam'))`. This app **IS the configured client for** external provider X, so installs under its managed home can be discovered. `''` = not a provider app, which is every pre-0044 row. **THIS COLUMN — AND ONLY THIS COLUMN — IS THE TRIGGER FOR DISCOVERY (Phase 4).** It is **operator-set and never inferred from the image name**, because image names change and a wrong inference here starts a filesystem scan of somebody's home. **Read it against `kind`, not with it:** `library_provider='steam'` is the functional fact and `kind='launcher'` is presentation; an admin editor may suggest one alongside the other, but nothing server-side branches on `kind`. **Do not confuse it with `external_source`**, which says the app IS a provider *title*; the two are mutually exclusive on one row, and a derived tile must carry `library_provider = ''` by the shape `CHECK` below. Optional on the write shape, where an explicit `''` **is** valid (a deliberate un-marking) but absent means **unchanged on patch** — the `cb97bfb` rule, and here an absent field overwriting the column would turn scanning off for a whole instance with nobody touching the setting. |
| *(constraint)* | — | *(Steam library discovery Phase 3, migration 0044)* **`apps_derived_shape_ck`** — `parent_app_id IS NULL OR (external_source <> '' AND external_id <> '' AND managed_home = false AND runtime_preset_id IS NULL AND runtime_spec = '{}'::jsonb AND library_provider = '')`. **THE POINT OF THE PHASE, NOT TIDINESS.** `runtime_spec = '{}'` is what makes *"the tile contributes no runtime"* **structural rather than conventional**: the parent's spec is merged in at launch, so an edit to the parent reaches every tile with no re-sync and no stale copies — the same reasoning UI-P3 applied to runtime presets. It is a database constraint because **a validated lab-host experiment hardcoded a host path into a tile's `runtime_spec.mounts`**, and because `runtime_spec` has **no schema validation anywhere on the control-plane write path** (raw JSONB in, opaque on the wire), so there is no existing validation layer for this rule to live in and only a `CHECK` survives an admin editing the row later. `managed_home = false` is load-bearing in the other direction too: the single-writer guard is gated on `managed_home`, so it must read the **parent's** value or it does not fire for derived tiles at all — the exact inverse of its purpose. |
| *(index)* | — | *(Steam library discovery Phase 3, migration 0044)* **`apps_parent_external_uk ON apps (parent_app_id, external_source, external_id) WHERE parent_app_id IS NOT NULL`** — one tile per (provider app, appid) **fleet-wide**. This is what makes the catalogue bounded by the **union** of all users' installed titles rather than by users × titles, and it is what lets a second user's scan of the same game find the existing tile instead of creating a duplicate. **Partial** on `parent_app_id IS NOT NULL`, because Postgres does not treat `NULL`s as equal in a unique index — every normal app would be trivially distinct and the index would be almost entirely dead keys. |
| `external_source` | `TEXT` NOT NULL DEFAULT `''` | *(Steam library discovery Phase 1, migration 0042)* `CHECK (external_source IN ('', 'steam'))`. Read with `external_id` below as one fact: **"this app IS provider X's title Y"**, today only `('steam', <appid>)`. `''` = **not a provider title**, which is every pre-0042 row, so the default makes them all valid with no backfill. Surfaced as `control-api.md` `AppListItem.external_source`, so it is on the public read shape, not admin-only: it is **identity**, not operator configuration. Optional on the write shape, where **absent means "default on create, unchanged on patch" — never a zero value**, but where an explicit `''` **is** valid (unlike `kind`, whose `''` is a `400`) because `''` is the real domain value here; the `CHECK` is the backstop, not the primary gate. Widening the enum is a later migration (the `TEXT` + `CHECK` convention above). **Nothing in scheduling, admission, profile/codec resolution, or the agent wire reads it** — the sole Phase 1 reader is artwork resolution. |
| `external_id` | `TEXT` NOT NULL DEFAULT `''` | *(Steam library discovery Phase 1, migration 0042)* `CHECK (external_id = '' OR external_id ~ '^[1-9][0-9]{0,9}$')` — a bare positive integer, no leading zero, no sign, no whitespace, no separators, so `'0'`, `'007'`, `'1 2'`, `'1;rm -rf /'` and `'-applaunch 480 -foo'` are all rejected **at the storage layer**. **THAT `CHECK` IS ARGUMENT-INJECTION CONTAINMENT, NOT TIDINESS** (spec §10): the value is eventually rendered into `STEAM_STARTUP_FLAGS`, which the `quasar-steam` entrypoint **word-splits** with `read -r -a`, so anything stored here reaches a shell-adjacent consumer as **arguments**. The appid is validated at four independent points (agent parse, control-plane ingest, here, launch-time render) and this is the one that survives **an admin editing the column later**, which is precisely why it is a database constraint and not only a handler guard. `''` = no provider id. Same write-shape semantics as `external_source`; the handler carries the identical regex as the primary gate. |
| *(index)* | — | *(Steam library discovery Phase 1, migration 0042)* **`apps_external_ref_idx ON apps (external_source, external_id) WHERE external_id <> ''`** — the artwork resolver's *"which app is `steam:<appid>`"* lookup, and the index the later discovery reconciler reuses. **Partial**, because every app in a pre-discovery catalogue has `''` and a full index would be almost entirely one dead key. |
| `runtime_spec` | `JSONB` NOT NULL DEFAULT `'{}'` | container launch spec the **node agent** consumes: `{ "image", "args":[], "env":{}, "mounts":[], "gpu":true }`. JSONB (not frozen columns) because this is agent-internal launch detail that will grow; the scheduler does **not** read it. *(Amendment 19, #455, additive key)* `direct_display` (bool, absent ⇒ `false`): the app's image can run as a console session, driving the display itself (`agent-api.md` `session_assign` `app.direct_display`). The control plane reads it from the effective spec (a derived tile's parent's) for the console's default-app list and the `console_default_app` readiness check, never for scheduling. |
| `default_vram_mb` | `INT` NOT NULL DEFAULT `1024` | **DEPRECATED (#383)** — no longer read by the scheduler. Retained so existing rows and API clients are undisturbed; still accepted on write and returned on read, but placement ignores it. Admission now gates on `default_encode_slots` plus the live free-VRAM veto (`control-api.md` §Admission control). It was never enforceable — no VRAM cap is applied to a session — so it only ever encoded a guess. Slated for removal once a release has passed with no readers. |
| `default_encode_slots` | `INT` NOT NULL DEFAULT `1` | encode sessions this app needs (normally 1). |
| `default_width` | `INT` NOT NULL DEFAULT `1920` | launch defaults for the P1-5 pipeline; per-launch overrides live on `sessions`. |
| `default_height` | `INT` NOT NULL DEFAULT `1080` | |
| `default_fps` | `INT` NOT NULL DEFAULT `60` | |
| `default_bitrate_kbps` | `INT` NOT NULL DEFAULT `15000` | |
| `enabled` | `BOOLEAN` NOT NULL DEFAULT `true` | hidden from the public library when false. *(Steam library discovery Phase 3, review ruling)* **A DERIVED TILE'S OWN `enabled` AND ITS PARENT'S ARE `AND`ed AT LAUNCH** — launching or swapping into a tile whose `parent_app_id` names a disabled app is `409 parent_app_disabled` (`control-api.md`). A tile has no independent existence: image, runtime, mounts and home are all the parent's, so launching a tile **is** running the parent, and `enabled = false` means *"stop this from running"*. **This is a launch-path rule, not a stored one** — disabling a parent does **not** write to its tiles, so their own `enabled` stays `true` and they keep appearing in the library; re-enabling the parent restores them all at once, which is the point of a kill switch. Nothing here is denormalised and no migration touches child rows. |
| `managed_home` | `BOOLEAN` NOT NULL DEFAULT `false` | *(P5-01, migration 0008)* when true the control plane injects the caller's per-(user, app) home into `runtime_spec.mounts` at dispatch (assign **and** swap) and enforces the single-writer + quota rules (`control-api.md` §Storage). False = today's stateless behaviour, byte-identical dispatch. |
| `home_container_path` | `TEXT` NOT NULL DEFAULT `'/home/quasar'` | *(P5-01, migration 0008)* container-side mount point for the managed home. |
| `share_steam_library` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 53, #1001, migration 0110, signed off 2026-10-31.)* the admin's switch: this app's sessions also mount the user's Steam data dir (`control-api.md` §Storage, "A shared Steam library"). Named CHECK **`apps_share_steam_library_ck`**: `NOT share_steam_library OR (parent_app_id IS NULL AND library_provider = '')` — never on a derived tile or a provider app. Read at launch from the app's own row, never a parent's. |
| `default_profile_id` | `TEXT` NULL → **`launch_profiles(id)`** | *(migration 0015; **FK repointed by UI-P4 / migration 0036** from `stream_profiles(id)`)* the **launch profile** this app pins or prefers, per `profile_policy`. The stored value is unchanged by the repoint, because existing ids are preserved as launch profile ids. |
| `profile_policy` | `TEXT` NOT NULL DEFAULT `'inherit'` | *(migration 0015)* `CHECK (profile_policy IN ('inherit','prefer','force'))` **as of UI-P4 / migration 0036 — `'custom'` was removed** (`control-api.md` amendment B2). `inherit` = the user/global default decides; `prefer` = the app's `default_profile_id`, user may still override; `force` = the app's profile always. `custom` (the app opting out of profiles and carrying its own `default_width/height/fps/bitrate_kbps`) is gone: under the two-object model every app points at a launch profile, and `custom` was also the one mode that could not express a codec. **The `default_*` columns above stay** — they are the `display_stream` COALESCE fallback when no launch profile resolves, they are what `LaunchConsoleSession` uses unconditionally, and they are the ceiling on the `POST /v1/sessions` stream-override escape hatch, which is reachable for **any** app. |
| *(no column)* | — | *(UI-P5, migration 0037)* the app's **launchable launch-profile allow-list** lives in the join table **`app_launch_profiles`**, not on this row. Empty = unrestricted = the pre-UI-P5 behaviour of every app. `default_profile_id` above is implicitly always included in it and is deliberately not duplicated there. |
| `runtime_preset_id` | `UUID` NULL → `runtime_presets(id)` **ON DELETE RESTRICT** | *(UI-P3, migration 0035)* the shared runtime preset this app inherits its container configuration from. **`NULL` = the app carries everything itself = the pre-UI-P3 behaviour**, so no existing row changes. The preset is **never** flattened into `runtime_spec` on save — the merge happens server-side at launch (`control-api.md` §Runtime presets), which is what makes a preset edit reach every app already using it. `RESTRICT` is a backstop under the application-layer `409` on delete-in-use, not the gate; `SET NULL` would silently strip an app's image/env/mounts and let it launch with a smaller spec instead of failing. Indexed (`apps_runtime_preset_id_idx`) — Postgres does not auto-index the referencing side of a FK, and both the in-use check and the admin "Used by" list are per-preset lookups. |
| `genres` | `TEXT[]` NOT NULL DEFAULT `'{}'` | *(Amendment 38, #720, migration 0104)* the Steam store's genre names (appdetails), English, store order, no duplicates. Surfaced as `AppListItem.genres`. Written by library-discovery reconcile only (the opt-in appdetails rung, `control-api.md` §Library discovery): on a tile's creation or by the backfill step, never by an admin write. `'{}'` = unknown. |
| `developer` | `TEXT` NULL | *(Amendment 38, migration 0104)* the store's developers joined with `', '`. Same writer and surfacing as `genres`; `NULL` = unknown. |
| `publisher` | `TEXT` NULL | *(Amendment 38, migration 0104)* the store's publishers joined with `', '`. As `developer`. |
| `release_date` | `TEXT` NULL | *(Amendment 38, migration 0104)* the store's release-date text as given, for display; not a date. As `developer`. |
| `controller_support` | `TEXT` NULL | *(Amendment 38, migration 0104)* `CHECK (controller_support IS NULL OR controller_support IN ('full','partial'))`. As `developer`; any other store value is stored as `NULL`. |
| `store_details_at` | `TIMESTAMPTZ` NULL | *(Amendment 38, migration 0104)* when reconcile wrote the five columns above from a store answer; `NULL` = never. The backfill's fill-once predicate: a row with it set is never written again, so a title the store lists with no genres is not asked about on every scan. Not surfaced. |
| `logo_url` | `TEXT` NULL | *(Amendment 38, migration 0104)* the **LOGO crop**, denormalised from `app_artwork.logo_asset` exactly as `cover_url` is from `tile_asset`: written only by the artwork service, in the same transaction as its `app_artwork` row, local `/v1/artwork/` path only. Surfaced as `AppListItem.logo_url`; read-only on the API write shape. |
| `icon_url` | `TEXT` NULL | *(Amendment 38, migration 0104)* the **ICON crop**, from `app_artwork.icon_asset`. As `logo_url`. |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | |

## `runtime_presets` (UI-P3)
> *Additive amendment (migration 0035). A new table; it changes no existing table semantics.*

A reusable container configuration many apps inherit instead of repeating. **This is not a
launch profile** — launch/stream profiles (UI-P4) are the quality/encode chain and have nothing
to do with this table. A runtime preset says *what container runs*; a launch profile says *how
the stream is encoded*.

The four container fields mirror the shape of `apps.runtime_spec`
(`{image, args, env, mounts}`) but as first-class columns rather than one opaque blob, because
the admin editor edits them individually and the launch-time merge reads them individually.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | |
| `name` | `TEXT` NOT NULL UNIQUE | display name; unique so an operator cannot end up with two presets they cannot tell apart. A collision is `409 conflict`. |
| `description` | `TEXT` NOT NULL DEFAULT `''` | what this preset is for, shown when picking one on an app. |
| `image` | `TEXT` NOT NULL DEFAULT `''` | the container image apps inherit. An app that sets its own `runtime_spec.image` overrides it; blank/absent on the app inherits this. |
| `args` | `JSONB` NOT NULL DEFAULT `'[]'` | launch arguments. **Prepended** to the app's own at launch (preset first). |
| `env` | `JSONB` NOT NULL DEFAULT `'{}'` | environment. Merged under the app's at launch — **a key set on the app wins**. |
| `mounts` | `JSONB` NOT NULL DEFAULT `'[]'` | mounts. **Prepended** to the app's own, with **no dedupe**: two mounts on one container path is a real misconfiguration and must surface rather than be silently resolved. |
| `managed_home` | `BOOLEAN` NOT NULL DEFAULT `false` | storage **default** for inheriting apps. `apps.managed_home` is `NOT NULL DEFAULT false` with no "unset", so an app can turn a managed home **on** when its preset has none but cannot turn a preset's **off** — a preset that provisions a per-user home is a storage guarantee for everything inheriting it. |
| `home_container_path` | `TEXT` NOT NULL DEFAULT `'/home/quasar'` | container-side mount point default. An app still at the schema default has expressed no preference and takes this; an app with its own non-default path keeps it. |
| `network` | `TEXT` NOT NULL DEFAULT `''` | *(first-run-experience §S2, migration 0061, additive)* `CHECK (network IN ('', 'none', 'bridge'))`. `''` = **inherit** the agent's host default (`QUASAR_CONTAINER_NETWORK`, else `none`) — the default, so every existing preset is unchanged. An app's own `runtime_spec.network` overrides this **in both directions** (an app can widen or narrow what its preset states, within `none`/`bridge`). `host` is **deliberately excluded from the `CHECK`**: `--network host` removes the container's network namespace rather than widening it, exposing every service on host loopback (control plane, Postgres, the docker proxy, any admin-only port) to the app container. Because a preset is portable — materialized from a catalog image manifest that may have been authored on another machine — accepting `host` here would let a manifest dissolve the isolation boundary on every host that installs it. Host networking stays a per-host operator decision made via the agent's `QUASAR_CONTAINER_NETWORK` knob, which never travels with a preset or manifest. The `CHECK` is one of four defence-in-depth layers (with the admin API's `400 validation_failed`, P5 manifest install validation, and the agent's independent backstop, `agent-api.md`) — the value becomes a `docker run --network` argument on a host, so an arbitrary string must never be storable. |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `updated_at` is maintained by the shared `set_updated_at()` trigger. |

**Referenced by** `apps.runtime_preset_id` (`ON DELETE RESTRICT`). Deleting a preset that any app
references — **including a disabled app**, which still holds the reference — is refused with
`409 conflict` at the application layer (`control-api.md`). The FK is the backstop for every
other path.

**Why `network` rides the preset and not `apps.runtime_spec`, unlike `no_new_privileges` above.**
Container network mode is a property of the **image**, not of a specific app row: a library
provider's app and every derived tile sharing that image (Steam library discovery Phase 3) share
one requirement, and P5's runtime-preset re-materialization is what keeps a manifest-driven
preset's `network` current as the image evolves. An individual app may still override via its own
`runtime_spec.network` when it genuinely differs from its preset's default — that path is not
closed, it is just not where the requirement is expected to live.

## `stream_profiles` (migration 0015; reshaped by UI-P4)
The encode-rung catalog. Created by migration 0015 and, before UI-P4, it *was* the profile a user
picked. **As of UI-P4 a row is one rung: one codec at one resolution, frame rate and bitrate.** It
is no longer user-facing; users pick a `launch_profiles` row, which lists these in preference
order. This table has never had a prose section here (the pre-0015 catalog was in-code); only the
columns UI-P4 touches are documented, and the committed `0015` SQL remains the definition of the
rest.

| column | type | notes |
|---|---|---|
| `id` | `TEXT` PK | pre-UI-P4 rows use the quality-tier id (`'1080p60'`); rung rows created by 0036's fan-out use `<launch-profile-id>-<codec>` (`'1080p60-h264'`). |
| `codec` | `TEXT` NULL | *(UI-P4, migration 0036)* `CHECK (codec IN ('h264','hevc','av1'))` — the **catalog** vocabulary, matching `codecs` below; the wire spells HEVC `h265` and the rename is bridged in exactly one place server-side. **NULL on every pre-0036 row**, non-NULL on every rung. The **contract** migration makes it `NOT NULL` once the legacy rows are gone. |
| `codecs` | `JSONB` NULL | *(multi-codec, migration 0031)* the pre-UI-P4 ordered `[{codec,status}]` preference list. **Retained by 0036 and read by nothing on the launch path after it** — the rung's `codec` is authoritative. It exists solely so a code-level revert onto a migrated database still finds the data it expects; the **contract** migration drops it. Its `launchable \| future \| unsupported` status enum is gone from the API (`control-api.md` amendment B3). |
| `visibility` | `TEXT` NOT NULL | rung rows created by the fan-out are `'internal'`: a rung is never offered standalone, only as part of the launch profile that lists it. The launch profile carries the user-facing visibility. |
| `retired_at` | `TIMESTAMPTZ` NULL | *(Amendment 144, signed 2026-12-28 by the owner, accreleus/quasar#1936, migration 0131)* NULL for a live rung; the time an admin deleted it otherwise. Never cleared. |
| *(all other columns)* | | unchanged from 0015. Every rung created by the fan-out copies **every** one of them from its parent row **verbatim** (resolution, fps, bitrate, ABR floor, playout0, `h264_profile`, the eligibility thresholds, `hardware_encoder_required`, `browser_client`). **No per-codec tuning happens in the migration** — that is the operator-facing payoff of the restructure and is a deliberate data change afterwards, not something smuggled into a behaviour-neutral migration. |

**Referenced by** `launch_profile_rungs.stream_profile_id` (`ON DELETE RESTRICT`) and
`sessions.stream_profile_id`. Deleting a rung listed by any launch profile is `409 conflict` at the
application layer, and that check with its locks is the only gate: retiring a row satisfies the
foreign keys, which guard only a physical delete.

**Retired rungs** *(Amendment 144, signed 2026-12-28 by the owner, accreleus/quasar#1936, migration 0131)*. The admin `DELETE` sets `retired_at` and keeps the row,
so `sessions.stream_profile_id` never loses its target and an `id` never comes back as a different
rung. Reads that list or edit the catalog, and launch-profile writes, skip rows with a non-NULL
`retired_at`; reads that follow a stored reference (session history, health evaluation,
certification) do not. **No `launch_profile_rungs` row may name a retired rung.** The foreign key's
own `FOR KEY SHARE` lock does not conflict with setting `retired_at`, so a chain write must take a
lock that does (`FOR SHARE`) on the rungs it lists and check `retired_at` under it.

## `launch_profiles` (UI-P4)
> *New table, migration 0036. This is the object a user picks.*

An ordered chain of encode rungs, best first. The launch walks them and takes the first the placed
host can encode and the client can decode, so falling through a rung can change **resolution** as
well as codec. Fall-through happens **at launch only**, never mid-session.

| column | type | notes |
|---|---|---|
| `id` | `TEXT` PK | 0036 preserves the pre-UI-P4 `stream_profiles` ids here (`'1080p60'`, `'high'`, …). That is what keeps the three un-FK'd `TEXT` id columns elsewhere (`sessions.profile_id`, `user_device_profile_history.profile_id`, `host_encoder_certification.profile_id`) meaningful, and what keeps the in-code `conservativeDefaultID = "1080p60"` and the SPT-06 `lowerProfileRung` ladder correct without edit. |
| `display_name` | `TEXT` NOT NULL | picker label. |
| `description` | `TEXT` NOT NULL DEFAULT `''` | operator-facing note shown in the admin list and editor. |
| `visibility` | `TEXT` NOT NULL DEFAULT `'user'` | `CHECK (visibility IN ('user','debug','internal'))`. Same semantics as the pre-UI-P4 `stream_profiles.visibility`, migrated from it. Debug/internal launch profiles are never returned by `GET /v1/me/profiles`. |
| `sort_order` | `INT` NOT NULL DEFAULT `0` | catalog order, highest quality first. Migrated from the parent row's `sort_order`. |
| `transport` | `TEXT` NOT NULL DEFAULT `'default'` | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06; amendment 61, accreleus/quasar#1217, migration 0116, signed off 2026-11-08.)* `CHECK (transport IN ('default','webrtc','webtransport_opt_in','webtransport'))`. Whether this profile's sessions may use WebTransport: as the instance setting `default_transport` says (`default`), never, when the launch asks, or unless the launch asks for WebRTC (`control-api.md` §Transport). 0111 added the column with DEFAULT `'webrtc'`; 0116 makes the default `'default'` and sets every `'webrtc'` row to `'default'`. |
| `pyrowave_mode` | `TEXT` NOT NULL DEFAULT `'off'` | *(Amendment 55, accreleus/quasar#1050; amendment 58, accreleus/quasar#1059, pre-approved 2026-11-07; PyroWave's migration, number taken at landing, 0114 or above.)* `CHECK (pyrowave_mode IN ('off','allow','prefer'))`. Ultra-low latency (PyroWave) for this profile: never, only when the user picks it, or also when Auto's launch-time rule holds (`control-api.md` §Ultra-low latency (PyroWave)). Every existing row reads `off`. Replaces amendment 55's `pyrowave_allowed BOOLEAN`, which is deleted; no build created it. |
| `pyrowave_kbps` | `INT` NULL | *(Amendment 55, accreleus/quasar#1050, pre-approved 2026-11-06; PyroWave's migration, 0114 or above.)* `CHECK (pyrowave_kbps IS NULL OR pyrowave_kbps BETWEEN 50000 AND 1000000)`. The **maximum** PyroWave bitrate in kbit/s, a cap, not a fixed target: a session's target is `min(floor(height_default × fps / 60), pyrowave_kbps ?? 1 000 000)` (`codec-pyrowave.md` §Rate), `height_default` 200 000 / 300 000 / 400 000 for an encoded stream height at launch up to 1080 / up to 1440 / above (`control-api.md` §Ultra-low latency (PyroWave)). NULL = no cap below 1 000 000; the console labels it "Maximum bitrate", blank = automatic by resolution. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | maintained by the shared `set_updated_at()` trigger. |

**Referenced by** `apps.default_profile_id`, `stream_profile_policy.global_default_profile_id` and
`user_profile_preferences.default_profile_id` — the **three** FKs 0036 repoints. Deleting a launch
profile referenced by any of them is `409 conflict` at the application layer.

**The H.264 floor is a write-time rule, not a constraint.** A launch profile must contain at least
one rung whose codec is `h264`. It is enforced in the API (`400 validation_failed`), not by a
`CHECK`, because the rule spans two tables. "And it must be **last**" is a **warning**, not a
rejection: rejecting would make a migrated launch profile whose stored codec order puts h264 first
permanently uneditable, and it would add no safety, because the guarantee is the resolver's
unconditional floor — if no rung survives, the **last h264 rung dispatches bypassing every clamp**,
including its own `hardware_encoder_required`.

## `launch_profile_rungs` (UI-P4)
> *New table, migration 0036. The ordered join. A table, not a `jsonb` column, so the rung
> reference is a real FK with a defined refusal on delete.*

| column | type | notes |
|---|---|---|
| `launch_profile_id` | `TEXT` NOT NULL → `launch_profiles(id)` **ON DELETE CASCADE** | deleting a launch profile takes its rung list with it; the rungs themselves are shared objects and survive. |
| `stream_profile_id` | `TEXT` NOT NULL → `stream_profiles(id)` **ON DELETE RESTRICT** | `RESTRICT`, not `CASCADE`: silently removing a rung from every launch profile that lists it is exactly the kind of quiet quality change this contract exists to prevent. The application layer refuses the delete with `409` first. |
| `position` | `INT` NOT NULL | `CHECK (position > 0)`. **Order is preference**, assigned by the server from the ordered id array the write shape carries; a client never sends positions. |

`PRIMARY KEY (launch_profile_id, position)` and `UNIQUE (launch_profile_id, stream_profile_id)` (a
rung may appear at most once in one launch profile). Indexed on `(stream_profile_id)` for the
delete-in-use check and the admin "Used by" list — Postgres does not auto-index the referencing side
of a FK.

## `app_artwork`
*(UI-P7, migration 0039)* Where an app's artwork came from, which locally cached blobs back it,
and whether an admin has corrected a wrong match. `apps.cover_url` / `apps.hero_url` are the
denormalised render URLs the library reads (so the library query is untouched); **this** table is
what the fetcher and the admin override reason about.

| column | type | notes |
|---|---|---|
| `app_id` | `UUID` PK → `apps(id)` **ON DELETE CASCADE** | artwork is a property *of* the app and has no meaning without it. The cached blobs are content-addressed and shared, so they are **not** deleted by the cascade — an orphan sweep reclaims any blob no row references. |
| `source` | `TEXT` NOT NULL | `CHECK (source IN ('provider','manual','none'))`. `provider` = matched and fetched automatically. `manual` = an admin picked, supplied or uploaded it. **`none` = we looked and there is nothing — a NEGATIVE CACHE and a first-class outcome, not an error.** An app whose `apps.kind` is `'desktop'` **or** `'launcher'` *(Steam library discovery Phase 3 added the second)* is not in a games database and never will be, so recording "no art" is what stops every sweep re-querying a third party for a row that can never match. The Steam client is the sharper case of the two: a games database mis-matches its *name* confidently rather than missing it, which is why `'launcher'` short-circuits rather than being left to the matcher. All three states render correctly; `none` is the gradient tile. |
| `provider` | `TEXT` NOT NULL DEFAULT `''` | which provider produced the match (`'steamgriddb'`). Empty for `manual`/unmatched. |
| `provider_ref` | `TEXT` NOT NULL DEFAULT `''` | the provider's opaque id for the matched title. |
| `matched_name` | `TEXT` NOT NULL DEFAULT `''` | the provider-side title matched. Surfaced in the admin UI so an operator can **see** that "Portal" matched "Portal Knights" rather than reverse-engineering it from the picture. |
| `tile_asset` | `TEXT` NOT NULL DEFAULT `''` | cached blob name, **content-addressed**: `<sha256>.<jpg\|png\|webp>`. Never a remote URL and never a remote-chosen filename — the name is the SHA-256 of the bytes actually stored plus an extension mapped from the **sniffed** content type, so a hostile response cannot pick its own path on disk and path traversal is impossible by construction. Empty = that crop is unavailable. |
| `hero_asset` | `TEXT` NOT NULL DEFAULT `''` | same, for the hero crop. |
| `attribution` | `TEXT` NOT NULL DEFAULT `''` | credit line rendered beside the art when the source asks for one. |
| `locked` | `BOOLEAN` NOT NULL DEFAULT `false` | set by any admin override. The automatic fetcher **never** touches a locked row: fuzzy matching is wrong sometimes, and an operator who fixed a match must not have that fix silently re-broken by the next sweep. |
| `logo_asset` | `TEXT` NOT NULL DEFAULT `''` | *(Amendment 38, #720, migration 0104)* cached blob name for the logo crop, content-addressed like `tile_asset`. Empty = no logo. |
| `icon_asset` | `TEXT` NOT NULL DEFAULT `''` | *(Amendment 38, migration 0104)* the same, for the icon crop. |
| `logo_icon_checked` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 38, migration 0104)* the provider was asked for this record's logo and icon and answered, so empty `logo_asset` / `icon_asset` mean "it has none" rather than "not asked". `false` on every row made before 0104. The sweep's backfill queue (`control-api.md` §Cover artwork, "Logo and icon") is unlocked `source = 'provider'` rows with this `false`. A resolve sets it, unless the logo or icon request failed, which leaves it `false`. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

Partial indexes on `tile_asset` / `hero_asset` *(and, amendment 38, `logo_asset` / `icon_asset`)* (`WHERE <> ''`) serve the orphan sweep's
"enumerate every blob still referenced" direction; the fetcher's own work query is the
anti-join "apps with no row here", already served by the primary key.

**The feature ships dark.** With no provider API key configured the control plane makes no
third-party request, writes no row for a game, and every app keeps `cover_url`/`hero_url` `NULL`
— byte-for-byte the pre-UI-P7 behaviour. The local half (upload, override, clear, serving) works
regardless, because it contacts nothing.

## `hosts`
One row per node agent (P1-A registration). At N=1 there is exactly one. Host-level
capacity (CPU/mem) lives here; GPU capacity is per-row in `gpus`.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | issued by the control plane on first registration; the agent persists/echoes it on reconnect. |
| `node_name` | `TEXT` NOT NULL UNIQUE | stable agent-provided identity (configured name / machine-id) used to map a reconnect to the same row. |
| `node_secret_hash` | `TEXT` NULL | SHA-256 of the per-node credential issued at enrollment (see `agent-api.md`); authenticates reconnects. |
| `status` | `TEXT` NOT NULL DEFAULT `'offline'` | `CHECK (status IN ('online','offline','draining'))`. `draining` = no new sessions, existing ones finish (Phase 3 rolling ops; modeled now). |
| `agent_version` | `TEXT` NULL | last reported. |
| `cpu_cores` | `INT` NULL | last-reported host capacity. |
| `mem_mb` | `INT` NULL | last-reported host capacity. |
| `last_registered_at` | `TIMESTAMPTZ` NULL | |
| `last_heartbeat_at` | `TIMESTAMPTZ` NULL | liveness; `online` requires recent heartbeat. |
| `cpu_model` | `TEXT` NULL | *(host-observability-2, additive)* last-reported CPU marketing name. |
| `storage` | `JSONB` NULL | *(host-observability, additive)* last-reported storage volumes (`agent-api.md` `capacity.host.storage`): array of `{label, path, total_mb, available_mb}`. |
| `effective_settings` | `JSONB` NULL | *(host-observability, additive)* last-reported resolved runtime settings (`agent-api.md` `capacity.effective_settings`): string map, restart-class knobs latched. |
| `codecs` | `JSONB` NULL | *(multi-codec, migration 0031, additive; **reworded by amendment 12, #296**)* last-reported **host codec set** (`agent-api.md` `capacity.codecs`): since amendment 12 the union of the per-GPU codec sets (`gpus.codecs`) over the host's GPUs with `encode_slots_total > 0`, as the agent reports it — the control plane stores the reported value and does not recompute it (it was "the **wire** codec set the host's active encoder path can produce"). It is also what a GPU with `gpus.codecs` NULL inherits. A JSON array subset of `["h264","h265","av1"]`. NULL ⇒ the control plane assumes `['h264']` (an old agent that never reports the field is H.264-only). Keep-if-absent on report (a later `capacity` that omits the key does not clobber the stored value). |
| `readiness` | `JSONB` NULL | *(first-run-experience §S1, migration 0062, additive; amended by amendment 11, #260)* the agent's last-reported host-readiness report (`agent-api.md` `capacity.readiness`): a JSON array of readiness checks `{id, status, summary, remediation}` plus the optional `observed_at` / `source` / `blocks`. **NULL** = no amendment-aware agent has reported yet, distinct from **`[]`** = reported, nothing to say. Keep-if-absent on report, exactly like `storage`/`effective_settings`. The check set is agent-owned — this column stores whatever the agent sends, **verbatim and never re-encoded**, so a field a newer agent adds survives to the console. ~~Never load-bearing.~~ **Since amendment 11 it is the input to the readiness gate** — but the scheduler never parses it: admission reads only the derived `readiness_block_*` columns below and `gpus.readiness_blocked`, which the control plane recomputes from this value whenever it or the host's overrides change. |
| `readiness_reported_at` | `TIMESTAMPTZ` NULL | *(first-run-experience §S1, migration 0062, additive)* when the agent **last reported** `readiness` — stamped on every real report, not only on a change (the shipped behaviour since 0062; the earlier "last changed" wording was wrong). It lets the UI show a report as stale, and since amendment 11 it is the readiness gate's freshness signal: older than the staleness window ⇒ the gate abstains. |
| `readiness_block_host` | `BOOLEAN` NOT NULL DEFAULT `false` | *(amendment 11, migration 0085, additive, **derived**)* true while the stored report has a check with `blocks.scope = "host"`, status `fail`, and no override. Written only by the verdict function, in the same transaction as the `readiness` write or the override change that caused it. Admission excludes the host while it is true **and** the report is fresh. **Not served** — the host body's `readiness_gate` is computed from `readiness` at read time by the same function. |
| `readiness_block_homes` | `BOOLEAN` NOT NULL DEFAULT `false` | *(amendment 11, migration 0085, additive, derived)* as above for `blocks.scope = "homes"`: excludes the host for a launch that would mount a managed home. Not served. |
| `source_commit` | `TEXT` NULL | *(platform-release amendment 1, migration 0074, additive)* the git commit the running **agent binary** was built from, as reported on `register` (`agent-api.md`): 7–40 lowercase hex, stored exactly as sent. **Replaced wholesale on every `register`; absent ⇒ NULL** — deliberately *not* keep-if-absent like `storage`/`codecs`/`readiness`. Those describe hardware an older agent merely fails to re-report; this describes the binary connected right now, so a downgrade to a pre-amendment agent must read as unknown rather than keep a commit nothing is running. |
| `built_at` | `TIMESTAMPTZ` NULL | *(platform-release amendment 1, migration 0074, additive)* when that agent binary was built. Same wholesale-replace rule. |
| `install_mode` | `TEXT` NULL | *(platform-release amendment 1, migration 0074, additive)* `CHECK (install_mode IS NULL OR install_mode IN ('registry','source'))`, **widened by amendment 14 (#353) to `('registry','source','owned')`** — a plain `CHECK` swap, the enum convention above. How this host got its platform images (`CONTEXT.md` "Install mode"): `registry` = pulled published images, `source` = built on the host, `owned` = created and replaced by the machine's recovery actor. A `source` host can be **told** about a platform release but never given one. Same wholesale-replace rule. |
| `updater_present` | `BOOLEAN` NULL | *(platform-release amendment 1, migration 0074, additive)* whether an **updater** sits on this host's stack. **NULL is not `false`**: NULL = no amendment-aware agent has registered (nobody has said), `false` = an agent looked and found none — the first is an old agent, the second a real gap an operator must close, and the release surface reports them differently. Same wholesale-replace rule. *(Amendment 14:)* on an `owned` host, whether its recovery actor answered on the agent socket. |
| `recovery_actor_version` | `TEXT` NULL | *(amendment 14, #353, additive)* the semver the **recovery actor** serving this host's machine reports, as sent on `register` (`agent-api.md`). NULL unless the host is `owned` and reported it. Same wholesale-replace rule as `source_commit`. Compared with the installed control plane's floor (`control-api.md` `below_floor`); never parsed for anything else. **Deliberately unlike `agent_version`** (stored as sent): a reported value that is not `MAJOR.MINOR.PATCH[-prerelease]` is stored NULL, because this column exists only to be ordered. |
| `recovery_actor_source_commit` | `TEXT` NULL | *(amendment 14, additive)* the git commit that recovery actor was built from: 7–40 lowercase hex, stored exactly as sent. What `up_to_date` compares for the actor half of an owned host. Same wholesale-replace rule. |
| `seed_version` | `TEXT` NULL | *(amendment 14, additive)* the version of the **seed** the recovery actor last saw on the machine, opaque, stored as sent. Informational only: nothing is decided on it (ADR 0007). Same wholesale-replace rule. |
| `engine` | `TEXT` NULL | *(amendment 17, RH07 #393, additive)* the **container engine** the host's agent drives, as reported on `register` (`agent-api.md` "Engine facts"): `docker`, `podman`, or another token matching `^[a-z][a-z0-9-]{0,31}$`, stored exactly as sent; the control plane stores NULL for anything else. `CHECK (engine IS NULL OR engine ~ '^[a-z][a-z0-9-]{0,31}$')`. Same wholesale-replace rule as `source_commit`. Informational only: nothing is decided on it. |
| `engine_version` | `TEXT` NULL | *(amendment 17, additive)* the engine's own product version, opaque, 1–64 printable ASCII characters, stored exactly as sent and never parsed; NULL for anything else. `CHECK (engine_version IS NULL OR engine_version ~ '^[!-~]{1,64}$')`. Same wholesale-replace rule. Informational only. |
| `engine_mode` | `TEXT` NULL | *(amendment 17, additive)* `CHECK (engine_mode IS NULL OR engine_mode IN ('rootful','rootless'))`. Whether that engine runs as root on its host. Any other reported value is stored NULL. Same wholesale-replace rule. Informational only: no admission, scheduling or release decision reads it. Not the storage code's "rootless" (a host with no storage root). |
| `transports` | `JSONB` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the agent's last-reported `capacity.transports` (`agent-api.md`), e.g. `["webrtc","webtransport"]`. **Replaced wholesale on every `capacity`; absent ⇒ NULL**, read as `["webrtc"]`. |
| `wt_port` | `INT` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the reported WebTransport listener port (`capacity.webtransport.port`); `CHECK (wt_port IS NULL OR wt_port BETWEEN 1 AND 65535)`. Same wholesale rule. |
| `wt_addresses` | `JSONB` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the reported `capacity.webtransport.addresses`, an array of IP address strings, best first. Same wholesale rule. |
| `wt_certificates` | `JSONB` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the reported `capacity.webtransport.certificates`: an array of at most two `{sha256, not_before, not_after}`, current first. Same wholesale rule. The control plane sends the client the `sha256` of each entry not yet expired. |
| `wt_public_url` | `TEXT` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the admin's WebTransport endpoint override (`PATCH /v1/admin/hosts/{id}/webtransport`): an absolute `https` URL, at most 2048 characters, validated by the API. NULL = none. Written only by the admin; a `capacity` report never touches it. |
| `wt_public_certificate` | `TEXT` NOT NULL DEFAULT `'public'` | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* `CHECK (wt_public_certificate IN ('public','agent'))`. With an override, whether the URL presents a publicly trusted certificate (`public`: no hashes sent) or the agent's own (`agent`: hashes sent). Ignored while `wt_public_url` is NULL. |
| `compat_tools_free_bytes` | `BIGINT` NULL | *(Amendment 56, accreleus/quasar#1066, migration 0113, pre-approved 2026-11-06.)* free space on the agent's tools filesystem from the latest `capacity.compat_tools`; NULL = never reported (no `compat_tools_v1` agent yet). Kept when a report omits the field. |
| `compat_tools_reported_at` | `TIMESTAMPTZ` NULL | *(Amendment 56, migration 0113.)* when `host_compat_tools` and the column above were last replaced. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

### Host status state machine (P3-01)
`hosts.status ∈ {online, offline, draining}`. **Liveness** is connection-derived (the agent's
WebSocket + heartbeats, `agent-api.md`); **`draining`** is an administrative cordon
(`control-api.md` `POST /v1/hosts/{id}/drain`). The scheduler (Phase 3 placement) considers
**only `online`** hosts — `draining` and `offline` are both ineligible for new sessions.

```
                 agent (re)connect + heartbeat
   offline ──────────────────────────────────────▶ online
      ▲                                            ▲   │
      │ agent disconnect /                         │   │ admin drain
      │ heartbeat-miss (from online or draining)   │   ▼
      └──────────────────────────────────────────── draining
                       admin uncordon ─────────────┘
```

| transition | driver | trigger |
|---|---|---|
| `offline → online` | system | agent (re)connects and heartbeats — **unless** the host was `draining` before the drop (see the limitation note) |
| `online → draining` | **admin** | `POST /v1/hosts/{id}/drain` |
| `draining → online` | **admin** | `POST /v1/hosts/{id}/uncordon` (requires the agent connected) |
| `draining → offline` | **admin** | `POST /v1/hosts/{id}/uncordon` while the agent is **not** connected (#11): the cordon is lifted but the host is not schedulable, so it lands where the missed disconnect would have put it and returns `online` on the agent's reconnect |
| `{online, draining} → offline` | system | agent disconnect or heartbeat-miss past threshold (`agent-api.md`) |

- **`draining` is stable, not transient.** A drained host stays `draining` (reachable, still
  heartbeating) until an admin uncordons it or its agent disconnects. It does **not** auto-flip to
  `offline` when its last session ends — auto-flipping would be indistinguishable from a crash and
  would be undone by the next heartbeat.
- **Offline reaping** (the existing frozen failure model — see the session state machine below and
  `agent-api.md` §Reconnection): when a host goes `offline`, its non-terminal sessions are driven to
  `failed` with `state_detail = 'host_lost'` (P3-01) and their reservations released.
  *(Amendment 99, #1697:)* a `stopping` session ends `stopped` instead (failure invariant 3).

> **Known limitation (Phase 3) — drain intent is not preserved across a full agent disconnect.**
> Because `status` is a single column conflating liveness with cordon-intent, a `draining` host
> whose agent disconnects becomes `offline`, and on reconnect returns to `online` (not `draining`) —
> the operator must re-drain. This is benign for short maintenance drains. The **additive** migration
> path (no shape change, exactly the pattern of the signaling-token note below) is a k8s-style
> orthogonal `hosts.cordoned_at TIMESTAMPTZ` column (schedulable ⇔ `status='online' AND cordoned_at
> IS NULL`), deferred until rolling-ops at scale need intent to survive a reconnect.

## `gpus`
Per-GPU capacity — the real resource budget. A `sessions` row reserves against exactly one
GPU. Totals are reported by the agent; **availability is derived** (totals minus the sum of
reservations held by active sessions), so reservations cannot drift from session truth.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | |
| `host_id` | `UUID` NOT NULL → `hosts(id)` ON DELETE CASCADE | |
| `index` | `INT` NOT NULL | GPU index on the host. `UNIQUE (host_id, index)`. |
| `vendor` | `TEXT` NULL | e.g. `'amd'`, `'nvidia'`, `'intel'`. |
| `model` | `TEXT` NULL | |
| `vram_mb_total` | `INT` NOT NULL | reported capacity. |
| `encode_slots_total` | `INT` NOT NULL | concurrent encode-session cap (NVENC/VCN limit). |
| `render_node` | `TEXT` NULL | *(host-observability-2, additive)* stable by-path render-node device path (`agent-api.md` `gpus[].render_node`). |
| `driver_identity` | `TEXT` NULL | *(#144, migration 0078)* opaque fingerprint of this GPU's driver/encode stack, as reported in `agent-api.md` `capacity.gpus[].driver_identity`. **NULL means unknown**, never "no driver". Replaced wholesale with the reported GPU set. Read at launch and stamped onto each `host_encoder_certification` row written for this GPU. |
| `codecs` | `JSONB` NULL | *(amendment 12, #296, migration 0086, additive)* the **GPU codec set** as reported in `agent-api.md` `capacity.gpus[].codecs`: a JSON array subset of `["h264","h265","av1"]`, `h264` always present on a usable GPU. **NULL ⇒ inherit `hosts.codecs`** (and a host with that NULL too is h264-only) — which is what every row existing when 0086 runs, and every row written from an older agent's report, holds, so no backfill is needed and a fleet of older agents behaves exactly as before. *(Amendment 55, accreleus/quasar#1050.)* The array may also hold `"pyrowave"` (a passing PyroWave codec probe, `agent-api.md` `capacity`); so may `hosts.codecs`. No migration: the columns are JSONB with no `CHECK`. Written **wholesale with the GPU row** on each `capacity` upsert, like `render_node` and `driver_identity`: a report that omits it stores NULL, with no keep-if-absent rule. Every read that needs a GPU's set (the placement codec constraint and preference, the `GET /v1/me/profiles` union, `GET /v1/hosts/{id}/gpus`) resolves the GPU→host inheritance the same way. Only the launch-side reads apply the final `['h264']` fallback for a GPU whose host never reported either; the admin GPU list serves `null` in that case (`openapi.yaml` `GPUAvailability.codecs`), because "never reported" and "reported h264 only" need different operator advice. |
| `readiness_blocked` | `BOOLEAN` NOT NULL DEFAULT `false` | *(amendment 11, #260, migration 0085, additive, **derived**)* true while the host's stored readiness report has a check with `blocks.scope = "gpu"`, `blocks.gpu_index` = this GPU's `index`, status `fail`, and no override. Written only by the verdict function together with `hosts.readiness_block_*`; admission excludes the GPU while it is true **and** the host's `readiness_reported_at` is fresh. A GPU index the report names but the host does not have is ignored. Not served. |
| `vram_mb_used` | `INT` NULL | *(#383, migration 0033)* last live sample from the agent heartbeat. **NULL means unknown** — never sampled, never reported, or the sample failed plausibility validation. NULL is not zero. |
| `vram_mb_free` | `INT` NULL | *(#383)* as above. This is the figure the admission veto reads. |
| `vram_sampled_at` | `TIMESTAMPTZ` NULL | *(#383)* when the control plane **ingested** the sample — its own clock, never the agent's. The debit below compares it against `sessions.started_at`, which is also DB time; mixing clocks would silently disable the debit. A sample older than the server's freshness window is treated as unknown. |
| `vram_sample_agent_ms` | `BIGINT` NULL | *(#383)* the agent's own `ts_unix_ms` for the sample. Used **only** as a monotonicity guard so a displaced (zombie) websocket cannot overwrite a fresh sample with pre-restart data. Not a time source. |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | |

**Availability (derived, not stored):**
```sql
-- encode slots free on a GPU -- the reservation dimension:
encode_slots_total - COALESCE(SUM(s.reserved_encode_slots) FILTER (WHERE s.gpu_id = g.id AND s.state IN ('assigned','starting','running','stopping')), 0)
```
The scheduler reserves and checks this transactionally (`SELECT ... FOR UPDATE` on the `gpus`
row, see P1-8) so two launches cannot oversubscribe. At N=1 the check always passes; the code
path is real.

**Live VRAM (sampled, not derived)** *(#383)*. `vram_mb_free` is a measurement, not an
accounting identity, and it is **not** a reservation — it cannot be, since nothing caps a
session's VRAM. Admission applies it as an advisory veto with an in-flight debit for sessions
whose allocation the sample cannot yet show:

```sql
-- a GPU is vetoed only when the sample is fresh, the pool is meaningful, and:
vram_mb_free - (in-flight sessions on this GPU) * <inflight estimate> < <min free floor>
```

In-flight means `state IN ('assigned','starting','running','stopping')` with `started_at` null
or newer than the sample minus one freshness window. Note this state set intentionally differs
from the reservation set above: a `stopping` pipeline still holds Vulkan image refs, so it holds
memory even though it no longer holds a reservation. Residency and reservation are different
questions.

The declared-VRAM availability formula that used to live here (`vram_mb_total − Σ
reserved_vram_mb`) is **removed** — see the deprecation notes on `apps.default_vram_mb` and
`sessions.reserved_vram_mb`.

## `sessions`
The central unit: a scheduled, resource-reserved, lifecycle-tracked stream. Created by
P1-B `/sessions` (launch), placed by the scheduler, run by the agent (P1-A), connected via
signaling (P1-D).

> **Amendment 31 — `sessions.device_id` is read at launch, not only shown (#203), doc-only,
> signed off by the operator 2026-10-13.** One cell's description, below. No column, type,
> constraint, default or migration changes, no API shape changes, and **`agent-api.md` is
> byte-identical**. The cell called the column a read-only linkage for showing and ending a
> device's live session. Since accreleus/quasar#203 the control plane also reads it: rung
> resolution uses the launching device's probe and decode-failure history, and the session's
> decode outcomes are recorded under that device.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | session id, used across all four contracts. |
| `user_id` | `UUID` NOT NULL → `users(id)` | owner. |
| `device_id` | `UUID` NULL → `user_devices(id)` ON DELETE SET NULL | *(LP-SEC-01, migration 0020, optional)* the device that launched the session, so the account UI can show/end a device's live session. *(Amendment 31, #203)* The control plane also reads it at launch, so that rung resolution uses that device's capability probe (`user_devices.capabilities`) and decode-failure history (`user_device_profile_history`), and it records the session's decode outcomes under that device. NULL = unknown (legacy / no `device_key` declared): rung resolution then reads the account's most recently seen device, and outcomes are recorded under the `device_key` the client reports in its health samples. **Not an authorization input; does not change scheduling, the session state machine, or the agent wire.** Ending it is the existing `DELETE /v1/sessions/{id}` (owner-or-admin). |
| `app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | what's launched. *(admin-delete erratum, migration 0014: was no-cascade.* Deleting an app — refused while any non-terminal session references it — cascades that app's **terminal** session history away.) |
| `host_id` | `UUID` NULL → `hosts(id)` **ON DELETE CASCADE** | set on assign; NULL while `pending`. *(admin-delete erratum, migration 0014: was no-cascade.* Forgetting a host — refused while online or holding a non-terminal session — cascades that host's terminal session history away; NULL rows unaffected.)* |
| `gpu_id` | `UUID` NULL → `gpus(id)` | set on assign; the reserved GPU. |
| `state` | `TEXT` NOT NULL DEFAULT `'pending'` | `CHECK (state IN ('pending','assigned','starting','running','stopping','stopped','failed'))`. See state machine below. |
| `state_detail` | `TEXT` NULL | human-readable substate / progress. |
| `error_message` | `TEXT` NULL | populated on `failed`. |
| `failure_code` | `TEXT` NULL | *(first-run-experience §S5, migration 0062, additive)* machine-readable classification of a terminal failure, sent by the agent as `session_state.reason_code` (`agent-api.md`). Defined values: `'app_exited_early'`; *(amendment 108)* `'app_never_presented'` and `'answer_rejected'`, written in the same transaction as the terminal transition. *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* And `'client_never_connected'` (`control-api.md` §Session lifecycle fields). An open string. Sits **beside** `error_message` rather than replacing it: `error_message` is operator prose that may be rewritten freely, while this is the stable key the UI branches on. NULL for every failure that carries no classification, and for every non-failed session. *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* Also `'library_drive_unsupported'`, written by the control plane alone when a session that carries a library drive is on a host that does not support drives, and `'library_drive_unavailable'`, written by the control plane from the agent's `reason_code` (accepted only for a session whose `library_drives` is not empty, and only with the `failed` it commits) or when the scheduled set cannot be read back; an agent classification outside those conditions is discarded and writes nothing here (`control-api.md` §Library drives, "At launch"). |
| `app_log_tail` | `TEXT` NULL | *(first-run-experience §S5, migration 0062, additive)* the app container's own captured log tail (newline-joined, oldest first, ~100 lines bound), sent by the agent as `session_state.app_log_tail`. Its own column because it cannot share `error_message` — that field renders inline as a one-line reason everywhere it appears, and a hundred lines of Steam output pasted into it would wreck every existing surface. App containers run `--rm`, so these lines are otherwise unrecoverable once the daemon reaps the container (#463) — this column is the only surviving copy. NULL unless a failure warranted capturing it. |
| `stop_reason` | `TEXT` NULL | *(amendment 24 #516, migration 0101, additive)* the `session_stop` reason (`agent-api.md`) the control plane recorded in the write that moved the session to `stopping`. Written once: a later stop of the same session keeps the first reason. NULL when the control plane never stopped the session through that path (live, `failed`, a session the reaper failed). *(Amendment 99, #1697:)* a `stopping` session the host-loss reaper ends `stopped` keeps the reason it had. Unconstrained text, and **not served as is**: `control-api.md` §`stop_reason` exposes only its closed set and reads every other value as `null`. *(Amendment 39, #759:)* also `parked_expired`, `parked_evicted` and `parked_superseded` on parked rows, and `runtime_released`, written with the `stopped` of a play session whose held runtime the control plane released; the launch path reads it, as it reads a holder whose adopting row (`adopt_session_id`) ended unadopted, to answer `503` while that runtime's cleanup proof is pending (`control-api.md` §Warm Steam, "Park on exit"). `runtime_released` is the one exception to "written once": it replaces any earlier reason except `entitlement_revoked` (the only served one), because a user stop can race the game exit. *(Amendment 108:)* **deprecated** in favour of `end_reason`; kept, written and served unchanged. |
| `end_reason` | `TEXT` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* `CHECK (end_reason IN ('user_stopped','admin_stopped','entitlement_revoked','host_draining','host_lost','start_timed_out','session_lost','launch_failed','signaling_failed','stream_unsustainable','game_exited','app_exited','idle_timeout','client_disconnected','agent_restarted','other'))`. Why the session ended (`control-api.md` §Session lifecycle fields). Control-plane written: set in the write that moves the row to `stopping`, or in its terminal transition when it skips `stopping`, only while NULL (first writer wins; the reaper, a stop route and an agent report all use `end_reason IS NULL` as the guard). NULL on a live row and on every row that ended before 0122 (served as `other`). |
| `generation` | `INT` NOT NULL DEFAULT `1` | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* `CHECK (generation >= 1)`. Control-plane written: incremented in the write that commits a swap (the one that moves `app_id`). |
| `swap_id` | `UUID` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* the `swap_id` of the last **committed** swap; NULL before the first. Control-plane written, in the commit write. The fence a stored `agent_lifecycle` snapshot is compared with. |
| `last_swap` | `JSONB` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* `{swap_id, target_app_id, outcome, generation}` of the latest accepted swap, as served. Control-plane written only: at acceptance (`outcome` `in_progress`, in the write that sets `state_detail = 'swapping'`) and at resolution. |
| `agent_lifecycle` | `JSONB` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* the last accepted `session_lifecycle` snapshot (`agent-api.md`), stored whole with its `swap_id` stamp and the writing connection's epoch; only a snapshot stamped with the committed `swap_id` is stored. **Written only by the agent path**, fenced to the current authenticated connection of the session's host; never by any control-plane timer or route. NULL until the first snapshot and for every older agent. |
| `reveal_reason` | `TEXT` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* the reveal latch for the current generation: non-NULL = `ready_to_reveal` is latched open, with the served `reveal_reason`. Control-plane written: set once per generation, cleared in the write that commits a swap (unless that commit itself opens the reveal, as a container-swap commit does for an agent without `session_lifecycle_v1`). The migration sets it to `'legacy'` on every play row already `running`; parked rows have no reveal and stay NULL. |
| `reveal_deadline_at` | `TIMESTAMPTZ` NULL | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* when the reveal backstop opens the current generation (180 s after launch and after each committed swap). Control-plane written. |
| `revision` | `BIGINT` NOT NULL DEFAULT `1` | *(Amendment 108, accreleus/quasar-protocol#87, migration 0122 or the next free number.)* the served `revision`. Bumped by a `BEFORE UPDATE` trigger on every row update; a change with no row write of its own (agent connect or disconnect, external display state, capability, a deadline passing) bumps it with a one-column write. Never written by the agent path except through that trigger. |
| `idempotency_key` | `TEXT` NULL | *(Amendment 120, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1866, migration 0126 or the next free number.)* the `Idempotency-Key` the launch request carried (`control-api.md` §Launch idempotency key), as sent: 16 to 64 characters from `A-Za-z0-9_-`, validated by the control plane before it is written. NULL for a session launched without one, which is every row before the migration, every parked session and every session the control plane makes for itself. Written once, in the INSERT; never updated. Nothing removes session rows by age: a row, and its key with it, goes only when its user, app or host is deleted (the cascades of migrations 0007 and 0014). Served as the session's `idempotency_key`. `sessions_user_idempotency_key_uniq` (unique, on `(user_id, idempotency_key) WHERE idempotency_key IS NOT NULL`) is what makes one user's key name at most one session, in any state: the launch looks the key up under the per-user launch lock and answers a repeat from the row it finds, and the index is the guarantee behind that read. |
| `idempotency_request_hash` | `BYTEA` NULL | *(Amendment 120, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1866, same migration.)* SHA-256 of the launch request body in the control plane's canonical form, written with `idempotency_key` and NULL exactly when it is. Compared on a repeat to tell the same launch (`200`) from a different one (`409 idempotency_key_reused`). Never served. The canonical form is the control plane's own and is not part of this contract; it only has to equate the bodies `control-api.md` calls the same launch. |
| `teardown_held` | `BOOLEAN` NOT NULL DEFAULT false | *(Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1880, migration 0129.)* True on a `stopping` session the control plane ended without its host's report (at the teardown bound, or by amendment 99's reaper), until a heartbeat of that host no longer lists it or the host reports its end (`control-api.md` §Session lifecycle fields, "The teardown bound"). Only ever true on a terminal row. Placement skips a GPU that has one, and the home guard refuses a launch on its home. Served only as the admin GPU read's `teardown_holds`. Partial index `sessions_teardown_held_idx (host_id) WHERE teardown_held`. |
| `home_seed` | `JSONB` NULL | *(RH05 #344, migration 0093)* actual initial Steam managed-home seeding outcome from an authenticated `session_state`. Exact object `{mode,reason}` only: `reflink/seeded`, `copy/seeded`, `existing/existing_home`, or `cold` paired with `template_unavailable`, `source_disabled`, `host_templates_disabled`, `host_setting_invalid`, `policy_unavailable`, `storage_unavailable`, `clone_failed` or `policy_changed`. NULL means no accepted evidence, never inferred cold. First accepted outcome wins; swaps leave it unchanged. No path, user identifier, image ref, command output or free text. Only `reflink/seeded` proves reflink storage saving. |
| `kind` | `TEXT` NOT NULL DEFAULT `'play'` | *(Amendment 39, #759, migration 0105)* `CHECK (kind IN ('play','parked'))`. `play` = a session someone launched to play, which is every row before 0105. `parked` = a warm Steam: the user's Steam parent app running `-silent` with no viewer, holding a normal reservation (`control-api.md` §Warm Steam). Every user-facing read and count leaves `parked` rows out (the user's session list and per-session routes, play history, highlights, the per-user quota, `AdminApp.sessions_30d`); admin reads and the reservation sum include them. Served as `Session.kind`. |
| `parked_until` | `TIMESTAMPTZ` NULL | *(Amendment 39, #759, migration 0105)* when a parked session expires: set to now plus `instance_settings.steam_warm_idle_minutes` at creation and by each library heartbeat. The `session.parked_expire` job stops a parked row past it. `NULL` on every play row. Not served. |
| `launch_progress` | `JSONB` NULL | *(Amendment 39, #759, migration 0105)* the agent's last accepted `session_state.launch_progress` (`agent-api.md`), exactly `{"step":"shaders","percent":<integer 0–100>}`; validated by the control plane, not by a CHECK. Written only while the session is `running` with `state_detail = 'app booting'`, and cleared (`NULL`) when the detail leaves `app booting`. Served as `Session.launch_progress`. |
| `adopt_session_id` | `UUID` NULL | *(Amendment 39, #759, migration 0105)* the session whose runtime this one adopts: the parked id on a claim's play row, the ended play id on a parked row made by a park on exit. Partial unique index `sessions_one_adopter`: at most one row adopts a runtime. No foreign key. The managed-home hold stays on that id until this row's first non-terminal agent report, or passes to this row on that id's cleanup proof while this row is live or, *(Amendment 127, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1654)*, while its `adopter_stop_pending` is true (`control-api.md` §Warm Steam, "Claim"). *(Amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#29 item 14)* Set to `NULL` when that id's cleanup proof passes the hold to this row while this row is live: the agent built this session fresh, so it adopts nothing, and a park on exit then takes this row's own `width`, `height` and `fps`. `NULL` on every other row. Not served. |
| `adopter_stop_pending` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 127, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1654, migration 0131 or the next free number.)* `true` = this row still had `adopt_session_id` set when it ended, ended without reaching `running`, and that end was not its own cleanup proof, so its agent may still be building or stopping an app under this id. Set in the same write that ends the row, except where that end is a launch failure before the control plane had the agent's acceptance of `session_assign`, or (an agent without `terminal_home_cleanup_v1`) ends a stopped launch the agent never started. Every other write that ends such a row sets it, even when `session_start` was never sent: for example a failed start dispatch, the start watchdog, a host-loss or reconnect reap. A proof applied before the ending write does not prevent the mark; if the hold then passes to this row, the next cleanup reconcile's `session_stop` brings the proof again (`agent-api.md`, a repeated `session_stop` for a retired ID). Cleared only by this row's own qualified cleanup proof from its host. Deleting the host deletes this row and its mark (`ON DELETE CASCADE`); a hold that had passed to it stays on the claim, like any hold on a deleted host, for the audited repair (accreleus/quasar#347). No time limit; the launch answer still changes to `409 home_conflict` after 2 minutes (`control-api.md` §Warm Steam, "Claim"). While true, the cleanup proof of the runtime named by `adopt_session_id` passes the managed-home hold that runtime still has to this row instead of releasing it. Not served. |
| `park_on_end` | `BOOLEAN` NOT NULL DEFAULT `true` | *(Amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#29 item 22, accreleus/quasar#1171, migration 0114)* Whether this play session's runtime may be parked when its game exits (`control-api.md` §Park on exit). Set to `false` on every live play session by a change to the effective compatibility-tool mapping, in that write's transaction (`control-api.md` §Compatibility tools, "Hot Loading"); never set back. Not read on a parked row. Not served. |
| `shared_home_app_id` | `UUID` NULL → `apps(id)` **ON DELETE SET NULL** | *(Amendment 53, #1001, migration 0110, signed off 2026-10-31.)* the Steam app whose home this session also mounts; `NULL` = none. Written by the placement transaction, under the per-user lock, and *(amendment 60, accreleus/quasar#1006, signed off 2026-11-08)* by a swap's commit, under the session row lock, when the agent reports the swap complete: the target's shared home, or `NULL` for a target that shares nothing. Otherwise only the FK sets it to `NULL`, when the Steam app is deleted, which is refused while the session is live. **Every storage-keyed in-use guard counts it**: a live session holds `parent_app_id ?? id` of its app **and** this app's home (the single-writer launch and swap guard, whose self-exclusion on a swap never covers this home; the home-tombstone guard; claim release; the GC claim cleanup; app delete). Partial index `sessions_shared_home_live_idx ON sessions (user_id, shared_home_app_id) WHERE shared_home_app_id IS NOT NULL AND state NOT IN ('stopped','failed')`. |
| `transport` | `TEXT` NOT NULL DEFAULT `'webrtc'` | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* `CHECK (transport IN ('webrtc','webtransport'))`. The transport the stream plan chose at launch (`control-api.md` §Transport), sent as `session_assign.transport`. Written once, by the launch; a swap keeps it. Every earlier row reads `webrtc`. Served as `Session.transport`. |
| `transport_reason` | `TEXT` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* why a wanted WebTransport was not chosen (`profile_disallows`, *(amendment 61)* `instance_default_disallows`, `host_no_endpoint`, `device_no_webtransport`, `device_no_webcodecs`, *(amendment 78)* `codec_unsupported_on_transport` and `device_no_webgpu`; an open string), written with `transport`. NULL when WebTransport was chosen or never wanted. Served as `Session.transport_reason`. |
| `transport_fallback_reason` | `TEXT` NULL | *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* the reason in the latest `transport.fallback` trace event the client posted while the session was non-terminal, `^[a-z0-9_]{1,64}$`, validated by the API. Observability only: nothing reads it to decide anything. Served as `Session.transport_fallback_reason`. |
| `pyrowave` | `JSONB` NULL | *(Amendment 55, accreleus/quasar#1050, pre-approved 2026-11-06; amendment 58 adds `choice` and `auto_reason`; PyroWave's migration, 0114 or above.)* The session's PyroWave record, served as `Session.pyrowave` (shape: `control-api.md` §The session's `pyrowave`): `{allowed, reason, wanted, choice, auto_reason, active, used, target_kbps, switch_reason}`. Written whole at launch by the stream plan (`allowed`, `reason`, `wanted`, `choice`, `auto_reason`, `target_kbps`); `wanted`, `active`, `used` and `switch_reason` are then updated from the agent's `codec.switched` trace events while the session is non-terminal. NULL for every earlier row. **Observability and UI state only**: the agent holds the live state, and nothing in scheduling, admission or the stream plan reads this back. JSONB rather than columns for the reason `codec_decision` gives: read only whole, with its row, never queried by its contents. No `CHECK` on the shape. `codec` above never holds `pyrowave`: it stays the session's standard codec. |
| `pyrowave_slot` | `BOOLEAN` NOT NULL DEFAULT `false` | *(Amendment 58, accreleus/quasar#1059, pre-approved 2026-11-07; PyroWave's migration, 0114 or above.)* Whether the session holds one of its GPU's PyroWave slots (`control-api.md` §The PyroWave ceiling). **A reservation, read by scheduling**, unlike `pyrowave` above: set true by the scheduling transaction, in the same insert, while it holds the picked GPU's row `FOR UPDATE` (host row first) and has counted the GPU's sessions with it true in the **active set**, `state IN ('assigned','starting','running','stopping')` (the encode-slot reservation's set, `gpus` above), below `instance_settings.pyrowave_max_per_gpu`; cleared by the stream plan's write when the session ends up not allowed or not wanted, and *(Amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#29 item 21)* by the write that records a step-down that clears `wanted` (`control-api.md` §The PyroWave ceiling). A launch inserts its row in `assigned`, so it counts at once. A claim of a parked session (Hot Loading) takes the slot in its own transaction, locking session row → host row → GPU row. A session outside the active set never counts, so the slot needs no clearing at stop. **No new index**: the count reads one GPU's active rows through the existing partial index `sessions_active_gpu_idx (gpu_id) WHERE state IN ('assigned','starting','running','stopping')` and filters `pyrowave_slot` on them; there are at most that GPU's `encode_slots_total` such rows, the same rows the encode-slot sum in the same transaction already reads, so a narrower `(gpu_id) WHERE pyrowave_slot AND state IN (…)` index would save nothing measurable. Every existing row reads `false`. |
| `compat_tool_names` | `TEXT[]` NULL | *(Amendment 56, accreleus/quasar#1066, migration 0113, pre-approved 2026-11-06.)* The GE Steam names in `session_assign.compat_tools.mount`: the enabled tools installed on its host at assign, which the agent mounted. NULL when no `compat_tools` was sent. *(Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911)* A session that adopts a runtime holds the names copied from the session it adopts instead, until `adopt_session_id` is set to `NULL` on that session's cleanup proof; the same write takes them from `compat_tool_names_sent`. Two writes change them while it is still set, also from a `compat_tool_names_sent`: that proof, when the session it adopts had itself adopted the runtime the proof is for (from the adopted session's), and a park on exit that ends this session after a proof that could not be applied (from its own). Read by the parked-session claim check and by `force-remove`'s stop step to find the sessions that mount a tool, through `sessions_compat_tool_names_live_idx` (`CREATE INDEX … ON sessions USING GIN (compat_tool_names) WHERE state NOT IN ('stopped','failed')`) (`control-api.md` §Compatibility tools). |
| `compat_mapping_revision` | `BIGINT` NULL | *(Amendment 90, accreleus/quasar#1555, migration 0118, 2026-11-18, erratum.)* The highest `compat_tool_mappings.revision` the launch's compat-tool assign read, written with `compat_tool_names` in the same transaction; a Hot Loading adoption copies it with them. *(Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911)* A fresh build takes `compat_mapping_revision_sent`, with the names. The swap guard admits a mapped GE tool only when the mapping's `revision` is ≤ this (`control-api.md` §Compatibility tools, "Placement"). NULL for every session from before 0118 and for one that was sent no `compat_tools`: such a session carries no mapping, so a swap into a game with a GE mapping is refused. |
| `compat_tool_names_sent` | `TEXT[]` NULL | *(Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911)* Migration 0133. The names in `session_assign.compat_tools.mount` as last prepared for this session, written just before that assign is sent, on every session. Read only while `adopt_session_id` is set, and by the cleanup proof that clears it: what the session mounts if its agent built it fresh. NULL when no `compat_tools` was sent, and for every session from before 0133. |
| `compat_mapping_revision_sent` | `BIGINT` NULL | *(Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911)* Migration 0133. The mapping revision read with `compat_tool_names_sent`, written and used with it. NULL under the same conditions. |
| `library_drives` | `JSONB` NULL | *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* The session's **scheduled set** of library drives (`control-api.md` §Library drives, "At launch"): an array, in `container_path` order, of complete descriptors `{ "id", "host_path", "folder", "container_path", "created" }`, at most 4. NULL when the session carries none; `[]` is never written. Written once, by the transaction that schedules the row, whether or not the session is then dispatched: a launch computes it, and a claim or a park copies the set of the runtime it adopts with every `created` `true`; **no later write changes it**, and a swap never does. Every `session_assign` of the row sends exactly it. **It is the authority after scheduling**: dispatch, a repeat, an adoption and a replacement container use it as recorded and consult no `library_drives`, `library_drive_assignments` or `library_drive_folders` row to reconstruct it (the host's reserved roots are still read live for every command), so retiring or releasing a drive, or detaching a folder, changes nothing for the row. No foreign key and no index: it is read only with its own row. It holds a host path, so it is **served on no session read shape and in no diagnostic export.** |
| `mount_sources` | `TEXT[]` NULL | *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* The host paths this session's runtime was told to mount: the source of every `app.mounts` entry of its `session_assign` and of every admitted `session_swap_app`, each cleaned (repeated `/`, `.` components and a trailing `/` removed). A library drive's folder is not an `app.mounts` entry and is not listed. **Who writes it:** the scheduling transaction writes the sources known then, for every session, with or without a drive; a source resolved only at dispatch (the managed home's) is appended by that dispatch transaction before the command is enqueued; the transaction that admits a swap appends the target's sources; a claim or a park starts from a copy of the adopted row's array, and stays NULL when that array is NULL, because the runtime it adopts keeps those mounts. Entries are only ever added: nothing shortens or clears the array, and a terminal row keeps it. `'{}'` means the session was scheduled and mounts nothing; NULL means that the row, or a row whose runtime it adopted, predates the migration, so what it mounts is unknown. **Who reads it:** only a `POST` of a library drive, *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* or a `PATCH` that adds an alias, which locks the host's row and is refused while a session on that host whose runtime's cleanup is not proven (a non-terminal session, an ended one with `teardown_held` or `adopter_stop_pending` true, or the historical session of an unresolved managed-home cleanup hold) lists a source that overlaps the new root or alias; **NULL counts as overlapping, and so does a hold whose session row is missing** (`control-api.md` §Library drives, "Reserved roots", rule 2). No index. It holds host paths, so it is **served on no session read shape and in no diagnostic export.** |
| **launch params** | | drive the P1-5 pipeline; default from `apps` then overridable per launch. |
| `width` | `INT` NOT NULL | |
| `height` | `INT` NOT NULL | |
| `fps` | `INT` NOT NULL | |
| `bitrate_kbps` | `INT` NOT NULL | |
| `h264_profile` | `TEXT` NOT NULL DEFAULT `'constrained-baseline'` | `CHECK (h264_profile IN ('constrained-baseline','main','high'))`. P1-11 negotiates this up; the Phase-0 floor is the default. Applies to the `h264` codec only (see `codec`). |
| `codec` | `TEXT` NOT NULL DEFAULT `'h264'` | *(multi-codec, migration 0031)* `CHECK (codec IN ('h264','h265','av1'))`. The single video codec resolved server-side at launch (profile preference, clamped by host encoder + device decode + decode-failure history; guaranteed h264 floor) and sent to the agent in `session_assign.stream.codec` (`agent-api.md`). WIRE vocabulary: `h265` is HEVC (the in-code profile catalog's `hevc` maps to it in one place). Default `'h264'` so every pre-multi-codec / legacy / tier / override launch is unchanged. `h264_profile` above is meaningful only when this is `'h264'`. |
| `mic` | `BOOLEAN` NOT NULL DEFAULT `false` | *(microphone capture amendment, migration 0049, additive)* the **granted** microphone state for this session (launch request `mic:true` ∧ `instance_settings.mic_capture_enabled`). Sent to the agent as `session_assign.stream.mic` and reported on every session `stream` body. Default `false` — every pre-amendment row and every non-mic launch is unchanged. |
| `profile_id` | `TEXT` NULL | AS10-03: the profile id this session was launched from (e.g. `'1080p60'`); NULL for a legacy/tier/override launch. The `width`/`height`/`fps`/`bitrate_kbps`/`h264_profile` columns carry the resolved concrete values. **Not FK-constrained**, deliberately: terminal session history must survive a profile being deleted. *(UI-P4: this is now a **launch profile** id — the user's pick, or the one the server resolved when none was named *(wording corrected by Amendment 129, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*. The rung it resolved to is `stream_profile_id` below. The pre-UI-P4 note claiming "the profile catalog is an in-code table, not a DB table" was already stale: migration 0015 created `stream_profiles`.)* |
| `stream_profile_id` | `TEXT` NULL → `stream_profiles(id)` | *(UI-P4, migration 0036)* the **rung** this session resolved to (e.g. `'1080p60-h264'`); NULL for every pre-0036 session and for any legacy/tier/override/console launch. `profile_id` answers *which launch profile was launched*, this answers *what did they get* — and because a rung carries its own resolution, the two can legitimately disagree about width, height, fps and bitrate. The `width`/`height`/`fps`/`bitrate_kbps`/`h264_profile`/`codec` columns remain the truth for the running session; this records which catalog row produced them. It is also the column the ABR floor and the AS10-06 stream-health evaluation must read, **not** `profile_id` (the health evaluation reads it only for a `session_metrics` sample that carries no `abr_floor_kbps`, amendment 75) — reading the floor off the launch profile works only while every rung inherits its parent's floor unchanged, and silently reads the wrong number the first time an admin tunes a per-rung bitrate, which is the entire point of the restructure. |
| `codec_decision` | `JSONB` NULL | *(UI-P6, migration 0038)* **how** the rung/codec above was resolved: every rung walked in position order, the clamp that rejected each (`host_encoder`/`client_decode`/`decode_height`/`decode_history`/`hardware_encoder`/`unknown_codec`), and whether the dispatched rung won on merit, was forced by an operator override, or is the unconditional h264 floor. Shape and the three-outcomes rule: `control-api.md` §Codec decision. NULL for every pre-0038 session and for any launch that walked no rung chain. **Observability only** — nothing in scheduling, admission, rung resolution or the agent wire reads it back. Written exactly once, in the single post-placement stream update that already persists the resolved values, so the two can never disagree. **A `JSONB` column rather than a child table** deliberately: the document is written once, never updated, never queried *by* its contents, and only ever read back whole with its session row, so a child table would buy queryability nobody needs and cost a join on the session read path. The rung ids inside are frozen text, not foreign keys — the record must survive the rung being retired, because it states what was true at launch. No `CHECK` on the shape: Postgres could validate structure but not meaning, and a malformed diagnostic must never fail the write carrying the resolved stream values. |
| `negotiated_codec` | `TEXT` NULL | *(UI-P6, migration 0038)* the wire codec the **client** reports it is actually decoding (`getStats()` mimeType, normalised at ingest via `POST /v1/sessions/{id}/stats` `codec_mime_type`). Sits beside `codec` — what the **server** resolved — so an operator can spot a silent fallback or a mis-negotiated m-line. A per-**session** fact, not a time series, which is why it is here and not in `session_metrics`: that dictionary is numeric by contract, and a string that changes at most once per session does not belong in a per-sample series pruned on a rolling window. **Deliberately NOT constrained to the `codec` CHECK set**: it records what the receiver said, including a codec the server never resolves (`vp9`), and that disagreement is the loudest signal this column exists to surface. Length and character set are bounded in Go at ingest — untrusted client input. Written only when the value changes and only while the session is non-terminal, so a late flush from a torn-down client cannot rewrite history. |
| **reservation** | | what was reserved on assign. |
| `reserved_vram_mb` | `INT` NOT NULL DEFAULT `0` | **DEPRECATED (#383)** — written as `0` for sessions created after the live-VRAM change; historical rows keep their values. Encode slots are now the only reservation dimension. |
| `reserved_encode_slots` | `INT` NOT NULL DEFAULT `0` | |
| **timestamps** | | |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `assigned_at` | `TIMESTAMPTZ` NULL | |
| `started_at` | `TIMESTAMPTZ` NULL | entered `running`. |
| `ended_at` | `TIMESTAMPTZ` NULL | entered `stopped`/`failed`. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | bumped on every state change. |

Indexes: `(user_id, created_at DESC)` for a user's session list; `(host_id)` and `(gpu_id)`
for the availability sums; partial index `(gpu_id) WHERE state IN ('assigned','starting','running','stopping')`
to make the reservation sum cheap. *(Amendment 39, #759, migration 0105)* **Partial unique index
`sessions_one_parked_per_user` ON `(user_id) WHERE kind = 'parked' AND state IN
('pending','assigned','starting','running','stopping')`**: at most one parked, non-terminal
session per user. It includes `stopping`, because a parked Steam that is shutting down still
holds the user's home. This is what makes two concurrent heartbeats, or a heartbeat racing a park
on exit, unable to leave a user with two warm Steams.

## `session_tokens`
Repeatable issuance with single-use consumption for launch and mid-session reconnection.

```sql
CREATE TABLE session_tokens (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id   UUID NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    token_hash   TEXT NOT NULL UNIQUE,
    expires_at   TIMESTAMPTZ NOT NULL,
    consumed_at  TIMESTAMPTZ,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX session_tokens_session_created_idx
    ON session_tokens (session_id, created_at DESC);
```

Every token remains hashed, short-lived, and atomically single-use. Expired rows may be deleted by
normal maintenance. The legacy three token columns on `sessions` are migrated into this table and
then removed.

*(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100; no DDL change, no migration.)*
`created_at` is the mint order of a session's signaling tokens (`signaling-transport-failed.md` §0).
Each mint of a signaling token writes a value greater than every `created_at` the session already has: `now()`, or the
largest one plus a microsecond when the clock has not passed it. Mints that overlap may write equal
values. Rows from before this amendment keep the `now()` they were given. While a session is not
terminal, maintenance does not delete the signaling row with its largest `created_at`: a new token
must be later than the token of any socket still attached.

*(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)* The table gains
`kind TEXT NOT NULL DEFAULT 'signaling' CHECK (kind IN ('signaling','transport'))`. A
`transport` row is a transport token (`transport-webtransport.md`): `/v1/signal` redeems only
`kind = 'signaling'` rows, and only a `kind = 'transport'` row's hash goes to the agent, which
redeems nothing else
(`agent-api.md` `session_assign.wt_token_hash`, `session_transport_token`). The agent, not this
table, enforces its single use, so `consumed_at` stays NULL on a `transport` row. Every existing
row is a signaling token, so the default needs no backfill.

*(Amendment 121, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1867, migration 0127 or the next free
number.)* The table gains `device_id UUID NULL REFERENCES user_devices(id) ON DELETE SET NULL`:
the device the bearer token that minted this token was bound to, NULL when it had no device
binding. Written once at the mint, on `signaling` and `transport` rows alike, and never updated.
It is read to serve `attachment.this_device` (`control-api.md` §`attachment`): when a `signaling`
token is consumed, and when a host reports the hash of a `transport` token its client attached
with (`agent-api.md` §`media_client`). It is never serialized. Additive and nullable: every
existing row reads NULL, no backfill.

## `admin_activity`

Append-only administrative audit history. `actor_user_id` is nullable so deletion of a user does
not erase history; the UUID value is retained without a foreign key. `details` is bounded sanitized
JSONB and must never contain credentials or signaling payloads.

```sql
CREATE TABLE admin_activity (
    id            BIGSERIAL PRIMARY KEY,
    actor_user_id UUID,
    action        TEXT NOT NULL,
    target_type   TEXT NOT NULL,
    target_id     TEXT,
    details       JSONB NOT NULL DEFAULT '{}'::jsonb,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX admin_activity_created_idx ON admin_activity (created_at DESC, id DESC);
```

---

## `session_metrics` (P4-01)
> *Additive, observability amendment (migration 0003). A new append-only table; it changes
> no existing table, column, type, or the session state machine. Telemetry is a cache of
> reporter truth for troubleshooting — never the access control, never a session-state
> authority.*

Per-session performance telemetry, append-only time-series, **one row per sample per
source**. Two independent reporters write here: the **agent** (`agent-api.md`
`session_metrics`, host-observable encode numbers) and the **browser** (`control-api.md`
`POST /v1/sessions/{id}/stats`, its own `getStats()` — RTT, jitter-buffer, decode time,
packet loss, frame drops). The `source` column keeps them distinct so the admin surface can
reconcile a host→browser timeline (`P4-05`/`P4-06`).

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `session_id` | `UUID` NOT NULL → `sessions(id)` ON DELETE CASCADE | the session this sample belongs to; cascade so a deleted session takes its metrics with it. |
| `source` | `TEXT` NOT NULL | `CHECK (source IN ('agent','browser','native'))` *(P9-01, migration 0014 widens this from `('agent','browser')`)*. Which reporter produced the sample. |
| `ts_unix_ms` | `BIGINT` NOT NULL | reporter wall-clock of the sample (ms since epoch), same convention as `agent-api.md` `heartbeat.ts_unix_ms`. |
| `metrics` | `JSONB` NOT NULL DEFAULT `'{}'` | the sample payload (the field dictionary below). JSONB (not frozen columns) so a new metric is not a migration; no consumer reserves a fixed shape — but the **staged glass-to-glass budget keys are enumerated** so two implementers cannot invent divergent names. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | **server-only** ingestion time (distinct from `ts_unix_ms`, the reporter's clock); not surfaced by the admin read. |

Index: `(session_id, ts_unix_ms DESC)` — serves "latest N samples for a session" (the admin
read) and the per-source ordering cheaply.

**`metrics` field dictionary.** All keys optional (a reporter sends what it has); units are in
the key suffix (`_ms`, `_kbps`). The `source` column scopes which set applies.

> **The dictionary of record is `docs/session-trace/metrics.json` in the quasar repo — the
> *metric manifest*.** It carries, per key, the four things a key suffix cannot: the unit, the
> clock the value sits on, the window it summarises, and the estimator that produced it (plus the
> key carrying its sample count, and whether the key is stored at all). Read it before reading a
> number. What follows here stays the **storage-shape** reference — which keys exist per source —
> and is deliberately not a second copy of the manifest's semantics.
- **`source='agent'` (host-observable):** `fps`, `bitrate_kbps`, `encode_ms`,
  `encode_ms_p50`, `encode_ms_p95`, `frames_encoded`, `frames_dropped` (encoder-side),
  `source_fps`, `compositor_fps`, `compositor_pts_delta_p50_ms`, `compositor_pts_delta_p95_ms`,
  `interpipe_queue_level_max`, `interpipe_queue_dwell_p50_ms`,
  `interpipe_queue_dwell_p95_ms`, `interpipe_queue_drops`, `rtp_fps`, and
  `rtp_bitrate_kbps`. The admin UI joins these bounded per-window stage signals as the
  host-side portion of the glass-to-glass timeline.
- **`source='browser'` (`getStats()`-derived):** `fps`, `bitrate_kbps`, `rtt_ms`,
  `jitter_buffer_ms`, `decode_ms`, `packets_lost`, `frames_dropped` (receiver-side),
  `freeze_count`, `display_refresh_hz`,
  the **presentation-pacing** keys (`#108`, always-on, `requestVideoFrameCallback`-derived):
  `present_fps` (distinct frames presented to the display per second),
  `present_interval_sd_ms` (σ of frame-to-frame *presentation* intervals — the headline
  smoothness/judder metric: a clean 60 fps stream onto a 60 Hz display reads ~2 ms when smooth,
  rising sharply when the playout buffer is too tight to keep a frame ready for every vsync),
  `present_interval_p95_ms`, and `playout_target_ms` (the receiver jitter-buffer/playout target
  the sample was measured under, so a stored σ correlates with its setting); and the
  **RVFC capture-to-display estimate** when a valid `captureTime` exists. The capability marker
  `rvfc_capture_time_available` is `1` only after such a valid sample; strict
  `abs_capture_time_negotiated` remains `0` until SDP/RTP-extension wire proof lands. The legacy
  staged keys (`glass_to_glass_ms`, **`network_pacing_ms`**, **`jitter_buffer_ms`**, and
  **`decode_display_ms`**) must not be interpreted as strict abs-capture-time G2G. They form the
  qualified browser-only bar when `rvfc_capture_time_available=1`; valid-captureTime staleness
  clears that marker and stops the staged keys even if null/invalid RVFC callbacks continue.
  `decode_display_ms` is an **unattributed residual**, so the
  bar closes as `network_pacing_ms + jitter_buffer_ms + decode_display_ms ≤ glass_to_glass_ms`.
  Agent `encode_ms` is independently sampled and must not be added without correlated trace proof.
- **`source='native'` (P9-01, the native client via `client: "native"`):** the same
  receiver-side key set as `source='browser'` (`fps`, `rtt_ms`, `jitter_buffer_ms`,
  `decode_ms`, `packets_lost`, `frames_dropped` (receiver-side), the presentation-pacing
  keys, and the always-on staged glass-to-glass budget). Values the browser cannot
  expose — **true hardware-decode** and real jitter-buffer depth — ride the **capability
  report** (`native-client.md`, `user_devices.capabilities`), not per-sample. The producer
  + migration 0014 land in **P9-07**.
- **The dictionary is NUMERIC.** A reporter fact that is a string has no home inside `metrics`
  and travels as a **sibling field on the sample** instead: `client_health` /
  `client_health_reason` / `device_key` (AS10-11), `codec_mime_type` (UI-P6), and
  `app_launch_state` (steam-game-exit). `is_hidden` is
  the shape of the rule rather than an exception — tab visibility rides *in* the dictionary
  because it can be expressed as `0`/`1`. Sibling fields are not stored in `metrics`; each has
  its own destination (`codec_mime_type` normalises into `sessions.negotiated_codec`;
  `app_launch_state` is cached in-memory on the session and surfaced read-only on the session
  resource (`control-api.md`) — never persisted here; its durable timeline is the
  `app.launch_state` row in `session_trace_events`).
- **Cross-source note:** `frames_dropped` exists under **both** sources with **different**
  meaning (encoder-side vs receiver-side). It is disambiguated by `source`; a merged
  `latest_metrics` (`control-api.md`) **must** keep them source-scoped (namespace or pick by
  source), never blind-overlay one key over the other.

> **Retention (bounded — load-bearing).** This table must not grow without bound.
>
> *Amended 2026-08-23 (approved by Michael): storage policy only — no wire, column, or type
> change. The original text described the post-terminal TTL as "short" and left it
> unimplemented; in practice a terminal session's telemetry was deleted the instant it
> stopped, which is precisely when an operator wants to read it.*
>
> The policy, implemented in `control-plane/internal/telemetry`:
>
> 1. **Rolling window.** While a session is **non-terminal**, samples older than the rolling
>    window are swept, so a long-lived session has bounded rows. Default 1 hour
>    (`QUASAR_TELEMETRY_ROLLING_WINDOW`).
> 2. **Post-mortem retention.** On a session reaching a **terminal** state its telemetry is
>    **frozen, not deleted** — the rolling window is no longer applied to it — and kept for
>    the post-mortem retention so the verdict and diagnostic-bundle reads still answer on a
>    session that failed hours ago. Default 24 hours
>    (`QUASAR_TELEMETRY_POSTMORTEM_RETENTION`, which must be >= the rolling window). After
>    that it is swept: samples, non-capture events, and the `session_trace_clock` row.
> 3. **Captures are exempt** from both rules — see `session_trace_events` below.
>
> Both durations are measured against the server-side `created_at` (the ingestion clock),
> never a reporter's `ts_unix_ms`, so a skewed reporter clock cannot evade the cap.
>
> **One periodic janitor applies all of this** (`telemetry.retain`, every 5 minutes by
> default), in bounded batches. **No ingest path prunes** — the earlier shape ran a DELETE on
> each of the four ingest paths, on the hot path, almost always deleting nothing. The
> `ON DELETE CASCADE` remains the backstop if a `sessions` row is ever reaped.
>
> The admin "recent history" view (`P4-06`) is always a bounded window, never the full
> history. No metric write is on the session hot path — ingestion is decoupled from the
> lifecycle transaction.

## `user_devices` (P4-01)
> *Additive amendment (migration 0004). A new table, owner-scoped; it changes no existing
> table. Built here because login is the natural capture point; **Phase 7 surfaces and
> manages it** (device list, trust posture) — Phase 4 only writes it. Privacy: `device_key`
> is an app-scoped opaque id the client generates, **not** a hardware fingerprint or
> cross-site identifier (see below).*

One row per `(user, device)` — the per-device connection + decode-capability probe captured
at login (`control-api.md` `POST /v1/me/devices`). The data source for later per-user/-device
settings (FPS tiering, codec selection); **Phase 4 produces it, no optimizer consumes it.**

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `user_id` | `UUID` NOT NULL → `users(id)` ON DELETE CASCADE | owner. |
| `device_key` | `TEXT` NOT NULL | a **stable, privacy-preserving** per-device id the client generates once (random UUID) and persists in `localStorage`; app-scoped, **not** derived from hardware and **not** a cross-site supercookie. Clearing browser storage resets it (a new device row results) — acceptable; this is best-effort device grouping, not identity. |
| `user_agent` | `TEXT` NULL | last-seen UA string (mirrors `auth_tokens.user_agent`). |
| `capabilities` | `JSONB` NOT NULL DEFAULT `'{}'` | the probe result: `{ "codecs": {"h264":true,"hevc":false,"av1":false,"vp9":true}, "max_decode_height": 2160, "bandwidth_kbps": 48000, "rtt_ms": 12, "measured_at": "<rfc3339>" }`. JSONB so the probe can grow without a migration. `measured_at` is **server-stamped** at upsert (not client-supplied, so a client cannot backdate). **Note:** browsers do not directly expose *hardware*-decode support; `codecs` is a best-effort heuristic (codec acceptance via `RTCRtpReceiver.getCapabilities` + a resolution probe) and is documented as such in `P4-08`. *(Amendment 35, #605, signed off 2026-10-15.)* `codecs.h264` is the browser's own answer to an H.264 offer where the client measures one (web: Firefox). |
| `first_seen_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | first login from this device. |
| `last_seen_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | updated on each capability upsert. |
| `name` | `TEXT` NULL | *(LP-SEC-01, migration 0020)* user-set display label ("Living-room PC"). NULL = unnamed; the UI falls back to UA/first-seen. |
| `trusted` | `BOOLEAN` NOT NULL DEFAULT `false` | *(LP-SEC-01, migration 0020)* user trust posture. **Advisory metadata for the account UI — not an authorization input in W1.** Any future step-up/skip behaviour keyed on it is a separate, sign-off-gated change. |

Constraints: `UNIQUE (user_id, device_key)` — the upsert key (insert on first sight, update
`capabilities`/`last_seen_at`/`user_agent` thereafter). Index `(user_id)` for listing a
user's devices (the Phase-7 surface).

---

## `session_trace_events` (Observability v2, ST-01)
> *Additive, observability amendment (migration 0016). A new append-only table; it changes no
> existing table, column, type, or the session state machine. Discrete per-session markers
> (events) that complement the periodic `session_metrics` samples; the diagnostic bundle
> (`control-api.md`) reads existing `session_metrics` JSONB **joined with** this events table —
> there is no new samples table and no second sample write path. Telemetry is a cache of
> reporter truth for troubleshooting — never the access control, never a session-state
> authority.*

Per-session discrete events, append-only, **one row per event per source**. Two reporters write
here: the **agent** (`agent-api.md` `session_trace_event`, host-side markers — ABR retarget,
source swap, encoder drop, webrtc state) and the **browser** (`control-api.md` trace-events
ingest — playout change, freeze, visibility, client webrtc state). The `source` column keeps
them distinct so the admin surface can reconcile a host→browser timeline (the same pattern as
`session_metrics.source`).

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `session_id` | `UUID` NOT NULL → `sessions(id)` ON DELETE CASCADE | the session this event belongs to; cascade so a deleted session takes its events with it (identical to `session_metrics`). |
| `source` | `TEXT` NOT NULL | `CHECK (source IN ('agent','browser'))`. Which reporter produced the event. (No `'native'` value in v1 — the native client rides the browser ingest as `source='browser'`; widening, if ever wanted, is a later migration, mirroring how `session_metrics.source` widened in 0014.) |
| `ts_unix_ms` | `BIGINT` NOT NULL | reporter wall-clock at the event (ms since epoch), same convention as `session_metrics.ts_unix_ms` / `agent-api.md` `heartbeat.ts_unix_ms`. |
| `type` | `TEXT` NOT NULL | the event type from the `trace-format.md` §3 v1 allow-list (`abr.retarget`, `pipeline.source_swapped`, `encoder.drop_detected`, `webrtc.state_changed`, `app.launch_state`, `playout.changed`, `client.freeze_detected`, `client.visibility_changed`, `bench.window`; plus the reserved `operator.annotation` and, *Amendment 126, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation*, `client.frames`, below, and, *Amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#29 item 1*, `transport.fallback`, `control-api.md` §Transport fallback). Browser-source unknown types are dropped at ingest (never stored). |
| `payload` | `JSONB` NOT NULL DEFAULT `'{}'` | the per-type payload (`trace-format.md` §3). JSONB (not frozen columns) so a new event field is not a migration. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | **server-only** ingestion time (distinct from `ts_unix_ms`, the reporter's clock); used by the retention prune. |

Indexes:
- `(session_id, ts_unix_ms DESC)` — serves "recent events for a session" (the trace/bundle read)
  and per-session ordering, mirroring `session_metrics_session_ts_idx`.
- `(session_id, type, ts_unix_ms DESC)` — serves the typed read (`.../trace/events?types=`) and
  the bundle's per-type derived windows.

**Plain Postgres only — no `CREATE EXTENSION`, no `create_hypertable`.** A plain relational table
on the same retention model as `session_metrics` (`trace-format.md` §6): rolling window while the
session runs, post-mortem retention once it is terminal, then sweep; FK cascade as the backstop.

> **Retention.** Same policy as `session_metrics` above, with one exception: **capture results
> (`diag.*`) are exempt from both the rolling window and the post-mortem sweep.** A capture is an
> artifact a human explicitly asked for, polls for by id, and may go looking for long after the
> session ended — "why did that session behave that way" is asked in the past tense. It is safe to
> exempt because captures are sparse (one per explicit request), single-flight per session, and
> bounded in bytes by their own budget and again on the wire. Captures leave with the session
> row's `ON DELETE CASCADE` and by nothing else. No event write is on the session hot path.

> **`client.frames`** *(Amendment 126, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1323; no DDL change.)* One
> row is one chunk of a client's per-frame records (`control-api.md`
> §`POST /v1/sessions/{id}/trace/frames`): `source='browser'`, `ts_unix_ms` the chunk's
> `base_unix_ms`, `payload` the validated request. A session has at most **16** such rows of at most
> 384 KiB each, and at most one per `(payload.view, payload.chunk)`; the writer enforces both under
> concurrency. The type is bulk data, not a marker on the timeline: every reader of this table's
> events leaves it out except `GET /v1/admin/sessions/{id}/trace/frames`. Retention is the ordinary
> one for events (it is not a capture).

## `session_trace_clock` (Observability v2, ST-01)
> *Additive, observability amendment (migration 0016, same migration as `session_trace_events`).
> One optional row per session carrying the client↔host clock-offset estimate **and its
> uncertainty**, so the browser-clock series can be aligned against the host-clock series
> honestly. Absence of a row means the clock is **unmeasured** — never interpreted as offset 0.*

| column | type | notes |
|---|---|---|
| `session_id` | `UUID` PRIMARY KEY → `sessions(id)` ON DELETE CASCADE | the session this clock estimate belongs to. PK so there is exactly one row per session. Cascade-reaps with the session. |
| `client_offset_ms` | `DOUBLE PRECISION` NOT NULL | estimated host-clock − client-clock offset (ms); add to a browser `ts_unix_ms` to express it on the host clock. From the deep-trace ping/pong sync (ST-05). *(Erratum, accreleus/quasar#1876, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: this said client-clock − host-clock, the opposite sign; the stored value is unchanged.)* |
| `uncertainty_ms` | `DOUBLE PRECISION` NOT NULL | the spread of the offset estimate (e.g. min-RTT-derived) — the honest error bar carried on every cross-clock alignment. |
| `measured_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when the offset was measured. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | last write (a re-measure refinement updates this). |

**Unmeasured is the absence of the row.** A session for which clock sync never succeeded has
**no** `session_trace_clock` row; the bundle reports `clock: { "unmeasured": true }`. There is no
sentinel `client_offset_ms = 0` — offset 0 is a measured value, not a default (`trace-format.md`
§4, no false precision). v1 stores **one** offset per session.

Migration `0016_session_trace`: creates both tables + the two `session_trace_events` indexes in
one `BEGIN; … COMMIT;` block. The down migration drops them in reverse order.

> **Retention (amended 2026-08-23).** The clock row is swept by the **post-mortem sweep**, with the
> session's samples and events — not only by the `ON DELETE CASCADE`. `sessions` rows are not
> deleted in practice, so relying on the cascade alone left one clock row behind per terminal
> session, forever.

---

## `host_readiness_overrides` (evidence-gated readiness, amendment 11, #260, migration 0085)
> *Additive amendment. A new table; it changes no existing table. One row is an admin's recorded
> decision to launch on a host despite one named failing readiness check (`control-api.md`
> "Readiness override"). Its own table rather than a `host_settings` knob: the knob catalog is a
> closed set of scalar types with no map, and an override has an author, a time and a lifecycle
> (it lapses) that a knob has not.*

| Column | Type | Notes |
|---|---|---|
| `host_id` | `UUID` NOT NULL REFERENCES `hosts(id)` ON DELETE CASCADE | |
| `check_id` | `TEXT` NOT NULL | the agent-owned readiness check id, stored as sent. `CHECK (length(check_id) BETWEEN 1 AND 128)`. Not a foreign key to anything: check ids live inside `hosts.readiness`. An id the current report no longer contains makes the row **inert**, not invalid. |
| `created_by` | `UUID` NULL REFERENCES `users(id)` ON DELETE SET NULL | the admin who set it. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

`PRIMARY KEY (host_id, check_id)` — which is what makes `PUT` idempotent. **Lapse:** the row is
deleted by the control plane, in the transaction that stores a readiness report in which that
`check_id` has status `pass`. Rows are otherwise removed only by an admin's `DELETE` or the host's
deletion. **Rollback note:** the down migration drops the table and the three derived columns; the
loss is the admins' override decisions, and the effect is that nothing blocks — an older control
plane does not read readiness at all.

---

## `host_settings` (native-client-spike-186 / host-runtime-settings-admin)
> *Additive amendment (migration 0010). A new table; it changes no existing table, column,
> type, or constraint. Stores per-host sparse overrides for the server-side knob catalog;
> the JSONB column means future knobs are catalog-only additions (no migration per new knob).*

One row per host that has **at least one knob override**. Hosts with no overrides simply have
no row — the control plane resolves every knob to its catalog default in that case.

| column | type | notes |
|---|---|---|
| `host_id` | `UUID` PRIMARY KEY → `hosts(id)` ON DELETE CASCADE | the host these overrides belong to. PK so there is exactly one overrides row per host. Cascade-deletes automatically when the host is removed. |
| `overrides` | `JSONB` NOT NULL DEFAULT `'{}'` | **sparse** map of catalog knob keys → values. Absent keys resolve to the catalog default at read time. The JSONB is **validated server-side against the hostcfg catalog on every PATCH** and is never trusted blindly — unknown keys, out-of-range values, and wrong types are rejected before the row is written. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | last modification time; maintained by the application. |
| `updated_by` | `UUID` NULL → `users(id)` | the admin user who last changed the overrides. NULL until the first admin write (e.g. pre-populated by a migration). No cascade — the admin's identity is kept for the audit trail even after the admin user is deleted. |

Migration: `0010_host_settings.up.sql` — `CREATE TABLE host_settings (...)`. The down migration drops the table.

> **Knob catalog (authoritative in the control plane, not in the schema).** The catalog is a
> server-side typed manifest — each entry carries: key, type (`bool`/`int`/`float`/`enum`/`string`),
> default (equals today's env-var default), optional range/enum constraints, the corresponding env
> var name, and a class (`live` or `restart`). The control plane exposes the catalog to the UI via
> `GET /v1/admin/config/catalog` (`control-api.md`). **Live-class knobs** take effect on the next
> session launch (no restart needed). **Restart-class knobs** (`encoder`, `render_node`,
> `cuda_device`) are read once at the agent's first session build (`gst::init` is a process-wide
> `Once`); changing them requires an agent restart via the `restart` downstream message (`agent-api.md`).
> Precedence: catalog default → per-host override; env vars are the agent's bootstrap fallback only.
>
> *(storage-config amendment, catalog-only addition — no schema change, per the JSONB design
> above.)* The catalog gains **`home_root`** (`string`, live-class, env `QUASAR_HOME_ROOT`,
> default empty): the absolute host directory holding managed homes (P5). The **control plane**
> resolves a session host's *effective* home root as stored-override → the host's last-reported
> `effective_settings.home_root` (the agent's env baseline) → the control plane's own
> `QUASAR_HOME_ROOT` env (legacy fallback) when synthesizing local-driver home paths, so
> different hosts may use different roots. The **agent** uses the same overlaid value for its
> post-session home-usage measurement (`metrics.bytes_used`); an empty effective root disables
> measurement (volume-driver semantics).

---

## `console_config` (CM-01 / console-mode)
> *Additive amendment (migration 0022). A new table; it changes no existing table, column,
> type, or constraint. Stores per-host console-mode configuration (local display + local
> audio + local input for "use the host like a console"). Mirrors the `host_settings`
> pattern — per-host JSONB, validated server-side — but is a distinct structured surface
> (lists, nested selectors) rather than the flat scalar knob catalog. Requires sign-off.*

One row per host that has console mode configured. A host with no row = console disabled
(the control plane resolves the all-default object). Delivered to the node-agent additively
via `config_update.console_config` (`agent-api.md`); the agent reads it **instead of** the
spike's `QUASAR_LOCAL_DISPLAY` env hardcode.

| column | type | notes |
|---|---|---|
| `host_id` | `UUID` PRIMARY KEY → `hosts(id)` ON DELETE CASCADE | one row per host; cascades on host removal |
| `config` | `JSONB` NOT NULL DEFAULT `'{}'` | the console-config object (below). Sparse — absent keys resolve to defaults at read time. **Validated server-side on every PATCH** (unknown keys / bad types / bad enum / non-reported device rejected), never trusted blindly — same discipline as `host_settings.overrides`. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | app-maintained |
| `updated_by` | `UUID` NULL → `users(id)` | last admin to write; no cascade (audit trail). *(Amendment 18:)* null after the control plane itself reset `enabled` following a restored console-access attempt. |

Migration: `0022_console_config.up.sql` — `CREATE TABLE console_config (...)`. Down drops it.

Console capability is host-scoped, but output topology is session-scoped through
`session_assign.video_topology` (`stream_only` | `local_only`). This prevents an
enabled console host from mirroring unrelated browser sessions. A local-only console launch has
zero reserved encode slots and no signaling-token row. *(Amendment 19)* `dual_output` is
retired: a console session's desktop drives the display directly and is never streamed.

Wave 3.2 adds `console_capabilities.outputs`, a typed per-card DRM connector/mode inventory. It
preserves card/render association and exact millihertz timing identity rather than flattening
connector names. The existing `connectors` array remains an additive compatibility projection.

*Amendment 18 (RH07 #395), no DDL.* The host's latest capabilities report is stored in the
`console_capabilities` table (migration 0022: `host_id` PK → `hosts(id)` ON DELETE CASCADE,
`capabilities` JSONB, `updated_at`). That report may now carry the agent's `access` object
(`agent-api.md` `capacity.console_capabilities.access`), kept verbatim in the same JSONB, beside
the control plane's own record of the last restored `request_id` it handled; a report without
`access` clears `access` and keeps that record. When the agent reports a restored attempt whose `target` equals the
stored `enabled`, the control plane writes `enabled` back to the opposite value with
`updated_by` **null, which here means the system rather than an admin** (`control-api.md`
§Console mode), once per `request_id`, so `console_config.config.enabled` never claims console
access the host does not have.

**The `config` object (resolved shape + defaults)** *(trimmed by amendment 19, #453/#455)*.
Console mode is **off by default** (`enabled:false`):
```json
{
  "enabled": false,                 // master switch
  "output_id": null,                // the output pick: card-scoped id from console_capabilities.outputs ("card0:DP-4") = this card, launch when this connector has a monitor; null = automatic (any connected output)
  "input_devices": "auto",          // "auto"(every input device) | ["/dev/input/eventN", ...]: the allowlist passed into the console container (validated vs reported input devices)
  "auto_start_on_display": false,   // CM-06: auto-launch default_app when a monitor is connected on the picked output
  "default_app": null,              // UUID of the app the console session runs, or null (FK-checked vs apps.id). Offered only when its runtime_spec declares direct_display:true
  "default_user": null              // CM-06: UUID → users.id — OWNER of auto-started console sessions (admin-set; FK-checked). Required when auto_start_on_display=true (else auto-start is skipped + logged)
}
```
Validation: `output_id` must name an output in the host's reported
`console_capabilities.outputs` (`agent-api.md` `capacity`) unless `null`; it need not be
connected at write time, since it means "launch when this connector has a monitor".
`input_devices` entries are checked against the reported input devices unless `auto`;
`default_app` FK-checked against `apps(id)`; `default_user` FK-checked against `users(id)`.

*Amendment 19 (migration 0099).* `connector`, `mode`, `compositor`, `audio_output`, `stream`,
`stream_audio`, `grab`, `auto_connect_controller` and `fullscreen` are retired: the desktop owns
its mode, audio output and input, and a console session is never streamed. Migration
`0099_console_config_trim` removes them from every stored `config`. **Unknown keys in a stored
`config` are ignored on read**, so a row the migration has not seen, or a key a later release
retires, never blocks a read, a push to the agent or an upgrade. A PATCH still rejects a key it
does not know. A default app whose effective `runtime_spec` (a derived tile's parent's) lacks
`direct_display: true` is not a validation error: it is reported as the failed console readiness
check `console_default_app` and the console session is not launched (`control-api.md` §Console
mode).

---

## `user_homes` (P5-01)
> *Additive amendment (migration 0008). A new bookkeeping table; it changes no existing
> table semantics. The table tracks managed homes — the **backing store** (a docker volume
> or a host directory) is the authoritative data; rows here are the control plane's index
> of it (where it lives, how big it is, whether it awaits GC).*

One row per provisioned per-(user, app) home, **pinned to the host that holds it** (v1
homes are host-local; a shared-storage driver later relaxes `host_id`).

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()` |
| `user_id` | `UUID` **NULL** → `users(id)` **ON DELETE SET NULL** | *P5-05 erratum to P5-01: changed from NOT NULL/no-cascade.* NULL means the user was deleted and the row is orphaned pending GC. User deletion tombstones the row (sets `gc_after`) **before** the user row is deleted; the FK then sets this to NULL. After the grace period the row (and its backing store) is removed per the GC lifecycle note below — by the agent confirm if still host-pinned, else by the janitor. |
| `app_id` | `UUID` **NULL** → `apps(id)` **ON DELETE SET NULL** | *P5-05 erratum to P5-01: changed from NOT NULL/no-cascade.* Same orphan-pending-GC rule on app deletion. |
| `host_id` | `UUID` NULL → `hosts(id)` **ON DELETE SET NULL** | the host holding the backing store. NULLable for future shared-storage drivers (a shared home belongs to no single host). *(admin-delete erratum, migration 0014: was no-cascade.* Forgetting a host tombstones its homes (`gc_after`) **before** the host row is deleted; the FK then NULLs `host_id` and the janitor reaps the orphan via the `host_id`-NULL GC path.)* |
| `provider` | `TEXT` NOT NULL | `CHECK (provider IN ('volume','local'))` — extended by future driver amendments, never repurposed. |
| `ref` | `TEXT` NOT NULL | provider-scoped locator: the docker volume name (`volume`) or the host path under the agent's `QUASAR_HOME_ROOT` (`local`). |
| `bytes_used` | `BIGINT` NOT NULL DEFAULT `0` | last reported usage (the agent measures post-session; `volume`-driver usage is measured the same way via the mounted path). Advisory freshness — quota is enforced against the last report. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `last_used_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | touched on session end. |
| `gc_after` | `TIMESTAMPTZ` NULL | non-null = tombstoned; after a 24h grace period the row is removed — see the GC lifecycle note below for *who* removes it (control-plane janitor vs. agent confirm). |

Unique: `(user_id, app_id, host_id)` — one home per (user, app) per host.
Index: `(user_id)` (per-user usage summation); `(gc_after)` partial `WHERE gc_after IS NOT NULL` (janitor sweep).

> **GC lifecycle (#175 note).** A tombstoned row (`gc_after` set) lives out a 24h grace period,
> then its **backing store and row** are removed by one of two paths depending on `host_id`:
> - **`host_id` set (host-pinned).** The home's backing store sits on a specific host, and only
>   that host's node-agent can remove it (the control plane has no host/docker access —
>   invariant #1). The agent **pulls** these past-grace rows (`GET /v1/agent/storage/gc-pending`,
>   `control-api.md §Agent storage GC`), reaps the docker volume / directory host-side, and
>   **confirms** (`POST …/gc-confirm`) — the confirm is what hard-deletes the row, *after* the
>   backing store is gone. The control-plane janitor deliberately **leaves these rows alone**.
> - **`host_id IS NULL` (unpinned / host removed).** No agent owns the backing store, so there
>   is nothing to reap and nobody to confirm. The control-plane **janitor** hard-deletes these
>   rows directly after grace (a row-only delete — the pre-#175 status quo, when the janitor
>   deleted every past-grace row regardless).

---

## `host_encoder_certification` (Stream Perf Tuning Phase C, SPT-05)
> *Additive, scheduling-support amendment (migration 0018). A new table; it changes no existing
> table, column, type, or constraint, and it does **not** touch the session state machine. It
> records the measured, sustainable performance envelope of a concrete encode configuration on a
> concrete GPU — the per-(host, GPU, encoder, profile) answer to "can this box hold this rung in
> real time?". It is **scheduling input, not telemetry**: unlike `session_metrics` (a rolling
> per-session cache the retention prune reaps), a certification row is a durable capability fact
> about the host that the scheduler reads at launch and that survives across sessions. It is
> never access control and never a session-state authority.*

One row per **certified configuration**: a (host, GPU, encoder, profile/resolution+fps) tuple
plus the bitrate the bench was run at. Produced by the SPT-06 certification routine, which runs a
short bench encode at the candidate rung and records how the encoder behaved against the frame
budget. The scheduler reads the **latest** row per tuple to decide whether a profile is safe to
default-start on that host.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | `gen_random_uuid()`. |
| `host_id` | `UUID` NOT NULL → `hosts(id)` ON DELETE CASCADE | the host the bench ran on; cascade so forgetting a host reaps its certifications (identical posture to `gpus`/`session_metrics`). |
| `gpu_index` | `INT` NOT NULL | the GPU index on that host (matches `gpus.index`; **not** an FK to `gpus.id` — certification is keyed by the stable host+index the agent reports, so a GPU row re-creation does not orphan a still-valid measurement). |
| `encoder` | `TEXT` NOT NULL | the encode element family the verdict is for — `CHECK (encoder IN ('va','nvenc','openh264'))`. Matches the `QUASAR_ENCODER` selector. Widening (e.g. an AV1 element) is a later migration, mirroring how `session_metrics.source` widened in 0014. |
| `profile_id` | `TEXT` NOT NULL | the LAUNCH PROFILE the bench ran under (e.g. `'1080p60'`). Same id space as `sessions.profile_id`; **not** FK-constrained. **CONTEXT, NOT KEY since 0041** — a launch profile is a chain of rungs and has no single encode cost, so it identifies the run, not the measurement. |
| `stream_profile_id` | `TEXT` NOT NULL → `stream_profiles(id)` ON DELETE CASCADE | **(migration 0041)** the RUNG that was streamed and measured, i.e. one concrete (resolution, fps, codec). This is the key dimension the verdict is actually about, and what `sessions.stream_profile_id` records for a live session. `CASCADE` (not the `NO ACTION` `sessions.stream_profile_id` uses) because a session row is history that must survive its rung while a certification row is a measurement *of* the rung and is meaningless without it. |
| `width` | `INT` NOT NULL | resolved bench resolution (self-describing even if the profile catalog later re-tunes a rung). |
| `height` | `INT` NOT NULL | |
| `fps` | `INT` NOT NULL | the bench target fps — the frame budget is `1000.0 / fps` ms. |
| `bitrate_kbps` | `INT` NOT NULL | the CBR/ceiling bitrate the bench ran at (one row per (rung, bitrate) point). |
| `verdict` | `TEXT` NOT NULL | `CHECK (verdict IN ('ok','capped','unsafe'))`. `ok` = sustainable at this rung; `capped` = sustainable only with a live downshift / not at full fps; `unsafe` = cannot hold the frame budget (the Renoir-1080p60 motivating case). |
| `encode_ms_p50` | `DOUBLE PRECISION` NOT NULL | measured encode-time p50 over the bench window (agent `encode_ms` series). |
| `encode_ms_p95` | `DOUBLE PRECISION` NOT NULL | encode-time p95 — **the headline number the scheduler rule keys on**. |
| `encode_ms_max` | `DOUBLE PRECISION` NOT NULL | worst observed encode time in the window. |
| `output_fps` | `DOUBLE PRECISION` NOT NULL | the actual sustained encoder output fps during the bench (distinguishes "asked for 60, delivered 45"). |
| `drop_rate` | `DOUBLE PRECISION` NOT NULL | encoder-side dropped-frame fraction over the window, `[0.0, 1.0]`. |
| `live_write_stable` | `BOOLEAN` NOT NULL | whether live bitrate/CPB property writes applied cleanly on this encoder during the bench (the same writability probe ABR uses to arm). `false` ⇒ ABR cannot live-adapt this encoder, so the scheduler/ABR must treat the rung as static CBR. |
| `sample_window_ms` | `INT` NOT NULL | the bench measurement window length (ms) the percentiles were computed over. |
| `sample_count` | `INT` NOT NULL | number of `encode_ms` samples in the window (no false precision off a short run). |
| `agent_version` | `TEXT` NULL | `hosts.agent_version` at measurement time. **Recorded, not matched** — matching it strictly would invalidate every certification on each agent update, which is a policy decision and not this table's job. |
| `driver_identity` | `TEXT` NULL | *(#144, migration 0078)* `gpus.driver_identity` at measurement time, written from the GPU row by the upsert itself so it cannot be stamped with an identity the host was not reporting. A measurement describes one silicon + driver + encode-stack combination, so the launch path applies a row only when this matches the GPU's current identity. **NULL means unknown and stays eligible** — every pre-0078 row is NULL, and a host whose agent reports no identity keeps its measurements. |
| `measured_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when the bench ran. The scheduler may treat a row older than a staleness horizon as "uncertified". |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | last write (an upsert refresh bumps this). |

**Upsert-latest, not append-only.** Unlike `session_metrics`, this table holds the **current
capability verdict** per configuration. A re-certification of the same (host, gpu_index, encoder,
stream_profile_id, bitrate_kbps) tuple **replaces** the prior row (upsert on the unique key below,
bumping `updated_at`/`measured_at`). `profile_id` rides along and is refreshed on conflict but is
not part of the key: one rung may be listed by more than one chain, and re-certifying it under a
different chain must update the single measurement rather than fork it. Uniqueness:

```
UNIQUE (host_id, gpu_index, encoder, stream_profile_id, bitrate_kbps)   -- migration 0041
```

Index: `(host_id, gpu_index, encoder, stream_profile_id)` — serves the scheduler's per-launch
lookup across all bench bitrates, and the admin per-host read.

**Why the key is the rung and not `(profile_id, codec)` (migration 0041).** The 0018 key had no
codec dimension at all: `encoder` is the backend *family* (`va`/`nvenc`/`openh264`/`vulkan`), not
the codec. Encode cost is codec- **and** resolution-dependent, and since the Phase-4 restructure a
launch profile chains rungs for up to all three codecs — `launch_profile_rungs` is unique on
`(launch_profile_id, stream_profile_id)`, so a chain may legally hold two rungs of the same codec
at different resolutions. `(profile_id, codec)` is therefore only unambiguous while every chain is
single-resolution, which the model does not promise. This is the same conclusion Phase 4 reached
for the other wrong-grained per-profile table: migration 0032 re-keyed
`user_device_profile_history` on `(profile, codec)`, and Phase 4 then moved decode-failure history
to rung grain for exactly this reason.

**The 0041 data migration.** Every pre-0041 row is an H.264 measurement — the SPT-06 bench sets no
codec on its bench session and the `sessions` INSERT coalesces an empty codec to `h264` — so rows
are re-pointed at the **first h264 rung by position** of the launch profile they name. 0036's
fan-out cloned every column of the legacy stream profile into that rung, so a migrated row's
`width`/`height`/`fps` still match its new key exactly. A row naming no launch profile with an
h264 rung cannot be interpreted at the new grain and is **deleted** (a missing cert is the
optimistic "uncertified" case, so dropping one can only remove a cap, never add one); the whole
pre-migration table is snapshotted to `_backup_0041_host_encoder_certification` first, and the down
path restores from it. The down direction is lossy where two rungs of one chain were certified at
the same bitrate — the 0018 key cannot represent both — and resolves it by keeping the newest
measurement, which is that key's own upsert-latest rule.

**Plain Postgres only — no `CREATE EXTENSION`, no `create_hypertable`.** There is no time-series
growth concern because it is upsert-latest (bounded by hosts × GPUs × encoders × rungs × bench
bitrates).

**The `verdict` enum (sustainability classification).** Derived from the bench window against
`budget_ms = 1000.0 / fps`: **`ok`** — `encode_ms_p95 ≤ 0.70 × budget_ms` **and** `output_fps ≥
0.97 × fps` **and** negligible `drop_rate`; **`capped`** — `encode_ms_p95 ∈ (0.70, 1.0] ×
budget_ms`, or `output_fps` short of target while drops stay low; **`unsafe`** —
`encode_ms_p95 > budget_ms`, or `output_fps` materially below target, or a non-trivial
`drop_rate`. The `0.70 × budget` threshold is the same constant the scheduler's session-start cap
uses (`control-api.md` §Host encoder certification) — the enum values and the `0.70`-budget
boundary are the contract; the exact epsilon/`output_fps` cutoffs are SPT-06 implementation
tuning.

Migration `0018_host_encoder_certification`: creates the table + the lookup index in one
`BEGIN; … COMMIT;` block. The down migration drops the table.
Migration `0019_encoder_cert_vulkan`: widens the `encoder` CHECK to admit `'vulkan'`.
Migration `0041_cert_rung_key`: adds `stream_profile_id`, migrates the existing rows onto it,
swaps the unique key and the lookup index onto the rung, and snapshots the pre-migration table for
its down path.
Migration `0078_gpu_driver_identity`: adds the nullable `driver_identity` column here and on
`gpus`. No backfill: every existing row reads as unknown and stays applicable, and is replaced —
carrying an identity — the next time that (host, gpu, encoder, rung, bitrate) is certified. The key
is **unchanged**; identity is a property of the measurement, not a new dimension of it, so a
re-certification after a driver change replaces the row rather than forking a second one.

**What matching means at launch.** A stored row applies only when its `encoder` and
`driver_identity` both describe the encode path the session will run on. Either side unknown — the
host has not reported an encoder or an identity, or the row predates 0078 — matches everything:
dropping a cap outright would start the session at a rung the host may not sustain, which is the
worse failure. The rule lives in one function (`pickCert`, `control-plane/internal/session/stream_plan.go`),
with its SQL twin `CertForRung` held to the same answers by `TestCertForRungMatchesPickCert`.

## `user_app_favourites` (UI-P1)
> *Additive amendment (migration 0034). A new join table; it changes no existing table
> semantics. It is **presentation state** — which apps a user pinned in their library — and is
> never access control, never a launch input, and never a session authority.*

One row per (user, app) favourite. **The presence of the row is the fact**: there is no
`favourited` boolean to keep in sync and no soft delete, so unfavouriting is a row delete and
the table can never hold a "false" row that a reader must interpret.

| column | type | notes |
|---|---|---|
| `user_id` | `UUID` NOT NULL → `users(id)` **ON DELETE CASCADE** | the owner. Always the bearer identity at the API (`control-api.md` §Favourites) — no endpoint accepts a `user_id`, so cross-user isolation is structural. |
| `app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the favourited app. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when it was favourited. **Not exposed on the wire** — kept so a "recently favourited" ordering is a query change, not a future migration. A repeat `PUT` is `ON CONFLICT DO NOTHING` and therefore does **not** re-stamp it. |

```
PRIMARY KEY (user_id, app_id)
```

The composite primary key is **both** the uniqueness constraint and the **idempotency key**:
`PUT /v1/me/favourites/{app_id}` is `INSERT … ON CONFLICT (user_id, app_id) DO NOTHING`, so
favouriting twice is one row and one `204`.

Index: `(app_id)`. Postgres indexes the primary key (hence the `(user_id, …)` leading edge for
the per-user library join) but does **not** auto-index the *referencing* side of a foreign key —
so without this index the `apps` cascade delete has to sequential-scan this table per deleted
app. `DELETE /v1/apps/{id}` is a real operator path, so the index is part of the contract.

**Both FKs are `ON DELETE CASCADE`, deliberately not `SET NULL`** — note this differs from the
neighbouring `user_homes.user_id` / `user_homes.app_id`, which *are* `SET NULL`. The difference
is that `user_homes` guards a **backing store**: a home row must survive its user's or app's
deletion long enough for the GC path to reap the volume/directory it points at, so it is
orphaned-then-tombstoned rather than deleted outright. A favourite guards nothing — there is no
backing store to reap and no meaning to preserve in "somebody once favourited an app that no
longer exists". It is derived presentation state whose only consumer is a per-user library view,
so the correct behaviour on either parent's deletion is for the row to disappear.

## `user_ui_preferences`

| column          | type          | notes |
|-----------------|---------------|-------|
| `user_id`       | `UUID` PK     | `REFERENCES users(id) ON DELETE CASCADE` |
| `session_overlay` | `JSONB` NOT NULL DEFAULT `'{}'` | validated key-by-key on write; unknown keys preserved |
| `updated_at`    | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` |
| `home_layout`   | `JSONB` NULL | *(Amendment 101, accreleus/quasar#1701, migration 0119)* the user's Home layout override, `{"sections": [ … ]}` as `PUT /v1/me/home` validated it (`control-api.md` §Home layout). `NULL` = no override: the admin default or the built-in one applies. **Read by the server** to answer `GET /v1/me/home`, unlike `session_overlay`, and never served or written through `ui-preferences`. A user who sets an override before any ui-preference gets a row with `session_overlay` at its default. |

JSONB rather than columns: these are pure client presentation values that the
server never joins, filters or aggregates on, and adding a knob must not cost a
migration. Validation still happens on write (see `control-api.md`) — JSONB is a
storage decision, not a licence to store anything.

A missing row is not an error state; it means "all defaults". Reads return the
default object rather than 404.

## `user_profile_preferences` (CP-01, migration 0015)
The caller's own launch preferences, `GET`/`PATCH /v1/me/profile-preferences`. One row per user
who has saved one; a missing row reads as every default.

| column | type | notes |
|---|---|---|
| `user_id` | `UUID` PK → `users(id)` ON DELETE CASCADE | |
| `default_profile_id` | `TEXT` NULL → `launch_profiles(id)` | the user's preferred launch profile, honoured only while user overrides are allowed (migration 0036 repointed the FK). |
| `steam_dialogs` | `TEXT` NOT NULL DEFAULT `'show'` | *(Amendment 39, #759, migration 0105)* `CHECK (steam_dialogs IN ('show','dismiss_safe'))`. Whether the Steam launch helper may answer a fixed list of Steam's waits for this user (`control-api.md` §Warm Steam, "`steam_dialogs`"). Reaches the app only as `QUASAR_STEAM_DIALOGS=dismiss_safe`, from this fixed set. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | `set_updated_at` trigger. |

## `user_region_input` *(Amendment 49, #845, migration 0108)*
The caller's own Region and Input settings, `GET`/`PATCH /v1/me/region-input` (`control-api.md`
§Region and Input settings). One row per user who has saved one; a missing row reads as every
field `NULL`. `NULL` = not set: the field follows the browser or the install default
(`instance_settings.default_*`).

| column | type | notes |
|---|---|---|
| `user_id` | `UUID` PK → `users(id)` ON DELETE CASCADE | |
| `timezone` | `TEXT` NULL | an IANA name, validated by the PATCH handler as `instance_settings.default_timezone` is. |
| `language` | `TEXT` NULL | the CHECK of `instance_settings.default_language`. |
| `region_format` | `TEXT` NULL | the same CHECK. |
| `keyboard_layout` | `TEXT` NULL | the CHECK of `instance_settings.default_keyboard_layout`. |
| `keyboard_variant` | `TEXT` NULL | the CHECK of `instance_settings.default_keyboard_variant`, and `CHECK ((keyboard_layout IS NULL) = (keyboard_variant IS NULL))`: the pair is set and cleared together. |
| `match_cursor` | `TEXT` NULL | `CHECK (match_cursor IN ('auto','on','off'))`. |
| `mouse_sensitivity` | `DOUBLE PRECISION` NULL | `CHECK (mouse_sensitivity BETWEEN 0.25 AND 4)`. |
| `raw_mouse` | `BOOLEAN` NULL | |
| `flip_scroll` | `BOOLEAN` NULL | |
| `nintendo_layout` | `BOOLEAN` NULL | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | `set_updated_at` trigger. |

## `app_launch_profiles` (UI-P5)
> *Additive amendment (migration 0037). A new join table; it changes no existing table
> semantics. It is **stream-quality curation** — which launch profiles an app offers from the menu
> beside Play — and is **never an authorization boundary**: it can only narrow what eligibility
> already permits.*

One row per (app, offered launch profile). **The presence of rows is the fact**: there is no
"restricted" boolean to keep in sync, so an app cannot be in a state where a flag says restricted
and no row says which.

| column | type | notes |
|---|---|---|
| `app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the app. The list is a property *of* the app and has no meaning once the app is gone — same posture as `user_app_favourites`. |
| `launch_profile_id` | `TEXT` NOT NULL → `launch_profiles(id)` **ON DELETE CASCADE** | the offered launch profile. **The side that had a real choice.** `RESTRICT` would make retiring a launch profile harder the more carefully an operator had curated their apps; `DELETE /v1/admin/launch-profiles/{id}` already refuses (`409`) for the three references that would leave something pointing at nothing, and an allow-list entry is not one of those — it is a *restriction* naming a catalogue object, and removing it leaves the app fully functional. **Cost, recorded not discovered:** a cascade that empties an app's list turns it back into "unrestricted", so a delete can widen a menu. Bounded (the widened set is still only what the device is eligible for = the pre-UI-P5 behaviour) and logged (the affected apps go into the admin activity log). |

```
PRIMARY KEY (app_id, launch_profile_id)
```

The composite primary key is both the uniqueness constraint and what makes a duplicate id in a
write shape a non-event (the API dedupes; this refuses).

Index: `(launch_profile_id)`. Postgres indexes the primary key (giving the `(app_id, …)` leading
edge the per-app launch read needs) but does **not** auto-index the *referencing* side of a foreign
key — so without it **both** cascade deletes above sequential-scan this table, as does the
"which apps allow-list this profile" lookup that runs before every launch-profile delete.

**What is deliberately NOT here.** The app's own default (`apps.default_profile_id` under
`profile_policy = 'prefer'`) is **implicitly always included** and is not stored as a row: it is one
column away, and a copy would need syncing on every default change. The `'force'` exclusion is
likewise not a `CHECK` — the rule spans two tables, so it lives in the write path, which refuses to
store a list for a `force` app and clears any existing one when an app is switched to `force`.

**Empty set = today's behaviour**, which is why no backfill exists and why upgrading changes
nothing for any app.

## `entitlements` (Steam library discovery Phase 2)
> *Migration 0043. The table is new and changes no existing table; **what reads it is not
> additive** — `control-api.md`'s `GET /v1/apps` becomes entitlement-filtered for every role and
> the launch/swap paths gain a terminal `403`. Requires Opus + explicit human sign-off. Unlike
> `user_app_favourites` (presentation state) and `app_launch_profiles` (stream-quality curation,
> explicitly never an authorization boundary), **this table IS an authorization boundary.***

One row per grant. **Presence of the row is the fact**: there is no `revoked` boolean and no soft
delete, so the table can never hold a row a reader must interpret before trusting.
*(Amendment 22, #497)* For a derived tile, readers also require a row on its parent app
(`apps.parent_app_id`); see `control-api.md` §Derived tiles.

| column | type | notes |
|---|---|---|
| `id` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | a **surrogate** key, unlike the composite-PK join tables above, because the revoke API addresses one grant by id (`DELETE /v1/admin/apps/{id}/entitlements/{entitlement_id}`) and a composite key would put a subject id in a URL. Uniqueness is carried by the two partial indexes below, not by this. |
| `subject_type` | `TEXT` NOT NULL | `CHECK (subject_type IN ('user','all'))`. `'all'` = everyone; `'user'` = one account. **Widening to `'group'` is additive**: a new `CHECK` value and a third partial unique index, no shape change — which is the reason this is a subject *type* + id and not a `user_id` column. The `TEXT` + `CHECK` convention, as elsewhere in this schema. |
| `subject_id` | `UUID` NULL → `users(id)` **ON DELETE CASCADE** | the subject, `NULL` for `'all'`. **`CASCADE`, deliberately not `SET NULL`** — a `NULL`ed `subject_id` on a `'user'` row would violate the shape `CHECK` below anyway, and a grant to a deleted account has no meaning. Same call as `user_app_favourites`. |
| `app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the app. An entitlement to an app that no longer exists has no meaning, and leaving one behind would silently re-grant access if an id were ever reused. |
| `granted_by` | `TEXT` NOT NULL | `CHECK (granted_by IN ('admin','provider','migration'))`. **Provenance, not authority** — all three grant identical access. `'admin'` = an operator granted it (audited in `admin_activity`). `'provider'` = a library-discovery sync wrote it, and a sync may revoke it — **written since Phase 4 (migration 0045)** by the scan reconciler, carrying `source_ref = 'library:steam:<appid>'`. It was in the `CHECK` from 0043 precisely so Phase 4 needed no `ALTER`, and so revoking one was already a working path the day the first one appeared. **The sync owns only what the sync wrote:** it never touches an `'admin'` row in either direction, so an operator's grant survives an uninstall — an admin said so and a filesystem did not. `'migration'` = the 0043 backfill and *only* the backfill, so an operator auditing "who made this app public" gets "it was public before entitlements existed" rather than a false attribution to whichever admin happened to act first. |
| `granted_by_user` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | who performed an `'admin'` grant. **`SET NULL` rather than `CASCADE`** — and the difference matters: deleting the operator who granted an entitlement must not silently **revoke** it. Same posture as `instance_secrets.updated_by`. |
| `source_ref` | `TEXT` NOT NULL DEFAULT `''` | free-form provenance for a `'provider'` grant. `''` for everything Phase 2 writes; *(Phase 4, migration 0045)* the reconciler writes `library:<external_source>:<external_id>` — e.g. `library:steam:620`. It is provenance for a human reading a row, **not** a key anything joins on. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when it was granted. |

```
CONSTRAINT entitlements_subject_shape_ck
  CHECK ((subject_type = 'all') = (subject_id IS NULL))
```
The two legal shapes and nothing else: `('all', NULL)` or `('user', <uuid>)`. Written as an
**equivalence** rather than two `OR`ed clauses so it stays one readable line when `'group'` is
added — it becomes `subject_type = 'all'` on the left and nothing else changes.

```
CREATE UNIQUE INDEX entitlements_all_uk  ON entitlements (app_id)             WHERE subject_type = 'all';
CREATE UNIQUE INDEX entitlements_user_uk ON entitlements (subject_id, app_id) WHERE subject_type = 'user';
CREATE INDEX        entitlements_app_idx ON entitlements (app_id);
```

**Two partial unique indexes, not one plain `UNIQUE` — a correctness requirement, not a style
choice.** Postgres does not treat `NULL`s as equal in a `UNIQUE` constraint, so a single
`UNIQUE (subject_type, subject_id, app_id)` would consider every `('all', NULL, <app>)` row
distinct from every other and **silently permit unlimited duplicate `all` rows for the same app**.
That is not merely untidy, and the failure is quiet in a specific way worth spelling out: the read
predicate is `EXISTS`, so duplicates would *not* corrupt the library list and nothing would break
loudly — but a revoke that deletes *"the"* row would leave the app still visible, and a grant's
`ON CONFLICT` idempotency would have nothing to conflict on. Splitting by shape gives each shape a
real uniqueness key. (Postgres 15+ has `NULLS NOT DISTINCT`, which would also work; two partial
indexes are used because they additionally serve as the **lookup** indexes for the two halves of
the filter predicate and carry no version floor.)

**Both shapes may coexist for one (user, app), deliberately.** The unique indexes prevent
duplicates *within* a shape, never *across* them: "everyone may see it" and "you specifically were
granted it" are two independent facts, and revoking one must not revoke the other. The consequence
for readers is that the filter must match on **existence**, never by joining the entitlement rows
into the app query — a join emits such an app twice, and `GET /v1/apps` pages by offset with a
`limit + 1` overfetch, so a duplicated row consumes a slot, shifts the page boundary and silently
drops an app off the far end. Every single-user test passes that defect.

`entitlements_app_idx` is the app-direction lookup (`GET /v1/admin/apps/{id}/entitlements`) and the
index the `apps` cascade needs: Postgres does not auto-index the *referencing* side of a foreign
key, and `DELETE /v1/apps/{id}` is a real operator path.

**The 0043 backfill — `INSERT ... SELECT 'all', NULL, id, 'migration' FROM apps`, in the same
transaction.** This is the most load-bearing statement in the migration and the reason this table
cannot be created ahead of its readers or after them. It is described in full in the amendment
block at the top of this document; the one-line version is that **filtering an empty table blanks
every user's library on every deployment at once, and every automated gate passes while it
happens.** The backfill makes the day-one behaviour change exactly zero.

## `pending_provider_entitlement_modes` (amendment 21, #490, migration 0100)
> *Signed off by the operator on #484 (2026-10-09). A new table; no existing table changes.*

An entitlement mode an admin asked for (`control-api.md` §Provider entitlement mode, `202`)
before the provider app existed. `EnsureProviderApp` reads and deletes the row in the
transaction that creates the app, and writes the mode's grants in place of the `all` grant.
`POST`/`PATCH /v1/apps` making the provider app by hand consume it the same way, under the same
per-provider lock. No row means `all`, as before this amendment. The same writes keep one app
per provider (`control-api.md` §Provider entitlement mode); that is enforced under the lock,
not by an index on `apps.library_provider`, so apps that already shared a provider are left
alone.

| column | type | notes |
|---|---|---|
| `provider` | `TEXT` PRIMARY KEY | the `library_provider` name, lower-cased and trimmed as `EnsureProviderApp` keys it. One request per provider; a later one replaces it. No CHECK on the name: the route stores only a provider an `image_catalog` entry claims. |
| `mode` | `TEXT` NOT NULL | `CHECK (mode IN ('all','user','none'))`, the route's `ProviderEntitlementMode`. |
| `requested_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | the acting admin. Grants are written `granted_by: 'admin'`, `granted_by_user` this. **`SET NULL`, never `CASCADE`**: a cascade would delete the request and the app would be created open to everyone. A `'user'` row whose requester is gone grants nobody. |
| `requested_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when it was asked for; refreshed when replaced. |

## `library_scans` (Steam library discovery Phase 4)
> *Migration 0045. New table; changes nothing existing. One row per (user, provider app, host)
> scan job. **This is the table that lets the agent never learn a user:** the pull payload carries
> a scan id and an opaque path, and the mapping below is resolved here on receipt.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | the `scan_id` on the wire, and **the only handle the agent ever holds**. |
| `user_id` | `UUID` NOT NULL → `users(id)` **ON DELETE CASCADE** | whose home is being walked. **Never on the wire.** |
| `app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the **provider** app (the one carrying `library_provider='steam'`), not a derived tile. |
| `host_id` | `UUID` NOT NULL → `hosts(id)` **ON DELETE CASCADE** | the host holding the install. Scopes both the claim and the report, so an agent can never see or report against another host's scan. |
| `state` | `TEXT` NOT NULL | `CHECK (state IN ('pending','claimed','reported','failed'))`. See the ladder below. |
| `claimed_at` | `TIMESTAMPTZ` NULL | when an agent claimed it; a claim older than 30 minutes returns to `pending`. |
| `reported_at` | `TIMESTAMPTZ` NULL | when it reached a terminal state. |
| `error` | `TEXT` NOT NULL DEFAULT `''` | the agent's failure text, truncated. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | enqueue time; the claim order. |

The four states, and one of them is terminal-with-work-done:

- `pending` — enqueued, waiting for an agent to claim it.
- `claimed` — an agent holds it. **A claim older than 30 minutes is reaped back to `pending`**,
  and that reap is the *only* recovery for an agent that died mid-walk or a control plane that
  restarted between the claim and the report. It is also what makes the pull model survive a
  reconnect for free: the claim is a database row, not a socket, so there is nothing to correlate
  across the gap.
- `reported` — the agent reported success **and reconciliation committed**. Those are one
  transaction, so there is no "reported but not yet reconciled" state to represent.
- `failed` — the agent reported `{ok:false}`, or refused the path, or the row was expired because
  its home stopped being scannable. **A failed scan changes nothing else**: revocation is driven
  by *absence*, and absence is exactly what a transient error looks like.

```
CREATE UNIQUE INDEX library_scans_open_uk ON library_scans (user_id, app_id, host_id)
    WHERE state IN ('pending', 'claimed');
CREATE INDEX library_scans_claim_idx ON library_scans (host_id, created_at)
    WHERE state = 'pending';
```

**`library_scans_open_uk` is PARTIAL on the two open states, and that is load-bearing in both
directions.** It permits at most one *open* scan per triple, which is what makes the scheduler's
enqueue safe to run concurrently with itself — a duplicate `INSERT` is a unique violation, not a
second walk of the same tree. And because it is partial, the **history** of completed scans is
unbounded by it: it constrains the queue, not the log, so a terminal row blocks nothing. The
consequence a reader should hold onto is that a `pending` row nothing can ever claim would occupy
this index **forever** for that triple, which is why a scan whose home was tombstoned or relocated
is marked `failed` rather than left sitting.

**There is no `entries` column and no `reconciled_at`, deliberately.** Reconciliation runs in the
same transaction that sets `state='reported'`, with the report body still in hand — strictly
stronger than persisting the entries and reconciling later, because creating a tile and granting
its first entitlement then commit **together** and there is never a window in which a tile exists
with no entitlement. If the transaction fails, the scan stays `claimed`, the reaper returns it to
`pending`, and the next agent re-walks the tree. Nothing is lost, because **the filesystem, not
this table, is the source of truth.**

**Claiming is `FOR UPDATE SKIP LOCKED` scoped to the calling host.** There is no job queue in this
codebase and this contract does not introduce one: a table plus `SKIP LOCKED` is the
Postgres-native answer and it is what "state is external" (invariant #5) looks like here. Two
agents claiming simultaneously get **disjoint** sets, because each skips rows the other has locked
rather than blocking on them.

## `library_observations` (Steam library discovery Phase 4)
> *Migration 0045. New table; changes nothing existing. "Who was seen to have this installed, and
> when" — **the sole input to provider entitlement grants and revokes**.*

> **Amendment 25 — a game is pruned only when a second scan agrees (#521), additive, signed off
> by the operator 2026-10-10 for exactly this column and rule. Migration 0102.** One nullable
> column, `missing_since`, with no default and no backfill. No existing column, type,
> constraint or default changes, and every pre-0102 row reads as seen. No API shape changes
> (`control-api.md` §Library discovery, amendment 25, carries the behaviour), no new setting,
> and **`agent-api.md` is byte-identical**: the agent's report is the one it already sends.

| column | type | notes |
|---|---|---|
| `user_id` | `UUID` NOT NULL → `users(id)` **ON DELETE CASCADE** | whose install this is. The cascade is what makes the per-user inventory below disappear with the account. |
| `parent_app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the **provider** app the observation was made under. |
| `external_source` | `TEXT` NOT NULL | `'steam'` today; provider-shaped so Heroic/RomM slot in with no re-model. |
| `external_id` | `TEXT` NOT NULL | `CHECK (external_id ~ '^[1-9][0-9]{0,9}$')` — **argument-injection containment**, the same regex as `apps_external_id_ck`, `crud`'s handler pattern and the launch-time flag composer. Four validation points rather than one because the value is written by an **automated job** and read by a **shell-adjacent consumer**. |
| `name` | `TEXT` NOT NULL DEFAULT `''` | the manifest title. |
| `host_id` | `UUID` NOT NULL → `hosts(id)` **ON DELETE CASCADE** | which host it was seen on. Part of the key: a user with homes on two hosts has **two independent observation sets**, and a scan of one must never speak for the other. |
| `last_seen_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | refreshed by every successful scan that still lists it. |
| `missing_since` | `TIMESTAMPTZ` NULL | *(amendment 25 #521, migration 0102, additive)* when a successful scan of this (user, parent, host) first did not list the row. NULL, with no default, while the last scan that could speak for the row listed it. **Written** only by the reconciler, in the transaction that marks the scan `reported`: set once, to that transaction's `now()`, by the first scan that misses the row, and cleared by any scan that lists it. **Read** only by the reconciler's prune, below. A row carrying a mark is still an observation to every other reader. |

`PRIMARY KEY (user_id, parent_app_id, external_source, external_id, host_id)`, plus
`CREATE INDEX library_observations_parent_idx ON library_observations (parent_app_id,
external_source, external_id)` for the parent-scoped "Seen, not published" read, which the
user-leading primary key cannot answer without a scan.

**It records EVERY observed appid, including the ones the denylist suppresses.** That is
deliberate and it is what replaces the first draft's review queue: without it there is no record
of what discovery chose *not* to publish, and a game the built-in denylist wrongly caught would be
invisible with no way for an admin to find it — let alone `allow` it. `name` is carried here
rather than only on the tile for exactly that reason (**a suppressed appid has no tile to carry
it**), and it is additionally **half of the denylist key**, which matches on appid *or* name
prefix, so it is load-bearing for correctness and not only for presentation.

**A row disappears only when two SUCCESSFUL scans agree** *(amendment 25)*. One scan cannot
tell an uninstall from a library that was out of its reach for a moment (a mount briefly
away). So the reconciler upserts one row per reported entry,
clearing `missing_since`, and **marks** the rows of that exact (user, parent, host) triple that
the scan did not list: `missing_since = now()` where it is NULL. It **deletes** a marked row only
when a later scan of the same triple also does not list it and that scan was queued at least one
scan interval after the mark: `missing_since <= library_scans.created_at - interval`, with the
interval resolved at reconcile time (`QUASAR_LIBRARY_SCAN_INTERVAL`, else
`instance_settings.library_discovery_interval_minutes`). The mark is that report transaction's
`now()`, and a scheduled scan is queued one interval after the previous scan's queue time, so the
next scheduled scan is short of the mark by the report lag and deletes nothing. The scheduled scan
after that, queued two intervals after the marking scan, qualifies when the interval is unchanged.
A scan that falls short deletes nothing and leaves the mark where it is. A scan now queued
sooner than one interval after the mark does not qualify.
With no positive interval a scan marks and deletes nothing. The scope is the triple a
`library_scans` row names: `host_id` is in this table's key, so a scan of one host neither marks
nor confirms another host's row. A failed scan writes nothing, marks nothing and deletes
nothing. The same holds for an empty report over existing rows, and for the rows a report at
the entry cap does not list. None of them clears a mark either; only a sighting does, and a
capped report is a sighting for the rows it lists. Keeping all of this on the success path is what
stops one transient error from mass-revoking a fleet's libraries. The cost is that a
real uninstall is marked by the first scan that misses it and leaves on the second scheduled scan
after that mark, about two intervals after the mark.

**The revoke it drives is deliberately NOT host-scoped.** A provider entitlement is revoked when
**no observation remains on any host** — a user who moved a game from host A to host B still has
it, and scoping the revoke to the scanned host would revoke it on A's sweep and re-grant it on
B's, flapping the tile in and out of their library. *(Amendment 25)* A row marked
`missing_since` is still an observation here: the entitlement, the tile and a running session
are untouched until the row is deleted.

**The second-order PII, said out loud:** this table is a **per-user record of which games a person
has installed**. It is inherent to the feature the operator asked for, admins can see it by
design, and it is **new** — nothing in Quasar recorded a per-user game inventory before. It is
only appids and titles, and it cascades away with the user. What it does **not** contain is
`LastOwner`, the SteamID64 in every `appmanifest_*.acf`: the agent's parser is a key **allow-list**
(`appid`, `name`, `installdir`, `SizeOnDisk`, `StateFlags`) rather than a denylist, because Steam
adds keys over time and a denylist leaks every future key by default, and the report struct has no
field capable of holding a sixth value even if the parser were wrong.

## `library_appid_rules` (Steam library discovery Phase 4)
> *Migration 0045. New table; changes nothing existing. **Layer 2 of the denylist:
> operator-writable, overlaid at runtime over the layer-1 code constant.** One table, two
> directions, no second code path.*

| column | type | notes |
|---|---|---|
| `parent_app_id` | `UUID` NOT NULL → `apps(id)` **ON DELETE CASCADE** | the provider app the rule applies under. Rules are per-provider-app, not global. **The FK only requires an `apps` row, so "and it must actually be a library provider" is a WRITE-PATH rule, enforced at the handler as `400 validation_failed` and re-checked inside the write transaction** (`control-api.md`). It is not a `CHECK` because `library_provider` lives on a different table and a row `CHECK` cannot see it; the consequence a reader should hold onto is that the constraint set alone would happily store a rule the reconciler can never read, since the reconciler only ever joins rules whose parent carries `library_provider='steam'`. |
| `external_source` | `TEXT` NOT NULL | `'steam'` today. |
| `external_id` | `TEXT` NOT NULL | `CHECK (external_id ~ '^[1-9][0-9]{0,9}$')`. **This table needs the `CHECK` more than `apps` does**: it is **admin-writable and takes an appid straight from an HTTP body**, and the value ends up in `STEAM_STARTUP_FLAGS` via a tile. The handler validates first so a bad value is a `400` and not a `500`; the `CHECK` is the durable guard and the only one that survives an admin editing the row later. |
| `rule` | `TEXT` NOT NULL | `CHECK (rule IN ('ignore','allow'))`. `'ignore'` suppresses an appid the built-in denylist does not know about; `'allow'` un-suppresses a game it wrongly caught. |
| `note` | `TEXT` NOT NULL DEFAULT `''` | why, for the next operator. Truncated at the handler. |
| `created_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | the acting admin. **`SET NULL`, not `CASCADE`** — deleting the operator who wrote a rule must not silently un-suppress every appid they ignored. Same call as `entitlements.granted_by_user`. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | set, and re-set on replace. |

`PRIMARY KEY (parent_app_id, external_source, external_id)`. **The primary key is the idempotency
key**: a rule is set, replaced or deleted, never accumulated, which is what lets the API be one
`PUT` rather than a create/update pair.

**The ladder, evaluated per observed appid, first match wins:**

1. an `allow` rule exists → **publish**;
2. an `ignore` rule exists → **suppress**;
3. the built-in denylist matches the appid **or** a case-insensitive name prefix → **suppress**;
4. otherwise → **publish**.

Rung 1 above rung 3 is what makes a wrongly-denylisted game **recoverable without a release**, and
that is the entire reason this table exists: updating layer 1 is a code change and an operator
cannot wait for one. Rung 2 above rung 4 is what makes an operator's Ignore stick. (A fifth rung,
the opt-in `QUASAR_STEAM_APPDETAILS_LOOKUP`, is *appended* and is never consulted for an appid a
rule decided — see `control-api.md`.)

**Suppression is a hide, never a delete, and the schema is why.** `apps.parent_app_id` cascades,
`user_app_favourites` cascades on `app_id`, and `app_artwork` cascades on `app_id`, so **`DELETE`ing
a junk tile destroys every user's favourite of it and its artwork row, irreversibly** — and the
next scan re-creates a bare row anyway, because the appid is still on disk. So an `ignore` writes
this row, sets `enabled = false` on the tile, and revokes that tile's `granted_by='provider'`
entitlements: three things, none of them a delete.

Durability across scans rests on **two independent facts, deliberately**, because either alone is a
resurrection bug: this row makes the reconciler skip the appid, **and** the reconciler never
modifies an existing tile (`ON CONFLICT DO NOTHING`, not `DO UPDATE`), so `enabled = false` is
never flipped back even if this row were somehow lost.

## `compat_tools` (compatibility tools, amendment 56, accreleus/quasar#1066, migration 0113)
> *New table; changes nothing existing. Pre-approved by the owner 2026-11-06. The catalogue of
> compatibility tools (`control-api.md` §Compatibility tools). Valve builds and the recommended
> list are code-owned rows reconciled at boot; `tag` rows are added by an admin. Rows are never
> deleted in this amendment.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | |
| `kind` | `TEXT` NOT NULL DEFAULT `'proton'` | `CHECK (kind IN ('proton'))`. Provider-neutral: no column here names Steam except `steam_name`, the Steam binding's key. |
| `family` | `TEXT` NOT NULL | `CHECK (family IN ('valve','ge'))`. |
| `source` | `TEXT` NOT NULL | `CHECK (source IN ('steam','recommended','tag'))`. |
| `tag` | `TEXT` NULL UNIQUE | `CHECK (tag IS NULL OR tag ~ '^GE-Proton[0-9]{1,3}-[0-9]{1,4}$')`. The GE release tag. |
| `steam_name` | `TEXT` NULL UNIQUE | `CHECK (steam_name IS NULL OR steam_name ~ '^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$')`. The name Steam registers the tool under; a GE name must also start with `GE-Proton` (`compat_tools_shape`). For GE, read from the verified tarball's `compatibilitytool.vdf` by the first host to install it, **bound** then (a differing name from another host is refused); NULL until then. **This grammar is injection containment**: the value becomes a directory name on hosts and a token in `QUASAR_COMPAT_TOOLS`, so it is checked here, at the control plane, at the agent and in the Steam image's wrapper. |
| `display_name` | `TEXT` NOT NULL | |
| `recommended` | `BOOLEAN` NOT NULL DEFAULT `false` | on this Quasar release's recommended list; set by the boot reconcile. |
| `name_conflict` | `BOOLEAN` NOT NULL DEFAULT `false` | set when a host reported a Steam name for this tag that fails the grammar, is reserved or another row holds (`control-api.md` §Install job). While true the tool is out of desired state and reads `failed` (`name_conflict`) on every host. Cleared only when an admin disables and re-enables the tool. Always `false` on a Valve row. |
| `pin_conflict` | `BOOLEAN` NOT NULL DEFAULT `false` | set by the boot reconcile when the recommended list ships this tag with a different SHA-512 from the row's (`control-api.md` §The catalogue). While true the tool is out of desired state and enabling it is `409 compat_tool_pin_conflict`. Cleared when a later release ships the row's own SHA-512. Always `false` on a Valve row. |
| `first_enabled_at` | `TIMESTAMPTZ` NULL | when the tool was first enabled; never cleared. `DELETE /v1/admin/compat-tools/{id}` is allowed while it is NULL, or for a disabled `pin_conflict` row nothing references (no mapping, not the default, no host install, no live session mounting it; `control-api.md` §Every state has an exit). |
| `force_remove_pending_at` | `TIMESTAMPTZ` NULL | set by `force-remove`; while set, the control plane re-runs its stop step at startup and every 60 s. The stop step targets only sessions created at or before this time; it is cleared when none of those remain live. The crash-safe record of a pull in progress. |
| `enabled` | `BOOLEAN` NOT NULL DEFAULT `false` | admin-owned; the reconcile never writes it (a new Valve row is inserted `true`). For GE, enabled = desired on every host. |
| `asset_name` | `TEXT` NULL | `<tag>-x86_64.tar.gz` or `<tag>.tar.gz`. The URL is derived from `tag` and this, never stored. |
| `asset_size_bytes` | `BIGINT` NULL | `CHECK (asset_size_bytes IS NULL OR asset_size_bytes BETWEEN 1 AND 2147483648)` (trust rule T3). |
| `asset_sha512` | `TEXT` NULL UNIQUE | `CHECK (asset_sha512 IS NULL OR asset_sha512 ~ '^[0-9a-f]{128}$')`. Pinned in the release for `recommended`; from the release's `.sha512sum` at add time for `tag`. |
| `created_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | the admin who added a `tag` row; NULL for code-owned rows. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | shared `set_updated_at()` trigger. |

```sql
CONSTRAINT compat_tools_shape CHECK (
  (family = 'valve' AND source = 'steam' AND tag IS NULL AND asset_name IS NULL
     AND asset_size_bytes IS NULL AND asset_sha512 IS NULL
     AND steam_name IS NOT NULL AND steam_name ~ '^proton_(experimental|hotfix|[0-9]{1,3})$')
  OR
  (family = 'ge' AND source IN ('recommended','tag') AND tag IS NOT NULL
     AND asset_name IN (tag || '-x86_64.tar.gz', tag || '.tar.gz')
     AND asset_size_bytes IS NOT NULL AND asset_sha512 IS NOT NULL
     AND (steam_name IS NULL OR (steam_name ~ '^GE-Proton'
          AND lower(steam_name) !~ '^(proton_|steamlinuxruntime|legacysteamruntime)'))))
```

## `compat_tool_mappings` (amendment 56, accreleus/quasar#1066, migration 0113)
> *New table. One row per game: the per-game tool mapping, fleet-wide, keyed by the provider's
> game id, never by an app row or a user's tile.*

| column | type | notes |
|---|---|---|
| `provider` | `TEXT` NOT NULL | `CHECK (provider IN ('steam'))`. Widened by a later provider's amendment. |
| `external_id` | `TEXT` NOT NULL | `CHECK (external_id ~ '^[1-9][0-9]{0,9}$')`, the `apps_external_id_ck` regex: argument-injection containment, because the appid reaches `QUASAR_COMPAT_TOOLS` and `config.vdf`. Appid `0` (the fleet default's slot) is `instance_settings.compat_tool_default_id`, never a row. |
| `tool_id` | `UUID` NOT NULL → `compat_tools(id)` **ON DELETE RESTRICT** | an enabled tool at write time; disabling a mapped tool is refused by the API. |
| `forced` | `BOOLEAN` NOT NULL DEFAULT `false` | true: overwrite the user's own choice in Steam. |
| `updated_by` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `revision` | `BIGINT` NOT NULL DEFAULT `nextval('compat_tool_mappings_revision_seq')` | *(Amendment 90, accreleus/quasar#1555, migration 0118, 2026-11-18, erratum.)* Set at insert and again (`nextval`) on every replace. Every write holds the mapping lock from before it until commit, so revision order is commit order. Compared with `sessions.compat_mapping_revision` by the swap guard; `updated_at` is display only, since `now()` is the transaction's start. |

`PRIMARY KEY (provider, external_id)`: a mapping is set, replaced or cleared, never accumulated.
`CREATE INDEX compat_tool_mappings_tool_idx ON compat_tool_mappings (tool_id)` for the in-use
check. At most 1000 rows, enforced by the API.

## `host_compat_tools` (amendment 56, accreleus/quasar#1066, migration 0113)
> *New table. The GE tools a host reports installed (`agent-api.md` `capacity.compat_tools.tools`),
> replaced wholesale for the host on each report that carries the field. Read by placement, the
> session's tool list, the reconciler and the host card. Reporter truth, never desired state.*

| column | type | notes |
|---|---|---|
| `host_id` | `UUID` NOT NULL → `hosts(id)` **ON DELETE CASCADE** | |
| `name` | `TEXT` NOT NULL | `CHECK (name ~ '^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$')`. The Steam name and directory name. |
| `tag` | `TEXT` NOT NULL | `CHECK (tag ~ '^GE-Proton[0-9]{1,3}-[0-9]{1,4}$')`, as reported. |
| `sha512` | `TEXT` NOT NULL | `CHECK (sha512 ~ '^[0-9a-f]{128}$')`. Joined to `compat_tools.asset_sha512`; a row matching no catalogue row is listed on the host card for removal only. |
| `bytes` | `BIGINT` NOT NULL | `CHECK (bytes >= 0)`. Unpacked size. |

`PRIMARY KEY (host_id, name)`.

## `library_drives` *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
> *New table; changes nothing existing. Migration 0132 ("0132 — library drives", below). One row per
> library drive: one directory on one host, its root, offered to chosen users of one library
> provider app (`control-api.md` §Library drives). A row outlives its drive: deleting a drive
> retires the row, which keeps the root reserved until it is forgotten. The directory and
> what is in it are never Quasar's to delete.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | |
| `name` | `TEXT` NOT NULL | `CHECK (char_length(name) BETWEEN 1 AND 64)`. The admin's label; the only column besides `enabled`, `retired_at` *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* and `aliases` a route changes. |
| `app_id` | `UUID` NULL → `apps(id)` **ON DELETE SET NULL** | the library provider app the drive serves; fixed at creation. A root app with `library_provider = 'steam'` and an effective managed home (amendment 82) at write time, enforced by the API. NULL only on a retired row: the app's delete retires its drives in the same transaction, so the root stays reserved after the app is gone. |
| `host_id` | `UUID` NOT NULL → `hosts(id)` **ON DELETE CASCADE** | the host that holds the directory; fixed at creation. `CASCADE`: a deleted host is no longer known to the control plane, and neither are its roots. |
| `host_path` | `TEXT` NOT NULL | `CHECK (octet_length(host_path) <= 1024 AND host_path ~ '^/' AND host_path <> '/')`. The drive's root on the host; fixed at creation. It is never bound into a session: only a user's folder in it is. The full path rules are the API's and the agent's (`control-api.md` §Library drives, "Path rules"); the CHECK is the floor. **Admin-only**: no non-admin read serves it. |
| `aliases` | `TEXT[]` NOT NULL DEFAULT `'{}'` | *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* `CHECK (cardinality(aliases) <= 63)`: the 64 names per host, less the root. Migration 0134 *(Erratum to amendment 143, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*. Other absolute paths on the host that lead to the root or to part of it, as the admin declared them, in byte order. Reserved as `host_path` is and never bound (`control-api.md` §Library drives, "The drive"). The path rules are the API's. **Admin-only**, as `host_path`. |
| `container_path` | `TEXT` NOT NULL | `CHECK (octet_length(container_path) <= 1024 AND container_path ~ '^(/[A-Za-z0-9._-]+)+$')`. Where a session sees its folder; fixed at creation. **This grammar is injection containment**: the value is written into `QUASAR_LIBRARY_DRIVES` and into `libraryfolders.vdf`, so it is checked here, at the API, at the agent and in the Steam image's wrapper. |
| `enabled` | `BOOLEAN` NOT NULL DEFAULT `true` | a disabled drive is carried by no session scheduled from then on; a live session keeps what it was scheduled with. |
| `retired_at` | `TIMESTAMPTZ` NULL | set by `DELETE /v1/admin/library-drives/{id}` and by the delete of the drive's app; never cleared. A retired row is no drive: it is listed only as a retired root, scheduled into no session, and has no assignments. **Its root is still reserved.** A row is deleted in three ways and no other: `POST …/{id}/release`, the delete of its host (cascade), and the migration's down. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | shared `set_updated_at()` trigger. |

```sql
CONSTRAINT library_drives_retired_ck CHECK (retired_at IS NOT NULL OR app_id IS NOT NULL)
CREATE UNIQUE INDEX library_drives_host_path_uk      ON library_drives (host_id, host_path);
CREATE UNIQUE INDEX library_drives_container_path_uk ON library_drives (app_id, host_id, container_path) WHERE retired_at IS NULL;
CREATE UNIQUE INDEX library_drives_name_uk           ON library_drives (app_id, host_id, name)           WHERE retired_at IS NULL;
```

`library_drives_host_path_uk` covers every row, retired ones included: **a root is reserved for
as long as its row exists.** The two partial indexes hold the equal-path and equal-name halves of
the API's rules among live drives whatever `enabled` says, so enabling a drive can never collide.
The rest is enforced by the API under the **drive lock**, one transaction-scoped advisory lock
taken by every drive route's write, by every write of `mounts` on an app or a runtime preset
through any door, and by the delete of an app, a host or a user, after any provider-app lock and before any row
lock (`control-api.md` §Library drives, "Reserved roots"): no root equal to, containing or under
another root of the host, a declared mount source, a managed home's host path on that host,
*(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* that host's homes root, or a
source a runtime on that host may still be bound to (`sessions.mount_sources`, read for every
session whose cleanup is not proven); no collision
with the home container path or a declared destination; at most 64 rows per host; and at most 4
enabled, unretired drives per (`app_id`, `host_id`). That limit counts enabled rows only.
*(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* An alias is held to all of it as a root is, and the 64 count
roots and aliases together. While any root is reserved, the declared mount sources are also held to
two rules among themselves (`control-api.md` §Library drives, "Which names are compared").

## `library_drive_assignments` *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
> *New table, same migration. Who a drive is assigned to, in the entitlement's subject shape
> (`entitlements`). **Presence of the row is the fact.** `PUT
> /v1/admin/library-drives/{id}/assignments` replaces a drive's rows as a whole; retiring a
> drive deletes them.*

| column | type | notes |
|---|---|---|
| `drive_id` | `UUID` NOT NULL → `library_drives(id)` **ON DELETE CASCADE** | |
| `subject_type` | `TEXT` NOT NULL | `CHECK (subject_type IN ('user','all'))`, as `entitlements.subject_type`; widening to `'group'` is additive the same way. |
| `subject_id` | `UUID` NULL → `users(id)` **ON DELETE CASCADE** | the user, `NULL` for `'all'`. Deleting a user removes the row and **nothing on any host**. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

```sql
CONSTRAINT library_drive_assignments_subject_shape_ck
  CHECK ((subject_type = 'all') = (subject_id IS NULL))
CREATE UNIQUE INDEX library_drive_assignments_all_uk  ON library_drive_assignments (drive_id)             WHERE subject_type = 'all';
CREATE UNIQUE INDEX library_drive_assignments_user_uk ON library_drive_assignments (drive_id, subject_id) WHERE subject_type = 'user';
CREATE INDEX        library_drive_assignments_subject_idx ON library_drive_assignments (subject_id);
```

Two partial unique indexes, for the reason `entitlements` has two. The API writes a drive's set
in one transaction.

## `library_drive_folders` *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
> *New table, same migration. The folder each user has on each drive: a random name the control
> plane mints, so that nothing sent to a host says whose folder it is (`control-api.md` §Library
> drives). Read by `GET /v1/admin/library-drives/{id}/folders`, admin-only.*

| column | type | notes |
|---|---|---|
| `folder` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | the directory name in the drive's root. Random: derived from nothing about the user or the drive. Sent to the agent in canonical lowercase form. A value that collides with an existing row is minted again. |
| `drive_id` | `UUID` NOT NULL → `library_drives(id)` **ON DELETE CASCADE** | a folder belongs to one drive. Retiring the drive keeps the rows; releasing it drops them. The directories stay on the host. |
| `user_id` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | whose folder it is. `NULL` only after the account is deleted: the record stays as a folder of no user. **No row with a `NULL` user is ever scheduled into a session.** |
| `bound_at` | `TIMESTAMPTZ` NULL | when a session first bound the folder: stamped once, in the transaction that stores the first `running` of a session whose scheduled set holds it. `NULL` means no session has. A launch's descriptor takes `created` as `bound_at IS NOT NULL`, read in its scheduling transaction. *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* It is `bound_at IS NOT NULL OR existing_library = 'accepted'`. |
| `detached_at` | `TIMESTAMPTZ` NULL | set once, never cleared: a session whose scheduled set held this folder with `created: false` reached a terminal state while `bound_at` was still `NULL`, once the session's dispatch was bound (`sessions.managed_home_id` is set), so a `session_assign` carrying the descriptor may have been handed to a connection and the control plane cannot say whether the directory was made (`control-api.md` §Library drives, "At launch"). The row **keeps its user**, so the folders route still says whose it is. **A detached row is never scheduled into a session**; the user's next launch mints a new row. Not bounded per user in this amendment. *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* It is also set by `POST …/folders/{folder}/detach`, on a row whose `existing_library` is not NULL and on no other. |
| `existing_library` | `TEXT` NULL | *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* `CHECK (existing_library IN ('awaiting','accepted'))`. NULL: a launch minted the row. `'awaiting'`: `POST …/{id}/folders` minted it for a Steam library its user already has, and **it is scheduled into no session**. `'accepted'`: the host's agent checked that library and `POST …/folders/{folder}/accept` recorded it; it is scheduled like any folder. It goes from `'awaiting'` to `'accepted'` and changes in no other way; a detached row keeps it (`control-api.md` §Library drives, "An existing Steam library"). |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

```sql
CREATE UNIQUE INDEX library_drive_folders_user_uk ON library_drive_folders (drive_id, user_id) WHERE user_id IS NOT NULL AND detached_at IS NULL;
CREATE INDEX        library_drive_folders_user_idx ON library_drive_folders (user_id);
```

A row is inserted by the transaction that schedules a session carrying the drive for a user
who has no row there that is not detached (`INSERT … ON CONFLICT DO NOTHING`, then read: a
concurrent insert that loses reads the winner's row), and by nothing else: no scan and no admin
write mints one. It reads the folder record `FOR UPDATE`, and the terminal transaction that
detaches a record locks it the same way, so each sees the other. Unassigning a user keeps the
row, so the same folder comes back with the drive.

*(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* One admin write does mint a row, as `'awaiting'`: `POST
/v1/admin/library-drives/{id}/folders`. It holds the drive's row `FOR UPDATE`, which a scheduling
transaction share-locks before it reads the folder row, so the two never both mint.
`library_drive_folders_user_uk` covers a waiting row like any other: a user has at most one row on
a drive that is not detached.

**The pairing of a folder with a user is read in a scheduling transaction and nowhere else.**
Scheduling puts a folder in a session's set only when a row that is not detached pairs it with
that session's owner; a claim and a park read a row here only to compare sets, and record a
copy.
From then on the descriptor in `sessions.library_drives` is the authority: dispatch, adoption
and a replacement container need no row here, and deleting or detaching one changes no session
already scheduled.

## `jobs` (background-jobs framework, 2026-08-12)
> *Migration 0066. New table; changes nothing existing. The registry row for one piece of
> background work. **Its columns are split by OWNERSHIP and the split is load-bearing:** identity
> (`name`, `description`, `plane`, `scope`, `managed`) is owned by CODE and reconciled at every
> boot; schedule (`enabled`, `schedule_kind`, `interval_secs`, `window_*`, `timezone`,
> `history_limit`) is owned by an ADMIN and is never overwritten by a sync. A boot that clobbered
> an admin's 02:00–06:00 window because a developer edited a literal would make the whole surface
> untrustworthy, so the reconcile writes the two sets with different SQL rather than one blanket
> upsert.*

| column | type | notes |
|---|---|---|
| `id` | `TEXT` PRIMARY KEY | the code-owned dotted identifier (`artwork.sweep`). **Not a generated uuid** — a job's identity is authored in code, so the id in the URL, the id in the log line and the primary key are one string. |
| `name` | `TEXT` NOT NULL | operator-facing display name. Code-owned. |
| `description` | `TEXT` NOT NULL DEFAULT `''` | what the job does. Code-owned; for an unmanaged row it is also the API's `unmanaged_note`. |
| `plane` | `TEXT` NOT NULL | `CHECK (plane IN ('control','agent'))`. Where the work executes — it decides which of the two dispatch paths ever sees a run, not merely how it is displayed. |
| `scope` | `TEXT` NOT NULL | `CHECK (scope IN ('instance','host'))`. `instance` = one run for the deployment; `host` = one independent run per host. |
| `managed` | `BOOLEAN` NOT NULL DEFAULT `TRUE` | `false` is the **"listed but not adopted"** state: the row exists so the Jobs page can show an operator a goroutine they cannot otherwise see, and the list of unmanaged rows doubles as the adoption backlog. It is never scheduled and has no run history. |
| `enabled` | `BOOLEAN` NOT NULL DEFAULT `TRUE` | the operator's kill switch. A disabled job never runs, **not even from a manual trigger**. |
| `schedule_kind` | `TEXT` NOT NULL | `CHECK (schedule_kind IN ('interval','event','manual'))`. |
| `interval_secs` | `INTEGER` NULL | `CHECK (interval_secs IS NULL OR interval_secs >= 60)`. The 60 s floor is deliberate: the dispatcher tick is 10 s, and a job that wants to run more often than once a minute is not a background job. Measured from the **end** of the previous run. |
| `window_start` | `TIME` NULL | permitted run window, evaluated in `timezone`. A window that **wraps midnight** (22:00 → 04:00) is legal. |
| `window_end` | `TIME` NULL | the window governs **STARTING** a run, never stopping one: killing a half-finished dedupe pass or a half-built template is worse than overrunning by minutes. |
| `window_days` | `SMALLINT[]` NOT NULL DEFAULT `'{}'` | 0 = Sunday … 6 = Saturday, matching Go's `time.Weekday`. Empty = every day. **A day constrains the instant the window OPENS**, so a wrapping window on `{5}` runs Friday 22:00 → Saturday 04:00. |
| `timezone` | `TEXT` NOT NULL DEFAULT `'UTC'` | IANA name. Only the *window* is zone-sensitive; an interval is a duration in absolute time. |
| `history_limit` | `INTEGER` NOT NULL DEFAULT `50` | `CHECK (history_limit BETWEEN 1 AND 500)` — how many `job_runs` rows this job retains. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | maintained by the shared `set_updated_at` trigger. |

```sql
CONSTRAINT jobs_window_paired     CHECK ((window_start IS NULL) = (window_end IS NULL)),
CONSTRAINT jobs_interval_needed   CHECK (schedule_kind <> 'interval' OR interval_secs IS NOT NULL),
CONSTRAINT jobs_window_days_valid CHECK (window_days <@ ARRAY[0,1,2,3,4,5,6]::SMALLINT[])
```

**There is no seeding in the migration, deliberately.** *Which* jobs exist is code-owned and
reconciled at boot (the same shape `settings` seeding already uses), so adopting a job never means
editing an applied migration.

## `job_runs` (background-jobs framework, 2026-08-12)
> *Migration 0066. New table; changes nothing existing. Every run of every job on either plane — a
> control-plane sweep and an agent-side warm-up produce the **same row shape**, distinguished only
> by `host_id`. **A `pending` row IS the next run**: there is deliberately no `next_run_at` column
> on `jobs`, because a denormalized next-run timestamp is exactly the derived state that drifts out
> of sync with the thing it describes.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PRIMARY KEY DEFAULT `gen_random_uuid()` | the `run_id` on the wire, and the only run handle an agent ever holds. |
| `job_id` | `TEXT` NOT NULL → `jobs(id)` **ON DELETE CASCADE** | |
| `host_id` | `UUID` NULL → `hosts(id)` **ON DELETE CASCADE** | NULL for a `scope='instance'` job; the target host for a `scope='host'` one. **The agreement between this and `jobs.scope` is enforced in Go, not by a `CHECK`**: a cross-table invariant is not expressible as a row constraint, and a tautological `CHECK` that pretends otherwise is worse than an honest comment. |
| `state` | `TEXT` NOT NULL | `CHECK (state IN ('pending','running','succeeded','failed','deferred','skipped','aborted'))`. `deferred` = the job's own gate refused (an outcome, not an error); `aborted` = the claim-timeout reaper's verdict, and the one state a host may never report about itself. |
| `trigger` | `TEXT` NOT NULL | `CHECK (trigger IN ('schedule','manual','event'))`. |
| `actor_user_id` | `UUID` NULL → `users(id)` **ON DELETE SET NULL** | who pressed Run now. `SET NULL` so deleting an operator does not delete the record that a run happened. |
| `attempt` | `INTEGER` NOT NULL DEFAULT `1` | `CHECK (attempt >= 1)`. The deferral ladder's counter (30 s doubling, capped at 15 min). **PERSISTED**, unlike the in-memory backoff it replaces, so a back-off decision survives an agent reconnect and a control-plane restart — and, for the first time, is visible to an operator. |
| `scheduled_for` | `TIMESTAMPTZ` NOT NULL | when this run may start. For a `pending` row this **is** the job's next-run time. |
| `claimed_at` | `TIMESTAMPTZ` NULL | stamped when a dispatcher or an agent claims the row; the reaper's input. |
| `template_publish_claim_token` | `UUID` NULL *(RH05 #344, 0093)* | Random per-claim token for a capable `template.warmup` runner. Replaced atomically on every claim; internal, absent from public job reads/logs/diagnostics. |
| `template_publish_connection_id` | `TEXT` NULL *(RH05 #344, 0093)* | The host's current database source-policy registration epoch at claim. A reconnect changes the host epoch and invalidates an older worker. Internal only. |
| `publish_permit_accepted_at` | `TIMESTAMPTZ` NULL *(RH05 #344, 0093)* | Stamped by the conditional final-permit SQL statement only when all current predicates hold. Evidence for a later successful run report, never reusable authorization or proof that publication completed. Internal only. |
| `started_at` | `TIMESTAMPTZ` NULL | |
| `finished_at` | `TIMESTAMPTZ` NULL | duration is **derived** from these two, never stored. |
| `params` | `JSONB` NOT NULL DEFAULT `'{}'::jsonb` | the opaque per-job JSON the control plane stored when it materialized the run (for an event trigger, whatever the event carried). Handed to the runner verbatim; **the framework never interprets it**. |
| `summary` | `JSONB` NOT NULL DEFAULT `'{}'::jsonb` | the runner's own result blob, in its own vocabulary. |
| `error` | `TEXT` NULL | failure text for a `failed` run. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |

```sql
CONSTRAINT job_runs_summary_bounded CHECK (octet_length(summary::text) <= 4096),
CONSTRAINT job_runs_params_bounded  CHECK (octet_length(params::text)  <= 4096)
```

Both bounds are the **same 4096-byte ceiling `admin_activity.details` already uses**. A summary
that blows the bound **fails the REPORT, never the run** — the work happened, and losing the record
of a successful pass because its bookkeeping was verbose would be the wrong failure.

```sql
CREATE UNIQUE INDEX job_runs_open_per_target
    ON job_runs (job_id, COALESCE(host_id, '00000000-0000-0000-0000-000000000000'::uuid))
    WHERE state IN ('pending', 'running');

CREATE INDEX job_runs_due     ON job_runs (scheduled_for) WHERE state = 'pending';
CREATE INDEX job_runs_claimed ON job_runs (claimed_at)    WHERE state = 'running';
CREATE INDEX job_runs_history ON job_runs (job_id, created_at DESC);
CREATE INDEX job_runs_host    ON job_runs (host_id, created_at DESC) WHERE host_id IS NOT NULL;
```

**`job_runs_open_per_target` is THE single-flight guarantee**, and it lives in the database rather
than in code so that a second dispatcher instance, a double-clicked "Run now" and a racing event
trigger are **impossible rather than merely unlikely**. The zero UUID stands in for "no host" so
that instance-scoped rows collide with **each other** — a plain partial index on a nullable column
would not, since `NULL <> NULL`. The index is the **invariant, not the error path**: every insert
goes through one materialize helper that treats a unique violation as "a run is already open" and
returns that run, rather than surfacing a constraint error. The remaining four indexes are the
dispatcher's hot paths: the due-run scan, the abandoned-claim reap, and the two history reads (per
job for the viewer, per host for a host detail page).

## `platform_releases` (platform-release amendment 1, migration 0074)
> *Additive amendment (#104/#106, migration 0074). A new table; it changes no existing table.
> One row per **platform release** this instance's detector has seen — the control-plane and
> node-agent images built from one commit and published together (`CONTEXT.md` "Platform
> release"). It is a **cache of what exists**, never a record of what was done: the apply-history
> table belongs to amendment 2. Read by `control-api.md` §Platform releases.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | stable across detections — the handle the release view serves as `PlatformRelease.id` and amendment 2's apply will name. |
| `channel` | `TEXT` NOT NULL | `CHECK (channel IN ('stable','edge','preview'))` — **unchanged by amendment 3; `'preview'` added by amendment 48 (#840, migration 0107)**, whose builds are rows of their own, as edge's are. Which source this row was discovered from. The table holds **all three** at once; the instance's `instance_settings.release_channel` selects which are shown, so switching channels needs no re-detection of the other one. `beta` is not a value here: every GitHub Release, prerelease or not, is stored on `'stable'` carrying its `prerelease` flag, and `beta` is the channel that selects those rows *without* filtering the flagged ones out. A `'beta'` row would be a second copy of a `'stable'` one under a second key, and switching channels would then mean re-detecting. |
| `version` | `TEXT` NULL | stable semver **without** a leading `v` (`'0.2.0'`, `'0.2.0-rc.1'`). **NULL on `edge`** — an edge build is a commit, not a version, and a synthesized one would be rendered to an operator as if it were real. |
| `source_commit` | `TEXT` NOT NULL | full 40-character lowercase hex. The identity on both channels, which is why it is NOT NULL while `version` is nullable. |
| `built_at` | `TIMESTAMPTZ` NOT NULL | when the release was built; the **second** ordering key. |
| `schema_version` | `INTEGER` NOT NULL | the highest migration version the release's control-plane image embeds. The **first** ordering key and the ADR 0002 gate: a release whose `schema_version` is below the installed control plane's is never offered, on either channel, because the control plane cannot boot against a database ahead of it. |
| `prerelease` | `BOOLEAN` NOT NULL DEFAULT `false` | true for a prerelease tag. Stored so a release candidate is *discoverable* while the `stable` channel filters it out of the view. |
| `manifest` | `JSONB` NULL | the **release manifest** asset (`platform-release-manifest.json`) as parsed JSON — `control-api.md` `ReleaseManifest`. **NULL on `edge`**, which publishes no asset. On `preview`, the preview manifest (amendment 48). Stored whole rather than exploded into columns for the same reason `hosts.readiness` is: the asset's format is versioned by its own `format_version` and can grow without a migration. *(Amendment 104, accreleus/quasar#1695, no migration; approved by the release lead under the low-risk rule; confirmed 2026-12-25 by the owner.)* The column is `JSONB`, so the stored value is the manifest's content, not its published bytes: whitespace, the trailing newline and object-key order are not kept, and the manifest's signature (ADR 0003, over the exact bytes) cannot be checked against this row. The signature is checked on the fetched bytes before the row is written, and the recovery actor fetches and verifies its own copy at apply time; anything that must re-check a signature later fetches the asset again. |
| `notes` | `TEXT` NOT NULL DEFAULT `''` | the release notes, markdown, verbatim from the GitHub Release's `body` field. **`''` on `edge`** (no notes exist) — NOT NULL with a default so every consumer renders one type. Untrusted upstream text: sanitized at render, never at write, so what is stored stays what was published. |
| `compare_url` | `TEXT` NULL | on `edge`, the GitHub compare link between the installed and this build's commits — what stands in for absent notes. NULL on `stable`. |
| `discovered_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when **this instance** first saw the release. Provenance, not ordering: two instances can legitimately disagree, and ordering is `schema_version` then `built_at`. |

**Constraints.**
- `UNIQUE (channel, source_commit)` — one row per build per channel, and the detector's idempotency
  key: re-running detection re-observes the same commits and must not accumulate duplicates. It is
  `(channel, source_commit)` rather than `source_commit` alone because the same commit can
  legitimately be published to both channels (an edge build that is later tagged).
- `UNIQUE (version) WHERE version IS NOT NULL` — a partial unique index. A semver names exactly one
  release; two rows claiming `0.2.0` means something upstream is wrong and must fail loudly rather
  than be shown twice. Partial because every `edge` row has a NULL `version` and a plain unique
  index would be satisfied by them anyway (NULL ≠ NULL) — the partial form states the intent.

**Detection semantics this table exists to support.**
- **The last known list survives a failed detection.** A failure records the job's error (and
  `last_error` on the view) and writes **nothing** here — an unreachable GitHub or registry must not
  empty an operator's Releases page.
- **Detection never deletes a row.** A row is a fact about a published release, and a release that
  scrolls off the upstream listing did not stop existing. Rows leave only by an operator-run
  cleanup, which this amendment does not add.
- **Nothing here is an apply record.** No column says what was installed, when, or by whom; the
  installed side is `hosts`' identity columns and the control plane's own build stamps. Amendment 2
  adds the per-target apply history, and it will be a separate table for exactly this reason.

## `platform_release_notifications` (release notifications, amendment 4, migration 0080)
> *Additive amendment (#123, migration 0080). A new table; it changes no existing table. One row
> per platform release an outbound notification has been **attempted** for. Read and written by
> `control-api.md` §"Release notifications".*

Detection runs weekly **and** on demand ("Check now"), so the same release is re-observed
indefinitely. This table is what makes an announced release stay announced.

| column | type | notes |
|---|---|---|
| `release_id` | `UUID` PK → `platform_releases(id)` **ON DELETE CASCADE** | the release this row is the notification record for. **The key is the release, not a timestamp watermark**: a watermark ("notified everything published before T") silently swallows a release published out of order or re-detected after a channel switch, and the identity of the thing announced is the only key that cannot drift. **CASCADE** because `platform_releases` is a cache — a notification record for a release that no longer exists would suppress nothing and explain nothing. (The opposite call from `platform_apply_runs.release_id`, which is RESTRICT, and for the opposite reason: that table records what was *done*, this one records only that a message was sent.) |
| `status` | `TEXT` NOT NULL | `CHECK (status IN ('delivered','failed'))`. **`delivered` is terminal** — the release is never announced again. `failed` is retried on the next detection pass until the attempt cap. |
| `attempts` | `INTEGER` NOT NULL DEFAULT `0` | `CHECK (attempts >= 0)`. How many detection **passes** this release has cost, **not HTTP requests** — the retries within one pass are the server's business. It is what bounds a permanently-broken URL to a finite amount of noise; the cap itself is a constant in the server, not a CHECK, because a schema that also encoded it would be a second place to change it. |
| `last_attempt_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | when the last attempt ran. The ordering key for "the last delivery on this instance". |
| `last_status_code` | `INTEGER` NULL | the receiver's HTTP status, or **NULL when the request never got one** (DNS, TLS, a refused dial, the egress allowlist). Those are different failures and an operator reading this needs to tell them apart. |
| `last_error` | `TEXT` NULL | bounded operator prose, NULL on success. **Never the webhook URL** and never the signing secret: nothing that writes this row has either in scope. |
| `delivered_at` | `TIMESTAMPTZ` NULL | set once, on the delivery that succeeded, and never rewritten. |

`CHECK ((status = 'delivered') = (delivered_at IS NOT NULL))` — the two halves of "delivered"
cannot disagree.

- **The claim is one statement holding a LEASE** (amendment 7, #123). A pass takes the right to
  send with a single
  `INSERT … ON CONFLICT (release_id) DO UPDATE … WHERE status = 'failed' AND attempts < <cap>
  AND last_attempt_at < now() - <lease>`, so a scheduled pass and a "Check now" racing on the same
  release cannot both POST it: the loser matches no row and sends nothing.
  **The lease is load-bearing, not belt-and-braces.** A claim leaves the row at
  `status = 'failed'` for the whole send, which is indistinguishable from "an earlier pass failed,
  retry me" — so without it an overlapping pass matched the same row and both POSTed. The lease
  must exceed the delivery retry ladder's worst case, and refusing a row touched inside it is what
  makes the claim exclusive. It also means the guarantee belongs to **this table**, rather than
  being a side effect of the jobs framework single-flighting the detection job: it still holds with
  a second control-plane replica.
- **A test send writes nothing here.** `POST /v1/admin/platform/release-webhook/test` must never
  be able to consume a release's dedupe record and suppress the real notification for it.

## `platform_apply_runs` (platform-release apply, amendment 2, migration 0075)
> *Additive amendment (#104/#114, migration 0075). A new table; it changes no existing table.
> One row per **fleet apply** — an admin asking that one platform release be applied across the
> instance: the control plane first, then every eligible host in sequence (ADR 0002). Where
> `platform_releases` (amendment 1) is a cache of **what exists**, this is a record of **what was
> done**, which is why they are separate tables. Read and written by `control-api.md`
> §"Platform-release apply".*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | the run handle: `GET /v1/admin/platform/apply/runs/{id}`, and `POST .../cancel`. |
| `release_id` | `UUID` NOT NULL → `platform_releases(id)` **ON DELETE RESTRICT** | the release being applied. **RESTRICT, not CASCADE or SET NULL**: detection never deletes a row, so the only thing that could remove one is an operator cleanup, and a cleanup must not be able to silently erase the record of a fleet-wide change. A run always names a real release row — unlike an *attempt*, which may name none (below). |
| `state` | `TEXT` NOT NULL | `CHECK (state IN ('pending','running','succeeded','succeeded_partial','failed','cancelled'))` *(widened by migration 0083, amendment 9)*. `pending` = accepted, nothing sent yet; `running` = a target is being applied; `succeeded` = **every** target succeeded and nothing behind the release was passed over; `succeeded_partial` = nothing failed, but at least one host in `skipped` carries a reason other than `up_to_date` — the fleet is on mixed versions (terminal; NOT a failure, so it never feeds the unattended suppression below); `failed` = a target failed and **the run stopped there**; `cancelled` = an admin cancelled and the run stopped before its next target. |
| `retry_of` | `UUID` NULL → `platform_apply_runs(id)` ON DELETE SET NULL | *(migration 0083, amendment 9, #185/#190)* the `succeeded_partial` run this one was started to finish, when an admin pressed "Retry skipped hosts". **Provenance only** — the retry is an ordinary fleet apply of the same release and decides its hosts at their turn exactly as any run does; nothing reads this column to choose a target. SET NULL so deleting the original leaves the retry's record standing. Served as `retry_of`. |
| `skipped` | `JSONB` NOT NULL DEFAULT `'[]'` | *(migration 0083, amendment 9, #185/#190)* the hosts the run passed over, `[{host_id, node_name, reason}]` in the order they were reached — the served `skipped` array, which was held in memory before this migration and lost on a crash. Persisted because `succeeded_partial` is DECIDED from it and a partial run whose explanation evaporated is a state with no reason. `CHECK (jsonb_typeof(skipped) = 'array' AND octet_length(skipped::text) <= 16384)`. |
| `force` | `BOOLEAN` NOT NULL DEFAULT `false` | the admin's decision, applied to **every host target** in this run: skip the wait for zero sessions and kill whatever is running. Recorded on the run *and* copied onto each attempt, so history stays readable after a run row is read out of context. |
| `unattended` | `BOOLEAN` NOT NULL DEFAULT `false` | *(unattended apply, amendment 8, migration 0081, additive)* the detection schedule started this run, not an admin (#122). **THIS COLUMN IS WHAT MAKES THE FAILURE POLICY EXPRESSIBLE**: an unattended run that failed must not be retried on the next pass, and "has unattended apply already failed on this release" cannot be answered from a history that does not record who started the run. `requested_by` cannot stand in — it is NULL for an unattended run *and* for one whose requesting admin has since been deleted (it is ON DELETE SET NULL). The suppression is per **release**: a newer release is still tried, and an admin's own apply of the failed one clears it, so one flaky host cannot end automatic updates for the instance. An unattended run is never `force` and is only ever created for a release whose `migrates` is false. |
| `requested_by` | `UUID` NULL → `users(id)` ON DELETE SET NULL | the admin who started it. SET NULL and not CASCADE for the reason every audit-shaped column here is: deleting an operator must not delete the record of what they did. |
| `cancel_requested` | `BOOLEAN` NOT NULL DEFAULT `false` | the cancel **flag**, not the cancel state. Set by `POST .../cancel`; the run reads it **between targets** and never mid-attempt. It is a persisted flag rather than an in-memory signal so a cancel survives a control-plane restart — which matters here more than anywhere, because a fleet run's first target *is* a control-plane restart. |
| `cancel_requested_at` | `TIMESTAMPTZ` NULL | when. |
| `current_target` | `TEXT` NULL | `CHECK (current_target IS NULL OR current_target IN ('control_plane','host'))`. Which target the run is on right now; NULL when `pending` or terminal. Denormalized from the attempts deliberately: it is what a resuming control plane reads first after a restart, before it has loaded the attempt rows. |
| `current_host_id` | `UUID` NULL → `hosts(id)` ON DELETE SET NULL | the host of `current_target='host'`; NULL otherwise. |
| `error` | `TEXT` NOT NULL DEFAULT `''` | operator prose for a run-level failure that belongs to no attempt (nothing to do, the release stopped being offered mid-run). `CHECK (octet_length(error) <= 4096)` — the ceiling `admin_activity.details` and `job_runs.summary` already use. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `started_at` | `TIMESTAMPTZ` NULL | when the first target was reached. |
| `finished_at` | `TIMESTAMPTZ` NULL | when the run became terminal. |
| `cordoned_hosts` | `JSONB` NOT NULL DEFAULT `'[]'` | *(migration 0076)* what the run found before it cordoned: `[{host_id, was_cordoned}]`, one entry per host. **An entry is written before the cordon it describes and, once written, is never rewritten or re-derived from a later status read** — the run's own control-plane step restarts this process, and a re-read afterwards would record the run's own cordons as the operator's (#140). The array itself grows in two ways: the whole fleet is recorded at once before a control-plane step, and on a run that has no control-plane step (its control plane is already on the release) each host is recorded immediately before its own host step (#200) — that run took cordons through its host attempts while recording nothing, so its finish had nothing to lift. A host already present is left exactly as first written. Restored on every terminal path, including after the restart the run itself causes. **Persisted rather than held in memory because the run's FIRST TARGET RESTARTS THIS PROCESS** — holding it in memory loses it exactly when the restore needs it, and the fleet is then left `draining` with nothing that knows to lift it (observed live: a failed run left every host out of scheduling). **Not served**: `PlatformApplyRun` gains no field, so `control-api.md` is unchanged. |
| `cordons_restored_at` | `TIMESTAMPTZ` NULL | *(migration 0084, amendment 10, #176)* when this run's scheduling changes were **proven** undone — every host it cordoned back in scheduling, every admin cordon it found put back. NULL on a **terminal** run whose `cordoned_hosts` is non-empty is a **recovery requirement**, and the next control-plane start retries it. Needed because `finish` writes the terminal state BEFORE it restores the cordons, and `ActiveRun` selects only non-terminal runs — so a restore that failed, or a process that died in that window, left hosts `draining` with nothing that would ever look again. **Not served**: `PlatformApplyRun` gains no field, so `control-api.md` is unchanged. |
| `cordon_restore_attempted_at` | `TIMESTAMPTZ` NULL | *(migration 0084, amendment 10, #176)* when the boot sweep last tried this run's cleanup. An **ordering key, not a record**: the sweep is bounded per start (20 runs, one pass per start), so a plain newest-first selection would re-pick the same handful of permanently-failing runs forever and an older requirement behind them would never be looked at again. Never-attempted rows are claimed first, then the least recently attempted. **Not served.** |

**Constraints.**
- `CREATE UNIQUE INDEX platform_apply_runs_active_uk ON platform_apply_runs ((1)) WHERE state IN ('pending','running')` — **at most one active fleet run per instance, enforced by the database and not by code**, exactly as `job_runs_open_per_target` enforces single-flight for jobs. This *is* the `run_active` refusal (`control-api.md`): two admins pressing Apply at the same moment produce a unique violation, not two fleets moving at once. The index is on the constant expression `(1)` because the uniqueness is instance-wide — there is no column to key it on.
- `INDEX platform_apply_runs_history_idx (created_at DESC, id DESC)` — the run-list read, newest first.

## `platform_apply_attempts` (platform-release apply, amendment 2, migration 0075)
> *Additive amendment (#104/#114, migration 0075). One row per **attempt to move one target** —
> the control plane, or one host — to one digest set. Every apply produces a row: fleet or
> standalone, apply or revert, success or failure. This is the apply history
> (`GET /v1/admin/platform/attempts`) and it is the only durable record of the **previous**
> digests a target was on, which is what makes a revert possible at all.*

| column | type | notes |
|---|---|---|
| `id` | `UUID` PK | |
| `run_id` | `UUID` NULL → `platform_apply_runs(id)` **ON DELETE CASCADE** | the fleet run this attempt belongs to. **NULL for a standalone per-host apply or revert** (`POST /v1/admin/platform/hosts/{id}/apply` / `/revert`), which is the normal shape of an operator fixing one box — those are attempts with no run, not one-target runs, because a run carries fleet ordering and a single-host action has none. |
| `kind` | `TEXT` NOT NULL | `CHECK (kind IN ('apply','revert','auto_revert'))` *(widened by migration 0083, amendment 9)*, **widened by amendment 14 (owner addition on #353) to add `'developer_apply'`** — an admin's developer apply of an arbitrary digest set (`control-api.md` §"Developer apply"), with `release_id` NULL; it is otherwise an ordinary apply and an ordinary revert source. **A revert is an apply with an older digest set** — same wire message, same states, same reasons — so it is a `kind` on this row rather than a second table or a second `agent-api.md` message. The column exists so history can say which button was pressed, and for nothing else. `auto_revert` is the one kind no button produced: the host's updater restored the previous digests itself after a failed health wait (`agent-api.md` `release_state.restored`), and the control plane inserted this row **already `succeeded`** beside the failed apply, with the failed apply's `previous_digests` as its `requested_digests` and vice versa (a restore that itself failed leaves no row; `restored` is only sent for one that came up). It is never driven over the wire and never holds the open-target index. |
| `target` | `TEXT` NOT NULL | `CHECK (target IN ('control_plane','host'))`. |
| `host_id` | `UUID` NULL → `hosts(id)` **ON DELETE CASCADE** | the host, NULL for the control-plane target. CASCADE (not SET NULL) so the `target`/`host_id` CHECK below can be a real invariant rather than one a host deletion silently breaks; the precedent is `DELETE /v1/hosts/{id}`, which already cascades a forgotten host's GPUs and terminal session history. |
| `release_id` | `UUID` NULL → `platform_releases(id)` **ON DELETE SET NULL** | the release the digests came from, when they came from one. **NULL is legitimate on a `revert`**, whose digest set is read from an earlier attempt's `previous_digests` and may correspond to no row this instance still has. SET NULL rather than RESTRICT precisely because `requested_digests` — not this column — is the authority for what an attempt did; the release row is provenance. (The opposite call from `platform_apply_runs.release_id`, and for the opposite reason.) |
| `requested_digests` | `JSONB` NOT NULL | what was asked for: a JSON array of `{name, image, digest}` in manifest order, the exact `components` array sent on `agent-api.md` `release_apply`. **The authority for what this attempt did.** Stored rather than re-derived because a manifest can be re-fetched and a release row can be cleaned up, while this row must stay true forever. `CHECK (octet_length(requested_digests::text) <= 4096)`. *(Amendment 14, no DDL: on an owned machine the array may also name `recovery-actor`, and its order is the order of replacement.)* |
| `previous_digests` | `JSONB` NOT NULL DEFAULT `'[]'` | what the target was on **before**: a JSON array of `{name, digest}` (`digest` may be `null` when the updater could not determine it), as reported in **every** `release_state`, not only failing ones. `'[]'` until first reported. This is what `POST /v1/admin/platform/hosts/{id}/revert` reads back, and what the manual restore recipe in a failure is copied from. `CHECK (octet_length(previous_digests::text) <= 4096)`. |
| `updater_request_id` | `UUID` NULL | the request id the control plane **minted and persisted before sending** (`agent-api.md` `release_apply.request_id`; for the control-plane target, before calling its own host's updater socket). NULL only while the attempt is `queued` or `waiting_sessions`. It is what a control plane **polls on boot** to learn the outcome of the apply that replaced it — prototype finding 2: reading the result once at boot is wrong, because the new container is up before the executor is terminal. |
| `state` | `TEXT` NOT NULL | `CHECK (state IN ('queued','waiting_sessions','pending','pulling','recreating','verifying','succeeded','failed','cancelled'))`. The six middle values are exactly `agent-api.md` `release_state.state`, relayed. `queued` and `waiting_sessions` precede the wire (the command has not been sent); `cancelled` follows a cancel that caught the attempt **before** it was sent. |
| `reason` | `TEXT` NULL | the failure identifier, from the closed vocabulary in `agent-api.md` §`release_state` plus the control-plane-only `unsupported` (no ack within the timeout — the agent predates the amendment). *(Amendment 14, no DDL: the column carries no value `CHECK`, so the five appended identifiers need none.)* `CHECK ((state = 'failed') = (reason IS NOT NULL))`: a failure always says why, and nothing else ever carries a reason. |
| `sessions_remaining` | `INTEGER` NULL | `CHECK (sessions_remaining IS NULL OR sessions_remaining >= 0)`. The **N in "waiting on N sessions"**: the last observed non-terminal session count on the host while `state = 'waiting_sessions'`. Advisory and last-observed, never a gate — the drain decision is made against the live `sessions` table, not against this column. **On a control-plane attempt it is the FLEET-WIDE count**, not one host's — a control-plane recreate is instance-wide. It is only ever set on a control-plane attempt whose release **carries a migration** (amendment 6, #153): since #128 a recreate alone no longer ends a `running` session, so a non-migrating control-plane attempt never enters `waiting_sessions` and leaves this NULL throughout. A migrating one still drains, because every migration here was authored under "no session is live while I run". NULL once the attempt has been sent. |
| `force` | `BOOLEAN` NOT NULL DEFAULT `false` | copied from the run, or from the standalone request body. History must be readable without joining the run. |
| `output` | `TEXT` NOT NULL DEFAULT `''` | the bounded tail of the failing step's output, as relayed. `CHECK (octet_length(output) <= 8192)` — twice the 4096 ceiling used elsewhere, because a compose failure's tail is the one artifact an operator has and truncating it further would cost the diagnosis; the agent already truncates to this bound before sending, so **the CHECK fails the report, never the apply**. Never a credential or an environment value (`agent-api.md`). |
| `pre_update_dump` | `TEXT` NULL | *(amendment 14, #353, additive)* the **dump reference**: the name of the pre-update dump the recovery actor took before replacing the control plane with a migrating release, exactly as the operator passes it to the recovery actor's `restore` command. Opaque — stored and served, never parsed; the dump itself stays in the machine's machine-state volume, never in Postgres. `CHECK (pre_update_dump IS NULL OR target = 'control_plane')` and `CHECK (pre_update_dump IS NULL OR octet_length(pre_update_dump) <= 255)`. NULL on every host attempt, on a non-migrating or external-database control-plane attempt, and on every attempt a `registry` control plane made. |
| `requested_by` | `UUID` NULL → `users(id)` ON DELETE SET NULL | the admin who asked, copied from the run or taken from the standalone request. |
| `created_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | |
| `started_at` | `TIMESTAMPTZ` NULL | when the command was sent / the local updater was called. |
| `finished_at` | `TIMESTAMPTZ` NULL | when the attempt became terminal. |
| `updated_at` | `TIMESTAMPTZ` NOT NULL DEFAULT `now()` | last state write; `set_updated_at` trigger, as elsewhere. |

**Constraints.**
- `CHECK ((target = 'host') = (host_id IS NOT NULL))` — the control-plane target has no host and a host target always has one. Expressible as a row `CHECK` (unlike `job_runs`' host/scope agreement, which straddles two tables), so it is one.
- `CREATE UNIQUE INDEX platform_apply_attempts_open_target_uk ON platform_apply_attempts (COALESCE(host_id, '00000000-0000-0000-0000-000000000000'::uuid)) WHERE state NOT IN ('succeeded','failed','cancelled')` — **at most one open attempt per target**, which *is* the `attempt_in_flight` refusal and the wire's "single-flight per host: refuse, never queue". In the database rather than in code, so "the admin clicked twice" and "the fleet run reached a host an operator had just applied by hand" are impossible rather than merely unlikely. The zero UUID stands in for the control-plane target for the same reason `job_runs_open_per_target` uses it: a plain partial index on a nullable column would **not** make the NULL rows collide (NULL is never equal to NULL), so the control plane could otherwise have two open attempts.
- `CREATE UNIQUE INDEX platform_apply_attempts_request_uk ON platform_apply_attempts (updater_request_id) WHERE updater_request_id IS NOT NULL` — a `release_state` maps to **exactly one** attempt. Partial, because a queued attempt has no request id yet and those NULLs must not collide.
- `INDEX platform_apply_attempts_history_idx (created_at DESC, id DESC)` — the unfiltered history read.
- `INDEX platform_apply_attempts_host_idx (host_id, created_at DESC)` — the `?host_id=` history read, and the revert lookup ("this host's last succeeded attempt").

**What these two tables deliberately do not hold.**
- **No schedule and no policy.** Nothing here says *when* an instance should apply a release. Applies are operator-initiated; detection is the thing that runs on a schedule, and it rides the jobs framework (amendment 1).
- **No rollback pointer beyond `previous_digests`.** A revert is an ordinary attempt with `kind='revert'` (or `'auto_revert'`); there is no `reverted_by` column, because a target's state is whatever its **latest** attempt says and a chain of pointers would be a second, disagreeable answer to that question. (A run's `retry_of` is not a counter-example: it is provenance on the *run*, read by nothing that decides a target.)
- **No copy of the release manifest.** `requested_digests` is what was applied; the manifest stays on `platform_releases`, once.

### Not frozen: the updater's local socket

*(Amendment 14, #353, widens this section to the recovery actor's local interfaces — see the last
paragraph. The heading is kept so existing references stay valid.)*

The **updater** (`CONTEXT.md`) is reached over a **unix socket in a named volume shared by the
containers of one host's stack**, and it reports through **one result file per request id** in that
same volume. That local request/result interface — the socket path and mode, the request body, the
result file's name, layout and field spellings, its atomic tmp+rename write, the log file beside
it — is **explicitly NOT a frozen interface and not part of any contract in this repository**. It
is internal to a single host's stack, both ends of it ship in the same platform release, and it is
expected to change without an amendment. **Nothing outside a host ever speaks it**: the control
plane learns an apply's progress only through `agent-api.md` `release_state` (or, for its own
target, by polling `platform_apply_attempts.updater_request_id` against its own host's updater
after it reboots), and those *are* frozen. Do not mistake a field name in an updater result file
for a contract, and do not move one here — if something about an apply must be durable across
components, it belongs in `release_state` and in the tables above.

**The recovery actor's local interfaces are not frozen either** *(amendment 14, #353)*. On an
owned machine the recovery actor creates two scoped unix sockets and mounts each only into the
container it creates for it: the **control socket** into the control plane (which may name the
control plane, the node agent and the recovery actor) and the **agent socket** into the node agent
(which may name only the node agent and the recovery actor). Their paths, request and status
bodies, the recovery actor's journal, its machine-state volume layout, its compiled recipes and its
operator commands (`restore`, `uninstall`, `reconfigure`, `status`) are **explicitly NOT frozen and
not part of any contract in `protocol/`**: both ends ship in the same platform release, and their
request and status shapes are pinned instead by shared JSON fixtures tested in Go and in Rust in the
`quasar` repository. The control plane learns what they carry only through `agent-api.md`
`register` / `release_state` and the tables above. **One local artefact is frozen, outside this
repository's contracts:** the seed's interface — its state file, its two labels and the compiled
actor profile — recorded as ADR 0007 in the `quasar` repository, because a seed deployed years ago
must keep working against every later recovery actor.

## Session state machine (shared contract)
This is the canonical lifecycle. `agent-api.md` and `control-api.md` use exactly these
names. State is owned by the **control plane** (it writes the row); the agent *reports*
progress via callbacks (P1-A `session_state`) and the control plane maps those onto these
states.

```
              launch (P1-B)    scheduler places     agent acks assign,
              creates row      + reserves GPU       brings pipeline up
 (none) ───────▶ pending ───────▶ assigned ───────▶ starting ───────▶ running ───┐
                    │                 │                 │                 │       │ stop
                    │                 │                 │                 │       ▼  (P1-B / idle / drain)
                    │                 │                 │                 └────▶ stopping ───▶ stopped
                    │                 │                 │                            │
   ── failure from ─┴─────────────────┴─────────────────┴────────────────────────────┴──▶ failed
      ANY non-terminal state (pending, assigned, starting, running, stopping)
```

`stopped` and `failed` are the only **terminal** states; the other five are non-terminal and
**every one of them can transition directly to `failed`**.
*(Amendment 99, #1697:)* when the host is lost, `stopping` goes to `stopped`, not `failed`: the
control plane ends it without the agent's confirmation, because its teardown was already asked
for (failure invariant 3). `stopping → failed` stays possible on every other failure edge.

*(Amendment 39, #759.)* Two writes for warm Steam (`control-api.md` §Warm Steam), with no new state.
**A claim** moves a parked row `running → stopped` with `state_detail = 'claimed'`, written by the
control plane with no teardown, because the agent keeps the runtime for the play session. That one
transaction releases the parked reservation and inserts the play session `assigned` on the same
GPU, so invariant 2 below holds and no other launch can take the room in between. **A park on
exit** stores the play session's ordinary `stopped` and, in the same transaction, inserts the
parked row `assigned` on that GPU with the reservation moved to it.

| state | meaning | resources reserved? | who drives the transition | → `failed` cause |
|---|---|---|---|---|
| `pending` | row created, not yet placed | no | control plane (launch) | scheduler error; `capacity_unavailable` after the row exists; launch abandoned |
| `assigned` | scheduler chose host+GPU, reserved VRAM+slots, sent `session_assign` | **yes** | control plane (scheduler) | agent `ack{ok:false}`; assign times out; host goes `offline` before start; *(amendment 117, accreleus/photon#113, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, a clarification)* start times out (the start watchdog runs from the `session_start` ack, so it can fire while the session is still `assigned`: `control-api.md` `budgets.start_timeout_s`) |
| `starting` | agent began the build after `session_start`, bringing up compositor→encode→webrtcbin *(amendment 117, accreleus/photon#113, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, a clarification: this said "agent acked assign"; the session stays `assigned` through the assign and start acks and through any wait before the build)* | yes | agent callback | pipeline build error (`session_state:failed`); agent WS drops; start times out |
| `running` | pipeline live, signaling offer available; client may connect | yes | agent callback | pipeline crash (`session_state:failed`); **agent WS drops / host heartbeat-miss → host `offline`**; *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* the agent's idle reap when no client's media transport ever connected (`session_state:failed`, `control-api.md` §Session lifecycle fields) |
| `stopping` | teardown requested, pipeline coming down | yes (released on terminal) | control plane or agent | teardown times out (control-plane reconciliation still ends it terminal); *(amendment 99, #1697)* not host loss: an agent that dies or is lost mid-teardown ends it `stopped`; *(Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1880)* not the teardown bound either: after 120 s `stopping` the control plane ends it `stopped` with `state_detail: teardown_timed_out` (`control-api.md` §Session lifecycle fields, "The teardown bound"); *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1862)* the agent's `failed` with `reason_code: client_never_connected` on a row whose `end_reason` is `idle_timeout` (`control-api.md` §Session lifecycle fields, "With `idle_reap_stopping_v1`"); every other agent `failed` report on a `stopping` row is stored `stopped` |
| `stopped` | terminated normally, **reservation released** | no | agent callback (or control plane on confirmed teardown; *(amendment 99)* or the host-loss reaper on a `stopping` row, with no cleanup proof; *(Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* or the teardown bound on a `stopping` row, likewise) | — (terminal) |
| `failed` | terminated abnormally; `error_message` set, **reservation released** | no | agent callback / control-plane timeout / host-offline reaper | — (terminal) |

### Failure & reservation-release invariants (load-bearing)
1. **`failed` is reachable from every non-terminal state.** There is no non-terminal state from
   which a session cannot fail; a stuck session is a bug, not a designed state.
   *(Amendment 99, #1697:)* on host loss a `stopping` session ends `stopped` instead (invariant
   3); it still always reaches a terminal state.
2. **Every terminal transition releases the reservation in the same transaction** that writes the
   terminal state. The release is unconditional: reservation is *held* only while
   `state ∈ {assigned, starting, running, stopping}` (exactly the GPU-availability-sum filter), so on
   `pending → failed` the release is a no-op (nothing was reserved) and on every other path it
   returns the held VRAM + encode slots. There is **no terminal path that leaves a reservation
   dangling.**
   *(Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1880:)* a `stopping` row ended without its host's
   report (at the teardown bound, or by amendment 99's reaper) releases its reservation like any
   other. `teardown_held` is not a reservation and counts no VRAM or slots: it keeps placement
   off that row's GPU, and launches off its home, while the host still lists the session.
3. **The agent WebSocket dropping while a session is `running` is an explicit failure edge.**
   Per `agent-api.md` §Reconnection: a heartbeat-miss / lost agent connection past the threshold
   marks the host `offline` and the control-plane reaper drives **all** that host's non-terminal
   sessions (including `running` and `stopping`) to `failed`, releasing each reservation. This is
   the multi-host failure model exercised at N=1 — the reaper is the authority of last resort, so
   liveness never depends on a cooperative `session_state` callback that a dead agent can't send.
   *(P3-01)* The reaper stamps `state_detail = 'host_lost'` on these sessions so a client can
   distinguish a host-loss from an ordinary failure; `state` stays `failed` (a free-text convention
   over the existing column, like P2-02's `swapping` — no new state).
   *(Amendment 99, accreleus/quasar#1697, signed off 2026-11-28:)* Except a `stopping` session, whose teardown was already asked for: the reaper ends it `stopped`, keeping its `state_detail` and `stop_reason`, with no `error_message`, never `host_lost`, and no failure audit. A user who pressed Leave, or an agent that began its own teardown, then sees an ordinary stop, not a host loss. This holds for every host-loss path: heartbeat omission, a dropped or replaced agent connection, and the stale-host sweep. A `running`, `starting` or `assigned` session is reaped as above. Invariant 1 still holds: such a session leaves `stopping` terminal, by the reaper,
   with its reservation released in the same transaction (invariant 2).
4. Whether the client's WebRTC transport is connected is a *transport* detail, not a session
   state — the session is `running` once the pipeline is up regardless of browser connection
   (architecture invariant #3: transport is an interface, not part of the session model). A
   browser disconnect therefore does **not** by itself fail the session; see the mid-session
   reconnection limitation in `signaling.md`.

## Migrations
**Tooling: `golang-migrate`** with plain-SQL, paired up/down files. Chosen because:
- It is the de-facto standard for Go services; the control-plane skeleton (P1-1) embeds the
  `migrations/` dir via `embed.FS` and runs it both at service boot and as a CLI
  (`migrate -path migrations -database "$DATABASE_URL" up`).
- **Plain SQL, no ORM** — migrations are reviewable wire-level truth, matching the "real SQL,
  not TOML-as-database" stance; no schema-from-struct magic that hides the contract.
- Linear integer versioning is easy to reason about and to gate in CI.

Layout (`migrations/` inside the control-plane module so `//go:embed` can reach it):
```
control-plane/migrations/
  0001_initial_schema.up.sql     -- all six tables, CHECKs, indexes, updated_at trigger
  0001_initial_schema.down.sql   -- drops them in FK-safe order
  0002_user_session_quota.up.sql -- (P2-01) ADD users.max_concurrent_sessions INT NOT NULL DEFAULT 3 CHECK (>= 0)
  0002_user_session_quota.down.sql -- DROP that column
  0003_session_metrics.up.sql    -- (P4-01) CREATE session_metrics (append-only telemetry) + index
  0003_session_metrics.down.sql  -- DROP session_metrics
  0004_user_devices.up.sql       -- (P4-01) CREATE user_devices (per-device capability) + unique(user_id, device_key)
  0004_user_devices.down.sql     -- DROP user_devices
  0005_session_playout.up.sql    -- (AS-02) ADD sessions.playout0_ms (tier-selected initial playout)
  0006_metrics_prune_idx.up.sql  -- (#148) INDEX session_metrics (session_id, created_at) for the retention prune
  0007_user_delete_cascade.up.sql -- (#154) sessions.user_id FK → ON DELETE CASCADE (admin user deletion)
  0008_storage_foundation.up.sql -- (P5-01) CREATE user_homes; ADD apps.managed_home, apps.home_container_path
  0009_user_homes_orphans.up.sql -- (P5-05 erratum) user_homes.user_id/app_id NULLable + ON DELETE SET NULL
  0010_host_settings.up.sql      -- (#212) CREATE host_settings (per-host runtime config overrides)
  0011_session_profile.up.sql    -- (AS10-03) ADD sessions.profile_id (selected AS10-01 stream profile)
  0012_stream_health.up.sql      -- stream-perf support (per-host stream-health)
  0013_user_device_profile_history.up.sql -- (AS10-08) per-device profile history
  0014_app_host_delete_cascade.up.sql -- (admin-delete) sessions.app_id/host_id → CASCADE, user_homes.host_id → SET NULL; widens session_metrics.source to include 'native' (P9-01)
  0015_profile_preferences.up.sql -- (CP-01) stream_profile_policy singleton + updated_by
  0016_session_trace.up.sql      -- (ST-01) CREATE session_trace_events + session_trace_clock + indexes
  0017_policy_updated_by_set_null.up.sql -- (#154 follow-up) stream_profile_policy.updated_by → ON DELETE SET NULL
  0018_host_encoder_certification.up.sql -- (SPT-05) CREATE host_encoder_certification (upsert-latest) + lookup index
  0019_encoder_cert_vulkan.up.sql -- (Vulkan adoption) encoder-certification vulkan encoder support
  0020_invites_device_binding.up.sql -- (LP-SEC-01) CREATE instance_settings (singleton) + invites; user_devices +name/+trusted; auth_tokens.device_id + index; sessions.device_id
  -- (migrations 0021 through 0030 predate this prose ledger's last refresh; the committed SQL in
  --  migrations/ is authoritative. The multi-codec amendment adds the two lines below.)
  0031_multi_codec.up.sql        -- (multi-codec) ADD sessions.codec (CHECK h264|h265|av1, DEFAULT 'h264') + stream_profiles.codecs JSONB NULL (per-profile codec-pref list, catalog vocab) + hosts.codecs JSONB NULL (host wire codec set; NULL ⇒ ['h264'])
  0032_codec_scoped_history.up.sql -- (multi-codec §3.4, codec-aware decode-failure verdicts) ADD user_device_profile_history.codec (CHECK ''|h264|h265|av1, DEFAULT ''); widen its UNIQUE to (user_id, device_key, profile_id, codec). codec='' = profile-level verdict (all pre-0032 rows, plus presentation_degrading fails and pass outcomes, which are codec-independent); codec IN ('h264','h265','av1') = a decode-side fail (client_unsupported / decode_degrading) scoped to the codec the session streamed. (Amendment 119, accreleus/quasar#1830, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, a correction of what eligibility does with these rows:) a codec='' fail is keyed by the launch profile and hides that profile on that device: `ineligible` for a retry period after the fail was last recorded (today 24 h), then `risky` until the fail is cleared or expires. A fail on the retry records again and hides the profile for another period. A decode-side fail is keyed by the rung that played and makes only that rung `ineligible`, in every launch profile that lists it, while the rung keeps that codec; the launch codec resolver (clamp 4) skips the same rung. It has no retry period. (A pre-0036 decode-side row keyed by a launch profile covers that profile's rungs of the codec.) Every fail stops counting an expiry period after it was last recorded (today 14 days); the row is kept. A pass overwrites the launch profile's codec='' row and deletes the decode-side fail of the rung that actually played, never another rung's. An admin can delete a user's fail rows (control-api.md, DELETE /v1/admin/users/{id}/performance-history). The admin stream.codec override bypasses clamp 4 (the forced re-test whose sustained smooth run records the clearing pass is the recovery path for a fixed encoder).
  -- (migration 0033 also predates this ledger's last refresh; the committed SQL in migrations/
  --  is authoritative. The UI-P1 amendment adds the line below.)
  0034_app_kind_favourites.up.sql -- (UI-P1) ADD apps.kind (CHECK game|desktop, DEFAULT 'game', presentation-only — no scheduler/agent reader); CREATE user_app_favourites (user_id, app_id, created_at) PK (user_id, app_id), both FKs ON DELETE CASCADE, + INDEX (app_id) for the apps-cascade delete. The down migration drops the table and the column.
  0035_runtime_presets.up.sql     -- (UI-P3) CREATE runtime_presets (name UNIQUE, description, image, args/env/mounts JSONB, managed_home, home_container_path, timestamps + set_updated_at trigger); ADD apps.runtime_preset_id UUID NULL REFERENCES runtime_presets(id) ON DELETE RESTRICT (NULL = the app carries everything itself = pre-UI-P3 behaviour, no backfill) + INDEX apps_runtime_preset_id_idx for the in-use check and the "Used by" list. The down migration drops the column FIRST (it is the dependent FK) then the table.
  0036_launch_profiles.up.sql     -- (UI-P4, EXPAND half of an expand/contract pair; NOT purely additive) (a) snapshot stream_profiles / stream_profile_policy / user_profile_preferences / (apps.id, default_profile_id, profile_policy) into _backup_0036_* tables FIRST — the fan-out is lossy and `down` is a verbatim restore, not a computed collapse; (b) ASSERT no app has profile_policy='custom' and FAIL naming them if any does (it cannot be converted behaviour-neutrally: a custom app lands on the legacy tier path where its settings are min(tier, app defaults)), then narrow the CHECK to ('inherit','prefer','force'); (c) ADD stream_profiles.codec TEXT NULL CHECK (h264|hevc|av1) — catalog vocabulary; (d) CREATE launch_profiles (id TEXT PK, display_name, description, visibility CHECK user|debug|internal, sort_order, updated_at + set_updated_at trigger); (e) CREATE launch_profile_rungs (launch_profile_id -> launch_profiles ON DELETE CASCADE, stream_profile_id -> stream_profiles ON DELETE RESTRICT, position CHECK > 0, PK (launch_profile_id, position), UNIQUE (launch_profile_id, stream_profile_id), INDEX (stream_profile_id)); (f) FAN OUT by RULE, never by special-casing an id: per existing stream_profiles row create a launch profile with the SAME id, resolve NULL/empty/unparseable `codecs` to the in-code default [h264 launchable, hevc future, av1 future], keep only `launchable` entries IN STORED ORDER (reordering h264 to last would flip an already-enabled AV1 host and is forbidden here), synthesise a lone h264 rung when zero are launchable (today that profile still streams h264 via the resolver floor), and materialise each surviving codec as a NEW stream_profiles row id = '<parent>-<codec>' with visibility='internal' and EVERY other column copied verbatim; RAISE NOTICE per launch profile whose h264 rung is not last (rungs after it are unreachable); (g) ADD sessions.stream_profile_id TEXT NULL REFERENCES stream_profiles(id) — the resolved rung, vs profile_id which keeps the user's pick; (h) REPOINT THREE FKs to launch_profiles(id): stream_profile_policy.global_default_profile_id, apps.default_profile_id, AND user_profile_preferences.default_profile_id (the third has 0 rows, so omitting it passes every test and 500s on the first real user preference). Deliberately NOT done here: dropping stream_profiles.codecs, deleting the legacy stream_profiles rows, making codec NOT NULL, or giving the global default a value — the first three are the later CONTRACT migration, the fourth would change every `inherit` app's effective resolution at once. The down migration drops the three FKs, drops launch_profile_rungs + launch_profiles, drops sessions.stream_profile_id, restores stream_profiles / policy / preferences / the two apps columns from the _backup_0036_* snapshots, drops stream_profiles.codec, widens the profile_policy CHECK back, recreates the three FKs against stream_profiles(id), and drops the backups — emitting a NOTICE naming any launch profile created after `up` (it is dropped, not collapsed, because the fan-out cannot be inverted). Admin writes made after `up` are lost by `down`; both facts are stated verbatim in the migration file header.
  0037_app_launch_profiles.up.sql -- (UI-P5, purely additive) CREATE app_launch_profiles (app_id -> apps ON DELETE CASCADE, launch_profile_id -> launch_profiles ON DELETE CASCADE, PK (app_id, launch_profile_id), INDEX (launch_profile_id)) — the per-app allow-list of launch profiles a user may pick from the menu beside Play. A TABLE, NOT A COLUMN: a jsonb/text[] column carries no referential integrity, so an entry could name a launch profile that no longer exists and nothing would notice. EMPTY SET = today's behaviour (any launch profile the device is eligible for), which is every existing app — no backfill, no behaviour change on upgrade; non-empty INTERSECTS with eligibility and can only narrow. The app's own default (apps.default_profile_id under profile_policy='prefer') is IMPLICITLY always included and deliberately NOT stored here (a copy would need syncing on every default change), and the 'force' exclusion is a WRITE-PATH rule rather than a CHECK because it spans two tables. CASCADE on the launch_profile side is the deliberate choice over RESTRICT: an allow-list entry is a restriction naming a catalogue object, not a reference that would be left pointing at nothing, so it must not make retiring a launch profile harder the more carefully an operator curated their apps — the cost, that a cascade emptying a list turns it back into 'unrestricted', is bounded (the widened set is still only what the device is eligible for) and is written into the admin activity log. Touches NOTHING of 0036's expand/contract state: stream_profiles.codecs and the legacy rows stay. The down migration drops the table; any allow-list configured while 0037 was applied is discarded, because the pre-0037 schema has no representation for it.
  0039_app_artwork.up.sql -- (UI-P7, purely additive) ALTER apps ADD hero_url TEXT (the wide HERO crop, distinct from cover_url's TILE crop — 16:10 as shipped, 2:3 portrait since #385, which changed no column and needed no migration — two different source assets, not one image scaled) + CREATE app_artwork (app_id PK -> apps ON DELETE CASCADE, source CHECK ('provider','manual','none'), provider/provider_ref/matched_name, tile_asset/hero_asset content-addressed blob names, attribution, locked, updated_at) with partial indexes on the two asset columns. NOTHING existing changes: both new URL columns are NULL for every existing row, which is the pre-UI-P7 gradient-tile rendering, and no app_artwork row exists until the feature is switched on. source='none' is a NEGATIVE CACHE, not an error state — a desktop app is not in a games database, so the row records that fact and stops every later sweep re-asking a third party. locked=true marks an admin override the automatic fetcher must never overwrite. Touches NOTHING of 0036's expand/contract state: stream_profiles.codecs and the legacy rows stay, awaiting their own later contract migration. The down migration drops the table and the column; cached image files on disk survive (they are content-addressed, so a re-apply re-fetches rather than reusing them), and the provenance — including which matches an admin had corrected — is lost, which is acceptable for a rollback path whose only casualty is a cache and its bookkeeping.
  0040_instance_secrets.up.sql -- (encrypted-secrets facility, purely additive) CREATE instance_secrets (name PK, ciphertext BYTEA, nonce BYTEA, key_version INT CHECK >= 1, hint TEXT, updated_by -> users ON DELETE SET NULL, updated_at) + the shared set_updated_at trigger. NOTHING existing changes and no row exists until an admin stores a secret, so an upgraded deployment behaves byte-for-byte as before (the artwork key keeps coming from QUASAR_STEAMGRIDDB_API_KEY until someone sets one in the UI). Values are AES-256-GCM with a per-encryption random nonce and the row's NAME bound in as additional authenticated data, so a ciphertext moved to another name fails to decrypt instead of silently becoming that other secret. The MASTER KEY IS NOT IN THE DATABASE — it is QUASAR_SECRET_KEY in the environment — which is the entire point: a database dump cannot read these values. key_version is recorded per row so rotation is possible later with no schema change. The down migration drops the table and therefore every stored secret; that is unavoidable and honest, since the values are only readable with a key that lives outside the database. An operator rolling back keeps their env-var fallbacks and must re-enter anything set only through the UI.
  -- (migration 0041 also predates this ledger's last refresh; the committed SQL in migrations/ is
  --  authoritative, and its prose lives at §host_encoder_certification. Phase 1 adds the line below.)
  0042_app_external_ref.up.sql -- (Steam library discovery Phase 1, purely additive) ALTER apps ADD external_source TEXT NOT NULL DEFAULT '' CHECK (external_source IN ('', 'steam')) + external_id TEXT NOT NULL DEFAULT '' CHECK (external_id = '' OR external_id ~ '^[1-9][0-9]{0,9}$'); CREATE INDEX apps_external_ref_idx ON apps (external_source, external_id) WHERE external_id <> ''. Together the two columns say "this app IS provider X's title Y", today only ('steam', <appid>). NOTHING existing changes: both default to '' = "not a provider title", the state of every existing row, so no backfill and no behaviour change on upgrade. The apps_external_id_ck regex is ARGUMENT-INJECTION CONTAINMENT, not tidiness — the appid is eventually rendered into STEAM_STARTUP_FLAGS, which the quasar-steam entrypoint word-splits with `read -r -a`, so the constraint is what stops a stored '480 -foo' reaching the Steam client as two extra arguments; it is one of four validation points and the only one that survives an admin editing the column by hand later. The index is PARTIAL because every app in a pre-discovery catalogue has '' and a full index would be almost entirely one dead key. SCOPE: spec §4.1 lands five columns; parent_app_id, origin, library_provider, the derived-tile shape CHECK and the (parent_app_id, external_source, external_id) unique index are all PHASE 3 and deliberately not here — Phase 1 ships only what it reads, which is artwork resolution by id instead of by fuzzy title. The down migration drops the index, both CHECKs and both columns in symmetric order; which apps were tagged is lost, so a re-apply leaves every app back on the fuzzy title path until an admin re-tags them — a tagging, not a cache (the app_artwork rows are keyed on app_id and survive).
  0043_entitlements.up.sql -- (Steam library discovery Phase 2 — the TABLE is additive, WHAT READS IT IS NOT: GET /v1/apps becomes entitlement-filtered for every role and the launch/swap paths gain a terminal 403; see control-api.md. Opus + human sign-off.) CREATE entitlements (id UUID PK, subject_type TEXT CHECK IN ('user','all'), subject_id UUID NULL -> users ON DELETE CASCADE, app_id UUID -> apps ON DELETE CASCADE, granted_by TEXT CHECK IN ('admin','provider','migration'), granted_by_user UUID NULL -> users ON DELETE SET NULL, source_ref TEXT DEFAULT '', created_at) + CONSTRAINT entitlements_subject_shape_ck CHECK ((subject_type = 'all') = (subject_id IS NULL)) + UNIQUE INDEX entitlements_all_uk (app_id) WHERE subject_type='all' + UNIQUE INDEX entitlements_user_uk (subject_id, app_id) WHERE subject_type='user' + INDEX entitlements_app_idx (app_id) + THE BACKFILL. TWO PARTIAL UNIQUE INDEXES, NOT ONE PLAIN UNIQUE: Postgres does not treat NULLs as equal in a UNIQUE, so a single UNIQUE (subject_type, subject_id, app_id) would consider every ('all', NULL, <app>) row distinct and silently permit unlimited duplicate 'all' rows — quietly, because the read predicate is EXISTS, so the list would look right while a revoke that deletes "the" row left the app visible and a grant's ON CONFLICT had nothing to conflict on. THE BACKFILL (INSERT SELECT 'all', NULL, id, 'migration' FROM apps) IS IN THIS TRANSACTION AND IS THE MOST LOAD-BEARING STATEMENT IN THE MIGRATION: filtering goes live in the same deploy, and against an empty table it returns nothing — every user's library goes blank on every deployment simultaneously, and it would SHIP (migration applies, service boots, go-test-db passes because the tests create their own entitlements, web build passes). There is no automated gate between "empty table" and "every library is empty" other than this INSERT; with it, Phase 2's day-one behaviour change is EXACTLY ZERO. Disabled apps ARE backfilled — the filter is ANDed with enabled=true so they are invisible either way today, but skipping them would mean re-enabling an app silently failed to bring it back months later with nothing to point at. granted_by='migration' (not 'admin') keeps the backfill distinguishable forever. 'provider' is in the CHECK but NOTHING WRITES IT YET — that is Phase 4; it is here so Phase 4 needs no ALTER and so revoking one is already a working path. NUMBERING: the spec says 0042 throughout, written when Phases 1 and 2 shared a migration; Phase 1 shipped first and took it, and §13's "0042 continued, or 0043 if Phase 2 shipped separately" is the clause that applies. The down migration drops the table, and therefore the backfill AND every grant made since — a re-apply re-runs the backfill, so the catalogue returns FULLY OPEN rather than at whatever narrower state was configured: a widening, safe for availability and UNSAFE for confidentiality, so dump entitlements before rolling back any deployment where access has actually been restricted.
  0044_derived_tiles.up.sql -- (Steam library discovery Phase 3 — ADDITIVE, but Opus + human sign-off on TWO counts: it widens a FROZEN ENUM and it adds an app shape enforced by a DB CHECK. See control-api.md §Derived tiles.) ALTER apps DROP CONSTRAINT apps_kind_check + ADD CONSTRAINT apps_kind_check CHECK (kind IN ('game','desktop','launcher')); ALTER apps ADD parent_app_id UUID NULL -> apps(id) ON DELETE CASCADE + origin TEXT NOT NULL DEFAULT 'manual' + library_provider TEXT NOT NULL DEFAULT ''; + CONSTRAINT apps_origin_ck CHECK (origin IN ('manual','discovered')) + apps_library_provider_ck CHECK (library_provider IN ('', 'steam')) + apps_derived_shape_ck CHECK (parent_app_id IS NULL OR (external_source <> '' AND external_id <> '' AND managed_home = false AND runtime_preset_id IS NULL AND runtime_spec = '{}'::jsonb AND library_provider = '')); + UNIQUE INDEX apps_parent_external_uk ON apps (parent_app_id, external_source, external_id) WHERE parent_app_id IS NOT NULL + INDEX apps_parent_app_id_idx ON apps (parent_app_id) WHERE parent_app_id IS NOT NULL (Postgres does not auto-index the referencing side of an FK, and the unique index above cannot serve the plain "which tiles belong to this parent" lookup). NOTHING existing changes: every default (NULL, 'manual', '') makes every pre-0044 row valid with no backfill, and widening a CHECK is data-safe in itself since no row can violate a strictly larger allow-list — so the recreate is deliberately NOT `NOT VALID`. THE TRAP IS THE CONSTRAINT NAME, NOT THE DATA: 0034 declared apps.kind's CHECK INLINE and UNNAMED, so it carries a SERVER-GENERATED name — conventionally apps_kind_check, but that is a convention and not a guarantee. VERIFY THE REAL NAME AGAINST THE LIVE DATABASE (\d apps, or pg_constraint filtered on conrelid) BEFORE WRITING THIS MIGRATION: a DROP CONSTRAINT naming a constraint that does not exist fails the migration ON BOOT, which is the control-plane crash-loop class CLAUDE.md warns about. apps_derived_shape_ck IS THE POINT OF THE PHASE, NOT TIDINESS: runtime_spec = '{}' is what makes "the tile contributes no runtime" STRUCTURAL rather than conventional, so the parent's spec merges in AT LAUNCH and an edit to the parent (an image bump, a new GPU flag, a new mount) reaches every derived tile with no re-sync and no stale copies — the same call UI-P3 made for runtime presets. It is a DB CHECK and not a handler rule because a validated lab-host experiment hardcoded a host path into a tile's runtime_spec.mounts, and because runtime_spec has NO schema validation anywhere on the control-plane write path (raw JSONB in, opaque on the wire), so there is no existing validation layer for it to live in and only a constraint survives an admin editing the row later. managed_home = false is load-bearing in the other direction too: the single-writer guard is GATED on managed_home, so it must read the PARENT's value or it does not fire for derived tiles at all — the exact inverse of its purpose. apps_parent_external_uk is PARTIAL and is what bounds the catalogue by the UNION of all users' installed titles rather than by users x titles. kind STAYS PRESENTATION-ONLY and that promise is now load-bearing: discovery is triggered by library_provider and NEVER by kind, or an operator flipping a presentation dropdown silently stops a background job; the single reader anywhere is artwork resolution, which short-circuits 'desktop' AND 'launcher'. This completes the five-column plan 0042 deliberately split. FORWARD COMPAT: a client pinned before this amendment holds AppKind as a closed two-value union and will receive kind:"launcher" — benign (TS unions are erased, the filter predicate never matches, the tile shows under All and no segment) but a DEGRADATION, so the quasar-client pin bump is scheduled WITH this phase. The down migration narrows kind back to ('game','desktop') and MUST run UPDATE apps SET kind='game' WHERE kind='launcher' FIRST — a narrowing CHECK is validated against existing rows on creation, so any row left at 'launcher' aborts it, and a down migration that cannot apply is not a down migration; the rewrite is lossy (re-applying 0044 does not restore the classification) but cosmetic by this contract's own promise that nothing reads kind. Then the two indexes, the three CHECKs and the three columns in symmetric order. Dropping parent_app_id does NOT delete the derived tiles, deliberately: they become ordinary apps with runtime_spec '{}' and no image — UNLAUNCHABLE rows still carrying their appid, artwork and favourites — because a DELETE would cascade user_app_favourites and app_artwork irreversibly and an operator who rolls forward again wants those back. Clearing them out is an operator decision taken with that in hand.
  0045_library_discovery.up.sql -- (Steam library discovery Phase 4 — PURELY ADDITIVE, requires sign-off. See control-api.md §Library discovery.) CREATE library_scans (id UUID PK, user_id -> users ON DELETE CASCADE, app_id -> apps ON DELETE CASCADE [the PROVIDER app], host_id -> hosts ON DELETE CASCADE, state TEXT CHECK IN ('pending','claimed','reported','failed'), claimed_at, reported_at, error TEXT DEFAULT '', created_at) + UNIQUE INDEX library_scans_open_uk (user_id, app_id, host_id) WHERE state IN ('pending','claimed') + INDEX library_scans_claim_idx (host_id, created_at) WHERE state='pending'; CREATE library_observations (user_id -> users CASCADE, parent_app_id -> apps CASCADE, external_source TEXT, external_id TEXT CHECK ~ '^[1-9][0-9]{0,9}$', name TEXT DEFAULT '', host_id -> hosts CASCADE, last_seen_at, PK (user_id, parent_app_id, external_source, external_id, host_id)) + INDEX library_observations_parent_idx (parent_app_id, external_source, external_id); CREATE library_appid_rules (parent_app_id -> apps CASCADE, external_source TEXT, external_id TEXT CHECK ~ '^[1-9][0-9]{0,9}$', rule TEXT CHECK IN ('ignore','allow'), note TEXT DEFAULT '', created_by UUID NULL -> users ON DELETE SET NULL, created_at, PK (parent_app_id, external_source, external_id)); ALTER instance_settings ADD library_discovery_enabled BOOLEAN NOT NULL DEFAULT false. NOTHING existing changes: three new tables, one new column with a false default, no backfill, and a deployment that never flips the switch behaves byte-for-byte as before. THE AGENT NEVER LEARNS A USER, and library_scans is why: the pull payload is a scan id plus an opaque home path, and the (user_id, app_id, host_id) mapping is resolved here on receipt — agent-api.md is BYTE-IDENTICAL, exactly as the #175 GC amendment recorded, because this is a new additive HTTP surface and not a WebSocket-message change. library_scans_open_uk IS PARTIAL on the two OPEN states: it permits at most one open scan per triple (which is what makes the enqueue safe to run concurrently with itself — a duplicate INSERT is a unique violation, not a second walk of the same tree) while leaving the completed-scan history unbounded by it. The consequence to hold onto is that a pending row nothing can ever claim would occupy it FOREVER for that triple, so a scan whose home was tombstoned or relocated must be marked failed rather than left sitting. There is deliberately NO entries column and NO reconciled_at: reconciliation commits in the SAME transaction that sets state='reported', so creating a tile and granting its first entitlement commit together and there is never a window in which a tile exists with no entitlement; a failed transaction leaves the scan 'claimed', the 30-minute reaper returns it to 'pending', and nothing is lost because the FILESYSTEM, not this table, is the source of truth. Claiming is FOR UPDATE SKIP LOCKED scoped to the calling host — a table plus SKIP LOCKED is the Postgres-native answer and this contract introduces no job queue (invariant #5). library_observations RECORDS EVERY OBSERVED APPID INCLUDING SUPPRESSED ONES, deliberately: it is the only record of what discovery chose not to publish, and without it a game the built-in denylist wrongly caught would be invisible with no way for an admin to find it; `name` rides here rather than only on the tile for the same reason (a suppressed appid has no tile to carry it) and is additionally HALF THE DENYLIST KEY, which matches on appid OR name prefix. host_id is in its PRIMARY KEY because a user with homes on two hosts has two independent observation sets and a scan of one must never speak for the other — while the entitlement REVOKE it drives is deliberately NOT host-scoped (no observation on ANY host), or a game moved from host A to host B would flap in and out of the library on alternating sweeps. Rows are pruned only by a SUCCESSFUL scan; a failed scan writes nothing and deletes nothing, which is what stops one transient error mass-revoking a fleet's libraries. THE SECOND-ORDER PII, SAID OUT LOUD: library_observations plus the provider-written entitlements rows are a PER-USER RECORD OF WHICH GAMES A PERSON HAS INSTALLED — inherent to the feature, admin-visible by design, NEW (nothing in Quasar recorded a per-user game inventory before), and cascading away with the user. What it does NOT contain is LastOwner, the SteamID64 in every appmanifest_*.acf: the agent parses with a key ALLOW-LIST (appid, name, installdir, SizeOnDisk, StateFlags) and never a denylist, because Steam adds keys over time and a denylist leaks every future key by default, and the report struct has no field capable of holding a sixth value even if the parser were wrong. THE external_id CHECK IS ARGUMENT-INJECTION CONTAINMENT on both tables — same regex as apps_external_id_ck — and it matters MORE on library_appid_rules, which is ADMIN-WRITABLE FROM AN HTTP BODY while library_observations is only ever written by the reconciler; the appid is eventually rendered into STEAM_STARTUP_FLAGS, which the quasar-steam entrypoint word-splits with `read -r -a`, and the CHECK is the one validation point that survives an admin editing the row later. library_appid_rules' PRIMARY KEY IS ITS IDEMPOTENCY KEY (a rule is set, replaced or deleted, never accumulated), created_by is SET NULL and not CASCADE because deleting the operator who wrote a rule must not silently un-suppress every appid they ignored, and the ladder it drives is allow > ignore > built-in denylist > publish: rung 1 above rung 3 is what makes a wrongly-denylisted game recoverable WITHOUT A RELEASE, which is the entire reason the table exists. SUPPRESSION IS A HIDE, NEVER A DELETE: apps cascades to user_app_favourites and app_artwork, so deleting a junk tile destroys every user's favourite of it and its artwork row irreversibly — and the next scan re-creates a bare row anyway because the appid is still on disk — so an ignore writes the rule row, sets enabled=false and revokes the tile's granted_by='provider' entitlements, and durability rests on TWO independent facts (the rule row makes the reconciler skip the appid, AND the reconciler never modifies an existing tile, ON CONFLICT DO NOTHING rather than DO UPDATE) because either alone is a resurrection bug. instance_settings.library_discovery_enabled is THE master switch and THE ONLY switch — under operator decision 1 auto-publish IS the behaviour, so a second library_auto_publish column would only select between publishing and a review path that was never built — default false (ship-dark, and a feature that walks user home directories never fails open) and READ PER PASS rather than at boot, so an admin flipping it in the UI needs no restart. THIS PHASE IS ALSO THE FIRST WRITER OF entitlements.granted_by='provider', a value 0043 put in the CHECK and deliberately left unwritten, so no ALTER is needed and revoking one was already a working path. NUMBERING: the spec says 0044 throughout, written before Phases 1-3 took 0042/0043/0044; a migration whose number is already taken fails ON BOOT, which is the control-plane crash-loop class CLAUDE.md warns about, so Phase 4 lands at 0045 and 0044's own header records the same correction. The down migration drops the column and then the three tables, in symmetric order. Observations are a CACHE LOSS — the next successful scan rebuilds them in full — and the toggle simply reverts to off; the loss THAT MATTERS is every operator-written ignore/allow rule, which is NOT rebuilt, because layer 1 is a code constant and layer 2 was the only record of the decision. Rolling down and forward again therefore republishes every appid an admin had ignored, to every user at once (a suppressed runtime is installed for everybody), so export library_appid_rules before rolling back any deployment where suppressions have actually been curated. The derived tiles, their artwork and their users' favourites are DELIBERATELY NOT TOUCHED — they are apps rows, not library_* rows, and dropping the tables that explain where a tile came from is not a reason to DELETE the tile and cascade user_app_favourites and app_artwork with it, the same call 0044's down migration makes; the granted_by='provider' entitlements likewise survive and simply stop being maintained.
  -- (migrations 0046 through 0060 predate this prose ledger's last refresh; the committed SQL in
  --  migrations/ is authoritative. The first-run-experience amendments add the two lines below.)
  0061_runtime_preset_network.up.sql -- (first-run experience §S2, purely additive) ALTER runtime_presets ADD network TEXT NOT NULL DEFAULT '' CONSTRAINT runtime_presets_network_ck CHECK (network IN ('', 'none', 'bridge')). Container network is a PER-APP REQUIREMENT carried by the runtime preset, not a host env var: app containers run `--network none` by default (correct for almost everything), but Steam's first boot must reach the internet to download steamui.so or it clean-exits and the session dies as "media path interrupted" (#463) — flipping a host-wide env var would open the network for every app on that host to fix one, so the requirement travels with the image via its preset instead. `''` = INHERIT and is the default, so this migration changes nothing on upgrade: every existing preset reads `''` and the agent keeps its existing fallback chain (`QUASAR_CONTAINER_NETWORK`, else `none`). Only a preset that states a value overrides it; an app's own `runtime_spec.network` overrides the preset in turn, within the same `none`/`bridge` range. `host` is DELIBERATELY EXCLUDED FROM THE CHECK: `--network host` removes the container's network namespace rather than widening it, putting the app on the host's own loopback (control plane, Postgres, the docker proxy, any admin-only port) and letting it bind host ports — and because a preset is portable (materialized from a catalog image manifest that may have been authored on another machine), accepting `host` here would let a manifest dissolve the isolation boundary on every host that installs it. Host networking remains reachable only through the agent's own `QUASAR_CONTAINER_NETWORK` operator knob, which is host-local and never travels with a preset or manifest. The CHECK is one of four independent defence-in-depth layers (also the admin CRUD's `400`, P5 manifest install validation, and the agent's independent backstop) — an arbitrary string must never reach `docker run --network`. The down migration drops the column and the CHECK; any non-default value configured while 0061 was applied is discarded.
  0062_host_readiness_and_app_exit_detail.up.sql -- (first-run experience §S1 + §S5, purely additive) ALTER hosts ADD readiness JSONB NULL + readiness_reported_at TIMESTAMPTZ NULL; ALTER sessions ADD failure_code TEXT NULL + app_log_tail TEXT NULL. **§S1 (hosts):** the agent probes its own view of the host (NVIDIA EGL vendor config, libnvidia-eglcore, 32-bit GL, render node, `/dev/uinput`, user namespaces) and reports the result on the EXISTING host-observability channel (`agent-api.md` `capacity.readiness`); stored opaquely, exactly like `hosts.storage`/`hosts.effective_settings` before it, so the check set can grow, shrink or be renamed without ever needing another migration. NULL means "no amendment-aware agent has reported yet", distinct from `'[]'` ("reported, nothing to say"); keep-if-absent on report, so a stale readiness set is possible, and `readiness_reported_at` is what makes that visible instead of silently presenting old evidence as current. ADVISORY ONLY: nothing in the scheduler, the admission path, or session launch reads either column — a host with every check failing still registers and still runs sessions. **§S5 (sessions):** `failure_code` is the machine classification of a terminal failure (`'app_exited_early'` today), sent by the agent as `session_state.reason_code`; it sits beside `error_message` rather than replacing it — `error_message` is operator prose that may be rewritten freely, this is the stable key the UI branches on. `app_log_tail` holds the app container's own last ~100 log lines, captured while it ran; it needs its own column because it cannot share `error_message` (that field renders inline as a one-line reason everywhere it appears, and a hundred lines of Steam output pasted into it would wreck every existing surface). App containers run `--rm`, so these lines are unrecoverable once the daemon reaps the container — this column is the only surviving copy (#463). Neither sessions column is indexed: both are read only when a specific session row is already being fetched by id. NOTHING existing changes on any of the four columns: all NULL by default, no backfill, byte-identical behaviour for every pre-amendment agent and control plane. The down migration drops all four columns. [AMENDMENT 11, #260: that was the rule AS AUTHORED. It is withdrawn by migration 0085 -- the admission path now reads columns DERIVED from hosts.readiness; see the hosts table and control-api.md "Evidence-gated readiness".]
  0064_signaling_allowed_origins.up.sql -- (first-run wizard v2 §S6e, purely additive) ALTER instance_settings ADD allowed_origins TEXT[] NOT NULL DEFAULT '{}'. QUASAR_ALLOWED_ORIGINS was env-only, gated exactly /v1/signal, and its 403 is STRUCTURALLY INVISIBLE TO BROWSER JS — the case it exists for (a reverse proxy that rewrites Host, so the same-origin exemption misses) is therefore an outage an operator cannot diagnose from the client. Moving it to a column makes it admin-settable and reportable by GET /v1/admin/access-check. THE ENV VAR REMAINS AN OVERRIDE, NOT A DEFAULT: when it is SET — including to the empty string, which is a deliberate "explicitly nothing" — it wins outright and the column is not consulted, which is exactly what makes the upgrade a no-op for every existing deployment. An empty array is NOT deny-all (same-origin and no-Origin requests still pass), so a fresh instance keeps working with nothing configured; '*' is refused by the PATCH handler because a wildcard is indistinguishable from having no allow-list, as are out-of-range ports and non-canonical IPv6 spellings (both stored normalized, so a saved entry always matches what a browser actually sends). text[] rather than a comma-joined column because the value is a set. NUMBERING: 0063 was taken by a migration that was subsequently withdrawn, so this pair lands at 0064 — a number already applied to a live database must never be reused, since golang-migrate keys on the version alone. This migration originally also created instance_tls_certificate for the §S6d certificate-upload endpoint; that endpoint was split out before either shipped, so the table went with it and no deployed database has ever had it. The down migration drops the column.
  -- (migration 0065 predates this prose ledger's last refresh; the committed SQL in migrations/
  --  is authoritative. The jobs-framework amendment adds the line below.)
  0066_jobs_framework.up.sql -- (background-jobs framework, PURELY ADDITIVE, requires sign-off. See control-api.md §Background jobs and §`jobs` / §`job_runs` above.) CREATE jobs (id TEXT PK, name, description, plane CHECK IN ('control','agent'), scope CHECK IN ('instance','host'), managed BOOLEAN DEFAULT TRUE, enabled BOOLEAN DEFAULT TRUE, schedule_kind CHECK IN ('interval','event','manual'), interval_secs CHECK (NULL OR >= 60), window_start/window_end TIME, window_days SMALLINT[] DEFAULT '{}', timezone DEFAULT 'UTC', history_limit DEFAULT 50 CHECK BETWEEN 1 AND 500, timestamps + set_updated_at trigger) + jobs_window_paired / jobs_interval_needed / jobs_window_days_valid CHECKs; CREATE job_runs (id UUID PK, job_id -> jobs ON DELETE CASCADE, host_id UUID NULL -> hosts ON DELETE CASCADE, state CHECK IN ('pending','running','succeeded','failed','deferred','skipped','aborted'), trigger CHECK IN ('schedule','manual','event'), actor_user_id -> users ON DELETE SET NULL, attempt CHECK >= 1, scheduled_for, claimed_at, started_at, finished_at, params JSONB DEFAULT '{}', summary JSONB DEFAULT '{}', error, created_at) + job_runs_summary_bounded / job_runs_params_bounded CHECKs (octet_length <= 4096, the same ceiling admin_activity.details uses) + UNIQUE INDEX job_runs_open_per_target (job_id, COALESCE(host_id, zero-uuid)) WHERE state IN ('pending','running') + INDEXes job_runs_due / job_runs_claimed / job_runs_history / job_runs_host. NOTHING existing changes: two new tables, no altered column, no backfill. THERE IS NO SEEDING HERE, deliberately — which jobs exist is code-owned and reconciled at boot, so adopting a job never means editing an applied migration. A `pending` row IS the next run, which is why there is no next_run_at column to drift out of sync with the rows it would describe. job_runs_open_per_target IS the single-flight guarantee and it lives in the database rather than in code, so "two dispatchers double-fired" and "Run now while it is already queued" are impossible rather than merely unlikely; the zero UUID stands in for "no host" because a plain partial index on a nullable column would NOT make instance-scoped rows collide (NULL <> NULL). The host_id/scope agreement is enforced in Go and NOT by a CHECK: it is a cross-table invariant, and a tautological CHECK pretending otherwise is worse than an honest comment. attempt is PERSISTED backoff state, unlike the in-memory ladder it replaces, so a defer/back-off decision survives an agent reconnect and a control-plane restart. The two 4096-byte bounds fail the REPORT, never the run. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0065 — boot's golang-migrate m.Up() crash-loops with "no migration found for version 66". The down migration drops both tables; the loss is the run history and every admin-owned schedule edit (identity is code-owned and is re-reconciled at the next boot), so a re-apply returns every job to its code-declared default schedule.
  -- (migrations 0067-0069 predate this ledger's last refresh; the committed SQL is authoritative.)
  0071_ui_v3_indexes.up.sql -- (UI v3 console, PURELY ADDITIVE — two READ-PATH indexes, no column, no constraint, no data change; nothing in the launch or scheduling path reads them.) CREATE INDEX sessions_app_created_idx ON sessions (app_id, created_at DESC) — serves AdminApp.sessions_30d, which aggregates `sessions` over a 30-day window grouped by app_id; 0001's sessions_user_created_idx leads on user_id and cannot. CREATE INDEX sessions_user_active_idx ON sessions (user_id) WHERE state IN ('pending','assigned','starting','running','stopping') — serves AdminUser.active_session_count. PARTIAL because nearly every row in this table is terminal and never matches, so the index stays roughly the size of the LIVE FLEET rather than of all history. THE PREDICATE IS LOAD-BEARING TEXT: Postgres only chooses a partial index when the query's WHERE contains its predicate literally, so internal/auth's activeSessionPredicateSQL must stay character-identical to the line above — reformatting either one silently turns the count into a sequential scan of all session history, which fails nothing and gets slower forever. Both are IF NOT EXISTS, so re-applying is a no-op. The down migration drops both; losing a read-path index costs latency, never data.
  0074_platform_release_identity.up.sql -- (platform-release amendment 1, #104/#106, PURELY ADDITIVE — four nullable columns, one new table, two defaulted settings columns; no existing column changes, no backfill, no behaviour change for any component that never reports or reads them.) ALTER hosts ADD source_commit TEXT NULL + built_at TIMESTAMPTZ NULL + install_mode TEXT NULL CHECK (install_mode IS NULL OR install_mode IN ('registry','source')) + updater_present BOOLEAN NULL — the identity an amendment-aware agent reports on `register` (`agent-api.md`), REPLACED WHOLESALE on every register with absent ⇒ NULL, which is the one place this differs from every keep-if-absent column beside it: identity describes the binary connected right now, so a downgrade to a pre-amendment agent must read as unknown rather than keep a commit nothing is running. CREATE platform_releases (id UUID PK, channel CHECK IN ('stable','edge'), version TEXT NULL, source_commit TEXT NOT NULL, built_at TIMESTAMPTZ NOT NULL, schema_version INTEGER NOT NULL, prerelease BOOLEAN NOT NULL DEFAULT false, manifest JSONB NULL, notes TEXT NOT NULL DEFAULT '', compare_url TEXT NULL, discovered_at TIMESTAMPTZ NOT NULL DEFAULT now()) + UNIQUE (channel, source_commit) + UNIQUE INDEX ON (version) WHERE version IS NOT NULL — the detector's cache of what has been published, never a record of what was applied (that table is amendment 2). ALTER instance_settings ADD release_channel TEXT NOT NULL DEFAULT 'stable' CHECK IN ('stable','edge') + release_edge_branch TEXT NOT NULL DEFAULT 'develop' — both defaulted, so the singleton row upgrades in place with no seeding step and a fresh instance follows the stable channel. schema_version IS THE ORDERING KEY EVERYWHERE, not semver and not built_at: it is the only one with a consequence, since boot's m.Up() crash-loops against a database ahead of the binary (ADR 0002). NUMBERING: 0074 is PROVISIONAL — this contract is authored ahead of the SQL, which lands with the detection/read tickets (#107/#110); 0072 and 0073 are taken by the host-enrollment pair, so 0074 is the next free number at authoring time. If it has been taken by then, the SQL lands at the next free number and this header records the correction rather than reusing a version, exactly as 0045 and 0064 did — a number already applied to a live database must never be reused, since golang-migrate keys on the version alone. The down migration drops the four hosts columns, the two instance_settings columns, and the table; the loss is the detected-release cache (re-detected on the next run) and every host's reported identity (re-reported on the next register), so nothing unrecoverable.
  0075_platform_release_apply.up.sql -- (platform-release apply, amendment 2, #104/#114, PURELY ADDITIVE — two new tables and nothing else; no existing column changes, no backfill, no behaviour change for any component that never applies a release. See agent-api.md §`release_apply` / §`release_state`, control-api.md §"Platform-release apply", and §`platform_apply_runs` / §`platform_apply_attempts` above.) CREATE platform_apply_runs (id UUID PK, release_id UUID NOT NULL -> platform_releases ON DELETE RESTRICT, state CHECK IN ('pending','running','succeeded','failed','cancelled'), force BOOLEAN NOT NULL DEFAULT false, requested_by UUID NULL -> users ON DELETE SET NULL, cancel_requested BOOLEAN NOT NULL DEFAULT false, cancel_requested_at, current_target TEXT NULL CHECK (NULL OR IN ('control_plane','host')), current_host_id UUID NULL -> hosts ON DELETE SET NULL, error TEXT NOT NULL DEFAULT '' CHECK octet_length <= 4096, created_at, started_at, finished_at) + UNIQUE INDEX platform_apply_runs_active_uk ON ((1)) WHERE state IN ('pending','running') + INDEX platform_apply_runs_history_idx (created_at DESC, id DESC). CREATE platform_apply_attempts (id UUID PK, run_id UUID NULL -> platform_apply_runs ON DELETE CASCADE, kind CHECK IN ('apply','revert'), target CHECK IN ('control_plane','host'), host_id UUID NULL -> hosts ON DELETE CASCADE, release_id UUID NULL -> platform_releases ON DELETE SET NULL, requested_digests JSONB NOT NULL, previous_digests JSONB NOT NULL DEFAULT '[]', updater_request_id UUID NULL, state CHECK IN ('queued','waiting_sessions','pending','pulling','recreating','verifying','succeeded','failed','cancelled'), reason TEXT NULL, sessions_remaining INTEGER NULL CHECK (NULL OR >= 0), force BOOLEAN NOT NULL DEFAULT false, output TEXT NOT NULL DEFAULT '' CHECK octet_length <= 8192, requested_by UUID NULL -> users ON DELETE SET NULL, created_at, started_at, finished_at, updated_at + set_updated_at trigger) + CHECK ((target = 'host') = (host_id IS NOT NULL)) + CHECK ((state = 'failed') = (reason IS NOT NULL)) + the two 4096-byte JSONB bounds + UNIQUE INDEX platform_apply_attempts_open_target_uk (COALESCE(host_id, zero-uuid)) WHERE state NOT IN ('succeeded','failed','cancelled') + UNIQUE INDEX platform_apply_attempts_request_uk (updater_request_id) WHERE updater_request_id IS NOT NULL + INDEXes platform_apply_attempts_history_idx / platform_apply_attempts_host_idx. THE TWO UNIQUE PARTIAL INDEXES ARE THE SINGLE-FLIGHT GUARANTEES and they live in the database rather than in code, exactly as job_runs_open_per_target does: platform_apply_runs_active_uk IS the run_active refusal (two admins pressing Apply at once produce a unique violation, not two fleets moving), platform_apply_attempts_open_target_uk IS the attempt_in_flight refusal and the wire's "single-flight per host: refuse, never queue". The zero UUID stands in for the control-plane target because a plain partial index on a nullable column would NOT make the NULL rows collide. host_id CASCADES (unlike every audit-shaped column here, which is SET NULL) so that the target/host_id CHECK stays a real invariant instead of one a host deletion silently breaks — DELETE /v1/hosts/{id} already cascades a forgotten host's GPUs and terminal session history, and this follows it. THE TWO release_id FKs POINT OPPOSITE WAYS ON PURPOSE: a run's is RESTRICT (a fleet-wide change must not be erasable by a release-cache cleanup) while an attempt's is SET NULL (a revert's digest set legitimately corresponds to no known release, and requested_digests, not the FK, is the authority for what an attempt did). previous_digests IS THE WHOLE REVERT MECHANISM — prototype #113 finding 5: the previous digests do restore a half-failed stack, but something has to drive the restore, so they must already be recorded before they are needed, which is why every release_state carries them and not only the failing ones. NUMBERING: 0075 is PROVISIONAL — this contract is authored ahead of the SQL, which lands with the apply tickets (#116/#117/#118); 0074 is taken by amendment 1 (#107/#110, landing concurrently), so 0075 is the next free number at authoring time. If it has been taken by then, the SQL lands at the next free number and this header records the correction rather than reusing a version, exactly as 0045, 0064 and 0074 did — a number already applied to a live database must never be reused, since golang-migrate keys on the version alone. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0074. The down migration drops both tables (attempts first, then runs); the loss is the entire apply history INCLUDING every recorded previous_digests set, so a revert becomes impossible for every host whose last apply predates the rollback — export platform_apply_attempts before rolling back any deployment that has applied a release.
  0076_platform_apply_cordons.up.sql -- (platform-release apply, #117, PURELY ADDITIVE — one column with a default on platform_apply_runs and nothing else; no wire change, no backfill.) ALTER TABLE platform_apply_runs ADD COLUMN cordoned_hosts JSONB NOT NULL DEFAULT '[]'::jsonb. A fleet run cordons every host for its control-plane step, and that step RECREATES THE CONTROL PLANE — so the pre-run scheduling state must be in the database, not in the process that is about to be replaced. Observed live: a failed run left every host `draining` because the record died with the old process. The down migration drops the column; a run in flight across that rollback loses only its record of which cordons to lift, which then need lifting by hand.
  0078_gpu_driver_identity.up.sql -- (encoder-certification driver identity, #144, PURELY ADDITIVE -- two nullable columns, no default, no backfill, no key change.) ALTER TABLE gpus ADD COLUMN driver_identity TEXT + ALTER TABLE host_encoder_certification ADD COLUMN driver_identity TEXT. The first is what the agent reports for that GPU right now (agent-api.md `capacity.gpus[].driver_identity`); the second is what it was when the bench ran, written from the gpus row by the upsert itself. NULL MEANS UNKNOWN ON BOTH, never "no driver": every row that exists when this runs is NULL and STAYS ELIGIBLE, so the migration changes no launch decision on its own -- caps start narrowing only as certifications are re-measured under an identity. Failing closed instead (dropping every legacy cap) would start sessions at rungs their host may not sustain, which is the worse failure. The down migration drops both columns; the loss is the ability to tell measurements from different drivers apart, i.e. the behaviour before this migration.
  0079_release_channel_beta.up.sql -- (beta release channel, amendment 3, #121, PURELY ADDITIVE -- ONE WIDENED CHECK and nothing else; no column, no table, no data change, no backfill.) ALTER TABLE instance_settings DROP CONSTRAINT instance_settings_release_channel_check, then re-ADD it as CHECK (release_channel IN ('stable','edge','beta')). NOTHING ELSE MOVES: platform_releases.channel keeps CHECK IN ('stable','edge'), because `beta` selects the rows the stable channel already caches and keeps the prereleases among them -- so a channel switch re-detects nothing and writes nothing, and no row's meaning changes. The listing and ordering rules `beta` adds are code, not schema (control-api.md §"Platform-release beta channel"): SemVer 2.0.0 precedence is inserted between schema_version and built_at in the ordering, and a release whose version orders below an installed PRERELEASE at the same schema_version is not offered -- which is what makes a switch back to `stable` wait for stable to catch up instead of proposing a downgrade (ADR 0002). The down migration folds any row on `'beta'` back to `'stable'` (the column default, and the channel beta's rows come from) and then narrows the CHECK again; the only loss is the operator's channel selection.
  0080_platform_release_webhook.up.sql -- (release notifications, amendment 4, #123, PURELY ADDITIVE -- two defaulted columns on instance_settings and one new table; no existing column changes, no backfill, and a behavioural no-op on upgrade because release_webhook_enabled defaults false. See control-api.md §"Release notifications" and §`platform_release_notifications` above.) ALTER TABLE instance_settings ADD release_webhook_enabled BOOLEAN NOT NULL DEFAULT false + release_webhook_url TEXT NOT NULL DEFAULT ''. CREATE platform_release_notifications (release_id UUID PK -> platform_releases ON DELETE CASCADE, status CHECK IN ('delivered','failed'), attempts INTEGER NOT NULL DEFAULT 0 CHECK >= 0, last_attempt_at TIMESTAMPTZ NOT NULL DEFAULT now(), last_status_code INTEGER NULL, last_error TEXT NULL, delivered_at TIMESTAMPTZ NULL) + CHECK ((status = 'delivered') = (delivered_at IS NOT NULL)). THE PRIMARY KEY IS THE DEDUPE GUARANTEE and it lives in the database, not in code: the claim is one INSERT ... ON CONFLICT DO UPDATE ... WHERE status = 'failed' AND attempts < cap, so a scheduled detection pass and a "Check now" racing on the same release cannot both send it. NO CHECK ON THE URL: a CHECK cannot express "https, no userinfo, a host we are willing to dial", and half of that rule in SQL would read as the whole rule -- the PATCH handler validates it and the delivery path re-checks it. THE SIGNING SECRET IS NOT IN THIS MIGRATION: it is an instance_secrets row (migration 0040), encrypted under a key that is never in the database, because a plaintext credential column would put the one thing a database dump must not yield straight into the dump. The down migration drops the table and both columns; the loss is the dedupe record, so a re-applied 0080 announces the currently-available release once more -- noisy, never wrong.
  0081_platform_auto_apply.up.sql -- (unattended automatic apply, amendment 8, #122, PURELY ADDITIVE -- two defaulted booleans, no new table, no existing column changed, and a behavioural no-op on upgrade because both default false. See control-api.md §"Platform-release apply".) ALTER TABLE instance_settings ADD platform_auto_apply BOOLEAN NOT NULL DEFAULT false. ALTER TABLE platform_apply_runs ADD unattended BOOLEAN NOT NULL DEFAULT false + partial INDEX platform_apply_runs_unattended_idx (release_id, state) WHERE unattended. THE `unattended` COLUMN IS THE FAILURE POLICY: without it, "has an unattended run already failed on this release" is unanswerable, because requested_by is NULL both for an unattended run and for one whose admin was later deleted. NO WINDOW COLUMN, DELIBERATELY -- the pass runs from the platform.release_detect job, so that job's editable schedule is the window; a second time model would need its own validation and rendering to say the same thing twice. The down migration drops both columns and the index; the loss is which runs were automatic, so the per-release suppression forgets itself and a previously-failed release may be attempted once more -- noisy, never corrupting. Export platform_apply_runs first if that history matters.
  0083_self_update_hardening.up.sql -- (self-update hardening, amendment 9, #185, PURELY ADDITIVE -- two widened CHECKs and two defaulted/nullable columns on existing tables; no new table, no backfill, no behaviour change for a run or attempt that never reaches the new values. See control-api.md §"Self-update hardening".) ALTER TABLE platform_apply_runs: state CHECK widened to add 'succeeded_partial'; ADD retry_of UUID NULL REFERENCES platform_apply_runs(id) ON DELETE SET NULL; ADD skipped JSONB NOT NULL DEFAULT '[]' CHECK (array, <= 16384 bytes). ALTER TABLE platform_apply_attempts: kind CHECK widened to add 'auto_revert'. THE `skipped` COLUMN IS WHAT MAKES `succeeded_partial` DECIDABLE AFTER A CRASH: the list was in-memory before and a partial run whose explanation evaporated would be a state with no reason; `retry_of` is provenance only and is read by nothing that decides a target. The down migration must first rewrite every row in the new vocabulary to its nearest old value (succeeded_partial -> succeeded, auto_revert -> revert) BEFORE narrowing the CHECKs, or the ALTER fails on a live table; then it drops the two columns. The loss is which runs were partial and which reverts were automatic -- history becomes vaguer, never wrong about what is installed. NUMBERING: 0083 is the next free number on develop at authoring time; PR #182 (#176) also claims it, and whichever lands second renumbers to 0084 -- a number already applied to a live database must never be reused, and golang-migrate only moves forward, so a stack that applied 0084 first would never apply an 0083 landing later. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0082.
  0084_platform_apply_cordons_restored.up.sql -- (#176, amendment 10, PURELY ADDITIVE -- two nullable columns on platform_apply_runs, no existing column touched, no wire change.) ALTER TABLE platform_apply_runs ADD COLUMN cordons_restored_at TIMESTAMPTZ, ADD COLUMN cordon_restore_attempted_at TIMESTAMPTZ, plus a backfill stamping every ALREADY-terminal run. The backfill is deliberate: those rows' cordoned_hosts may carry the pre-#170 mis-recording that read an already-offline host as one the run had cordoned, and sweeping them would lift an operator's own cordon. NUMBERING: authored as 0083, renumbered to 0084 because #185's migration landed first with that number. The down migration drops both columns; the loss is which runs still owe the fleet its scheduling back, so an unfinished cleanup is forgotten rather than retried -- uncordon by hand after rolling back.
  0085_evidence_gated_readiness.up.sql -- (evidence-gated readiness, amendment 11, #260, ADDITIVE in shape -- hosts gains readiness_block_host / readiness_block_homes, gpus gains readiness_blocked (all BOOLEAN NOT NULL DEFAULT false, so every existing row starts unblocked and no backfill is needed: the next readiness report computes the verdict), plus the new table host_readiness_overrides. NOT additive in MEANING: hosts.readiness stops being "never load-bearing" -- see the hosts table. No existing column, type or constraint changes. NUMBERING: pull/rebase before authoring; if another migration takes 0085 first, renumber and correct this line.)
  0086_gpu_codecs.up.sql -- (per-GPU codec sets, amendment 12, #296, PURELY ADDITIVE in shape -- one nullable column, no default, no backfill, no key change.) ALTER TABLE gpus ADD COLUMN codecs JSONB. What the agent reports for that GPU (agent-api.md `capacity.gpus[].codecs`), written wholesale with the GPU row. NULL MEANS "INHERIT hosts.codecs", never "encodes nothing": every row that exists when this runs is NULL, and every older agent keeps writing NULL, so the migration changes no placement or rung decision on its own -- a GPU's set narrows only once an amendment-aware agent reports one. NOT additive in MEANING elsewhere: hosts.codecs is reworded to the union over usable GPUs (the agent computes it; the column is unchanged), and control-api.md "Rung resolution" / "Admission control" read the placed GPU's set. The down migration drops the column; the loss is per-GPU codec knowledge, i.e. the host-level behaviour before this migration. NUMBERING: 0086 is the next free number on develop at authoring time; pull/rebase before authoring the migration, and if another migration takes 0086 first, renumber and correct this line. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0085.
  0099_console_config_trim.up.sql -- (direct-display console, amendment 19, #453/#455, NOT ADDITIVE -- a data migration on an existing JSONB column, no DDL.) UPDATE console_config SET config = config - '{connector,mode,compositor,audio_output,stream,stream_audio,grab,auto_connect_controller,fullscreen}'::text[]. The nine retired console-config keys leave every stored row; the six remaining keys are untouched. The down migration is a no-op: the dropped values configured a display path that no longer exists, and every one of them had a default the old reader applied when absent.
  0100_pending_provider_entitlement_modes.up.sql -- (provider entitlement mode kept before the app exists, amendment 21, #490, ADDITIVE in shape -- one new table, no existing column touched, no backfill.) CREATE TABLE pending_provider_entitlement_modes (provider TEXT PK, mode TEXT CHECK all|user|none, requested_by UUID -> users ON DELETE SET NULL, requested_at). EnsureProviderApp consumes a row when it creates the app; no row keeps the all grant. The down migration drops the table, so an app created after a rollback is open to all again.
  0101_session_stop_reason.up.sql -- (session stop reason, amendment 24, #516, PURELY ADDITIVE in shape -- one nullable column, no default, no backfill.) ALTER TABLE sessions ADD COLUMN stop_reason TEXT. The session_stop reason recorded in the write that moves a session to `stopping`; served only through the closed set of control-api.md `stop_reason`. The down migration drops the column, so the recorded reasons are lost and every session reads `stop_reason: null` again.
  0102_library_observation_missing_since.up.sql -- (two-scan prune, amendment 25, #521, PURELY ADDITIVE in shape -- one nullable column, no default, no backfill.) ALTER TABLE library_observations ADD COLUMN missing_since TIMESTAMPTZ. When a successful scan first did not list the observation; the reconciler deletes the row only when a scan queued at least one scan interval after that also does not list it. The down migration drops the column, so the marks are lost and a missing game needs two fresh scans again.
  0104_library_metadata.up.sql -- (library and game page metadata, logos and icons, amendment 38, #720, PURELY ADDITIVE in shape -- eight new apps columns, three new app_artwork columns, two partial indexes; no existing column touched, no backfill in SQL.) ALTER TABLE apps ADD COLUMN genres TEXT[] NOT NULL DEFAULT '{}', developer TEXT NULL, publisher TEXT NULL, release_date TEXT NULL, controller_support TEXT NULL CHECK (controller_support IS NULL OR controller_support IN ('full','partial')), store_details_at TIMESTAMPTZ NULL, logo_url TEXT NULL, icon_url TEXT NULL; ALTER TABLE app_artwork ADD COLUMN logo_asset TEXT NOT NULL DEFAULT '', icon_asset TEXT NOT NULL DEFAULT '', logo_icon_checked BOOLEAN NOT NULL DEFAULT false; CREATE INDEX app_artwork_logo_asset_idx / app_artwork_icon_asset_idx ON app_artwork (logo_asset) / (icon_asset) WHERE <> ''. Existing rows are filled by the running services, not by the migration: store details by the next library scan that observes a tile (appdetails switch on), logo and icon by the artwork sweep. The orphan sweep MUST read logo_asset and icon_asset as references, or boot's PruneOrphans deletes every cached logo and icon. NUMBERING: 0104 is the next free number at authoring time; if it is taken at landing, the SQL takes the next free number and this line records it. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0103. The down migration drops the columns and indexes; the loss is the fetched store details and the logo and icon references (their blobs become orphans the next boot reclaims), all of which the services fetch again.
  0105_steam_warm.up.sql -- (warm Steam, parked sessions, amendment 39, #759, ADDITIVE in shape -- new columns with defaults that make every existing row valid, two partial unique indexes; no existing column touched, no backfill.) ALTER TABLE sessions ADD COLUMN kind TEXT NOT NULL DEFAULT 'play' CHECK (kind IN ('play','parked')), parked_until TIMESTAMPTZ NULL, launch_progress JSONB NULL, adopt_session_id UUID NULL; CREATE UNIQUE INDEX sessions_one_parked_per_user ON sessions (user_id) WHERE kind = 'parked' AND state IN ('pending','assigned','starting','running','stopping'); CREATE UNIQUE INDEX sessions_one_adopter ON sessions (adopt_session_id) WHERE adopt_session_id IS NOT NULL; ALTER TABLE instance_settings ADD COLUMN steam_warm_enabled BOOLEAN NOT NULL DEFAULT false, steam_warm_rewarm TEXT NOT NULL DEFAULT 'library_open' CHECK (steam_warm_rewarm IN ('library_open','next_steam_launch')), steam_warm_idle_minutes INT NOT NULL DEFAULT 10 CHECK (steam_warm_idle_minutes BETWEEN 1 AND 60); ALTER TABLE users ADD COLUMN steam_warm_suppressed BOOLEAN NOT NULL DEFAULT false; ALTER TABLE user_profile_preferences ADD COLUMN steam_dialogs TEXT NOT NULL DEFAULT 'show' CHECK (steam_dialogs IN ('show','dismiss_safe')). Every existing session is a play and the switch defaults off, so the migration changes no behaviour on upgrade. DOWN: refuses (RAISE EXCEPTION) while any kind = 'parked' row is non-terminal -- turn steam_warm_enabled off and wait for the next session.parked_expire run (60 s), which stops them. It then DELETEs the terminal parked rows, whose metrics, trace, clock and token rows cascade with them; dropping kind without that would bring every one back as a play in the user's history, highlights and quota. Then it drops the indexes and the columns. A launch that is mid-adoption at rollback can hit a transient `home_conflict`: the rollback drops the adoption edge while the managed-home hold is still on the old session. The old session's qualified cleanup clears the hold, so a subsequent launch can proceed. The loss is the parked rows, the adoption edges, each user's steam_dialogs choice and the three settings. NUMBERING: 0105 is the next free number at authoring time; if it is taken at landing, the SQL takes the next free number and this line records it. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0104 without running this down migration first; that includes going back to develop from the feature branch before it lands.
  0107_release_channel_preview.up.sql -- (preview release channel and release check, amendment 48, #840, PURELY ADDITIVE -- two widened CHECKs and one nullable column; no new table, no data change, no backfill. The number is provisional and is taken at landing.) instance_settings: re-ADD the release_channel CHECK as IN ('stable','edge','beta','preview') and ADD COLUMN release_check TEXT NULL CHECK (release_check IN ('daily','weekly')); platform_releases: re-ADD the channel CHECK as IN ('stable','edge','preview'). The down migration refuses while a `preview` row or setting exists, then reverses the three changes.
  0108_region_input.up.sql -- (Region and Input settings, amendment 49, #845, PURELY ADDITIVE in shape -- one new table, new instance_settings columns whose defaults make the singleton valid, no backfill. Number provisional, taken at landing.) CREATE TABLE user_region_input (user_id PK -> users ON DELETE CASCADE, timezone, language, region_format, keyboard_layout, keyboard_variant, match_cursor, mouse_sensitivity, raw_mouse, flip_scroll, nintendo_layout, all NULL, + updated_at and its set_updated_at trigger); ALTER TABLE instance_settings ADD default_timezone, default_language, default_region_format, default_keyboard_layout, default_keyboard_variant, default_match_cursor, default_mouse_sensitivity, default_raw_mouse, default_flip_scroll, default_nintendo_layout. The migration alone changes nothing a session sees. DOWN: drops the table and the columns; the loss is every user's settings and the install defaults. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0106 without running this down migration first.
  0109_recovery_hold_release.up.sql -- (recovery hold release, amendment 51, #656, ADDITIVE -- one widened CHECK and one nullable column; no data change, no backfill. Number provisional, taken at landing.) host_config_attempts: re-ADD the phase CHECK with 'released' added; ADD COLUMN release_requested_at TIMESTAMPTZ NULL. DOWN: refuses (RAISE EXCEPTION) while any attempt is 'released' or has a release_requested_at, because the agent may already hold `released` and an older control plane quarantines an agent journal that holds one; otherwise it drops the column and narrows the CHECK. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0108 without running this down migration first.
  0110_share_steam_library.up.sql -- (share the user's Steam library, amendment 53, #1001, ADDITIVE -- two new columns with defaults that make every existing row valid, one named CHECK, one partial index; no data change, no backfill.) ALTER TABLE apps ADD COLUMN share_steam_library BOOLEAN NOT NULL DEFAULT false, ADD CONSTRAINT apps_share_steam_library_ck CHECK (NOT share_steam_library OR (parent_app_id IS NULL AND library_provider = '')); ALTER TABLE sessions ADD COLUMN shared_home_app_id UUID NULL REFERENCES apps(id) ON DELETE SET NULL; CREATE INDEX sessions_shared_home_live_idx ON sessions (user_id, shared_home_app_id) WHERE shared_home_app_id IS NOT NULL AND state NOT IN ('stopped','failed'). DOWN: refuses (RAISE EXCEPTION) while a session with shared_home_app_id is live; otherwise it drops the index, both columns and the CHECK. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0109 without running this down migration first.
  0111_webtransport.up.sql -- (WebTransport transport #2, amendment 54, accreleus/quasar#1026, ADDITIVE -- defaulted or nullable columns and their CHECKs; no data change, no backfill. Number provisional, taken at landing.) ALTER TABLE launch_profiles ADD COLUMN transport TEXT NOT NULL DEFAULT 'webrtc' CHECK (transport IN ('webrtc','webtransport_opt_in','webtransport')); ALTER TABLE hosts ADD COLUMN transports JSONB NULL, ADD COLUMN wt_port INT NULL CHECK (wt_port IS NULL OR wt_port BETWEEN 1 AND 65535), ADD COLUMN wt_addresses JSONB NULL, ADD COLUMN wt_certificates JSONB NULL, ADD COLUMN wt_public_url TEXT NULL, ADD COLUMN wt_public_certificate TEXT NOT NULL DEFAULT 'public' CHECK (wt_public_certificate IN ('public','agent')); ALTER TABLE sessions ADD COLUMN transport TEXT NOT NULL DEFAULT 'webrtc' CHECK (transport IN ('webrtc','webtransport')), ADD COLUMN transport_reason TEXT NULL, ADD COLUMN transport_fallback_reason TEXT NULL; ALTER TABLE session_tokens ADD COLUMN kind TEXT NOT NULL DEFAULT 'signaling' CHECK (kind IN ('signaling','transport')). DOWN: refuses (RAISE EXCEPTION) while a live session has transport = 'webtransport'; otherwise it drops every column above. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0110 without running this down migration first.
  0113_compat_tools.up.sql -- (compatibility tools, amendment 56, accreleus/quasar#1066, ADDITIVE -- three new tables and nullable columns; no data change, no backfill. Number provisional, taken at landing.) CREATE TABLE compat_tools (... name_conflict BOOLEAN NOT NULL DEFAULT false, pin_conflict BOOLEAN NOT NULL DEFAULT false, first_enabled_at TIMESTAMPTZ NULL, force_remove_pending_at TIMESTAMPTZ NULL, compat_tools_shape CHECK ...); CREATE TABLE compat_tool_mappings (provider, external_id, tool_id REFERENCES compat_tools ON DELETE RESTRICT, forced, updated_by, updated_at, PRIMARY KEY (provider, external_id)); CREATE INDEX compat_tool_mappings_tool_idx; CREATE TABLE host_compat_tools (host_id REFERENCES hosts ON DELETE CASCADE, name, tag CHECK (tag grammar), sha512, bytes, PRIMARY KEY (host_id, name)); ALTER TABLE instance_settings ADD COLUMN compat_tool_default_id UUID NULL REFERENCES compat_tools(id) ON DELETE RESTRICT, ADD COLUMN compat_tools_max_enabled INT NOT NULL DEFAULT 8 CHECK (compat_tools_max_enabled BETWEEN 1 AND 32), ADD COLUMN compat_tools_disk_reserve_gib INT NOT NULL DEFAULT 10 CHECK (compat_tools_disk_reserve_gib BETWEEN 1 AND 1024); ALTER TABLE hosts ADD COLUMN compat_tools_free_bytes BIGINT NULL, ADD COLUMN compat_tools_reported_at TIMESTAMPTZ NULL; ALTER TABLE sessions ADD COLUMN compat_tool_names TEXT[] NULL; CREATE INDEX sessions_compat_tool_names_live_idx ON sessions USING GIN (compat_tool_names) WHERE state NOT IN ('stopped','failed'). No seeding: the Valve and recommended rows and the compat_tools.converge job row are code-owned and reconciled at boot. DOWN: drops the columns and the three tables. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only <= 0112 without running this down migration first.
  0114_park_on_end.up.sql -- (park on end, amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1171, ADDITIVE -- one defaulted column; no data change, no backfill.) ALTER TABLE sessions ADD COLUMN park_on_end BOOLEAN NOT NULL DEFAULT true. DOWN: drops the column; it never refuses. The loss is the marks: a play session started before a mapping change can then be parked. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  01NN_pyrowave.up.sql -- (Ultra-low latency (PyroWave), amendments 55 and 58, accreleus/quasar#1050 and #1059, ADDITIVE -- defaulted or nullable columns and three CHECKs; no data change, no backfill. Number: the next free one at landing, 0114 or above; 0112 was pencilled in and is not used for it.) ALTER TABLE launch_profiles ADD COLUMN pyrowave_mode TEXT NOT NULL DEFAULT 'off' CHECK (pyrowave_mode IN ('off','allow','prefer')), ADD COLUMN pyrowave_kbps INT NULL CHECK (pyrowave_kbps IS NULL OR pyrowave_kbps BETWEEN 50000 AND 1000000); ALTER TABLE sessions ADD COLUMN pyrowave JSONB NULL, ADD COLUMN pyrowave_slot BOOLEAN NOT NULL DEFAULT false; ALTER TABLE instance_settings ADD COLUMN pyrowave_max_per_gpu INT NOT NULL DEFAULT 1 CHECK (pyrowave_max_per_gpu BETWEEN 1 AND 4). DOWN: refuses (RAISE EXCEPTION) while a live session has pyrowave->>'allowed' = 'true'; otherwise it drops the five columns. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0116_default_transport.up.sql -- (instance default transport, amendment 61, accreleus/quasar#1217, signed off 2026-11-08. One data change, the UPDATE; no session changes. Number provisional, taken at landing.) ALTER TABLE instance_settings ADD COLUMN default_transport TEXT NOT NULL DEFAULT 'webrtc' CHECK (default_transport IN ('webrtc','webtransport')); ALTER TABLE launch_profiles: replace the transport CHECK with transport IN ('default','webrtc','webtransport_opt_in','webtransport'), ALTER COLUMN transport SET DEFAULT 'default'; UPDATE launch_profiles SET transport = 'default' WHERE transport = 'webrtc'. DOWN: sets each 'default' row to the instance's current default_transport, so no profile's effective transport changes, restores the 0111 CHECK and DEFAULT 'webrtc', and drops default_transport. It never refuses. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0118_swap_mapping_commit_order.up.sql -- (swap mapping commit order, amendment 90, accreleus/quasar#1555, 2026-11-18, erratum, ADDITIVE -- one sequence, one defaulted and one nullable column; no other data change.) CREATE SEQUENCE compat_tool_mappings_revision_seq; ALTER TABLE compat_tool_mappings ADD COLUMN revision BIGINT NOT NULL DEFAULT nextval('compat_tool_mappings_revision_seq') (every existing mapping takes a revision); ALTER TABLE sessions ADD COLUMN compat_mapping_revision BIGINT NULL. DOWN: drops both columns and the sequence; it never refuses. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0122_session_lifecycle.up.sql -- (session lifecycle, amendment 108, accreleus/quasar-protocol#87, ADDITIVE -- defaulted or nullable columns, one CHECK, one trigger, one UPDATE. Number: 0122 or the next free one at landing; amendment 105 also names 0122 provisionally, and whichever lands first takes it.) ALTER TABLE sessions ADD COLUMN end_reason TEXT NULL CHECK (...), generation INT NOT NULL DEFAULT 1 CHECK (generation >= 1), swap_id UUID NULL, last_swap JSONB NULL, agent_lifecycle JSONB NULL, reveal_reason TEXT NULL, reveal_deadline_at TIMESTAMPTZ NULL, revision BIGINT NOT NULL DEFAULT 1; UPDATE sessions SET reveal_reason = 'legacy' WHERE state = 'running' AND kind = 'play' (before the trigger, so every existing row stays at revision 1; erratum, review 2); then CREATE TRIGGER sessions_revision BEFORE UPDATE ON sessions (NEW.revision := OLD.revision + 1). DOWN: drops the trigger and the columns; it never refuses. The loss is the recorded end reasons, swap history and snapshots; `stop_reason` still holds what it held. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0126_launch_idempotency_key.up.sql -- (launch idempotency key, amendment 120, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1866, ADDITIVE -- two nullable columns and one partial unique index; no data change, no backfill. Number: 0126 or the next free one at landing.) ALTER TABLE sessions ADD COLUMN idempotency_key TEXT, ADD COLUMN idempotency_request_hash BYTEA; CREATE UNIQUE INDEX sessions_user_idempotency_key_uniq ON sessions (user_id, idempotency_key) WHERE idempotency_key IS NOT NULL. Down: drops the index and both columns; the keys are lost and a repeat of an earlier launch then launches again.
  0127_session_token_device.up.sql -- (session attachment, Amendment 121, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1867, ADDITIVE -- one nullable column; no data change, no backfill. Number: 0127 or the next free one at landing.) ALTER TABLE session_tokens ADD COLUMN device_id UUID REFERENCES user_devices(id) ON DELETE SET NULL. Down: drops the column; `attachment.this_device` then reads null for tokens minted before the next up.
  0129_session_teardown_held.up.sql -- (teardown bound, Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1880, ADDITIVE -- one column with a default and one partial index; no data change, no backfill.) ALTER TABLE sessions ADD COLUMN teardown_held BOOLEAN NOT NULL DEFAULT false; CREATE INDEX sessions_teardown_held_idx ON sessions (host_id) WHERE teardown_held. Down: drops the index and the column; a hold in force at that moment is forgotten, so let any session listed under `teardown_holds` clear its host first.
  0130_journal_restored_history.up.sql -- (accepted restored journal history, Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1865, ADDITIVE -- one new table; no data change, no backfill. Number: 0130 or the next free one at landing. Every migration with a lower number must be in the same build or an earlier one: a database already at this number skips lower ones.) CREATE TABLE host_journal_restored_history (host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE, attempt_id UUID NOT NULL, group_key TEXT NOT NULL, approved_digest TEXT NOT NULL, approved_revision BIGINT NOT NULL CHECK (approved_revision >= 0), grant_boot TEXT NOT NULL, grant_connection TEXT NOT NULL, phase TEXT NOT NULL, journal_sequence BIGINT NOT NULL CHECK (journal_sequence >= 0), reported_at TIMESTAMPTZ NOT NULL DEFAULT now(), accepted_at TIMESTAMPTZ, accepted_by UUID REFERENCES users(id) ON DELETE SET NULL, review TEXT NOT NULL DEFAULT 'listed' CHECK (review IN ('listed','accepted','unlisted')), PRIMARY KEY (host_id, attempt_id), CHECK (review = 'listed' OR accepted_at IS NOT NULL), CHECK (review <> 'accepted' OR phase IN ('applied','recovered','released'))); the down drops the table.
  0131_stream_profile_retired.up.sql -- (Amendment 144, signed 2026-12-28 by the owner, accreleus/quasar#1936, ADDITIVE -- one nullable column; no default, no data change, no backfill.) ALTER TABLE stream_profiles ADD COLUMN retired_at TIMESTAMPTZ. The down migration drops it, and retired rungs come back as live, unlisted ones.
  0131_adopter_stop_pending.up.sql -- (adopter stop pending, amendment 127, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1654, ADDITIVE -- one defaulted column; no data change, no backfill. Number: 0131 or the next free one at landing. Every migration with a lower number must be in the same build or an earlier one: a database already at this number skips lower ones.) ALTER TABLE sessions ADD COLUMN adopter_stop_pending BOOLEAN NOT NULL DEFAULT false. DOWN: drops the column; it never refuses. The loss is the marks: the cleanup proof of the runtime an ended adopter was to adopt can then release the home before that adopter has stopped. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0132_library_drives.up.sql -- (library drives, accreleus/quasar#1831. Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation. ADDITIVE -- three new tables, two nullable columns; no data change, no backfill. Number: 0132, above every migration of 0.6.9 and 0.6.10.) CREATE TABLE library_drives (id, name, app_id, host_id, host_path, container_path, enabled, retired_at, created_at, updated_at, the retired CHECK, one unique index and two partial unique indexes); CREATE TABLE library_drive_assignments (drive_id, subject_type, subject_id, created_at, the shape CHECK, two partial unique indexes, one index); CREATE TABLE library_drive_folders (folder, drive_id, user_id, bound_at, detached_at, created_at, one partial unique index, one index); ALTER TABLE sessions ADD COLUMN library_drives JSONB NULL, ADD COLUMN mount_sources TEXT[] NULL. The down REFUSES while a runtime may still hold a drive (below).
  0133_compat_tools_sent.up.sql -- (what an assign sent, Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911. ADDITIVE -- two nullable columns; no data change, no backfill. Number: 0133 or the next free one at landing. Every migration with a lower number must be in the same build or an earlier one: a database already at this number skips lower ones.) ALTER TABLE sessions ADD COLUMN compat_tool_names_sent TEXT[] NULL, ADD COLUMN compat_mapping_revision_sent BIGINT NULL. DOWN: drops both columns; it never refuses. The loss is what was sent: a take-over built fresh keeps the parked session's names again. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  existing_libraries.up.sql -- (existing Steam libraries, accreleus/quasar#1887. Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation. ADDITIVE -- one nullable column; no data change, no backfill. Erratum, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: not in 0.6.10; its number is assigned at landing, the next free one then, above 0132. Every migration with a lower number must be in the same build or an earlier one: a database already at this number skips lower ones.) ALTER TABLE library_drive_folders ADD COLUMN existing_library TEXT NULL CHECK (existing_library IN ('awaiting','accepted')). The down changes rows before it drops the column (below); it never refuses. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
  0134_library_drive_aliases.up.sql -- (aliases of a library drive's root, accreleus/quasar#1831. Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation. ADDITIVE -- one defaulted column; no data change, no backfill. Erratum, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: landed in 0.6.10 as 0134, the next free one above 0133. Every migration with a lower number must be in the same build or an earlier one: a database already at this number skips lower ones.) ALTER TABLE library_drives ADD COLUMN aliases TEXT[] NOT NULL DEFAULT '{}' CHECK (cardinality(aliases) <= 63). DOWN: drops the column; it never refuses. The loss is the aliases: an app mount may name one again. ROLLBACK, standing repo rule: once applied, never deploy a control-plane binary embedding only migrations below it without running this down migration first.
```
The golang-migrate CLI can target this path directly:
`migrate -path control-plane/migrations -database "$DATABASE_URL" up`
File naming is golang-migrate's `{version}_{description}.{up|down}.sql`. Future changes are new
numbered pairs; **0001 is frozen** like the rest of this contract (so `0002` is a new pair, not
an edit to `0001`). The default applies to existing rows, so no backfill is needed. The
committed SQL in `migrations/` is the authoritative DDL — this document is its prose companion;
if they ever disagree, that is a bug to fix under sign-off, not a silent divergence.

### 0110 — share the user's Steam library *(Amendment 53, #1001, signed off 2026-10-31.)*

Adds `apps.share_steam_library BOOLEAN NOT NULL DEFAULT false` with
`apps_share_steam_library_ck`, and `sessions.shared_home_app_id UUID NULL REFERENCES apps(id)
ON DELETE SET NULL` with `sessions_shared_home_live_idx`. No data change: every existing app
shares nothing. The down refuses while a session with `shared_home_app_id` is live (without the
column the single-writer guard stops counting it); after a refusal, end those sessions, run
`migrate … force 110`, then the down again. It then drops the index, both columns and the CHECK.

### 0111 — WebTransport, transport #2 *(Amendment 54, accreleus/quasar#1026, migration 0111, pre-approved 2026-11-06.)*

Adds `launch_profiles.transport`, the six `hosts` columns `transports`, `wt_port`, `wt_addresses`,
`wt_certificates`, `wt_public_url`, `wt_public_certificate`, the three `sessions` columns
`transport`, `transport_reason`, `transport_fallback_reason`, and `session_tokens.kind`, each with
its CHECK. No data change: every existing profile, host, session and token reads as WebRTC, and
the reported host columns fill on the agent's next `capacity`. The number is provisional and is
taken at landing, after a rebase on the integration branch. The down refuses while a live session
has `transport = 'webtransport'` (an older binary would treat its transport tokens as signaling
tokens); otherwise it drops the columns and CHECKs. After a refusal, end those sessions, run
`migrate … force 111`, then the down again.

### 01NN — Ultra-low latency (PyroWave) *(Amendments 55 and 58, accreleus/quasar#1050 and #1059, pre-approved 2026-11-06 and 2026-11-07; number taken at landing, 0114 or above.)*

Adds `launch_profiles.pyrowave_mode` (with its value CHECK) and `pyrowave_kbps` (with its range
CHECK), `sessions.pyrowave` and `pyrowave_slot`, and `instance_settings.pyrowave_max_per_gpu`
(default 1, with its range CHECK). No data change: every existing profile reads
`pyrowave_mode = 'off'`, so no session gets PyroWave until an admin sets `allow` or `prefer`, and
every earlier session reads `pyrowave` NULL. `hosts.codecs` and `gpus.codecs` need no change to
hold `"pyrowave"`. Amendment 55 pencilled in 0112; the lead decided on 2026-11-07 that PyroWave
takes **the next free number when it lands, 0114 or above**, after a rebase on the integration
branch. Amendment 55's `pyrowave_allowed BOOLEAN` is deleted, not added: no build created it, so
the migration has nothing to map. The down refuses while a live session was granted PyroWave (an
older binary would not record its switches); otherwise it drops the five columns. After a
refusal, end those sessions, run `migrate … force <number>`, then the down again.


### 0113 — compatibility tools *(Amendment 56, accreleus/quasar#1066, migration 0113, pre-approved 2026-11-06.)*

Adds `compat_tools`, `compat_tool_mappings` and `host_compat_tools`,
`instance_settings.compat_tool_default_id`, `compat_tools_max_enabled` and
`compat_tools_disk_reserve_gib`, `hosts.compat_tools_free_bytes` and
`compat_tools_reported_at`, and `sessions.compat_tool_names`. No data change and no seeding: the
catalogue fills at the next boot's reconcile, every tool starts disabled except the Valve builds,
the default is NULL and there are no mappings, so no session changes until an admin acts. The
number is provisional and is taken at landing. The down drops everything above; it loses the
catalogue, the mappings, the default and the install records. Tools already installed stay on
each host's disk, unmounted and unused by an older control plane, until a newer one removes them.

### 0116 — instance default transport *(Amendment 61, accreleus/quasar#1217, signed off 2026-11-08; number taken at landing.)*

Adds `instance_settings.default_transport` (default `webrtc`, with its value CHECK), lets
`launch_profiles.transport` hold `default` and makes it the column default. **One data change:**
every launch profile whose `transport` is `webrtc` becomes `default`. With `default_transport` at
`webrtc` that is the same transport, so no launch changes on upgrade; afterwards one setting moves
every such profile (`control-api.md` §Transport ▸ The instance default). Rows at
`webtransport_opt_in` or `webtransport` are untouched. On a fresh install the stock profiles that
0046 seeds reach `default` the same way. The down never refuses: it writes the current
`default_transport` into every `default` row, so each profile keeps its effective transport, then
restores 0111's CHECK and DEFAULT and drops the setting.

### 0118 — swap mapping commit order *(Amendment 90, accreleus/quasar#1555, 2026-11-18, erratum.)*

Adds the sequence `compat_tool_mappings_revision_seq`, `compat_tool_mappings.revision` (every
existing mapping takes one) and `sessions.compat_mapping_revision` (NULL on every existing row).
The swap guard compares the two instead of `updated_at` with `created_at` (`control-api.md`
§Compatibility tools, "Placement"). A session live across the upgrade has no revision, so a swap
from it into a game with a GE mapping is refused and the game is launched on its own; that fails
safe and ends with the session. The down drops both columns and the sequence and never refuses.

### 0119 — Home layout *(Amendment 101, accreleus/quasar#1701, 2026-11-28.)*

Adds `instance_settings.home_layout` and `user_ui_preferences.home_layout`, both `JSONB NULL`
with no default, so every existing install reads the built-in layout and nothing changes on
upgrade. Validation is the write handler's (`control-api.md` §Home layout), not a CHECK: the
kind set grows by amendment without a migration. The down drops both columns and never refuses.

### 0120 — device sign-in *(Amendment 102, accreleus/quasar-protocol#78, accreleus/quasar#1720; number taken at landing.)*

Creates `device_sign_ins` with its CHECKs and indexes, and adds `auth_tokens.via_device_sign_in
BOOLEAN NOT NULL DEFAULT false`, so every existing token reads as a normal one and nothing
changes on upgrade. The down first revokes every token minted by a device sign-in (`UPDATE
auth_tokens SET revoked_at = now() WHERE via_device_sign_in AND revoked_at IS NULL`), because
once the column is gone nothing could keep such a token off the admin routes; then it drops the
column and the table. It never refuses. A sign-in in flight is lost, and every signed-in device
signs in again.

### 0121 — reverse QR sign-in *(Amendment 103, accreleus/quasar-protocol#80, accreleus/quasar#1727; number taken at landing.)*

Creates `device_pairings` with its CHECKs and indexes. Nothing existing changes, and nothing
changes on upgrade. The down drops the table and never refuses. A pairing in flight is lost and
its screen starts again. A token already minted by a pairing keeps `via_device_sign_in = true`,
so it keeps effective role `user` while 0120 stands; 0120's own down revokes it.

### 0122 — session lifecycle *(Amendment 108, accreleus/quasar-protocol#87, signed off 2026-12-08; number taken at landing.)*

Adds the `sessions` columns `end_reason`, `generation`, `swap_id`, `last_swap`, `agent_lifecycle`,
`reveal_reason`, `reveal_deadline_at` and `revision`, and the `BEFORE UPDATE` trigger that bumps
`revision`. **Storage is split by owner:** the agent path writes only `agent_lifecycle`; the control
plane writes every other column; no JSONB column has two writers. Every existing row reads
`generation` 1, no swap, `end_reason` NULL (served `other` when terminal) and `revision` 1; play rows
already `running` are latched open (`reveal_reason = 'legacy'`), so no live client loses its
stream on upgrade. The down drops the trigger and the columns and never refuses.

### 0130 — accepted restored journal history *(Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1865; number taken at landing.)*

Adds `host_journal_restored_history`, one row per restart-scope journal entry of a host that
the database has neither an attempt nor an approval row for. `review` says where the row's
current reading stands:

- `listed`: it is in the review list of the host's last complete inventory. Each complete
  inventory replaces that list, and lists nothing when the quarantine has another cause.
- `accepted`: an administrator accepted the entry as it reads (`control-api.md` "Accepting
  restored journal history"). Only a final phase can be accepted, which a table CHECK repeats.
- `unlisted`: the attempt was accepted once, its entry has since changed or gone missing, and
  it is not in the current list.

`accepted_at` and `accepted_by` record the last acceptance. `accepted_at` is never cleared, and
a row that has it is never deleted while its host exists. An attempt ID once accepted remains
required in every later inventory until host deletion, including while a changed entry awaits
review. An accepted row whose entry is reported changed takes the new entry and goes back to
`listed`; a never-accepted row lives only as long as the list it is in. A row is not an
attempt: it has no approval, no restriction and no lifecycle, and nothing joins it to
`host_config_attempts`. Writers take the `hosts` row lock before it, like every other child of
a host; the GET and the approval preview read without it. Rows go only with their host. The
down drops the table; a host whose journal still holds such an entry is then quarantined again
at its next inventory.

### 0132 — library drives *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*

Number: 0132, above every migration of 0.6.9 and 0.6.10.
Adds `library_drives`, `library_drive_assignments`,
`library_drive_folders`, `sessions.library_drives` and `sessions.mount_sources`. No data change,
no backfill and no seeding: there is no drive until an admin declares one, and every existing
session reads both columns NULL, so no session changes. From then on every write that makes a
session row able to hold a runtime records its `mount_sources` in that transaction, the parked
row of a park on exit included; NULL is left only to a row older than this migration and to a
row that adopts such a row's runtime. A row that still reads NULL counts as overlapping any root declared on its
host until its runtime's cleanup is proven: until it is terminal, its `teardown_held` and
`adopter_stop_pending` are false, and no managed-home cleanup hold names it.

**The down refuses while a runtime may still hold a drive.** It first locks `sessions` and
`managed_home_claims` (`ACCESS EXCLUSIVE`), so a launch or a hold that commits beside it is seen
by the checks. It raises when any of these holds:

- a session with a non-empty `library_drives` is not terminal;
- an ended session with a non-empty `library_drives` has `teardown_held` or
  `adopter_stop_pending` true (migrations 0129 and 0131, which are still applied when this down
  runs);
- a managed-home cleanup hold is unresolved (a released runtime whose terminal proof has not
  arrived, or a hold awaiting repair) and the session it came from cannot be shown to have
  carried no drive: its row is missing, or its `library_drives` is not empty.

After a refusal, end those sessions, let the cleanup holds resolve or repair them, run
`migrate … force 132`, then the down again.

The last test is conservative on purpose: a hold whose origin cannot be read counts as
drive-bearing, so the down can refuse on an instance where no drive is in fact held, and never
runs on one where a drive is. An older control plane has no record of those binds and would
park, adopt and swap such a runtime as if it had none.

Once none holds, the down drops the two columns and the three tables. It loses the declarations,
the assignments, the record of whose folder is whose **and every reserved root, retired ones
included**: after it, nothing stops an app mount from naming a former root. The directories,
the games in them and the marker files stay on each host.

### 0133 — what an assign sent *(Amendment 142, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#1911)*

Number: 0133 or the next free one at landing.
Adds `sessions.compat_tool_names_sent` and `sessions.compat_mapping_revision_sent`. No data change:
both are NULL on every existing row. A session that is still adopting across the upgrade has nothing
recorded as sent, so a swap or a claim that needs a GE tool is refused for it, and if its agent turns
out to have built it fresh it reads as mounting nothing, so a `force-remove` misses it. That ends with
the session. The down drops both columns and never refuses.

### Existing Steam libraries *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation; migration number: Erratum, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*

Number: assigned at landing, the next free one then, above 0132 — not in 0.6.10, accreleus/quasar#1887 has not landed *(Erratum to amendment 140, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*. Adds
`library_drive_folders.existing_library`. No data change and no backfill: every existing row was
minted by a launch and reads NULL.

**The down keeps every library from being taken for a new folder.** It locks
`library_drive_folders` (`ACCESS EXCLUSIVE`), then, before it drops the column:

- sets `bound_at` to `now()` on each `'accepted'` row where it is NULL, so an older control plane
  sends that folder with `created: true`;
- sets `detached_at` to `now()` on each `'awaiting'` row where it is NULL, so an older control
  plane never schedules it. That user's next launch mints a new, empty folder.

It never refuses and touches no file. It loses which folders were existing libraries: after a
later up they read NULL, so an admin can no longer detach them.

### 0134 — aliases of a library drive's root *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation; renumbered from 0135: Erratum, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*

Number: 0134, the next free one at landing in 0.6.10, above 0133. Adds `library_drives.aliases`. It is a
migration of its own, not an edit of 0132: a database that already ran 0132 from a development build
would never get the column. No data change: every existing drive has no alias. The down drops the
column and never refuses. After it, the names that were aliases are reserved no longer.

## Steam preparation persistence (2026-09-06, Quasar #145)

Operator-approved additive schema extension; the operator explicitly waived the
separate Opus review requirement for this change. Migration 0077 in Quasar owns
the executable definitions. No existing user home, template or session is migrated.

Add to the `instance_settings` singleton:

| Column | Definition | Purpose |
| --- | --- | --- |
| `steam_preparation_enabled` | `BOOLEAN NOT NULL DEFAULT true` | Source-specific desired policy for both production and consumption. Independent of discovery/source enablement. |
| `steam_preparation_revision` | `BIGINT NOT NULL DEFAULT 1 CHECK (> 0)` | Monotonic snapshot revision, encoded as a read-only decimal string in APIs. |
| `steam_preparation_image` | Nullable `JSONB` | Frozen eligible adopted identity `{image_id,registry_ref,version}`, null when no eligible Steam image is adopted. |

A change to the boolean advances revision in the same transaction. A change to
the eligible adopted Steam digest/version, insertion or removal also advances
revision in that adoption transaction; a no-op does not. Capture eligibility
from the explicit prebuilt Steam/provider/managed-home predicate at adoption and
validate the exact immutable registry reference. A catalog refresh, unrelated
image mutation or no-op adoption must not change this frozen authorization.
Backfill the current eligible adopted identity on upgrade. Lock/serialize updates
to the singleton so policy, identity and revision cannot describe different
transactions. Snapshot reads must be consistent. A failed/missing policy read
cannot grant agent authorization.

Add nullable fields to `hosts`:

| Column | Definition | Purpose |
| --- | --- | --- |
| `source_policy_versions` | `JSONB` | Capability advertisement of the current registered connection. |
| `source_preparation_connection_id` | Nullable `TEXT` | Internal server-generated connection epoch; never transmitted by an agent. |
| `source_preparation` | `JSONB` | Last validated full Steam preparation acknowledgement/status snapshot. |
| `source_preparation_reported_at` | `TIMESTAMPTZ` | Server receipt time of that report. |

Every registration assigns a new server connection epoch, replaces capabilities and clears the previous report and
receipt time, including a reconnect by a version-1 agent. Absence of a capability
must clear earlier support. An old connection's persisted acknowledgement cannot
authorize jobs on a new connection. Normal capacity omission means unchanged;
a present empty image array clears image status. Accept updates only from the
current authenticated host connection with a matching server-generated epoch, so
a delayed report from the previous socket cannot overwrite the new acknowledgement.
Validate bounded payloads against the
adopted identity. On disconnect, remaining persisted data is historical only;
dispatch also requires current connectivity and matching revision acknowledgement.

These columns report operational state; they are not independent authorization
for the scheduler or a replacement for the agent's commit-time policy gate.
The image API projects desired versus last-observed effective state, with pending
and unsupported cases as specified in `control-api.md` and `agent-api.md`.
Down migration removes only the policy/report columns and associated trigger and
function. Published templates, existing homes, and ordinary image/session data
remain intact. Downgrading application behavior is not a supported deployment
operation; release schema-floor protections continue to apply.

## RH05-01 — host policy, idle apply and placement (proposed additive amendment, #334)

This reserves migrations **0087–0094**. It adds durable policy and scheduling state;
it does not rewrite `0001`–`0086`, `host_settings.overrides`, `hosts.status`,
`user_homes`, `host_images`, sessions, or platform run records. It supersedes the
older `host_settings` prose where that prose says an absent override selects the
catalog default: the agent's deployment resolution, including environment,
legacy device detection and per-key fallback, remains authoritative. The legacy
GET's `resolved` is a display projection, not proof of application. Configuration
applied, app prepared, and readiness remain separate verdicts. These are prose
reservations, not production SQL migrations.

### 0087 — typed settings and reconciliation

| Relation | Columns and constraints | Meaning |
|---|---|---|
| `host_policy_revisions` | `host_id UUID PRIMARY KEY REFERENCES hosts(id) ON DELETE CASCADE`, `revision BIGINT NOT NULL DEFAULT 0 CHECK (revision >= 0)`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT now()`, `updated_by UUID NULL REFERENCES users(id) ON DELETE SET NULL` | One row per host, locked by typed CAS edits and legacy PATCH. Choices, revision and obligations commit atomically. |
| `host_setting_choices` | `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `key TEXT NOT NULL`, `source TEXT NOT NULL CHECK (source IN ('automatic','deployment','explicit'))`, `explicit_value JSONB NULL`, `revision BIGINT NOT NULL CHECK (revision >= 0)`, `PRIMARY KEY (host_id,key)`, `CHECK ((source = 'explicit') = (explicit_value IS NOT NULL))`, `CHECK (explicit_value IS NULL OR jsonb_typeof(explicit_value) <> 'null')` | SQL NULL means no explicit value. JSON `null` is not a typed explicit value. The guarded `jsonb_typeof <> 'null'` is required because an unguarded SQL CHECK accepts unknown. Validate key, type and range against `hostcfg.Catalog` before writing. |
| `host_setting_groups` | `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `group_key TEXT NOT NULL`, `desired_revision BIGINT NOT NULL CHECK (desired_revision >= 0)`, `desired_digest TEXT NULL`, `applied_revision BIGINT NULL CHECK (applied_revision >= 0)`, `applied_digest TEXT NULL`, `scope TEXT NOT NULL CHECK(scope IN ('next_session','restart'))`, `status TEXT NOT NULL CHECK(status IN ('pending','applied','failed','upgrade_required','uncertain'))`, `evidence_connection UUID NULL`, `evidence_at TIMESTAMPTZ NULL`, `PRIMARY KEY (host_id,group_key)`, `CHECK (applied_revision IS NULL OR applied_revision <= desired_revision)`, `CHECK (status <> 'applied' OR ((desired_digest IS NOT NULL AND applied_digest = desired_digest AND applied_revision = desired_revision) IS TRUE))` | A verified active readback advances only the matching group, revision and content digest. Offline deployment choices may have no candidate digest yet. |
| `host_reconcile_obligations` | `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `kind TEXT NOT NULL`, `resource_key TEXT NOT NULL`, `revision BIGINT NOT NULL CHECK (revision >= 0)`, `next_attempt_at TIMESTAMPTZ NOT NULL`, `retry_count INTEGER NOT NULL DEFAULT 0 CHECK (retry_count >= 0)`, `PRIMARY KEY (host_id,kind,resource_key)` | New intent replaces the revision. A wakeup is never authority to apply obsolete intent. |

Migration 0087 also adds nullable `hosts.deployment_settings JSONB`,
`hosts.deployment_settings_connection UUID` and
`hosts.deployment_settings_reported_at TIMESTAMPTZ`, with
`CHECK (deployment_settings IS NULL OR jsonb_typeof(deployment_settings) = 'object')`
and `CHECK ((deployment_settings IS NULL) =
(deployment_settings_connection IS NULL) AND (deployment_settings IS NULL) =
(deployment_settings_reported_at IS NULL))`.
The 0087 down migration drops them. Store a catalog-typed
`capacity.deployment_settings` only from the authenticated RH05 agent
connection. A valid report replaces the entire map. A present malformed report
clears all three columns in the same write, even on the same connection. Omission
on the same authenticated connection preserves its current map; omission after
reconnect leaves only historical data. The map is usable for
resolving deployment-source choices only while its connection UUID equals the
live hub's current authenticated connection incarnation, checked under the same
host transaction/lock as preview and offer construction; a missing, invalid,
needed value or previous-connection map is unavailable.
The capacity writer checks under the per-host connection lifecycle gate and
host lock that the reporting socket is still the hub's current connection
incarnation **before** any baseline, accepted-group or capacity-detection
write. A displaced socket's late report is dropped; it cannot clear a newer
baseline or lift a newer seed connection's admission gate.
No backfill from `hosts.effective_settings`, environment guesses, catalog display
defaults or old agents is permitted. A current report replaces the entire map;
the candidate prerequisite hashes only the parsed typed projection of the
group's deployment-source keys, not the whole report. The agent validates that
fact independently before durable acceptance. Parse before canonicalization;
do not derive the hash from JSONB's serialized text.

Migration 0087 also adds `hosts.config_policy_versions JSONB NULL`,
`hosts.config_policy_advertised_groups JSONB NULL`,
`hosts.config_policy_confirmed_groups JSONB NULL`,
`hosts.config_policy_ever_owned_groups JSONB NOT NULL DEFAULT '[]'::jsonb`,
`hosts.config_policy_reported_at TIMESTAMPTZ NULL`,
`hosts.config_policy_gate_connection UUID NULL`, and
`hosts.config_policy_delivery_id UUID NULL` with
`CHECK (config_policy_delivery_id IS NULL OR config_policy_gate_connection IS NOT NULL)`.
Versions, advertised groups and report time are replaced on every
registration, including omission. Version 2 requires a sorted unique array;
unknown group names are ignored. Registration computes a provisional accepted
echo in connection memory, but does not replace stored confirmed groups or
extend ever-owned groups. A current-socket
capacity report must carry `config_policy_accepted_groups` exactly matching
that echo, after the agent fsyncs its ownership markers. Under the host lock
and connection lifecycle gate the control plane then replaces the confirmed
groups with the acknowledged echo and extends the ever-owned union. On a
missing, malformed or stale acknowledgement it retains the last confirmed
set for offline display/edit decisions and keeps current-connection admission
gated. The last confirmed set permits offline typed edits only for
groups known to be typed-owned, while every dispatch rechecks ownership against
the current authenticated connection. Version 1, unknown version or invalid
group shape grants no typed ownership. The 0087 down migration drops these
columns. No deployment-baseline map is inferred from the advertisement.
The ever-owned array is a monotone sorted union of groups whose accepted echo
was durably confirmed by the agent's current-socket capacity acknowledgement;
a seed alone never adds ownership. It is
not cleared by disconnect, smaller echo or rollback and prevents projecting a
pending typed desire into a legacy map for a previously owned group. Online
legacy PATCH includes the current provisional echo, confirmed echo and
ever-owned groups; offline legacy PATCH uses the last confirmed echo union
ever-owned groups. The provisional echo authorizes no typed offer or applied
claim. A subsequent complete journal inventory reconciles
any agent-owned group missing after database restore before legacy delivery
or admission resumes.

On every version 2 registration, the host transaction sets
`config_policy_gate_connection` to that new authenticated connection UUID
before scheduling can observe the host online. This dedicated 0087 admission
gate is separate from GPU `capacity_detection` and from 0088 owner-scoped
restrictions; it keeps #335 independent of #337. Complete journal inventory
precedes the one full legacy-owned settings delivery. That map excludes all
groups in the current provisional echo, confirmed echo or ever-owned union.
#335 implements the complete paged inventory handshake and durable agent
journal for its supported next-session group with 0087. Before 0089 exists,
finished `applied`, `recovered` and `revoked_unstarted` inventory entries are
history, not orphans; only their revision high-water mark fences future offers.
An unfinished entry whose group, revision and digest match the current
`host_setting_groups` desired candidate is held in current-connection memory
until the agent reports a durable terminal state. A different unfinished
entry, or any `uncertain` entry, keeps admission gated with an operator repair
remedy. A different unfinished entry can clear that gate after its safe durable
terminal report arrives on the current connection and its active snapshot is
reconciled; an `uncertain` entry cannot clear it this way. The
agent journal is the durable execution-start record in #335; the control plane
stores pending intent in `host_setting_groups` and advances that row's
`applied_revision`, `applied_digest`, status and evidence columns only after a
matching verified active readback. #338's 0089 replaces this limited
connection-memory rule with the durable control-plane attempt ledger and
general orphan/recovery reconciliation; the first-map safety gate does not
wait for that migration. Once 0089 exists, its
`host_journal_reconciliation` row supplies the inventory-complete condition
for the separate 0087 delivery gate.
The control plane stores
its fresh `settings_delivery_id` in `config_policy_delivery_id` before sending
the complete map. While the gate is closed, each changed complete map replaces
that ID under the same host lock before send; retransmission of an unchanged
map retains its ID. Only the latest ID can clear the gate. A bounded missing
acknowledgement either resends the same map or closes the socket to renegotiate;
an older acknowledgement cannot lift the gate. Only a current-socket capacity with exact matching
`config_policy_legacy_map_applied_id`, after accepted-group acknowledgement,
clears both columns under the host row lock. A later omission leaves a cleared
gate clear. A displaced socket cannot clear it. Every reservation and launch,
including explicit-host and console launch, checks the nullable gate under
the selected host lock; non-NULL means unavailable for new work. If a
pre-RH05, version 1 or unknown typed-version agent reconnects while `ever_owned_groups` is nonempty, set the gate
and retain it with an `upgrade_required` re-upgrade/repair remedy: that agent
cannot restore the durable active typed snapshot. A never-typed old agent
uses legacy admission as before. The down migration drops the gate columns.

`desired_digest` is NULL only while a candidate has never resolved for that
revision; an offline edit still commits choices, revision and obligation.
Losing current-connection baseline evidence blocks new offers/previews and
shows `baseline_unavailable`, but by itself changes neither an already resolved
digest nor status. On a valid new baseline report, recompute each affected
candidate under the host lock used by preview/offer construction, and supersede
any unstarted approval if the digest changed. The operator revision does not
increment for an environment observation; `(revision, content_sha256)` identifies
the candidate. If the new digest equals the previous desired digest, leave the
group unchanged. If it differs from `applied_digest`, move `applied`, `pending`
or `failed` to `pending` only when no started nonterminal attempt owns the
group. Never clear `uncertain` or `upgrade_required` on a baseline report;
those statuses require their own reconciliation. If a baseline report arrived
while a started attempt owned the group, re-evaluate its desired candidate
when that attempt reaches a terminal phase; do not leave a stale digest or
silently erase the attempt's original failure. A desired digest that changes
back to `applied_digest` restores `applied` only after a matching **verified**
active snapshot is read back on the current authenticated connection. A seed
never does. Applied requires matching revision **and** content digest from
active agent readback.
An unavailable baseline never authorizes a new candidate.
For a group outside the current confirmed echo and ever-owned union, a legacy
PATCH still commits its choice, policy revision and obligation, but the
obligation is parked: no typed offer is dispatched. Its typed status is
`upgrade_required` with a remedy saying the legacy writer remains active and
an agent upgrade is needed for RH05 proof. When that group becomes confirmed
typed-owned, reconcile the parked obligation against current evidence and
move it to `pending` without claiming the legacy write had been verified.

Backfill each present non-null legacy override as `explicit`; absent or cleared
keys are `deployment`. Never infer `automatic` from installer or catalog defaults.
An unset encoder can still use the agent's existing GPU detection. Legacy PATCH
non-null writes explicit; legacy null removes the override and writes deployment;
both serialize on `host_policy_revisions` and increment the same revision, though
legacy PATCH lacks a client CAS precondition. The catalog's nullable
`abr_floor_kbps` does not make JSON `null` a stored explicit choice: legacy null
means deployment, a typed caller selects deployment, and an explicit floor is an
integer >= 1. Other explicit values retain existing catalog type, enum and range
validation. Only `encoder` and `render_node` allow `automatic`; they resolve as
one hardware group using accessible-device and probe evidence, including explicit
`cuda_device` if set. New hosts may choose automatic only after enrollment and
capability evidence. Offline intent stays pending. An old agent's legacy effective
map never establishes RH05 applied proof.

### 0088 — owner-scoped admission restrictions

`host_admission_restrictions`: `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE
CASCADE`, `owner_kind TEXT NOT NULL CHECK (owner_kind IN
('manual','platform','idle_apply','recovery','legacy','reconciliation'))`, `owner_id UUID NOT NULL`,
`reason TEXT NOT NULL CHECK (reason IN ('manual_drain','legacy_drain',
'platform_apply','idle_configuration','configuration_recovery',
'journal_reconciliation','journal_quarantine'))`,
`created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, primary
key `(host_id,owner_kind,owner_id)`. The fixed all-zero UUID is the sole manual
owner ID; legacy and reconciliation each use a distinct fixed UUID (the
`host_id` key already scopes them per host); platform uses
`platform_apply_runs.id`; idle/recovery use attempt IDs. An admin uncordon
releases manual and legacy rows for that host, never platform or operation rows.
Only an owner releases its row. Any row restricts admission. Reason is a safe
code derived from owner kind: manual/legacy/platform/idle_apply/recovery map
respectively to manual_drain/legacy_drain/platform_apply/idle_configuration/
configuration_recovery; reconciliation uses journal_reconciliation while
pending or journal_quarantine if orphan inventory cannot be matched. Backfill a
legacy restriction for **every host currently draining**, even if an active or
terminal-unrestored platform run recorded `was_cordoned = false`. That flag is a
snapshot of status when the run first inspected the host, not proof that the
run is its sole current owner: an administrator could have explicitly drained
the host later, and the old schema cannot distinguish those histories. For
every `was_cordoned = false` entry of an active or terminal-unrestored run,
create that run's separate platform row **regardless of the host's current
status**. In this historical backfill only, `was_cordoned = true` does not
create a platform row and never proves a current manual hold by itself. A new
post-0088 platform run acquires its own platform row for every host it holds,
regardless of `was_cordoned`; an admin uncordon cannot release that run's hold.
After 0088, reconciling a terminal run with
`cordons_restored_at IS NULL` means only releasing that run's own platform rows
and then stamping `cordons_restored_at`; it performs no direct
`hosts.status` write: status is recomputed from remaining restriction rows and
connection state in the same transaction as the row release. It never
releases a manual/legacy row, and never re-imposes a `was_cordoned = true`
cordon. This supersedes the direct status-writing restore and admin-cordon
put-back promise in the 0076/0084 sections for every run reconciled after
0088. No old status-writing restore path may run once 0088 is applied.
Releasing a platform row never clears the legacy row; an admin explicitly
uncordons it after reviewing the host. This conservative backfill can leave
hosts unavailable after platform release even when the platform run was their
only owner. When 0088 arrives during a platform apply run, **every host still
`draining` when the migration executes is expected to retain a `legacy_drain`
hold** until
an operator reviews and uncordons it; release notes must say so. This is
visible, deliberate safety behavior, not a successful automatic uncordon.
A historical `was_cordoned = true` on a host now online or offline does not
recreate a manual restriction: in the old schema, a non-draining status means
the drain was already lifted by an admin or lost to a disconnect (the Phase 3
limitation), and the old flag cannot re-establish current intent. Thus this
rule deliberately supersedes 0084's put-back promise. The legacy backfill is
idempotent insert-if-absent on `(host_id,owner_kind,owner_id)`; simultaneous
active and terminal-unrestored runs each retain their own platform row.
`hosts.status = 'draining'` alone cannot identify a unique owner and must never
authorize globally clearing a cordon. Platform cordon writers and restore
paths migrate to owner-scoped acquisition/release at 0088. `hosts.status`
remains the compatibility/liveness projection:
draining while restricted, otherwise online/offline per connection. The scheduler
reads the restriction set under the selected host row lock in the reservation
transaction; it cannot reserve after an idle restriction wins that lock.
The reconciliation gate transition and its row reason update commit together.
Backfilled legacy rows use migration time as `created_at`; the original
cordon time cannot be reconstructed.

### 0089 — boot fence, approvals, attempts and journal inventory

Migration 0089 creates internal
`host_hardware_evidence(host_id UUID PRIMARY KEY REFERENCES hosts(id) ON DELETE
CASCADE, connection_incarnation UUID NOT NULL, gpus JSONB NOT NULL CHECK
(jsonb_typeof(gpus)='array'), readiness JSONB NOT NULL CHECK
(jsonb_typeof(readiness)='array'), received_at TIMESTAMPTZ NOT NULL DEFAULT
now())`. *(Amendment 112, accreleus/quasar#1793. Signed off 2026-12-14 (delegated sign-off, reported to the owner).)*
`gpus` holds each GPU object as the control plane's capacity projection serialises it.
Amendment 112 adds `vulkan_encode_excluded` to that projection, so the flag rides in the
existing JSONB with no column or migration; an object from an older agent, or written by a
control plane without this amendment, lacks it, which reads as `false`. A write accepts one validated capacity report's GPU and readiness
arrays in a host-locked transaction only if its authenticated socket's
connection incarnation matches the journal gate. Authentication sets that
connection on the gate as it enters `pending`, before the first capacity
report; projection writes are accepted while the matching gate is `pending`
or `complete`. A quarantined gate and any disconnected socket cannot
authorize a preview. A report missing readiness
or carrying invalid evidence **deletes** this connection's projection; a stale
socket cannot update or clear it. Every accepted report refreshes
`received_at` on the database clock even when content is unchanged. Preview
requires this row's connection to equal the complete gate's connection and
`received_at >= hosts.last_registered_at`. Generic retained GPU/readiness
columns may be overwritten by an old handler and never authorize Automatic
review. A relevant projection fact or availability change supersedes a
waiting approval and rotates all host restart review IDs in the same host
transaction; an offered approval becomes `cancel_pending` and retains its
restriction until authenticated nonacceptance. Agent-side final checks remain
the authority for actual device accessibility and most recent probe outcome.
When the authenticated current socket disconnects, the same host-locked
fence clears the journal gate's connection incarnation, sets the gate to
`pending`, deletes its hardware projection and applies those
supersession/rotation rules. The reconciliation restriction remains or is
recreated until a new authenticated connection completes inventory. A late
write from the disconnected socket cannot match the cleared gate, and no
preview can use its old active snapshot.
A displaced old socket cannot delete the new connection's projection.
Migration 0089 also records the bounded current-connection heartbeat list in
`host_idle_inventory(host_id UUID PRIMARY KEY REFERENCES hosts(id) ON DELETE
CASCADE, connection_incarnation UUID NOT NULL, running_sessions JSONB NOT NULL
CHECK (jsonb_typeof(running_sessions)='array'), reported_at TIMESTAMPTZ NOT
NULL DEFAULT now())`. Only an authenticated heartbeat with an explicit
`running_sessions` array may replace it under the host lock while its socket
matches a pending or complete journal gate. A missing list is unknown, not an
empty list. At most 1024 nonempty IDs of at most 64 bytes are admitted;
an oversized or malformed list is unknown. Boot, reconnect and current-socket disconnect clear the row in
the same host-locked fence; old-socket writes cannot restore it. A status
read treats the list as current only when its connection equals the complete
gate, its database receipt is after registration and at most 30 seconds old.
This is operator wait evidence, never independent permission to execute.
On reconnect the pending gate fences every old review and the old
connection-bound hardware projection; a new passing report must establish
new evidence. Any inventory that both reveals acceptance and changes a
snapshot reconciles the accepted attempt first, so a started attempt is
never reclassified as unstarted. All receipt timestamps here are set by
the same database. Registration writes `last_registered_at` before any
capacity report is admitted; each accepted report refreshes its projection
receipt time even if no field changed.

`rh05_control_boot` is a singleton (`id BOOLEAN PRIMARY KEY CHECK (id)`,
`incarnation UUID NOT NULL`, `started_at TIMESTAMPTZ NOT NULL`) in the **same
database** as approvals. Every control-plane process start, including a start
after stopped-stack restore, atomically replaces this incarnation and expires
all unstarted approvals **and reseeds every RH05 host's inventory gate to
pending with a reconciliation restriction row** in one transaction. A reconnect
likewise acquires the reconciliation row while setting that host's gate pending;
completion releases only that row, while quarantine retains it with reason
`journal_quarantine`. Dispatch and RH05 scheduling stay disabled until
it commits and the relevant host gate completes. An in-memory boot UUID cannot
fence an approval resurrected by restore.
Only one control-plane boot is active; live database rewind is outside the
supported restore guarantee.

The approval, review-token, issued-token and attempt tables first ship together
in migration 0089; there are no pre-0089 approval rows or indexes to backfill.
That migration seeds current review-token and issued-token rows for every
existing saved restart group. Newly saved restart groups seed both rows in the
same policy transaction.

`host_config_approvals`: `id UUID PRIMARY KEY`, `host_id UUID NOT NULL REFERENCES
hosts(id) ON DELETE CASCADE`, `group_key TEXT NOT NULL`, `revision BIGINT NOT NULL
CHECK (revision >= 0)`, `approved_digest TEXT NOT NULL`, `prerequisites_digest
TEXT NOT NULL`, `boot_incarnation UUID NOT NULL`, `review_id UUID NOT NULL`,
`expires_at TIMESTAMPTZ NOT NULL`, `state TEXT NOT NULL CHECK (state IN ('approved','offered',
'cancel_pending','superseded','expired','accepted','revoked_unstarted'))`,
`created_at TIMESTAMPTZ NOT NULL DEFAULT now()`, unique
`(host_id,group_key,review_id)` for deterministic replay lookup. A partial unique index allows
one live unstarted approval per **host** across groups where state is `approved`,
`offered` or `cancel_pending`; this covers the waiting grant before an agent offer.
The host-row lock and a recheck of this index plus the open restart-attempt index
serialize the handoff to an offered attempt. An unoffered grant is not recorded
as `host_config_attempts.phase='offered'`. `review_id` is the durable replay identity for
this approval even after the current review token rotates. An edit to the group's
source, value or prerequisite supersedes it; an unrelated safe edit preserves
it. Cancellation or supersession fences further grants in the database before
revocation is sent. Only confirmed nonacceptance releases the idle restriction
before execution. A lost revocation response retains `cancel_pending` and the
restriction until complete authenticated inventory settles whether acceptance
occurred. Expiry is checked with the boot ID and prerequisite digest at dispatch,
not just by a periodic sweep.
The approval ID is the public attempt ID throughout waiting, cancellation and
terminal unstarted reads; `host_config_attempts.id` takes that same value only
at offer. A host-locked transaction inserts the `offered` attempt and changes
approval state to `offered` before any send. After a process boot, old
`approved` rows move to `cancel_pending` and retain their admission hold until
complete authenticated current-connection journal inventory proves no record
under their ID; a stopped-stack database restore may have erased a later offer.
On a same-boot reconnect, `approved` may revoke locally and `offered` becomes
`cancel_pending`. All transitions and review-ID rotations are atomic. Missing
current token rows make preview and grants unavailable. Migration 0089 seeds
tokens for existing restart groups with saved policy.
Agent acceptance advances both rows to `accepted` atomically. Confirmed
nonacceptance of an offered grant terminalizes the approval and writes the
attempt's `revoked_unstarted` phase and `terminal_at` in the same transaction.
If stopped-stack restore erased an accepted attempt, authenticated journal
reconciliation recreates it under the approval's ID before releasing the gate.
That transaction also moves a restored `cancel_pending` approval to `accepted`.
The recreated row starts at the authenticated inventory phase and journal
sequence. Later authenticated state or inventory updates only advance to a
forward-reachable phase in the agent journal graph with a strictly increasing
per-attempt `journal_sequence` (so missed intermediate reports do not cause
false quarantine), or repeat
identical content at the same sequence), as required by `agent-api.md` §config
policy journal. Older or conflicting reports are ignored or quarantine the
host: a lower sequence is ignored; the same sequence with different content,
or an illegal phase edge, quarantines the host. Neither case clears
`terminal_at`, releases protection or rotates review IDs. The control-plane-only
`offered` row has NULL `journal_sequence`; the first authenticated
`accepted` report supplies its initial sequence. A confirmed pre-acceptance
`revoked_unstarted` terminal row keeps NULL sequence. A control-plane recovery
decision that terminalizes a journaled `failed` or `uncertain` row retains its
last authenticated sequence and does not impersonate a new agent journal report.
Once set, `terminal_at` is never cleared. `failed` becomes terminal only after
an explicit durable decision that recovery is impossible or after its authorized
recovery reaches a proven terminal outcome; stale `failed` cannot terminalize
an in-progress recovery.
The approval row is the phase authority until acceptance or terminal
nonacceptance; after acceptance the attempt row is authoritative.
An invalidated approval with uncertain nonacceptance physically remains
`cancel_pending`, indexed and held. `superseded` and `expired` are terminal only
after confirmed nonacceptance, and project as `revoked_unstarted`.
Every writer of approval state, attempt phase, protective restriction or review
token—including grant, offer, acceptance, terminal outcome, cancellation,
supersession, inventory, boot, expiry sweep and restriction release—locks in this order:
host row, policy revision, groups and choices, all restart-group review-token
rows in ascending `group_key`, then approval and attempt rows, then restrictions.
No database lock is held across agent transport. A grant
also checks protective restrictions owned by a terminal `uncertain` restart
attempt, since that attempt has `terminal_at` set and is outside the open-attempt
partial index.

`host_approval_review_tokens`: `(host_id UUID REFERENCES hosts(id) ON DELETE
CASCADE, group_key TEXT)` primary key,
`review_id UUID NOT NULL`. The token is seeded when a restart group first gains
saved policy and rotated for the host-wide disruptive lifecycle triggers below.
A token value is
never reused for the same host/group within one boot: UUIDv4 generation is
checked against durable issued IDs and retries a collision. Rotation and its
triggering phase change commit in the same transaction. A grant locks this row
`FOR UPDATE` before comparing the token and inserting the approval, and
rechecks availability under that lock. The row survives ordinary
restarts; the separate boot incarnation still changes on every process start.
Review IDs for all restart groups on a host rotate together when an approval
exits `approved` or `offered` for `cancel_pending` or a terminal state, or
exits `cancel_pending` for a terminal state; an accepted restart attempt reaches terminal outcome;
an unresolved disruptive admission hold resolves, connection/journal authority
changes, or complete authenticated inventory reconciliation opens disruptive
availability; this rotation commits with the triggering transition. Unrelated safe
next-session edits, ordinary session activity and unrelated owner holds do not
rotate them. Existing grants remain governed by their reviewed facts, expiry,
boot and connection, independent of the current token.
`host_approval_review_issued`: `(host_id UUID REFERENCES hosts(id) ON DELETE
CASCADE, group_key TEXT, review_id UUID)` primary key. Seed and rotation insert
here in the same transaction as updating the current token; a uniqueness
collision generates another UUIDv4. Rows survive ordinary process restarts;
the separate boot-incarnation fence protects a stopped-stack database restore
that rolls back this history.

`host_config_attempts`: `id UUID PRIMARY KEY`, `host_id UUID NOT NULL REFERENCES
hosts(id) ON DELETE CASCADE`, `group_key TEXT NOT NULL`, `approved_digest TEXT NOT
NULL`, `approved_revision BIGINT NOT NULL CHECK (approved_revision >= 0)`,
`scope TEXT NOT NULL CHECK (scope IN ('next_session','restart'))`,
`boot_incarnation UUID NOT NULL`, `grant_connection UUID NULL`, `phase TEXT NOT
NULL CHECK (phase IN ('offered','accepted','activating','awaiting_startup',
'verifying','applied','failed','recovery_verifying',
'recovery_awaiting_startup','recovered','uncertain','revoked_unstarted',
'released'))` *(`released`: amendment 51)*,
`journal_sequence BIGINT NULL CHECK (journal_sequence >= 0)`, `started_at
TIMESTAMPTZ NULL`, `terminal_at TIMESTAMPTZ NULL`, `recovery_attempted BOOLEAN NOT
NULL DEFAULT false`, `error_code TEXT NULL`, `error_detail TEXT NULL`, unique
`(host_id,group_key,id)`. A partial unique index on **`host_id` alone** where
`scope = 'restart' AND terminal_at IS NULL` allows only one open disruptive
attempt per host across all groups. `failed` records the original candidate
failure but leaves `terminal_at` NULL while the one authorized recovery is
undecided or running. Dispatch also requires completed journal reconciliation
and no protective restriction; a restored ledger cannot silently open a second
restart. The agent independently excludes concurrent restart operations.
Next-session groups retain independent progress. A per-host/group index would
allow simultaneous restarts. `terminal_at` is set only for `applied`,
`recovered`, `revoked_unstarted`, a `failed` attempt for which recovery is
finally impossible, or `uncertain`. An `uncertain` attempt is terminal for
retry accounting but keeps a protective admission restriction until resolved.
*(Amendment 51, #656, migration 0109.)* `release_requested_at TIMESTAMPTZ NULL`
records an administrator's release of an `uncertain` attempt; it lifts nothing.
*(Amendment 86, accreleus/quasar#968.)* It also records the release of an `applied` attempt's
`recovery` restriction (an `applied` replay without its verified active snapshot), which the
control plane deletes in the same transaction; such an attempt stays `applied`.
`released` is the only phase an attempt leaves `uncertain` for, written when the
agent reports it (live or in a complete inventory); `terminal_at` keeps its
`uncertain` time. A requested release that is still `uncertain` is sent again on
every reconciled connection.
A recovery transition retains
the requested choice's original failure in `error_code`/`error_detail` and the
group's failed status; `recovered` records restoration of the last verified
configuration, never application of the requested choice.
Only one recovery activation of the exact last verified group is allowed.

Agent `accepted` means its journal record, containing attempt ID, approved
digest, candidate and last verified snapshot, was fsynced and atomically
published before activation. `started_at` follows that report. Socket send,
receipt, ack, validation and pre-startup effective values are not proof. The
same attempt ID/digest is idempotent; a different digest or conflicting journal
sequence is rejected. Only the authenticated current connection reports state.
Historical grant boot/connection IDs must match the durable attempt but are not
current authority. Next-session applied proof is active next-session snapshot
plus revision/digest readback; restart proof is startup verification after restart.

`host_journal_reconciliation`: `host_id UUID PRIMARY KEY REFERENCES hosts(id) ON
DELETE CASCADE`, `boot_incarnation UUID NOT NULL`, `connection_incarnation UUID
NULL`, `state TEXT NOT NULL CHECK (state IN ('pending','complete','quarantined'))`,
`completed_at TIMESTAMPTZ NULL`, `continuation_cursor TEXT NULL`.
Migration 0089 also creates internal
`host_journal_active_snapshots(host_id UUID REFERENCES hosts(id) ON DELETE
CASCADE, group_key TEXT NOT NULL, connection_incarnation UUID NOT NULL, kind TEXT
NOT NULL CHECK (kind IN ('seeded','verified')), digest TEXT NOT NULL CHECK
(digest ~ '^[0-9a-f]{64}$'), observed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
PRIMARY KEY(host_id,group_key))`. `observed_at` is the database receipt time
set in the gate-opening transaction, never an agent clock. Its rows are an authenticated
current-connection projection, not a new source of applied proof. After
validating every inventory page and its stable header, the control plane
replaces the host's snapshot rows in the **same host-locked transaction** that
opens the gate. Preview uses a row only when its connection equals the complete
gate's current connection. A missing row leaves the restart candidate
unavailable; `seeded` supplies `seeded_group_digest` and `verified`
supplies `last_verified_group_digest`. A snapshot added, removed, or changed
in digest or kind on a later
authenticated inventory is a relevant prerequisite change: supersede an
unstarted approval for that group and rotate all host restart review IDs in that same
transaction, retaining an offered grant's restriction until nonacceptance
proof. This projection does not overwrite `host_setting_groups.applied_digest`
or convert `seeded` into application evidence. On boot/reconnect, the gate
closes before any old snapshot row can be used.
On every new
control-plane boot and relevant agent reconnect, this gate is pending until the
authenticated agent's **complete** journal inventory, including attempts absent
from the database, is consumed. Inventory must have bounded pages or continuation
and an explicit end marker; missing inventory is unknown, never zero. Scheduling
and idle dispatch on an RH05 host are gated until the current boot/connection
inventory and restrictions are reconciled. A backup can predate agent acceptance
and omit both attempt and restriction. Reseed the gate and protective restriction
before any post-restore reservation; reconstruct an orphan only if durable
identity/content matches surviving policy, otherwise quarantine and retain the
admission hold for operator repair. Started work is recovered from the agent
journal, never replayed from an old approval.
Inventory reports a stable per-group revision high-water mark across complete
pages. After a supported stopped-stack restore, reconciliation advances each
host policy and desired-group revision strictly above both the restored
database and agent high-water marks before dispatch. It preserves the saved
source and value but recomputes the content digest, which includes the new
revision, and invalidates all old approval digests. Historical attempt
revision/digest pairs remain intact for audit and reconciliation. The gate
stays pending if the inventory is incomplete or the revision cannot be safely
advanced within `BIGINT`.

### 0090–0094 — homes, placement, Steam seed evidence and images

| Migration and relation | Columns and constraints | Meaning |
|---|---|---|
| 0090 `managed_home_claims` | `user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE`, `canonical_app_id UUID NOT NULL REFERENCES apps(id) ON DELETE CASCADE`, `host_id UUID NULL REFERENCES hosts(id) ON DELETE SET NULL`, `state TEXT NOT NULL CHECK (state IN ('reserved','materialized','conflict'))`, `materialized_at TIMESTAMPTZ NULL`, `conflict_reason TEXT NULL CHECK (conflict_reason IS NULL OR conflict_reason IN ('legacy_location_uncertain','claim_owner_missing','location_mismatch','gc_pending'))`, `PRIMARY KEY (user_id,canonical_app_id)`, `CHECK ((state='conflict') = (conflict_reason IS NOT NULL))`, `CHECK (state='conflict' OR host_id IS NOT NULL)`, `CHECK (state<>'materialized' OR materialized_at IS NOT NULL)` | One canonical claim per user and parent app. Lost-host ownership, conflict or uncertainty is a tombstone, never permission to assign another host. Existing `user_homes` remains the backing-store index with its own tombstone and GC behavior. |
| 0091 `app_placement` | `app_id UUID PRIMARY KEY REFERENCES apps(id) ON DELETE CASCADE`, `mode TEXT NOT NULL CHECK (mode IN ('all_eligible','fixed'))`, `revision BIGINT NOT NULL DEFAULT 0 CHECK (revision >= 0)` | Canonical parent apps only. Backfill all existing canonical apps as `all_eligible`; derived tiles inherit parent placement and have no separate row. |
| 0091 `app_placement_hosts` | `app_id UUID NOT NULL REFERENCES app_placement(app_id) ON DELETE CASCADE`, `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `PRIMARY KEY (app_id,host_id)` | Fixed placement may deliberately have zero hosts, meaning no eligible host. Removal and reservation lock the same placement row. |
| 0092 `host_image_success_history` | `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `image_id TEXT NOT NULL REFERENCES image_catalog(id) ON DELETE CASCADE`, `current_version TEXT NOT NULL`, `current_identity JSONB NOT NULL`, `previous_version TEXT NULL`, `previous_identity JSONB NULL`, `verified_at TIMESTAMPTZ NOT NULL`, `PRIMARY KEY (host_id,image_id)`, paired nullability for previous version and identity | Each identity is the frozen adoption's registry ref or template build inputs (`registry_ref`, `local_tag`, `context_repo`, `context_sha`, `dockerfile`, `build_args`), not mutable catalog data. History advances only after ready evidence for a different adopted version. A same-version reinstall with changed identity leaves prior history intact because the agent's version-only ready report cannot prove which bits became ready; cleanup fails closed for the ambiguous pair. Separate FKs keep retention history when the current `host_images` inventory row is removed or refreshed. Unknown prior history stays unknown and cleanup fails closed. |
| 0093 `sessions.home_seed`; `job_runs` publication columns | `sessions.home_seed JSONB NULL` with named `sessions_home_seed_ck`: when nonnull `jsonb_typeof(home_seed)='object'`, exactly two keys (`home_seed - 'mode' - 'reason' = '{}'::jsonb`), both strings and a valid pair from the sessions table above. Add nullable `job_runs.template_publish_claim_token UUID`, `template_publish_connection_id TEXT`, `publish_permit_accepted_at TIMESTAMPTZ`; no backfill. | First authenticated initial-launch provisioning outcome and internal run-scoped selected Steam publication evidence. Older agents and unproven outcomes stay NULL/limited. Neither field governs session state, image readiness or claims. Down migration drops only these 0093 additions. |
| 0094 `host_image_operation_fences` | `host_id UUID NOT NULL REFERENCES hosts(id) ON DELETE CASCADE`, `image_id TEXT NOT NULL`, `generation BIGINT NOT NULL DEFAULT 0 CHECK (generation >= 0)`, `state TEXT NOT NULL CHECK (state IN ('idle','removing'))`, `attempt_id UUID NULL`, `PRIMARY KEY (host_id,image_id)` | The host FK allows a fence before `host_images` inventory or catalog adoption exists. No catalog FK permits manifest pruning while preserving generations/attempts. Requirement writers increment generation; launches take a shared lock without incrementing it. `removing` blocks ready/launch until verified re-ensure. |
| 0094 `host_image_cleanup_attempts` | `id UUID PRIMARY KEY`, `host_id UUID NOT NULL`, `image_id TEXT NOT NULL`, `version TEXT NOT NULL`, `image_ref TEXT NOT NULL`, `runtime_image_id TEXT NOT NULL`, `generation BIGINT NOT NULL CHECK (generation >= 0)`, `state TEXT NOT NULL CHECK (state IN ('removing','removed','failed','unknown'))`, `reason TEXT NULL`, `created_at TIMESTAMPTZ NOT NULL`, `updated_at TIMESTAMPTZ NOT NULL`, FK `(host_id,image_id)` to fence with delete cascade, unique partial index for one active `(host_id,image_id)` when state IN ('removing','unknown') | Persist identity and outcome across restart/lost ack. Acceptance re-dispatch, when needed, uses only the identical attempt ID, generation and identity; the agent journal/tombstone prevents a second physical delete. Terminal report CASes by attempt ID and generation; confirmed removal needs current exact runtime evidence. New requirement increments fence generation and forces re-ensure before launch. Fence.image_id intentionally has no catalog FK: sync may prune an image without deleting fence generations or attempts, and re-adding the same image ID reuses that monotonic fence. Migration 0094 also drops only `host_image_success_history_image_id_fkey` from 0092; the history host FK remains, so prune/re-add cannot silently erase the frozen previous-success pair. Host deletion cascades both tables. Terminal attempts are kept for 90 days, except the latest terminal row for each exact `(host,image,version,image_ref,runtime_image_id)` is retained indefinitely for idempotence; active removing/unknown rows are never pruned. |

For 0092, identity is a JSON object with all six frozen adoption keys always
present: `registry_ref`, `local_tag`, `context_repo`, `context_sha`, and
`dockerfile` are strings (empty where inapplicable), and `build_args` is an
object (`{}` when empty). Compare identities using JSONB equality. A first
verified ready report inserts the current pair. On a later different-version
verification, `previous_version` and `previous_identity` copy the row's prior
current pair verbatim, never the current adoption's fields. A same-version
report with a different adopted identity does not alter either retained pair
or `verified_at`. When history `current_version` equals the adopted version
but `current_identity` differs from the adopted identity, #345 cleanup removes
nothing for that host and image until a different version verifies. The
unverified same-version identity is not retained as previous history then.

**0090 managed-home recovery hold.**
`managed_home_claims` also has `legacy_unprotected_dispatch BOOLEAN NOT NULL
DEFAULT false` and nullable `pending_home_session_id UUID`,
`pending_home_token UUID`, and `pending_home_started_at TIMESTAMPTZ`, with a
named `managed_home_claims_pending_home_ck` CHECK requiring all three NULL or
all three non-NULL. A partial index
`managed_home_claims_pending_home_session_idx` on `pending_home_session_id`
where non-NULL supports late terminal reconciliation after a session row is
deleted. The session ID has no FK to `sessions`: synthetic reaping, session
deletion, restart and host deletion cannot erase uncertain mount evidence.
The hold's historical session ID and random token are internal CAS identities;
the hold relationship is never sent to an agent or exposed in an API, event,
trace, log or diagnostic export. Existing session APIs keep their own IDs.
Presence of all three columns is a durable **pending-home hold**, meaning the
agent may have mounted that canonical home. It is not proof of a current mount
and does not change claim `state`, owner, conflict reason or `materialized_at`.
`legacy_unprotected_dispatch=true` records that a pre-RH05 home or a managed-home
dispatch on an agent without cleanup capability was outside durable hold
coverage; it is an operator warning, not proof of a present copy. All 0090
claims backfilled from legacy `user_homes` begin true. A later unsupported
dispatch sets it true in the same transaction and it is sticky until audited
repair; a later capable registration never silently clears historical risk.

The original assigned managed home receives a hold atomically in the dispatch
transaction that writes `sessions.managed_home_id` and its mount digest, before
`session_assign` can be sent, **only when the selected authenticated command
connection epoch advertises `terminal_home_cleanup_v1`**. Every managed-home
swap target on such a connection receives the same hold atomically with its
claim/placement check, before mount resolution or `session_swap_app` send.
A claim-only target is included. On an older/unsupported connection, the
signed legacy launch/swap behavior continues without a new hold, and the
claim's `legacy_unprotected_dispatch` is set true; no cleanup proof is claimed.
The selected connection epoch is checked again before send: if it changed,
the old decision is not dispatched and the reservation/hold decision is
retried for the new epoch. A hold is keyed by
its claim's `(user_id,canonical_app_id)` and records the historical session ID;
its owner is `claims.host_id`, not a separate mutable field. A target held by
another session is refused. The same session may swap into its already-held
canonical target, including another derived tile of the same parent, while
retaining the original token and timestamp; rejection or pre-send failure of
that later swap does not clear the earlier hold. A different canonical target
may take a separate hold. Every new launch, swap or local launch of a home
held by another session is refused with privacy-safe `home_conflict`; a new
launch never reuses a prior terminal session's hold.
The original session's first accepted assigned-to-running transition may
still materialize its claim under the signed mount-binding checks while its
hold remains; materialization is use evidence, not unmount proof.

A newly created hold may be CAS-cleared by its exact token only if dispatch
fails before any send, the command's authenticated connection epoch is absent at send time, or
the frame fails before it is handed to the socket. A write failure after
handoff, timeout, lost ack, disconnect, crash or missing callback is uncertain
and retains the hold. An explicit `ack{ok:false}` may clear only the newly
created hold for its exact in-memory command-to-token correlation, if the ack
arrives on the **same command connection epoch** that advertised
`terminal_home_cleanup_v1` (defined in `agent-api.md`); the agent promises
this rejection had no home side effect. A late ack after control-plane restart
has no correlation and cannot clear a hold. Assignment rejection still leaves
the signed claim reservation; it does not prove no physical home exists.

Running, swap-complete and rollback callbacks have no operation ID and never
clear a hold, even if they commit the new `sessions.app_id`. A terminal
`session_state` clears holds for that historical session only when it does not
carry `runtime_held` (amendment 39: that report is not cleanup proof), its
*reporting connection* advertised `terminal_home_cleanup_v1`, the report is
authenticated, its host equals `claims.host_id` (non-NULL), and it also equals
`sessions.host_id` when the session row still exists. Such an agent reports
terminal only after all original and swapped source containers are removed
and retains home refs until cleanup completes. A current agent without that
capability, an old agent, a NULL-host claim, a report from another host, or a
terminal report with uncertain cleanup leaves the hold for audited repair
(#347). *(Amendment 139, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar#347; no DDL change, no
migration.)* That repair is `POST /v1/admin/storage/home-claims/release` with
`expected_pending_home_operation: true` (`control-api.md`), and it takes only a `conflict`
claim whose `host_id` is NULL. In one transaction it sets the three hold columns of that one
claim to NULL without a proof, deletes the claim's host-less `user_homes` rows and the claim,
and writes the audit record. The columns come first: the delete trigger below still refuses a
held claim. A late qualified terminal on an already-terminal or deleted session
changes **only** matching claim hold columns; it never rewrites the session,
emits a session event, changes a reservation or materializes a claim. The
session ID is never reused, so a pre-swap terminal means that agent could not
subsequently accept a swap for that same session. Clearing is idempotent.

Stop, `ReapHostExceptRunning`, heartbeat omission, offline sweep, restart and
session-row deletion never clear a hold. After cleanup-capable registration
**and at a capped interval while that authenticated connection epoch remains
active**, the control plane rescans all held claims on that owner host whose
session row is terminal or gone and sends `session_stop` on the current epoch.
It groups multiple claims for one session ID and retries while the hold
remains regardless of stop ack, including sessions that become terminal
**after** registration through heartbeat reconciliation, synthetic reaping or
row deletion. It also scans after later capable reconnects until a qualified
terminal clears the hold; a stop ack alone never clears it. A late or repeated
terminal is processed through the hold-only path above. This also recovers an
assignment/swap lost after socket handoff when the agent never recorded the
session ID. No stop is sent for a NULL-host claim. Session rows (when present,
ascending ID) are locked before all affected claims in ascending
`(user_id,canonical_app_id)` order, then `user_homes`; when the session row is
gone, the partial index finds its held claims before ordered claim locks.
This order applies to terminal reconciliation and #347 repair as well as
launch, tombstone and GC. HTTP user/app deletion locks affected nonterminal
and historical held-session rows in ascending ID, then claims in ascending
key order, checks the hold, then tombstones homes and deletes the user/app
**in the same transaction**. A refused delete rolls back all tombstones.
Direct SQL deletion can deadlock against a session callback; PostgreSQL
aborts one transaction and it must retry without a partial tombstone.
No network call occurs under these locks. Tombstone, agent GC pull and GC
confirmation treat a held claim as in
use independently of session state or `app_id`, and may neither reap its
backing home nor release its claim.

The signed admin host-delete path is an explicit tombstone exception: it may
tombstone the host's `user_homes` rows while holds exist, then its 0090 host
trigger changes affected claims to `conflict/claim_owner_missing`, sets owner
host NULL and **retains** each hold. A NULL-host janitor may delete its
orphaned bookkeeping row but never the claim or hold. User or canonical-parent
hard deletion instead refuses while any associated hold exists; ordinary
unheld claims still follow their signed `ON DELETE CASCADE` rule. Deleting a
derived tile alone preserves its parent's claim and retains the existing
active-session guard. The expired ephemeral-user reaper skips and retains
held users individually while continuing the rest of its batch; it prefilters
held users and handles a racing `QH001` per user in its own transaction or
savepoint. A set-based DELETE may not abort the whole batch. It never silently
cascades away a hold.

0090 names `rh05_guard_managed_home_claim_delete`,
`rh05_guard_user_delete_home_hold` and
`rh05_guard_parent_app_delete_home_hold` as `BEFORE DELETE` triggers on
`managed_home_claims`, `users` and `apps`, respectively, backed by same-named
`_fn` functions. Each locks affected claims in ascending claim-key order, tests for a
non-NULL `pending_home_token`, and on a held claim uses `RAISE EXCEPTION USING
ERRCODE='QH001', MESSAGE='managed home operation pending'`. It never returns
NULL to skip a cascade. The API maps `QH001` to HTTP `409 conflict`; other SQL
errors remain failures. The 0090 down migration drops these three triggers
and functions, then the partial index and claim table, after dropping the
sessions binding columns and the signed host-delete trigger. It never deletes
backing homes or user data.

0090 also adds nullable `sessions.managed_home_id UUID` and `sessions.managed_home_mount_sha256
TEXT CHECK (managed_home_mount_sha256 ~ '^[0-9a-f]{64}$')`. Both are written together before sending
the matching session assignment; named CHECK
`sessions_managed_home_binding_ck` requires both NULL or both non-NULL.
The digest is SHA-256 of RFC 8785 canonical JSON for the exact managed-home
entry the control plane injects into the `session_assign` mount array, including
backing provider/ref and resolved container target; unrelated runtime-spec
mounts are excluded. Neither ID nor digest is exposed. The dispatch transaction
locks the session row before the claim (the global order below), then stores
the selected live `user_homes.id` and this digest only after the claim
and assigned host have been rechecked, **commits, then sends** the same payload.
A crash after the row update but before send leaves no running evidence, so it
cannot materialize a claim. The managed-home binding is immutable for a
session ID after its first assignment send: a retry uses the identical mount
payload or creates a new session ID. A `session_swap_app` never changes the
binding; its target claim remains reserved because a rollback also reports
`running` for the same session ID. Only the first accepted nonterminal-to-running
state-machine transition for the original assignment can materialize a claim.
Rejected/ignored, late terminal-session, swap, heartbeat and reconnect running
reports are not evidence. This prevents an out-of-order running report for an
earlier payload on the same host from proving a newer mount.
Existing sessions backfill
both columns NULL and cannot become RH05 materialization evidence retroactively.
The home ID is a historical dispatch identity, deliberately not a foreign key:
home GC may delete its `user_homes` row, and materialization independently
requires that row to be live at the running transition.
The 0090 down migration drops both columns before `managed_home_claims`.

*(Amendment 53, #1001, signed off 2026-10-31.)* A session with `shared_home_app_id` binds and holds two claims. Placement and
dispatch lock the session's own claim and home rows, then the shared claim and its home rows;
before claiming a shared home that has no claim and no `user_homes` row yet, placement also share-locks the Steam app's `app_placement` row, after its own claim and home rows and before the shared claim. This
is an exception to the ascending claim-key order above, and it cannot deadlock: every other writer
that locks the shared claim either locks no other claim (a Steam-family launch, tombstone, GC
confirm, claim release, the release of an unused shared claim) or locks the session row first
(terminal reconciliation, dispatch, *(amendment 60)* a swap's guard, epoch refresh and commit, user and app deletion); a placement edit locks no claim, and meets a sharing launch's locks only through the image fence, when the desktop app runs the Steam app's own image (Postgres then aborts one of the two); and a
placement or dispatch that finds the shared claim held by another session stops before it locks
anything after it. Dispatch checks that the shared claim is on the assigned host and not held by
another session, and that the dispatch's last mount is the shared mount for the live `user_homes`
row, with the session's own managed-home mount before it. For a cleanup-capable dispatch it sets
the shared claim's `pending_home_session_id` with the **same** `pending_home_token` as its own.
For one that is not, it marks the shared claim `legacy_unprotected_dispatch`, as it marks its own.
The shared mount is not part of the managed-home digest. A proved-unstarted release clears every
claim held under the token; the qualified terminal clears every claim the session holds.

Backfill 0090 from known `user_homes` locations only. A unique live legacy
location becomes `reserved` on its known host, not `materialized`, because a
bookkeeping row is not physical-home proof. Multiple, null-host or ambiguous
locations become `conflict/legacy_location_uncertain`. A unique tombstoned
location becomes `conflict/gc_pending` until agent reaping is confirmed; RH05
launch, swap and local launch never revive it, including during the existing
24-hour GC grace. A matching authenticated `session_state=running` for the
same host, canonical app and managed-home mount, with a live `user_homes`
row, is the only automatic `reserved` → `materialized` transition. Decide
materialization in the **same transaction** that first accepts the session's
nonterminal-to-running state change. Under that session row lock, lock the
existing claim row `FOR UPDATE`, then
the live home row `FOR SHARE`. The authenticated reporting host must equal
`sessions.host_id`, the claim's `host_id` and `user_homes.host_id`;
`sessions.user_id` must be non-NULL and equal the claim's and home row's
non-NULL `user_id`; the canonical parent of non-NULL `sessions.app_id` and
non-NULL `user_homes.app_id` must equal the claim's `canonical_app_id`.
The home row's ID must equal `sessions.managed_home_id`, its `gc_after` must
be NULL, and the claim must still be `reserved`. Recompute the digest from
that live row and the `home_container_path` resolved from the canonical
parent (`parent_app_id ?? id`); it must
equal `sessions.managed_home_mount_sha256`. If the app target or backing row
changed since dispatch, the claim stays reserved. The running transition
updates only an existing claim; it never inserts or revives one. This is the
global lock order for the family: session rows (if needed, ascending ID) →
claim row → `user_homes` row. The admin host-delete path first locks the host
row `FOR UPDATE` to prevent new session reservations, then locks all of that
host's session rows, ended ones included, `FOR UPDATE` in ID order, **before**
tombstoning that host's homes and before the `DELETE` fires the claim tombstone
trigger and later session FK cascade. Tombstone and
GC-confirm paths lock the claim before the home row. A direct SQL host delete
may deadlock against a running callback; PostgreSQL aborts one transaction,
and the callback retries before accepting the state change. The claim is
never materialized from a failed or ignored callback.
An agent's bare session ID/state without this durable dispatch binding is
insufficient.
The transition stamps `materialized_at` but does not prove what data exists
inside the mount. If
the claim later conflicts, that timestamp remains historical evidence of a
previously used mount, not proof of current location or contents.

0090 includes a `BEFORE DELETE ON hosts` trigger that changes every affected
claim to `conflict/claim_owner_missing` and clears its host,
then permits the host FK's `ON DELETE SET NULL`. This preserves CHECK
invariants on direct SQL deletion as well as the admin delete path. A later
known location different from the owner becomes `conflict/location_mismatch`
under per-user serialization. Conflict reason precedence is
`legacy_location_uncertain` or `location_mismatch` over `claim_owner_missing`
over `gc_pending`: tombstoning one row does not erase evidence of divergence
or a lost owner. Tombstoning a uniquely owned known home marks its claim
`conflict/gc_pending` in the same transaction; the launch ban closes the race
with an agent GC pull.

Agent-authenticated `gc-confirm` on the exact past-grace tombstone may delete
its `user_homes` row and CAS-delete the matching claim in **one transaction**
only if it is still `conflict/gc_pending` on the calling host, no other known
home row, active/pending session, divergent location or uncertain operation
remains, and the exact backing store was confirmed reaped. Otherwise the claim
persists. A null-host tombstone is janitor-cleaned without agent proof and
leaves its claim for audited operator repair (#347). A claim-only reservation
from a failed committed launch has no general agent home-absence signal and
is never automatically released. A rolled-back reservation left no committed
claim. Any future general release requires authoritative negative evidence
and CAS proving the same attempt created the still-reserved claim. The down
migration drops its own trigger before the table and never deletes
`user_homes` or backing data.

The unique `(user_id,canonical_app_id)` key serializes first claims; a
competing insert retries before assigning. A failed launch never creates a
second owner. Deleting a user or canonical app cascades an **unheld** claim;
the 0090 held-claim delete guards refuse the delete until qualified cleanup
proof or #347 repair. Neither path deletes an existing `user_homes` tombstone
or backing store. Swap and local
launch apply canonical placement and claim checks before changing executable
app identity.

The image fence serializes cleanup with the union of selected app requirements,
all container references, pending ensure/template/launch operations and the
retained previous successful version. Cleanup increments the generation,
commits `removing` and its durable attempt, then dispatches that exact token.
The capable agent takes its local per-image operation/launch lock and rechecks
the frozen ref, daemon image ID and every container reference before physical
removal. The agent compares the token with its own journaled attempt; the
control plane owns later fence generations, which the agent cannot read while
working. A new requirement during removal stays pending, advances the fence
generation and re-ensures after the attempt reaches a proven terminal state;
it is never reported ready from stale state. No cancellation command is implied.
Unknown inventory and stale preview cannot authorize deletion. No database
transaction remains open across network, process restart, image pull or physical
removal.

### Transaction order and migration ownership

The launch/reservation order is: per-user advisory lock (namespace 1) →
per-app advisory locks (namespace 5), shared, on the parent, the tile and a
shared home's app → canonical parent app row `FOR KEY SHARE` → launched tile/app
row `FOR KEY SHARE` if different → per-GPU advisory lock (namespace 2)
→ selected host row, then GPU row → inventory and restriction gate →
entitlement `FOR SHARE` → placement row `FOR SHARE` → the image ref advisory
lock (namespace 4), shared → image fences for required `(host,image)` pairs
`FOR SHARE` in deterministic image-ID order → managed home claim keyed by user
and parent → session reservation. Locking both parent and tile before entitlement matches
parent/tile deletion's app-before-entitlement order. App deletion takes that
app's namespace 5 lock exclusively before any row.
*(Erratum, accreleus/quasar#1871, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation: this put the
entitlement lock before the GPU lock and the host row, did not name namespace 5,
had a host delete lock only nonterminal sessions, above, and did not say that a
placement edit and a cleanup lock host rows first, below. A library scan
report holds the host row while it revokes, so the old order deadlocked with it.
A revoke still cannot slip past a launch: the launch reads the entitlement
`FOR SHARE` in the transaction that inserts the session, so a revoke either
commits first and the launch is refused, or waits until the session is
committed. An earlier read without a lock only decides which error is
answered.)* Placement removal and
reservation lock the same placement row. A fence row is precreated or inserted
with `ON CONFLICT DO NOTHING` before taking its lock. Placement/requirement
writers lock parent app → for a placement edit, the selected host rows
`FOR KEY SHARE` in ID order → placement `FOR UPDATE` → image fence `FOR UPDATE`;
cleanup locks the host row `FOR KEY SHARE`, then the image fence `FOR UPDATE`,
before deciding. None of these takes a host lock after a placement or fence
lock; a workflow needing both takes the host row first or splits transactions.
Non-launch host policy, attempt, inventory, registration and restriction writes
use host row `FOR UPDATE` → `host_policy_revisions` → groups/choices → attempts
→ restrictions and take no user/GPU advisory lock. No database lock crosses
physical work. Verify delete/launch, placement/launch, cleanup/requirement,
and restriction/launch races against Postgres during implementation. Current
claim, placement, restriction and reconciled-boot predicates are rendered in
candidate, under-lock recheck, totals and rejection-classifier queries alike.
An existing home constrains host selection before ranking, not only a late
retry after selecting the wrong host.

#335 authors 0087; #337 0088; #338 0089; #341 0090; #342 0091; #343 0092;
#344 authors 0093; #345 authors 0094 and consumes 0092 without another writer.
This preserves monotonic migration
ordering: shipping 0094 before 0093 would cause the versioned runner to skip
0093. Integrate 0087 before
0088 before later numbers; never deploy an 0088-only branch to a shared
database. Recheck `origin/develop` immediately before authoring each SQL pair;
if upstream takes a number, renumber the unshared reservation rather than
reuse an applied version. Each down migration removes only its own structures.
Rolling down after RH05 use loses policy, attempts, claims or image evidence
and is not a safe live rollback: export and reconcile first, then use a binary
compatible with the applied schema. No down migration deletes `user_homes`,
images or session rows.

## RH06 — amendment 14 (#353): owned installs, the recovery actor and the dump reference

> *Expand step, purely additive, requires sign-off (the owner's standing approval on #352,
> conditional on an Opus APPROVED verdict). One migration, authored by the RH06 slice that first
> writes these columns; its number is assigned at integration.*

| table | change | notes |
|---|---|---|
| `hosts` | `install_mode` `CHECK` widened to `('registry','source','owned')` | a plain `CHECK` swap; existing rows are untouched |
| `hosts` | `ADD recovery_actor_version TEXT NULL` | wholesale-replaced on every `register`, like amendment 1's identity columns |
| `hosts` | `ADD recovery_actor_source_commit TEXT NULL` | as above |
| `hosts` | `ADD seed_version TEXT NULL` | as above |
| `platform_apply_attempts` | `kind` `CHECK` widened to add `'developer_apply'` *(owner addition on #353, 2026-09-25, beyond #352 decision 24)* | a plain `CHECK` swap; the developer-apply route's attempts (`control-api.md` §"Developer apply"), `release_id` NULL |
| `platform_apply_attempts` | `ADD pre_update_dump TEXT NULL` with `CHECK (pre_update_dump IS NULL OR target = 'control_plane')` and `CHECK (pre_update_dump IS NULL OR octet_length(pre_update_dump) <= 255)` | the dump reference a failed migrating control-plane attempt's `restore` command names |

- **No DDL for the rest of the amendment.** The appended failure reasons ride the existing
  `platform_apply_attempts.reason` column, which has no value `CHECK`; `requested_digests` /
  `previous_digests` may name `recovery-actor` inside their existing JSON shape; a local enrollment
  token is an ordinary `host_enrollments` row; the external-backup confirmation is carried on the
  request and in the audit event, not stored on `platform_apply_runs`; host removal writes no row.
- **Contract step (in force since RH06-15, #367):** nothing in this schema is
  dropped. `hosts.updater_present` keeps its name and means "the recovery actor answered"; `install_mode` keeps `registry` as a value an agent may still report.

## RH07 — amendment 17 (#393): engine facts on `hosts`

> *Purely additive, requires sign-off (the owner's standing pre-approval of RH07 contract
> amendments, 2026-09-28, conditional on an independent Opus review). One migration, authored by the
> RH07 slice that first writes these columns (provisionally 0098); its number is assigned when it
> integrates.*

| table | change | notes |
|---|---|---|
| `hosts` | `ADD engine TEXT NULL` with `CHECK (engine IS NULL OR engine ~ '^[a-z][a-z0-9-]{0,31}$')` | wholesale-replaced on every `register`, like amendment 1's identity columns |
| `hosts` | `ADD engine_version TEXT NULL` with `CHECK (engine_version IS NULL OR engine_version ~ '^[!-~]{1,64}$')` | as above |
| `hosts` | `ADD engine_mode TEXT NULL` with `CHECK (engine_mode IS NULL OR engine_mode IN ('rootful','rootless'))` | as above |

- No default, no backfill, no index; no existing table, column, type or constraint changes. The
  down migration drops only these three columns.
- The readiness clarification and the RH07 check ids ride the existing `hosts.readiness` column,
  which stores the agent's report verbatim: no DDL.
