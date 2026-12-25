# P1-A — Control-plane ↔ node-agent API (FROZEN)

The spine of architecture invariant #1 (*control plane / node agent split*). The control
plane (Go) owns accounts, scheduling and state; the node agent (Rust) owns a host's GPUs and
runs sessions. This document is the **only** interface between them. Get it right and
multi-host (Phase 3) and the K8s DaemonSet model (Phase 4) are added hosts, not a rewrite.

**Frozen** (see `CLAUDE.md`): P1-4 (agent skeleton), P1-6 (lifecycle), P1-8 (resource model)
implement against this freely; changes need Opus + human sign-off. Co-defined with
`schema.md` (the `hosts`/`gpus`/`sessions` tables and the **session state machine** are the
source of truth) and with `signaling.md` (this channel relays signaling — see §Signaling relay).

> **Amendment — P2-02 (launcher↔game swap), additive, requires sign-off.** Adds one
> control→node message, `session_swap_app` (§Messages — control → node), with its own ack +
> `session_state` callback semantics. **Additive** — a new `ControlMsg` variant; no existing
> message, field, or the assign/start/stop ack contract changes. The swap keeps the encode +
> `webrtcbin` tail live (no signaling renegotiation — `signaling.md` is unchanged). See
> `docs/phase2/P2-02-contract-app-swap.md`. **Stops at the contract — P2-07 implements the swap.**

> **Amendment — session-display-update (live render resolution / UI scale), additive, pre-approved
> 2026-08-15.** Adds one control→node message, `session_swap_app`'s sibling `session_display_update`
> (§Messages — control → node), with the same rejected-is-a-no-op ack contract as the swap. **Additive**
> — a new `ControlMsg` variant; no existing message, field, or the assign/start/stop/swap ack contract
> changes. The encode caps, interpipe boundary, and stream WxH are **untouched** — only the
> compositor's advertised `wl_output` logical mode and `wp_fractional_scale_v1 preferred_scale`
> change. Both values are **ephemeral** (agent-held only; not persisted in `sessions`, not on the
> `Session` resource) and are echoed back, when non-default, on `session_metrics` (§`session_metrics`)
> as the sole authoritative readback. See `control-api.md` `PATCH /v1/sessions/{id}/display`.

> **Amendment — session-display-stream (live external/encoded resolution), additive, approved 2026-08-16 (PR #15)
> 2026-08-16, approved 2026-08-16 (PR #15).** Sibling of `session_display_update`'s render-resolution half:
> adds `stream_width`/`stream_height` to that same message (§`session_display_update`) and two
> new optional `session_metrics` fields — `stream_width`/`stream_height` (present when ≠ launch)
> and `external_resize_supported` (bool, always present from a capable agent; absent from an
> older one, meaning *unknown*). **Additive** — new optional fields on an existing downstream
> message and an existing upstream report; no existing field, message, or ack contract changes.
> Unlike render resolution/UI scale, this pair changes what the **encoder** actually produces —
> the coded size moves at the **next IDR**, with **no WebRTC renegotiation** (`signaling.md`
> unchanged) — so it is gated on encoder support: an agent whose encoder cannot live-resize
> rejects with `ack{ok:false, error:"display_update_rejected: encoder does not support live
> resize"}` rather than attempting it. See `control-api.md` `PATCH /v1/sessions/{id}/display` for
> the INTERNAL-vs-EXTERNAL vocabulary and the fixed rung table. **The in-session ABR governor
> does not drive this yet** — manual/API lever only; a later amendment may add automatic stepping,
> and this message shape is what it would reuse. **APPROVED (Michael, 2026-08-16) — PR #15 merged; do
> implement against this until it is merged.**

> **Amendment — host-runtime-settings-admin: additive, requires sign-off.** Adds two new
> downstream (control → node) messages: `config_update` (push the resolved knob block after
> registration and after every admin change) and `restart` (ask the agent to exit cleanly so
> its container restart policy restarts it with the new config). **Additive** — new `ControlMsg`
> variants; no existing message, field, ack contract, or upstream message changes. An older agent
> that does not understand the new `type` values silently ignores them (existing discipline).
> See `control-api.md` §"Host Runtime Settings" for the admin surface that drives these messages.

> **Amendment — P3-01 (host-lifecycle + multi-host scheduling): no wire change.** Host drain/cordon
> is a **control-plane** concern (`control-api.md` `POST /v1/hosts/{id}/drain`; the host-status state
> machine lives in `schema.md`). A **force**-drain reuses the existing `session_stop`
> `reason:"host_draining"` (already enumerated under §`session_stop`) — no new or changed message.
> The offline reaper (§Reconnection & reconciliation) is unchanged; it now additionally stamps the
> session `state_detail = 'host_lost'` (on a session it fails; since amendment 99, #1697, a `stopping`
> session ends `stopped` instead), a control-plane-side `sessions` write that does not touch
> this wire. **This contract is therefore unchanged by P3-01; the note is recorded for
> traceability.** See `docs/completed/phase3/P3-01-contract-host-lifecycle.md`.

> **Amendment — AS10-04 (profile ABR floor), additive, requires sign-off.** Adds one optional
> field to the `session_assign` `stream` block: **`abr_floor_kbps`: int** (kbit/s, omitted ⇒
> `0`). When a session was launched from a stream profile (AS10-01) the control plane resolves
> the profile's ABR floor from its in-code catalog and sends it so the agent's in-session ABR
> governor honours the profile's stated minimum. **Additive** — a new optional field; no existing
> field, message, or ack contract changes. Omitted/`0` (legacy/tier/override launch, or an older
> control plane) ⇒ the agent keeps its env/ratio-derived floor. See §`session_assign` and
> `docs/phase-as10/`.

> **Amendment — ST-01 (Observability v2 — session trace), additive, requires sign-off.** Adds one
> upstream (node → control) message, `session_trace_event` (§Messages — node → control), by which
> the agent emits host-side discrete trace markers (ABR retarget, source swap, encoder drop burst,
> host webrtcbin ICE/connection transitions) event-driven, not on a clock. **Additive** — a new
> upstream `type`; no existing message, field, or ack contract changes. Like `session_metrics` it
> is **fire-and-forget** (no `ack`), carries **no** session-state authority (`session_state` stays
> the only progress signal), and is host-ownership validated (`GetSessionHostState`) exactly like
> `session_metrics` — a cross-host or not-running-here event is dropped, not stored, never fatal to
> the WS. An older control plane simply ignores the unknown `type`; an older agent never sends it.
> `signaling.md`, `input.md`, `native-client.md` are unchanged. See `docs/session-trace/contract-amendment.md` §C
> and `docs/session-trace/trace-format.md` §3.2 (the agent event allow-list).

> **Amendment — multi-codec (HEVC/AV1), additive, requires sign-off (signed off 2026-07-25).** Adds
> two optional, additive fields so a session can stream a codec other than H.264 while every
> existing H.264 session and every older agent behaves byte-identically. **(1)** The `session_assign`
> `stream` block gains **`codec`: `"h264" | "h265" | "av1"`** (omitted, or empty, defaults to
> `"h264"`): the single video codec the agent must encode for the session, resolved server-side at
> launch. `h264_profile` stays H.264-only and is ignored when `codec` names a non-h264 value. An
> unrecognised value fails the assignment (the agent must never silently produce a different codec
> than `sessions.codec` records). **(2)** The agent `capacity` report gains **`codecs`: `["h264",
> ...]`**, the wire codec set the host's *active encoder path* can actually produce (GStreamer
> registry probe: encoder element found AND payloader present). Omitted defaults to `["h264"]` so an
> old agent keeps working. Both are additive; no existing field, message, or ack contract changes.
> `h265` is the wire spelling of HEVC (the control-plane profile catalog's `hevc` maps to `h265` on
> this wire). See §`session_assign` and §`capacity`.

> **Amendment — per-codec encoder throughput hint (#506), additive, requires sign-off.** Adds ONE
> optional, additive field to the agent `capacity` report: **`codec_throughput`**, a map from a wire
> codec (`"h264" | "h265" | "av1"`) to `{ "max_pixel_rate_mpix_s": <number> }` — the sustained encode
> throughput, in megapixels per second, the host's *effective encoder element for that codec* can hold
> at session settings. A host advertises a codec (`capacity.codecs`) without any notion of how fast it
> encodes it, and the throughputs are not comparable: measured on an RTX 5090 (driver 610.57.04),
> `vulkanh265enc` sustains ~395 Mpix/s while `vulkanh264enc` sustains ~1400 and `vulkanav1enc` ~1215.
> 1440p120 needs 442 and 2160p60 needs 498, so an h265 session at either tier runs *below tier* with
> zero drops and zero freezes — the compositor is back-pressured by the encoder rather than dropping,
> so the shortfall is silent. The hint lets the control plane reject such a codec at launch and fall
> through its rung ladder to one the host can actually sustain. Absent field, absent codec key, or a
> non-positive value all mean **unknown**, and unknown gates nothing. See §`capacity`.

> **Amendment — image management P2 (ensure images onto hosts), additive, requires sign-off
> (signed off 2026-08-08).** Adds two downstream (control → node) messages — `image_ensure`
> (pull a prebuilt catalog image into the host's docker daemon) and `image_remove` (best-effort
> removal) — one upstream message, `image_state` (pull progress / terminal state), and one
> optional field on `register`: `images: [{image_id, version, state}]` so a reconnecting agent
> reports what it actually has and the control plane reconciles `host_images` against reality
> (same wholesale-snapshot principle as `capacity`). **Additive** — new `type` values and one
> optional field; no existing message, field, or ack contract changes. An older agent never
> receives `image_ensure` (the control plane only sends it to agents that reported `images` on
> register or acked a prior ensure — conservatively, it may send and tolerate silence, since an
> unknown downstream `type` is ignored by existing discipline) and never sends `image_state`;
> an older control plane ignores both unknown upstream shapes. `registry_ref` is always a
> concrete immutable sha- tag, never a floating tag. See §`image_ensure`, §`image_remove`,
> §`image_state`, §`register`, and `docs/design/plans/2026-08-08-image-management-p2-spec.md`
> in the quasar repo.

> **Amendment — image management P4 (template builds), additive, requires sign-off (delegated
> sign-off 2026-08-08 overnight campaign, flagged for review).** Adds one downstream (control →
> node) command, `image_build` — the template analogue of `image_ensure`: instead of pulling a
> prebuilt ref, the agent fetches a build context, runs `docker build` locally, and reports the
> same `host_images` state machine as a pull. It reuses `image_state` verbatim, sending the
> `building` state that P2 **already reserved** in the wire enum note and the schema CHECK — a P2
> control plane accepts `building` but never sent it; **P4 is the first sender.** No existing
> message, field, or ack contract changes: `image_ensure`, `image_remove`, and `image_state` keep
> their exact shapes; `image_build` is a new sibling `type`. An older agent that ignores
> `image_build` never becomes ready for a template image — wire-silent, exactly as for
> `image_ensure` (the control plane's ack-timeout "unsupported until next register" logic covers
> it). `image_remove` removes a template image by the `local_tag` the agent recorded, exactly as
> it removes a pulled `registry_ref`. See §`image_build`, §`image_remove`, §`image_state`, and
> `docs/design/plans/2026-08-08-image-management-p4-spec.md` in the quasar repo.

> **Amendment — platform-release identity (amendment 1, #104/#106), additive, requires sign-off.**
> Adds **four OPTIONAL flat fields to `register`** — `source_commit`, `built_at`, `install_mode`
> (`"registry"` | `"source"`) and `updater_present` — so the control plane can say which build each
> host actually runs, which is the precondition for detecting and later applying **platform
> releases** (`CONTEXT.md` §"Platform releases"). **Additive** — new optional fields on one existing
> upstream message; no existing message, field, or ack contract changes, and an older agent that
> sends none of them registers **byte-identically** and reads as identity-unknown. **This is the
> READ half only:** nothing here moves a host, and the apply command / its ack / the upstream
> apply-state message are **amendment 2**, whose shape nothing here presumes. Unlike `images`, the
> four are **replaced wholesale on every `register`** (absent ⇒ NULL) — see §`register`. Stored on
> `hosts` (`schema.md`, migration 0074) and served on the admin surface
> (`control-api.md` §Platform releases, §Hosts).

> **Amendment — platform-release apply (amendment 2, #104/#114), additive, requires sign-off
> (pre-authorised by the operator 2026-09-05).** The apply half of the platform-release feature,
> and the other half of amendment 1's read surface. Adds **one downstream (control → node)
> command, `release_apply`** (move this host's **node-agent** image to a release's pinned digest)
> and **one upstream message, `release_state`** (the relayed progress and terminal outcome of one
> apply). **Additive** — two new `type` values and nothing else: no existing message, field, ack,
> or timeout contract changes, and **`register` gains nothing** (amendment 1's `updater_present`
> is already the field that says whether this host can be applied to). An older agent silently
> ignores the unknown downstream `type` (existing discipline) and never sends `release_state`; an
> older control plane ignores the unknown upstream shape. See §`release_apply`, §`release_state`,
> §`register`, `control-api.md` §"Platform-release apply", and `schema.md`
> `platform_apply_runs` / `platform_apply_attempts` (migration 0075, provisional).
>
> The two load-bearing decisions are **ADR 0001** (a release is trusted by its **pinned digest**,
> never a tag or a signature — so every image on this wire is a repository name plus a
> `sha256:` digest, and never a tag) and **ADR 0002** (releases apply **control plane first**, and
> no surface offers a downgrade — so the control plane is never a target of this command, and a
> host is never moved past the control plane). Vocabulary is `CONTEXT.md` §"Platform releases"
> — **platform release**, **channel**, **release manifest**, **updater**, **install mode** — and
> this contract uses those words and no synonyms.

> **Amendment — GPU driver identity (#144), additive, requires sign-off (pre-authorised by the
> operator 2026-09-08).** Adds ONE optional, additive field to the agent `capacity` report:
> **`gpus[].driver_identity`** — a short opaque string identifying the driver / encode stack that
> GPU is running (`nvidia:610.57.04`, `vk:radv:Mesa 25.3.6`). It exists for **encoder
> certification**: `host_encoder_certification` records `encode_ms` measured on one silicon +
> driver + encode-stack combination, and until now carried nothing that could tell that
> combination apart, so a performance cap measured before a driver change stayed applicable until
> it expired. The control plane stores the reported value on `gpus`, stamps it onto each
> certification row it writes, and refuses at launch a measurement carrying a different one.
> **Additive** — one optional field on one existing upstream message; no existing message, field,
> or ack contract changes, and an older agent that omits it behaves byte-identically. The value is
> **opaque to the control plane**: it is compared for equality and never parsed. Absent ⇒ unknown,
> and unknown matches everything — a host that reports none keeps every stored measurement, since
> dropping the caps would launch at rungs the host may not sustain. See §`capacity` and `schema.md`
> `gpus` / `host_encoder_certification` (migration 0078).

> **Amendment 12 — per-GPU codec sets (#296), additive, requires sign-off (pre-authorised by the
> operator 2026-09-22).** Adds ONE optional, additive field to the agent `capacity` report:
> **`gpus[].codecs`** — the wire codec set that one GPU has been shown to encode. A host
> advertised one codec set for all its GPUs, so on a host whose GPUs differ (a discrete card that
> encodes AV1 beside an iGPU whose video engine does not), or on a single GPU whose Vulkan encoder
> element registers for a codec the device cannot run, a session could be placed on a GPU that
> cannot encode the codec it was resolved to, and it failed at pipeline start. **Additive in
> shape**; three meanings are sharpened and called out where they live: `capacity.codecs` becomes
> the union of `gpus[].codecs` over GPUs with `encode_slots_total > 0`; a codec probe readiness
> check never carries `blocks`; and the `session_assign` `stream.codec` guarantee narrows from the
> host's set to the assigned GPU's. **Backward compatible both ways:** a GPU that reports no
> `codecs` (an older agent) is read as inheriting the host's `codecs`, and an older control plane
> reads the host-level `capacity.codecs` exactly as before — its meaning, the union over usable
> GPUs, is at least as true as it was. See §`capacity`, §`session_assign`, `control-api.md`
> "Rung resolution" / "Admission control", and `schema.md` `gpus.codecs` (migration 0086).
>
> *Addendum (#311, signed off by the operator 2026-09-22):* readiness `status` gains the known
> value `unsupported` — observed, the hardware does not provide the capability; not a fault,
> definitive, never blocks, and never presented as a fault. A codec probe reports it when the GPU
> cannot open that codec's encoder at all. Additive: `status` was always an open string that
> consumers pass through. An older console shows it as an unrecognized status (advisory, listed
> with `unknown`, never as a fault); an older control plane stores and serves it verbatim, and its
> verdict ignores it, since only `fail` blocks. See §`readiness`.

> **Amendment 14 — RH06 Quasar-owned installation, updates and recovery (#353; specification
> #352, Implementation Decision 24), EXPAND step, additive, requires sign-off (the owner's
> standing approval on #352, conditional on an Opus APPROVED verdict).** A machine installed
> the RH06 way runs one Quasar-owned **recovery actor** that creates and replaces its platform
> services through the Engine API (`CONTEXT.md` §"Deployment ownership"). This wire gains, all
> optional and all additive: **(1)** `register` accepts `install_mode: "owned"` and three
> optional identity fields, `recovery_actor_version`, `recovery_actor_source_commit` and
> `seed_version` (§`register`); **(2)** `release_apply` may name the **`recovery-actor`**
> component beside `node-agent`, in an order that matters (§`release_apply`); **(3)**
> `release_state`'s wording no longer describes a Compose command, and its closed `reason`
> vocabulary appends **`recipe_unsupported`**, **`owner_conflict`**, **`backup_failed`**,
> **`backup_unconfirmed`** and **`interrupted`**, and confirms amendment 5's
> `signature_missing` / `signature_invalid` as members (§`release_state`); **(4)** one new
> downstream command, **`host_remove`**, removes an owned GPU host's node agent and recovery
> actor (§`host_remove`); **(5)** the static enrollment token is **deprecated** (§Auth /
> enrollment); and, **added by owner decision on #353 (2026-09-25) beyond Decision 24**, **(6)**
> `release_apply` may carry a **developer apply**, which names no release (§`release_apply`,
> `release`). No existing message, field, value, ack or timeout changes for a host that is not
> `owned`: an agent that predates this amendment registers, applies and reports byte-identically,
> and an older control plane reads an `owned` host as identity-unknown (the existing rule for an
> unrecognised `install_mode`) and so never applies to it. The **contract** step that retires the
> Compose-specific wording and the static token is written in §"RH06 contract step" at the end
> of this document and is **in force** since RH06-15 (#367). Decisions: ADR 0007 (the
> seed interface), ADR 0008 (compiled recipes; the recovery actor moves first) and the ADR 0004
> amendment (automatic restore of the recovery actor and of a non-migrating control plane that
> never passed a health check). The recovery actor's local sockets are **not frozen** (`schema.md`
> §"Not frozen: the updater's local socket", which amendment 14 widens to the recovery actor).

> **Amendment 17 — RH07 engine facts (#393; specification #390), additive, requires sign-off
> (the owner's standing pre-approval of RH07 contract amendments, 2026-09-28, conditional on an
> independent Opus review).** Quasar runs on Docker and on Podman, each **rootful** or
> **rootless** (`CONTEXT.md` "Engines and privilege"). This wire gains, all optional and all
> additive: **(1)** three flat `register` fields, `engine`, `engine_version` and `engine_mode`,
> naming the **container engine** the agent drives and its **engine mode** (§`register`,
> "Engine facts"); **(2)** a clarification that readiness `skip` also covers an **optional
> diagnostic the host was not prepared to grant**, with `summary` naming the host setting that
> would grant it (§`readiness`); and **(3)** an informative list of the readiness check ids the
> agent uses for RH07 (§`readiness`, "RH07 checks"), which stay agent-owned. No existing message,
> field, value, ack, timeout, readiness status or `blocks` scope changes. An agent that predates
> the amendment registers byte-identically and reads as "engine unknown"; an older control plane
> ignores the three fields. **They gate nothing**: no admission, scheduling, placement or
> platform-release decision reads them. See §`register`, §`readiness`, `control-api.md` §Hosts and
> `schema.md` `hosts.engine` / `hosts.engine_version` / `hosts.engine_mode`.

> **Amendment 18 — console access on owned hosts (RH07 #395; specification #390), additive,
> requires sign-off (the owner's standing pre-approval of RH07 contract amendments under D20,
> conditional on an independent Opus review; the owner routed this one there on 2026-09-29).**
> On an `owned` host, console mode needs a node agent created with the host's display, sound
> and monitor control, so turning it on or off makes the host's recovery actor **replace the
> agent**, with verify-and-restore. This wire gains one optional object,
> `capacity.console_capabilities.access`, through which the agent reports that replacement:
> off, applying, on, restored after a failed attempt, or unsupported, and why (§`capacity`).
> No existing message, field, value or ack changes; `config_update.console_config` stays the
> only carrier of the admin's setting. An agent that does not manage console access (a Compose
> or source install, or an agent that predates the amendment) omits `access`, and everything
> reads as before. See `control-api.md` §Console mode for what the control plane does with it.

> **Amendment 19 — console sessions drive the display directly (#453; ticket #455), signed off
> by the operator on #453 (2026-10-05). It removes shapes, so it is not additive.** A console
> session's desktop owns the host's screen itself: the agent hands its container the card
> node, the input devices, the sound device and the udev event stream, and puts no compositor,
> pipeline or display server of its own in the path (`CONTEXT.md` "Console session", "Direct
> display", "Displaying"; ADR 0009 in the quasar repository). The wire changes in five places.
> **(1)** `session_assign.video_topology` loses `dual_output`. `stream_only` and `local_only`
> remain, and a `local_only` session is its app container alone (§`session_assign`).
> **(2)** `config_update.console_config` is trimmed to six fields: `enabled`, `output_id`,
> `input_devices`, `auto_start_on_display`, `default_app` and `default_user`. `connector`,
> `mode`, `compositor`, `audio_output`, `stream`, `stream_audio`, `grab`,
> `auto_connect_controller` and `fullscreen` are retired, and a receiver ignores any key it
> does not know (§`config_update`). **(3)** `capacity.console_capabilities` keeps `connectors`,
> the typed DRM `outputs` and `input_devices`, and drops `audio_sinks`: the desktop picks its
> own audio output (§`capacity`). **(4)** The console readiness checks are redefined for
> direct display (§`readiness`, "Console checks"). **(5)** The `app` object gains one optional
> key, `direct_display` (§`session_assign`). **Compatibility:** the control plane moves first
> (ADR 0002). It never sends `dual_output` or a retired key, and it ignores an `audio_sinks`
> array from an older agent. An agent older than this amendment still accepts the trimmed
> `console_config`, but its own defaults for the missing keys are not the old control plane's:
> its local-display path would run with `grab` false (no physical input grabbed) and no local
> audio. From this amendment the control plane launches a console session only for an app
> whose `runtime_spec` declares `direct_display: true`, so an older agent's console path is not
> reached through a default app that predates direct display; an app declared direct is meant
> for agents with this amendment. An agent with this amendment may refuse a `dual_output`
> assignment, or a `local_only` one whose `app` lacks `direct_display`, with `ack{ok:false}`.

> **Amendment 54 — WebTransport, transport #2 (accreleus/quasar#1026; spec #1024), additive,
> pre-approved by the owner 2026-11-06, independent Opus review before merge.** The wire contract
> is `transport-webtransport.md`. This wire gains four things, and no existing message, field or
> ack changes. **(1)** `capacity` gains `transports` and `webtransport`: the listener port, the
> addresses the agent can see, and the certificates it may present, current and next
> (§`capacity`). **(2)** `session_assign` gains `transport` and, for `"webtransport"`, the hash of
> the first transport token (§`session_assign`). **(3)** A new control → node message,
> `session_transport_token`, delivers each later token's hash, acked before the control plane
> hands the token out (§`session_transport_token`). **(4)** The agent enforces one media client
> per session across both transports, the last to authenticate winning, and tells a displaced
> WebRTC client `error {code: "taken_over"}` through the relay (§Signaling relay). A session
> assigned `"webtransport"` still accepts a WebRTC peer: that is the client's fallback.
> **Compatibility:** an older agent sends neither field, so the control plane reads it as
> WebRTC-only and never assigns it `"webtransport"` or sends it `session_transport_token`.

> **Amendment 55 — PyroWave, "Ultra-low latency (PyroWave)" (accreleus/quasar#1050; spec #1048; revised by amendment 58, accreleus/quasar#1059),
> additive, pre-approved by the owner 2026-11-06, independent Opus review before merge.** The wire
> contract is `codec-pyrowave.md`. Amendment 55 gave this wire five things; amendment 58 withdrew
> the third, so **four remain**, and no existing message, field or ack changes shape. **(1)** The host and GPU codec sets may list `pyrowave`, after a passing
> PyroWave codec probe on that GPU (§`capacity`). **(2)** `session_assign` gains `pyrowave`, the
> grant: present only when the stream plan allowed PyroWave (§`session_assign`). **(3)** *(Withdrawn
> by amendment 58, accreleus/quasar#1059, 2026-11-07: the control → node message
> `session_pyrowave`, the user's mid-session toggle; §`session_pyrowave`.)* **(4)** A new trace event, `codec.switched`, reports every switch between
> PyroWave and the standard codec; `caps.negotiated.codec` may read `pyrowave`
> (§`session_trace_event`). **(5)** `session_assign.stream.codec` never holds `pyrowave`: it stays
> the session's standard codec, which a WebRTC peer and every step-down get.
> **Compatibility:** an older agent never reports `pyrowave`, so the control plane never grants it
> (the grant needs the placed GPU's set to list it).

> **Amendment 56 — compatibility tools (accreleus/quasar#1066; spec #1063), additive,
> pre-approved by the owner 2026-11-06, independent Opus review before merge.** The model, the
> admin routes, the install job and its trust rules are `control-api.md` §Compatibility tools.
> This wire gains three optional things, and no existing message, field or ack changes shape.
> **(1)** `register` may advertise `compat_tools_v1` (§`register`). **(2)** `capacity` gains
> `compat_tools`, the tools installed on the host and the free space (§`capacity`).
> **(3)** `session_assign` gains `compat_tools`, the effective mapping for a Steam-family session;
> the agent mounts each enabled tool read-only and sets two environment keys
> (§`session_assign`). The install itself rides the existing jobs pull channel
> (`compat_tools.converge`), so no message is added for it.
> **Compatibility:** an older agent never advertises the capability, so it is sent no
> `compat_tools`, is never given an install run, and is never chosen for a launch that needs a
> GE tool. An older control plane ignores the capability and the `capacity` field.

> **Amendment 59 — Hot Loading adopts across stream settings (accreleus/quasar#1133), additive,
> pre-approved by the owner 2026-11-07, two review seats before merge.** One optional `register`
> capability, `adopt_restream_v1` (§`register`). An agent that advertises it adopts a parked or
> held runtime whatever the play session's `codec`, `h264_profile` and `bitrate_kbps`, at a size
> and frame rate up to the ones the runtime was built with, and moves the warm runtime to the new
> stream at `session_start` (§`session_assign`, `adopt_session_id`). No message, field or ack
> changes shape. **Compatibility:** an agent without the capability is claimed and adopts exactly
> as before, and an older control plane never relaxes the claim.

> **Amendment 106 — Hot Loading adopts across transports (accreleus/quasar#1214), additive,
> drafted 2026-12-04 as amendment 104, renumbered 2026-12-06, owner sign-off required before
> merge (signed off 2026-12-13 under the owner's delegation; confirmed 2026-12-25 by the owner),
> two review seats.** One optional `register` capability, `adopt_restream_transport_v1`
> (§`register`). An agent that advertises it adopts a parked or held runtime whatever the adopting
> session's `transport`, and at `session_start` gives the runtime the media tail that transport
> needs, as one more step of amendment 59's restream (§`session_assign`, `adopt_session_id`, step
> (d)). It also states, as an invariant, that a WebTransport sender belongs to the session and
> survives a rebuild of the runtime's encode tail (accreleus/quasar#1197). No message, field or
> ack changes shape. **Compatibility:** an agent without the capability adopts exactly as before,
> and the control plane never claims across transports on its host.

> **Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation — library drives (accreleus/quasar#1831; ADR 0016),
> additive.** The model, the admin routes and the rules for which session carries a drive are
> `control-api.md` §Library drives. This wire gains four optional things, and no existing
> message, field or ack changes shape. **(1)** `register` may advertise `library_drives_v1`
> (§`register`). **(2)** `session_assign` gains `library_drives`, the drives to bind into the app
> container: the agent checks each one itself, prepares the folder through an unprivileged
> helper, binds it and sets two environment keys (§`session_assign`). **(3)** `session_assign`
> and `session_swap_app` gain `reserved_roots`, host paths no ordinary mount of any session may
> overlap, by name *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* (§`session_assign`).
> **(4)** A `failed` `session_state` may carry `library_drive`, the drive and the reason
> (§`session_state`), with `reason_code` `library_drive_unavailable`.
> `session_swap_app` carries no drives: the swap target keeps the session's, established again
> (§`session_swap_app`). The library scan is untouched. No field names a user: a folder name is
> a random UUID the control plane minted.
> **Compatibility:** an older agent never advertises the capability, so it is sent neither
> field; a session that needed a drive is failed by the control plane, not sent without it,
> and while its host has a reserved root the control plane schedules no session on it. An
> older control plane sends neither, and the agent binds nothing.

> **Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation — an existing Steam library on a library drive
> (accreleus/quasar#1887), additive.** One `register` capability, `library_drive_check_v1`, one
> downstream command, `library_drive_check`, and its one upstream result,
> `library_drive_check_result`. The agent looks at a library the operator moved into a drive's
> folder and says whether a session may be given it; it changes nothing on the host. No existing
> message, field or ack changes: a session gets an accepted folder as any folder that is there
> (`created: true`). The routes and the rules are `control-api.md` §Library drives, "An existing
> Steam library". **Compatibility:** an older agent never advertises the capability and is never
> sent the command; an older control plane never sends it.

> **Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation — library drives: names and engine options (accreleus/quasar#1831), relaxes amendment 116.** One optional key is added, `library_drive.path`.
> **(1)** A drive's bind is held by what the engine is told and by what it reports of the created
> container, no longer by proof from each running container; `nosuid` and `nodev` become a SHOULD
> (§`session_assign`, `library_drives`, "What must be true of the bind"). **(2)** "The realized
> mount decides" is gone: ordinary mounts and other containers are judged by the names of their
> sources, and `control-api.md` §Library drives, "Which names are compared", lists every such
> comparison of either side. **(3)** `reserved_roots` also carries the aliases of a drive's root, as
> further entries. **(4)** One new refusal: a source under another read-write source of the same
> command. **(5)** A `failed` report's `library_drive` may carry `path`, the reserved name at fault.
> **Compatibility:** amendment 116 has been in no release, so no behaviour migrates.

## Transport: one persistent, node-initiated WebSocket
The node agent **dials** the control plane and holds open a single WebSocket; all agent-API
traffic flows over it, in both directions. JSON, one message object per WS frame, discriminated
by `type` — identical encoding discipline to `signaling.md`/`input.md` (debuggable, cheap-tier
friendly).

Why node-initiated and persistent:
- **NAT / K8s friendly.** The control plane never has to reach *into* a node. Nodes behind NAT,
  or as a DaemonSet pod dialing a control-plane Service, work with zero extra plumbing. This is
  exactly why this split makes the Kubernetes story fall out cleanly.
- **Single liveness signal.** Connection up + heartbeats = host `online`; disconnect = `offline`
  and its sessions are reaped. No separate health-check fabric.
- **Bidirectional.** Upstream events (capacity, heartbeat, session state, signaling) and
  downstream commands (assign/start/stop, signaling) share one ordered channel.

```
node-agent                         control-plane
   | --- WS connect (TLS) --------->  |
   | --- {type:"register"} -------->  |   (auth: enrollment or node secret)
   | <-- {type:"registered"} ------   |   (host_id, heartbeat_interval_ms)
   | --- {type:"capacity"} -------->  |   (GPUs, host cpu/mem)  -> upserts hosts+gpus
   | --- {type:"heartbeat"} ------->  |   (periodic; liveness + live utilization)
   |                                  |
   | <-- {type:"session_assign"} --   |   (reserve done; prepare)   ─┐ command
   | --- {type:"ack", id} --------->  |                              │ + ack
   | <-- {type:"session_start"} ---   |                              │
   | --- {type:"session_state"} -->   |   (starting -> running ...)  ┘ callbacks
   | <===== signaling relay (both directions, see below) =====>      |
   | <-- {type:"session_stop"} ----   |
   | --- {type:"session_state"} -->   |   (stopping -> stopped; reservation released)
```

### Reconnect & message correlation
- If the WS drops, the agent re-dials with backoff and re-`register`s, then re-sends a full
  `capacity` report. The control plane maps the reconnect to the existing `hosts` row by
  `node_name` (see Auth). Sessions that were `running` are reconciled (§Reconnection).
- Commands that need a reply (`session_assign`, `session_start`, `session_stop`) carry an
  `id` (string, agent-unique per connection is sufficient as the control plane generates it);
  the agent replies with `{type:"ack", id, ok, error?}`. `session_state` callbacks are
  unsolicited (no `id` required) and carry their own `session_id`.

## Auth / enrollment
A node must prove it's allowed to join before it can register.
- **Enrollment (first contact):** the agent presents an `enrollment_token` plus its stable
  `node_name`. The token is a per-host token minted by an admin
  (`control-api.md` §Host enrollment tokens — hashed, single-use by default, expiring,
  optionally bound to this `node_name`) or a machine's single-use local enrollment token
  (below), and nothing else: a `register` presenting any other value fails `auth_failed`
  like any other unknown token. The control plane
  creates the `hosts` row, mints a per-node `node_secret`, returns it in `registered`, and
  stores `node_secret_hash`. The agent persists the secret locally.
  **Enrollment onto a `node_name` whose agent is currently live is refused** (#96):
  enrollment rotates `node_secret`, so allowing it against a live host is identity takeover.
  *(Amendment 20, #487:)* enrollment onto an **existing** `node_name` also needs a token bound
  to that name; an unbound token only creates a new host (`control-api.md` §Redemption).
  The credential is checked FIRST — this surface is pre-auth, so a bad token gets a plain
  `auth_failed` that says nothing about whether the `node_name` exists or is live.
  *(Amendment 14, #353:)* On an `owned` machine a GPU host's recovery actor hands the
  admin-minted enrollment string to the node agent it creates, and the agent redeems it as
  above; a combined or control-only machine's own agent enrolls with a **single-use local enrollment token** the recovery actor generates at
  install and gives to both the control plane and the agent, which the control plane redeems
  through the same hashed, single-use path as a minted token. The wire shape is identical in
  every case: `auth.enrollment_token` stays a string.
- **Reconnect:** the agent presents `node_name` + `node_secret`; the control plane checks it
  against `node_secret_hash`. No new row is created.
- End state (Phase 3/4) replaces the shared enrollment token with mTLS / SPIFFE identities;
  the message shape (`register` carrying a credential) does not change.

---

## Messages — node → control (upstream)

### `register` — first message after every (re)connect
```json
{
  "type": "register",
  "node_name": "gpu-host-01",
  "agent_version": "0.1.0",
  "auth": { "enrollment_token": "<pre-shared>" }
}
```
On reconnect, `auth` is `{ "node_secret": "<issued-earlier>" }` and `node_name` must match.
The control plane replies `registered` (below) or `{type:"error", ...}` and closes on auth failure.

**RH05 managed-home terminal proof (optional, additive):** a cleanup-capable
agent includes `"terminal_home_cleanup_v1": true` in this `register` message.
Absent or false means unsupported. The control plane binds this assertion to
the authenticated **connection epoch**, not a prior `agent_version` string or
stored host value; every reconnect replaces it. Older agents register as
before and continue signed legacy managed-home launch/swap behavior **without
new RH05 holds**. Their terminal reports are not RH05 cleanup proof. The admin
claim read exposes current capability and sticky unprotected legacy-dispatch
status, so absence of a hold is never presented as verified safety. The
control plane never treats a `source_commit` or version comparison alone as
proof.

An agent may advertise true only if it obeys this guarantee for every session:
it removes and verifies absence of **all** original and swapped source
containers before emitting terminal `session_state{stopped|failed}`. *(Amendment 39: a `stopped`
carrying `runtime_held` is not that terminal, §`session_state`.)* It
retains local home references until that cleanup succeeds. A fatal swap must
tear down the current source before reporting `failed`; an abandoned or
panicked runner must inspect and remove its containers before reporting
`failed` or freeing references. If cleanup cannot be verified, the agent
withholds terminal proof and retains protection; it must not send `failed`
merely because a runner thread ended. A negative ack for `session_assign` or
`session_swap_app` instead guarantees **that rejected command caused no home
side effect**; rejecting a swap does not tear down its live prior source.

Before advertising true after startup, the agent durably inventories its
previously held session IDs (recorded before a capable assignment is accepted
or creates a container), reconciles every orphan source container and
home reference, and excludes unsafe queued pre-capability terminal events.
After registration it emits a qualified terminal `session_state{stopped|failed}`
for every session ID whose containers or refs it cleaned up, including a
session the control plane already reaped. `session_stop` for any session it
holds likewise completes cleanup and emits a qualified terminal even if the
control plane already marked that session terminal. If cleanup cannot be
verified, it keeps the identity and refs pending and does not emit terminal.
The agent durably retires the session ID **before or atomically with terminal
emission**. A retired ID never accepts a later `session_assign` or
`session_swap_app`, across reconnect and restart; those commands are rejected
without side effects. Assign, swap and stop are serialized per session ID.
On a repeated `session_stop` for a retired ID, the agent resends the same
qualified terminal without side effects. On `session_stop` for an ID it never
recorded, it durably retires that ID first, then sends `stopped`. The
recorded/retired check and retirement are atomic under per-ID serialization
covering startup reconciliation and commands from **all** connection epochs;
an assign or swap processed later, including one read before an earlier
socket drop, is rejected without side effects. This repeated stop path
recovers a lost terminal frame or an assign/swap command
lost after socket handoff without adding a message or ack field. This makes a
delayed pre-swap terminal valid negative evidence for that same ID. Agent
tests cover fatal swap, abandoned runner, startup reconciliation, stop after
control-plane reap, lost terminal, lost assign, repeated stop and retired-ID
rejection. This is a behavioral change for agents that advertise the
capability, not a change
to `session_state` or ack JSON shape.

**Optional `images` array (image-management P2 amendment).** The agent may include
`"images": [{ "image_id": "steam", "version": "2026.08.07", "state": "ready" }, ...]` — the
managed catalog images it actually has (verified against its docker daemon, by `image_id`s it
was previously told to ensure). When present, the control plane reconciles its `host_images`
rows for this host **wholesale for the reported ids**, and any id the control plane believed
`ready` on this host but absent from the report is flipped to `absent` (a reconnected agent
that lost an image must not read as ready). Absent field ⇒ the control plane keeps its stored
rows unchanged (older agent).

**Optional identity fields (platform-release amendment 1).** The agent may include four flat
fields beside `agent_version`, describing the build it is:
```json
{
  "source_commit": "1f0c1e0e0c5a9d1b7a2f3e4d5c6b7a8901234567",
  "built_at": "2026-09-04T12:00:00Z",
  "install_mode": "registry",
  "updater_present": true
}
```
- **`source_commit`** — the git commit the running agent binary was built from, stamped at build
  time. **7–40 lowercase hex** is accepted and **stored exactly as sent** (a short commit is a real
  identity, only a less specific one); anything else is treated as **absent**.
- **`built_at`** — RFC3339, UTC.
- **`install_mode`** — `"registry"` (this host runs published platform images) or `"source"` (its
  images were built on the host). Any other value is treated as **absent**. A `source` host can be
  *told* about a platform release but is never given one (`CONTEXT.md` "Install mode").
- **`updater_present`** — whether an **updater** is present on this host's stack. `false` is a real
  answer ("I looked, there is none") and is not the same as the field being absent ("nobody has
  said"); the control plane stores the difference.
- The agent learns `install_mode` and `updater_present` from its own container and stack through the
  docker CLI it already uses. **How** it determines them is agent-side detail and deliberately not
  fixed here; this wire fixes only the answer it reports.

**Unlike `images`, identity is replaced WHOLESALE on every `register`.** Each of the four is written
from this message, and an **absent** field is stored **NULL** — absent means *identity unknown*, not
"keep what you had". An agent downgraded to a pre-amendment build must read as unknown rather than
carry a stale commit that describes nothing running. A host with **any** of the four NULL is
identity-unknown and is **never eligible for a platform-release apply**
(`control-api.md` §Platform releases). An older agent sends none of them and registers exactly as
before; the control plane never refuses a registration over these fields.

**Platform-release apply (amendment 2) adds nothing here.** `register` is unchanged by the apply
half: `updater_present` above is already the field that says whether this host has an actor
capable of recreating its containers, and `source_commit` is already how a completed apply is
recognised — the **new** agent's `register`, reporting the release's commit, is the success
evidence for a node-agent apply (§`release_state`). A second "I am mid-apply" field would be a
second source of truth for something the `platform_apply_attempts` row already owns.

**Owned installs (amendment 14, #353).** `install_mode` gains a third value, and an owned host may
report three more optional flat fields describing the rest of its machine:
```json
{
  "install_mode": "owned",
  "updater_present": true,
  "recovery_actor_version": "0.4.0",
  "recovery_actor_source_commit": "1f0c1e0e0c5a9d1b7a2f3e4d5c6b7a8901234567",
  "seed_version": "0.4.0"
}
```
- **`install_mode: "owned"`** — this host's platform services were created, and are replaced, by
  its **recovery actor** through the Engine API; no Compose file, `.env` or Compose label is read or
  written for them (`CONTEXT.md` "Install mode"). An `owned` host is given platform releases exactly
  as a `registry` host is. **An older control plane treats `owned` as absent** (the rule above for
  any other value), so it reads the host as identity-unknown and never applies to it — the safe
  failure for a control plane that cannot drive a recovery actor.
- **`updater_present`** keeps its name and its NULL-is-not-false rule; on an `owned` host it
  answers "did this host's recovery actor answer on the agent socket" rather than "is there an
  updater on this stack".
- **`recovery_actor_version`** — the semver the recovery actor serving this machine reports for
  itself, without a leading `v`; anything that is not `MAJOR.MINOR.PATCH[-prerelease]` is treated
  as **absent**. It is what the control plane compares with its declared floor (`control-api.md`
  §"RH06", `below_floor`). **Deliberately unlike `agent_version`**, which is stored exactly as sent:
  this field is only ever compared by SemVer precedence, so a value that is not a version is stored
  NULL rather than kept as a string nothing can order.
- **`recovery_actor_source_commit`** — the git commit that recovery actor was built from, under
  exactly the `source_commit` rule above (7–40 lowercase hex, stored as sent, anything else absent).
  It is how the control plane recognises that the actor is on a release, as `source_commit` is for
  the agent.
- **`seed_version`** — the version of the **seed** the recovery actor last saw on this machine, as
  an opaque string, stored as sent. Reported so an operator
  can see which seed a machine was set up with; the manager, not Quasar, updates the seed (ADR 0007),
  so nothing is ever decided on it. Absent means the recovery actor saw no seed or could not tell.
- The three are sent **only with `install_mode: "owned"`**; a control plane ignores them beside any
  other mode. The agent learns them from its recovery actor over the agent socket, which is not a
  frozen interface; how is agent-side detail, and this wire fixes only the answer.
- **Wholesale on every `register`, exactly like the four fields above**: absent is stored NULL. They
  are **not** part of `identity_known`, which stays the four fields above, so a host that reports
  none of them keeps the eligibility it had.
- **When the recovery actor is replaced while the agent stays connected** (an apply whose
  `components` named `recovery-actor` but not `node-agent`, §`release_apply`), the agent relays the
  terminal `release_state`, then closes its connection and re-dials, so the next `register` carries
  the new actor identity. A reconnect is not an enrollment and ends no session (§Reconnect &
  message correlation). Without it the host would go on reporting the actor it had before.

**Engine facts (amendment 17, RH07 #393).** Any host, whatever its `install_mode`, may report
three more optional flat fields describing the container engine its agent drives:
```json
{
  "engine": "podman",
  "engine_version": "5.8.4",
  "engine_mode": "rootless"
}
```
- **`engine`** — which **container engine** answers on the Engine API socket the agent uses. Known
  values: `"docker"` (Docker Engine) and `"podman"`. It is an **open** token: any value matching
  `^[a-z][a-z0-9-]{0,31}$` is stored exactly as sent, so a later engine needs no amendment; anything
  else is treated as **absent**. A consumer meeting an unrecognised value shows it verbatim and
  decides nothing on it.
- **`engine_version`** — the engine's own product version as the engine reports it (Docker's
  `Version`, Podman's), **opaque**: 1–64 printable ASCII characters (`0x21`–`0x7E`), stored exactly
  as sent, never parsed or ordered; anything else is treated as **absent**. It is not the Engine API
  version the agent negotiated.
- **`engine_mode`** — `"rootful"` (the engine runs as root on its host) or `"rootless"` (it runs as
  an ordinary user, inside a user namespace). It describes the **engine**, as the engine itself
  reports it, not the uid of the agent's own process. Any other value is treated as **absent**; there
  is no third value.
- **Wholesale on every `register`, exactly like amendment 1's identity fields**: each is written from
  this message and an absent (or invalid) field is stored NULL. An agent that moves to another engine
  or mode, or is downgraded to a pre-amendment build, must not keep reading as the engine it had.
- **Discovery is not a capability claim.** These fields say which engine and mode the agent found. They
  do not say that GPU injection, input, homes or any other capability works on it; each capability is
  reported by its own readiness check (§`readiness`, "RH07 checks").
- **They gate nothing.** They are **not** part of `identity_known`, and no admission, scheduling,
  placement, readiness-gate or platform-release decision may read them. They exist so an operator can
  see which engine profile a host runs.
- How the agent determines them is agent-side detail; this wire fixes only the answer it reports.

**Warm Steam capability.** *(Amendment 39, #759, approved in principle by the operator
2026-10-18; text reviewed before landing.)* An agent that implements parked sessions, adoption,
held runtimes, shader progress and the in-place swap (§`session_assign`, §`session_state`,
§`session_swap_app`) includes `"parked_sessions_v1": true` in this `register` message. Absent or
false means unsupported. Like `terminal_home_cleanup_v1`, the assertion is bound to the
authenticated connection epoch and every reconnect replaces it. The control plane sends `kind`,
`adopt_session_id` and `in_place` only on a connection that advertised it, and places a parked
session only on a host whose current connection did. An older agent therefore never receives
them, and an older control plane never sends them.

**Compatibility-tools capability.** *(Amendment 56, accreleus/quasar#1066.)* An agent that
implements the `compat_tools.converge` runner under the trust rules (`control-api.md`
§Compatibility tools), the `capacity.compat_tools` report and the `session_assign.compat_tools`
mount includes `"compat_tools_v1": true` in `register`. Absent or false means unsupported. Like
`parked_sessions_v1` it is bound to the connection epoch and every reconnect replaces it. An agent
advertises it only when its tools directory is usable: agent-owned, on a filesystem it can write,
and **not under the managed-home root** (nor under any directory an app may mount).

**Adopt-restream capability.** *(Amendment 59, accreleus/quasar#1133.)* An agent that moves an
adopted runtime to a new stream (§`session_assign`, `adopt_session_id`, "An agent that advertised
`adopt_restream_v1`") includes `"adopt_restream_v1": true` in `register`. Absent or false means
unsupported. It means nothing without `parked_sessions_v1`. Like that capability it is bound to the
connection epoch and every reconnect replaces it. The control plane relaxes claim check 4 only for
a parked session whose host's current connection advertised it (`control-api.md` §Warm Steam,
"Claim"), and sends nothing new. A claim decided on a capability that a reconnect then dropped is
caught by the agent's own compare: it builds fresh.

**Session-lifecycle capability.** *(Amendment 108, accreleus/quasar-protocol#87.)* An agent that
implements §`session_lifecycle` includes `"session_lifecycle_v1": true` in `register`. Absent or
false means unsupported. A control plane that implements the amendment echoes
`"session_lifecycle_v1": true` in `registered` (§`registered`); the agent sends `session_lifecycle`
and `session_state.end_reason`, and the control plane sends `swap_id`, only on a connection where
both sides said so. Like every capability it is bound to the connection epoch and every reconnect
replaces it.

**Media-client capability.** *(Amendment 121, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1867.)* An agent
that implements §`media_client` includes `"media_client_v1": true` in `register`. Absent or false
means unsupported. A control plane that implements the amendment echoes `"media_client_v1": true`
in `registered` (§`registered`); the agent sends `media_client` only on a connection where both
sides said so. Like every capability it is bound to the connection epoch and every reconnect
replaces it.

**Idle-reap `stopping` capability.** *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1862.)* An agent that
implements "Amendment 123" of §`session_state` includes `"idle_reap_stopping_v1": true` in
`register`. Absent or false means unsupported. A control plane that stores that report as
`control-api.md` §Session lifecycle fields says ("With `idle_reap_stopping_v1`") echoes
`"idle_reap_stopping_v1": true` in `registered` (§`registered`), and only beside
`"session_lifecycle_v1": true`: the report carries `end_reason`, so the capability means nothing
without that one, and an agent reads the echo only beside it. The agent sends the `stopping` of
that amendment only on a connection where both sides said so. Like every capability it is bound to
the connection epoch and every reconnect replaces it.

**Adopt-across-transports capability.** *(Amendment 106, accreleus/quasar#1214.)* An agent that
does step (d) of an adoption (§`session_assign`, `adopt_session_id`, "An agent that advertised
`adopt_restream_transport_v1`") includes `"adopt_restream_transport_v1": true` in `register`.
Absent or false means unsupported. It means nothing without `adopt_restream_v1`, and the control
plane reads it only beside it. Like that capability it is bound to the connection epoch and every
reconnect replaces it. The control plane relaxes the transport part of claim check 4, parks a
WebTransport play on exit and warms a parked session for a user whose launches plan WebTransport
only on a host whose current connection advertised it (`control-api.md` §Warm Steam). It sends
nothing new: the play session's `transport` and first token already ride `session_assign`
(amendment 54).

**Library-drives capability.** *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* An
agent includes `"library_drives_v1": true` in `register` only when it applies
`session_assign.library_drives` and `reserved_roots` exactly as defined (§`session_assign`)
**and, on the engine and identity mode it runs with, it can keep "What must be true of the
bind", "The drive identity" and "No other bind of the root"** (§`session_assign`,
`library_drives`) *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* as they are written there; no proof from
each running container is asked, **and only while no app container it builds is privileged, holds
`CAP_SYS_ADMIN`, `CAP_DAC_READ_SEARCH`, `CAP_SYS_RAWIO` or `CAP_MKNOD` in the host's user
namespace, or is given a block device.**
An agent that cannot keep one of them there does not advertise, whatever its version. This
contract names no engine as qualifying: that is evidence the build produces. The control plane
counts the capability only when the same `register` also carries `terminal_home_cleanup_v1`;
alone it is treated as absent (`control-api.md` §Library drives, "At launch"). Absent or false
means unsupported. Like `compat_tools_v1` it is bound to the connection epoch and every
reconnect replaces it. The control plane sends either field only on a connection that supports
drives, and fails a session that carries a drive on any other (`library_drive_unsupported`).
The agent advertises it whatever its mount policy holds: a drive its policy does not allow
fails per session, with its reason. An agent keeps every rule of this amendment for a runtime
it built, and a command it received, while it advertised, on any later connection. To a host
that has a reserved root the control plane sends no `session_assign`, `session_start` or
`session_swap_app` on a connection that does not advertise it (`control-api.md` §Library
drives, "Which sessions carry a drive").

**Library-check capability.** *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* An agent includes
`"library_drive_check_v1": true` in `register` only when it answers `library_drive_check` exactly
as defined (§`library_drive_check`). The control plane counts it only when the same `register`
also makes the connection one that supports drives (above); alone it is treated as absent. Absent
or false means unsupported. It is bound to the connection epoch, and every reconnect replaces it.

### `capacity` — full capacity report
Sent immediately after `registered`, and again whenever hardware/topology changes. Replaces
the previous report wholesale (idempotent upsert of `hosts` + `gpus`).
```json
{
  "type": "capacity",
  "host": {
    "cpu_cores": 16, "mem_mb": 64000,
    "cpu_model": "AMD Ryzen 9 7950X 16-Core Processor",
    "storage": [
      { "label": "agent-data", "path": "/var/lib/quasar-agent",
        "total_mb": 819200, "available_mb": 512000 }
    ]
  },
  "effective_settings": { "encoder": "nvenc", "render_node": "/dev/dri/renderD128" },
  "codecs": ["h264", "h265"],
  "codec_throughput": {
    "h264": { "max_pixel_rate_mpix_s": 1400 },
    "h265": { "max_pixel_rate_mpix_s": 395 }
  },
  "gpus": [
    { "index": 0, "vendor": "amd", "model": "Radeon Pro V520",
      "vram_mb_total": 16384, "encode_slots_total": 2,
      "render_node": "/dev/dri/by-path/pci-0000:04:00.0-render",
      "driver_identity": "vk:radv:Mesa 25.3.6",
      "codecs": ["h264", "h265"] }
  ],
  "console_capabilities": {
    "connectors": ["DP-4", "HDMI-A-1"],
    "input_devices": [
      { "path": "/dev/input/event4", "label": "Keyboard" },
      { "path": "/dev/input/event5", "label": "Mouse" }
    ]
  }
}
```
`console_capabilities` *(NEW, CM-01, optional, additive)* enumerates what the host can do in
console mode — DRM display connectors (with the typed `outputs` inventory, §`config_update`) and
physical input devices — so the admin console-config UI can populate its selectors instead of
guessing device paths. *(Amendment 19)* `audio_sinks` is retired: a console desktop picks its
own audio output from the sound device it is given. An agent with the amendment omits it, and the
control plane ignores it from an older agent. It rides `capacity` because these are **hardware/topology** facts: the agent re-sends
`capacity` when topology changes (e.g. a display hotplug), keeping the UI's lists fresh. Absent
⇒ the control plane reports empty capability arrays and the UI offers only `auto`. The control
plane stores the latest report and returns it in `GET /v1/admin/hosts/{id}/console-config`.

`console_capabilities.access` *(amendment 18, RH07 #395, optional, additive)* reports whether
this agent **can** run console mode, on a host where that is decided by how the agent was
created. On an `owned` host the recovery actor creates the agent with the console additions
(display, sound, monitor control) only while console mode is on, so a change of
`config_update.console_config.enabled` makes the agent ask its recovery actor to replace it,
and the new agent must pass the actor's verification before console mode counts as on; a
failure puts the previous agent back. **Has access** means `state` is `on`, or `state` is
`restored` with `target` false (a failed attempt to turn it off); every other state means no
access. **What starts a replacement:** a received `enabled` that differs from whether this agent
has access, while no attempt is `applying` and the state is not `unsupported`. A resent or unchanged `config_update`, including the
full one after a reconnect, starts nothing when the two already agree. The attempt is bounded
by the recovery actor's own verification deadline, after which it settles as `restored` (for
example `unhealthy`, or `interrupted` if the actor restarted), so `applying` cannot last
indefinitely.
```json
"access": {
  "state": "restored",
  "target": true,
  "request_id": "3f0812c4-6e1d-4f7a-9d55-8c1b0e2d44a2",
  "reason": "unhealthy",
  "started_at": "2026-09-29T14:12:03Z",
  "finished_at": "2026-09-29T14:13:40Z",
  "summary": "The node agent with console access did not become healthy, so the recovery actor put the previous one back."
}
```
- **`state`** *(string, required)* — one of:
  - **`off`**: this agent has no console access, and none is being applied.
  - **`applying`**: a replacement toward `target` is in progress. The agent sends it before it
    is replaced, and the replacing agent keeps sending it until the recovery actor has
    verified that agent.
  - **`on`**: this agent was created with console access, and the recovery actor verified it.
  - **`restored`**: the last replacement toward `target` failed and the previous agent, which
    is this one, was put back. The host has console access `!target` now, exactly as before
    the attempt.
  - **`unsupported`**: this host cannot have console access through its recovery actor (for
    example, a rootless engine, until RH07-15). `summary` says why. Nothing is replaced, and
    `target` and `request_id` are `null`. (Not to be confused with `release_state`'s failure
    reason `unsupported`: a different field with a different meaning.)

  A value this list does not name is shown verbatim and treated as `off`.
- **`target`** *(boolean or null, required)* — the console access the current or last attempt
  moves to; `null` when there has been no attempt.
- **`request_id`** *(uuid or null, required)* — the recovery actor's attempt, for the operator's
  Details; `null` when there has been no attempt. It is not a `release_apply` id and never
  appears in `release_state`.
- **`reason`** *(string or null, required)* — set exactly when `state` is `restored`: an
  identifier from §`release_state`'s failure vocabulary, as the recovery actor reported it.
- **`started_at`**, **`finished_at`** *(RFC 3339 or null, required)* — the attempt's start and,
  once it settled, its end; `null` when there has been no attempt, and `finished_at` is `null`
  while `applying`.
- **`summary`** *(string, required)* — one operator-facing sentence, under the same rules as a
  readiness check's `summary`.

The agent re-sends `capacity` whenever `access` changes, and every `capacity` it sends carries
the current `access`, so a report may repeat a settled attempt; a consumer acts on a settled
attempt at most once per `request_id`. Absent ⇒ console mode needs no replacement on this host
(a Compose or source install, whose operator grants console access in the stack), or the agent
predates the amendment: a `capacity` without `console_capabilities.access`, including one
without `console_capabilities` at all, **clears** any access state the control plane stored,
and the host behaves as before. The agent refuses no work because of `access`; what the control plane does
with it, including placing no new session on the host while it is `applying`, is in
`control-api.md` §Console mode.

`host.storage` *(NEW, host-observability, optional, additive)* reports the filesystem
capacity/availability (statvfs) of the storage roots the agent can see — at minimum its data
root (`/var/lib/quasar-agent`, which on the reference compose deployments is a named volume on
the Docker data filesystem, so it reflects the space available to images/containers/homes), plus
the managed-homes root when the `local` storage provider is configured. Each entry:
`label` (stable short id, e.g. `"agent-data"`, `"homes"`), `path` (agent-side mount point),
`total_mb`, `available_mb`. Because availability drifts, the agent re-sends `capacity` when a
report would change materially (checked on a debounced ~60 s cadence, re-sent on ≥1 GB or ≥1%
delta). Absent ⇒ the control plane keeps its last stored value (or null if never reported).

`effective_settings` *(NEW, host-observability, optional, additive)* is the agent's **resolved
runtime settings** — the `env ← overrides` overlay it is actually running with (values
stringified), reported **as configured** (verbatim overlay values). Path canonicalisation
(e.g. a `/dev/dri/by-path/...` render node resolving to its `renderD*` target) is an
agent-internal detail and is *not* reflected here — this keeps `effective` directly
comparable with the admin API's `resolved`/`overrides` views (same value space), which is the
field's purpose (host-observability-2 clarification). The agent re-sends `capacity` after applying each
`config_update`, so the control plane always holds the current effective view. This closes the
gap noted under `config_update` (the admin `resolved` field is a *display* view that cannot see
the agent's env): the control plane stores the latest map and returns it as `effective` in
`GET /v1/admin/hosts/{id}/settings` (`control-api.md`). Restart-class knobs are reported as
**latched** (the values the process is actually using), so a pending-restart discrepancy is
visible by comparing `effective` against `resolved`. Absent ⇒ `effective` is null.
*(Amendment 113, accreleus/quasar#1694, #1446, #1755, additive, signed off 2026-12-14 (delegated sign-off, reported to the owner))* The map also carries **`wt_audio_pacing`** (`on`, `keyed` or `off`) and **`wt_capacity`** (`legacy` or `v2`): the WebTransport sender settings the process latched at start from `QUASAR_WT_AUDIO_PACING` and `QUASAR_WT_CAPACITY`. These two are not catalog knobs: no override sets them and `resolved` has no value for them. So, unlike the rest of the map, they are reported as the agent resolved them, not as configured: an unset, synonymous (`1`, `true`, `0`, `false`) or unrecognised value is reported as the value the agent uses. They are not in `deployment_settings`. They name the settings, not each session's sender: whether a session uses the keyed or paced sender also depends on its encoder, codec, ABR mode and client. An older agent omits them.
*(Amendment 128, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1784.)* **Exception to "as configured": an encoder
fallback.** When the auto-selected `vulkan` encoder (an unset `QUASAR_ENCODER` with no override, an RH05
`automatic` choice, or a `deployment` choice over an unset env) crashed its media probe and every
usable GPU runs on the same fallback encoder (`nvenc` on NVIDIA, `va` on AMD and Intel), `encoder`
names that encoder, not the configured one. While the usable GPUs
run on different encoders it keeps the configured value. An encoder an operator chose is never
replaced, so this never hides an override. Whether or not `encoder` changes, a fallen-back GPU's `media_probe_gpu<N>` pass and `gpus[].codecs`
describe that GPU under the encoder it runs on, marked by the readiness check
**`encoder_fallback_gpu<N>`** (`status: warn`, `source: host_probe`, no `blocks`), whose `summary`
names both encoders. `deployment_settings` and the RH05 evidence, `resolved_settings` and digests keep
the configured value. A consumer that compares `effective` with `resolved` therefore reads a
differing `encoder` as a fallback, not a pending restart, only when the host reports an
`encoder_fallback_gpu<N>` check and `resolved` is still the encoder that crashed. Any other
difference keeps its meaning. The agent does not keep a fallback across its own restart.

`deployment_settings` *(RH05, optional for older agents)* is a separate,
catalog-typed map of the agent's **pre-policy deployment baseline**. An agent
advertising `config_policy_versions.deployment_baseline:1` MUST include it in
the first `capacity` report on every authenticated connection. The agent resolves it from
its current process environment and established device/default fallback logic,
before applying any legacy override or RH05 policy snapshot. Every RH05-supported
catalog key known to that agent is present unless resolution is indeterminate;
newer agents may add keys. JSON
`null` is valid only for a catalog-nullable key whose baseline is genuinely
unset (for example an optional bitrate floor). Indeterminate resolution omits
the affected key and makes any group needing it unavailable; `null` for a
non-nullable key is malformed. `render_node`
uses the configured value, as in `effective_settings`, rather than an internal
canonical path. The agent sends the map in its first authenticated `capacity`
report on each connection and sends it again if its baseline changes. An older
agent omits it. The control plane must not derive this map from the legacy
`effective_settings` report, catalog display defaults, a previous connection or
a previous process. Validate needed keys after parsing their catalog types;
unknown extra keys neither invalidate nor enter a group's baseline digest. A
missing or invalid needed value is unavailable evidence, never permission to
guess a deployment value. A present malformed later report invalidates the
earlier report even on the same connection.
For version 2, `capacity.config_policy_accepted_groups` acknowledges the
validated `registered` group echo after durable ownership-marker fsync;
`capacity.config_policy_legacy_map_applied_id` acknowledges the exact
`settings_delivery_id` of a complete legacy-owned `config_update.settings`
map after durable application. The latter is the per-connection admission
gate, not GPU `capacity_detection`; see the RH05 connection rules below.

`codecs` *(NEW, multi-codec, optional, additive; **reworded by amendment 12, #296**)* is the
**host codec set**: the union of `gpus[].codecs` over the GPUs with `encode_slots_total > 0` (a
render-node pin reports every other GPU with zero slots, so a pinned host's set is its one GPU's).
Its shape and its absent-rule are unchanged, so an older control plane reads the same field with a
meaning at least as true as before. *(Before amendment 12 it was "the **wire** codec set the host's
active encoder path can produce"; the rest of this paragraph is that original definition, and
still describes what the agent requires before it will put a codec into any GPU's set.)* It is a subset
of `["h264", "h265", "av1"]` (`h265` is HEVC on the wire; the
control-plane profile catalog's `hevc` maps to it in one place in the Go code). A codec is reported
only when both its encoder element is registered for the agent's active `EncoderChoice` (or, for the
Vulkan encoder configured with AV1, its per-session vendor-encoder fallback) AND its RTP payloader
is registered (`rtph265pay` for HEVC, `rtpav1pay` for AV1), so a missing plugin is self-describing
(the codec is simply absent from the set until the image carries it). The agent probes this from the
GStreamer registry at startup and **re-probes and re-sends `capacity`** whenever a `config_update`
flips its effective encoder (a restart-class encoder change reaches the process on reconnect, but a
live effective-encoder change is re-probed in place). Absent ⇒ the control plane assumes `["h264"]`
(an old agent that never reports the field is treated as H.264-only; the control plane keeps its
last-stored value rather than clobbering it when a later report omits the key). H.264 is always
producible, so the set is never empty in practice.

`codec_throughput` *(NEW, #506, optional, additive)* is the per-codec **sustained encode throughput
hint**: a map keyed by the same wire codec strings as `codecs`, each value an object carrying
`max_pixel_rate_mpix_s` — megapixels per second the codec's *effective encoder element on this host*
can sustain at session settings (CBR, one reference frame, no B-frames — the properties the agent
actually configures). An entry may be **measured** (an encoder probe on this host) or
**vendor-estimated** (a compiled-in table keyed by encoder element, which is what the agent ships
today); the wire does not distinguish the two, because a consumer must treat both the same way — as
a conservative capability ceiling, not a promise. The object form exists so a future measured probe
can add fields (a measurement timestamp, a confidence) without a shape change.

Semantics, all of which resolve toward *not* gating:

- **Absent field** ⇒ pre-amendment agent. The control plane keeps its last-stored value (same
  keep-if-absent discipline as `codecs`/`effective_settings`/`storage`); an explicit `{}` is a real
  overwrite to "nothing known". **Keep-if-absent means a DOWNGRADE leaves a stale hint in place:** a
  host rolled back to a pre-amendment agent cannot send `{}`, so whatever it last reported keeps
  gating that host's codec decisions until a hint-capable agent re-registers. The exposure is
  bounded — the stored value is a throughput ceiling, so a stale one costs at most a tier and never
  a failed launch — but an operator debugging an unexpected `encoder_throughput` rejection on a
  downgraded host should clear `hosts.codec_pixel_rates` rather than look for a live report.
- **A codec present in `codecs` but absent from `codec_throughput`**, or an entry whose
  `max_pixel_rate_mpix_s` is missing, non-numeric or ≤ 0 ⇒ **unknown**. Unknown never rejects
  anything.
- **A codec present in `codec_throughput` but not in `codecs`** is meaningless and ignored — the
  advertised set is what `codecs` says.

The agent re-sends `capacity` (and therefore this map) on the same triggers as `codecs`, including a
`config_update` that flips the effective encoder, since the map is keyed on the elements sessions
actually build. The hint is **advisory to the codec decision only**: it never blocks registration or
placement, and it never removes a codec from the host's advertised set. The control plane's use of it
is `control-api.md` `codec_decision.considered[].rejected_by = "encoder_throughput"`.

`host.cpu_model` *(NEW, host-observability-2, optional, additive)* — the CPU marketing name
(`/proc/cpuinfo` `model name`). `gpus[].render_node` *(NEW, host-observability-2, optional,
additive)* — the **stable** render-node device path for this GPU, in the reboot-safe by-path
form constructed from the device's PCI address
(`/dev/dri/by-path/pci-<addr>-render`). This string is valid as a `render_node` setting value
(the agent canonicalises by-path values, with a sysfs PCI-address fallback for containers that
lack `/dev/dri/by-path`), so the admin UI can offer the reported values as a picker instead of
free-text device paths. Absent ⇒ null on the API.

`gpus[].driver_identity` *(NEW, #144, optional, additive)* — a short **opaque** string naming the
driver / encode stack this GPU is running, e.g. `nvidia:610.57.04` or `vk:radv:Mesa 25.3.6`. It is
compared for equality and never parsed: the agent owns how it is derived, and the string's shape is
not a contract beyond being stable, single-line, and bounded (≤ 96 characters). What the contract
does require is that it **changes when the encode stack changes and does not otherwise**, because
encoder certifications are matched on it (`control-api.md` §Host encoder certification): a stored
measurement whose identity differs from the GPU's current one is not applied. The agent resolves it
by fallback — the NVIDIA kernel-module version, else Vulkan `VK_KHR_driver_properties`
(`driverName` + `driverInfo`, which covers RADV/AMDVLK/ANV uniformly) — and reports **nothing**
rather than a placeholder when neither answers. Absent ⇒ unknown: null on the API, and unknown
matches every stored measurement, which is also what every row written before migration 0078
does. Like `render_node`, it is replaced wholesale with the `gpus` set, so a report that stops
carrying one clears the stored value rather than keeping a fingerprint of software nothing is
running.

`gpus[].vulkan_encode_excluded` *(NEW, amendment 112, accreleus/quasar#1793, optional, additive;
Signed off 2026-12-14 (delegated sign-off, reported to the owner).)* — `true` when the agent excludes Vulkan video encode on this GPU because of the
driver loaded now (its own compatibility table, for example NVIDIA 620.70.06, accreleus/quasar#1783).
Absent means `false`. The value is **per GPU** and reflects the driver the agent sees at the time of
the report, so it may change across an agent restart (a driver upgrade or downgrade). The agent is
the only source of the table: a consumer never derives exclusion from `driver_identity` or keeps a
driver list of its own, and the control plane resolves an Automatic encoder (`control-api.md`
§RH05 Automatic) from the latest accepted report, never from a stored earlier copy.

`gpus[].codecs` *(NEW, amendment 12, #296, optional, additive)* — the **GPU codec set**: the wire
codecs this GPU can encode, a subset of `["h264", "h265", "av1"]` in the same vocabulary as the
host-level `codecs`. A *usable* GPU is one with `encode_slots_total > 0`. `h264` is always present on a usable GPU; it is the floor. A GPU with zero slots (a render-node pin reports every other GPU that way) may omit `codecs` or report `[]`; the control plane never places on it and the host-level union ignores it. A codec above the
floor appears **only after a passing codec probe on this GPU** — a host probe that runs the media
probe on this GPU for that codec — so an unknown result is not advertised, and after an agent
restart a GPU reports `["h264"]` until its codec probes have run. The agent derives the set under
the host's one encoder choice, from what the registry can build on this GPU's render node, minus
any driver-compatibility exclusion that applies to this GPU, minus every codec without a passing
probe. *(Amendment 128, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1784.)* A GPU on an encoder fallback
(`effective_settings`, above) is the one exception to the host's one encoder choice: its set is
derived under the encoder it runs on, and a codec probe passed on the crashed encoder no longer
counts. **Absent ⇒ the control plane reads this GPU's set as the host's `codecs`** (the
legacy-agent path; an older agent reports no per-GPU set and behaves exactly as before). Like
`render_node` and `driver_identity` it is replaced wholesale with the `gpus` set, so a GPU whose
report omits it stores NULL and inherits, and no keep-if-absent rule of its own applies. The
host-level `codecs` above is the union of this field over the GPUs with `encode_slots_total > 0`.
The agent re-sends `capacity` whenever a codec probe changes a GPU's set, rather than waiting for
the next periodic report. `codec_throughput` stays host-level.

*(Amendment 55, accreleus/quasar#1050.)* Both codec sets may also list **`pyrowave`**
(`codec-pyrowave.md`). A GPU lists it only after a passing **PyroWave codec probe** on that GPU:
the agent encodes a fixed test picture with its PyroWave encoder element on the GPU's Vulkan
device and checks that the reference decoder decodes it within the probe's tolerance. It reports
like every codec probe (a readiness check, `source: host_probe`, never `blocks`, `unsupported`
when the GPU cannot run PyroWave's Vulkan compute at all), and its result moves only the codec
set. `pyrowave` is never a rung's codec: the control plane's rung walk ignores it, and it has no
`codec_throughput` entry. An older control plane that does not know the string ignores it.

`compat_tools` *(amendment 56, accreleus/quasar#1066, optional, additive)*: sent only by an agent
that advertised `compat_tools_v1`. The GE tools it installed and the free space for more:
```json
"compat_tools": {
  "free_bytes": 182536110080,
  "tools": [ { "name": "GE-Proton11-12-x86_64", "tag": "GE-Proton11-12",
               "sha512": "<128 lowercase hex>", "bytes": 1717986918 } ]
}
```
`tools` lists every tool in the agent's install record, which it keeps in its own state outside
the tools directory (never inside a tool's tree, which the archive controls); any other directory
in the tools directory is not listed. `name` is
the directory name and Steam name, `sha512` the verified tarball's, `bytes` the unpacked size.
`free_bytes` is the free space on the tools directory's filesystem. The control plane replaces the
host's stored set wholesale on each report that carries the field, and keeps it on one that omits
it. The agent re-sends `capacity` after every install or removal.

`transports` and `webtransport` *(amendment 54, accreleus/quasar#1026, optional, additive)* say
which media transports the agent serves and where its WebTransport listener is
(`transport-webtransport.md`).
```json
"transports": ["webrtc", "webtransport"],
"webtransport": {
  "port": 4433,
  "addresses": ["192.0.2.10", "2001:db8::10"],
  "protos": [1],
  "certificates": [
    { "sha256": "<base64 SHA-256 of the DER certificate>",
      "not_before": "2026-11-06T00:00:00Z", "not_after": "2026-11-19T00:00:00Z" },
    { "sha256": "<base64>",
      "not_before": "2026-11-16T00:00:00Z", "not_after": "2026-11-29T00:00:00Z" }
  ]
}
```
- **`transports`** — a subset of `["webrtc", "webtransport"]`; `webrtc` is always listed.
  Absent ⇒ `["webrtc"]`.
- **`webtransport`** — present exactly when `transports` lists `"webtransport"`:
  - **`port`** — the UDP port of the agent's QUIC listener, as configured (one port per host).
  - **`addresses`** — the IP addresses the agent sees on its own interfaces, best first;
    possibly empty (for example an agent on a bridged container network). Loopback and
    link-local addresses are left out.
  - **`protos`** — the `wt_proto` versions the agent speaks.
  - **`certificates`** — every self-signed certificate the listener may present, current first:
    at most two, two only during a rotation overlap (`transport-webtransport.md`
    §Certificates). `sha256` is the base64 SHA-256 of the certificate's DER encoding, the value
    `serverCertificateHashes` takes. `[]` when the agent presents an operator-supplied, publicly
    trusted certificate.

**Replaced wholesale, not keep-if-absent:** a report without them means this agent serves no
WebTransport now, and the control plane stores that (`schema.md` `hosts.transports`,
`wt_port`, `wt_addresses`, `wt_certificates`). The agent re-sends `capacity` when any of them
changes, a certificate rotation included, and reports a certificate before its listener presents
it.

`encode_slots_total` is the concurrent encode-session cap (the NVENC/VCN limit — architecture
§"Resource governance"). At N=1 this is one GPU with generous slots; the field is mandatory so
the scheduler's reservation path is exercised from day one. The control plane upserts `gpus` by
`(host_id, index)`; GPUs absent from the report are removed (cascade-safe — a GPU with active
sessions should not vanish, that's a fault the control plane logs).

> **P2-01 review verdict — no agent-api change required.** The Phase-2 resource governor
> (`control-api.md` §Admission control) needs only per-GPU `vram_mb_total`, `encode_slots_total`,
> `vendor`, `model` to compute availability — all already carried here. The per-user session
> quota lives entirely in the control plane (`schema.md` `users.max_concurrent_sessions`) and
> never reaches the agent. This contract is therefore **unchanged** by P2-01; the note is
> recorded only for traceability.

`readiness` *(first-run-experience §S1, optional, additive; **amended by amendment 11, #260 —
evidence-gated readiness**)* is the agent's host-readiness report: an array of **readiness
checks** `{ id, status, summary, remediation }` plus three optional fields (below). `id` is a
stable machine key (e.g. `"nvidia_egl_vendor_json"`); `summary` is one operator-actionable
sentence; `remediation` is an exact fix command (empty unless the check asks the operator for
something). **The check set is agent-owned** — a consumer must pass an unrecognized `id`, `status`,
`source` or `blocks.scope` through rather than reject it, so adding, renaming, or removing a check
never needs a protocol amendment. Absent ⇒ the control plane keeps its last stored value
(keep-if-absent, exactly like `effective_settings`); an explicit `[]` is a real overwrite
("reported, nothing to say"), distinct from "never reported".

**`status`** is an open string. Known values *(amendment 11 regularises the three the agent
already sent beyond the original `pass | fail | skip`)*:

| `status` | Meaning |
|---|---|
| `pass` | observed and fine |
| `fail` | observed and not fine; `remediation` says what to do |
| `warn` | a named risk that is never a failure (a proxy that cannot prove harm) |
| `skip` | **not applicable to this host** (an NVIDIA check on an AMD box) — never "we could not tell" |
| `provisioning` | the agent is materialising the thing this check reads (the NVIDIA driver volume) right now |
| `unknown` | *(amendment 11)* **indeterminate**: a host probe could not be concluded — a deadline passed, a reply was lost, the runtime went away, a launch pre-empted it. `summary` carries the reason. It is neither a failure nor `skip` |
| `unsupported` | *(amendment 12 addendum, #311)* **observed: this hardware does not provide the capability** — not a fault, nothing to fix. Today only a codec probe reports it, for a GPU whose encode pipeline cannot open that codec's encoder at all. It is a **definitive** result (retained like `pass` and `fail`), it never blocks, it carries no `blocks` (so it is never overridable), and a consumer MUST NOT present it as a fault (a needs-attention count, a failure marker, a remediation prompt). It differs from `skip` (the check does not apply to this host) and from `fail` (the capability should work and does not) |

*(Amendment 17, RH07 #393 — a clarification of `skip`, not a new status.)* "Not applicable to this
host" includes an **optional diagnostic the host was not prepared to grant**: a check that needs
access Quasar holds only when the operator chose to grant it (kernel-log access for GPU fault
messages is the first), on a host where it was not granted. Such a check reports `skip`, and its
`summary` names the host setting that would grant it and says the diagnostic is optional (for
example: GPU fault messages are not collected because this host keeps the kernel log restricted;
host preparation can allow it). `remediation` stays empty, because a skip asks nothing of the
operator. It carries no `blocks`, and a consumer presents it as it presents any `skip` — never as a
fault, a needs-attention count or a remediation prompt. `skip` still never means "we could not
tell": a diagnostic the host did grant, whose read failed, is `fail` or `unknown` as before.

**Optional per-check fields** *(amendment 11, all additive; an agent that predates them omits
them and nothing changes for it)*:

- **`observed_at`** — RFC3339, when the observation behind this check was **made**, which for a
  retained host-probe result is earlier than the report that carries it. Absent ⇒ the consumer
  may assume the report's own time.
- **`source`** — open string, where the observation came from: `host_probe` (a bounded disposable
  job exercised the real path), `local` (the agent read its own container or host filesystem),
  `runtime` (the container runtime answered), `operator` (the operator's own configuration).
- **`blocks`** — `{ "scope": <string>, "gpu_index": <int, only when scope is "gpu">,
  "enforced_by": "control_plane" | "agent" }`. **Present only on a check that rests on
  evidence** — the result of a host probe, or a definitive local observation such as an
  unreachable container runtime or an unwritable homes root — and it declares what that check
  blocks **when and only when its `status` is `fail`**. It is present on such a check whatever its
  current status, so a consumer can mark the checks that *would* block. A proxy check (a file
  exists, a firewall rule parses) **never carries `blocks`**. Known scopes: `host` (every launch on
  this host), `homes` (every launch that mounts a managed home), `gpu` (launches placed on the GPU
  whose `capacity.gpus[].index` equals `gpu_index`). `enforced_by: "agent"` marks the agent's own
  safety states (container runtime unusable, startup cleanup not yet succeeded): the agent refuses
  those launches itself and **no readiness override lifts them**. Like every check id, the id of
  such a check is the agent's to choose; consumers key on `blocks`, never on a particular id.

**What may block (amendment 11, ADR 0005 — this replaces the original "ADVISORY ONLY" rule).**
Registration is still never affected: a host with every check failing still registers, which is
what lets the console show why. Admission and scheduling are affected by **exactly one thing**: a
check that carries `blocks` and whose `status` is `fail` (`control-api.md` "Evidence-gated
readiness"). Every other check, and every other status of a blocking-capable check — `unknown`
included — **MUST NOT** affect admission or scheduling. An agent MUST NOT put `blocks` on a proxy
check. When a host probe is inconclusive the agent keeps reporting that check's **last definitive
result** (`pass`, `fail` or, since the #311 addendum, `unsupported`), with its original
`observed_at`, and may say in `summary` that a later attempt was inconclusive; it reports
`unknown` only while no definitive result exists for that `id`. Either way an indeterminate probe
neither sets nor clears a block. See `schema.md` `hosts.readiness`.

**Codec probe checks never block (amendment 12, #296).** A codec probe — the media probe run on
one GPU for one codec above the H.264 floor — reports as a readiness check with an agent-owned id
(today `media_probe_gpu<N>_<codec>`; consumers key on fields, never on the id, as for every
check), carrying `source: host_probe` and `observed_at`, and **never `blocks`**. Its effect is on
`capacity.gpus[].codecs`, not on admission: a codec probe that does not pass removes that codec
from that GPU's set and blocks nothing. *(amendment 12 addendum, #311)* When the GPU cannot open
the codec's encoder at all, the check's `status` is `unsupported` (a hardware fact, not a fault);
any other definitive failure of a codec probe is `fail`. No `blocks` scope is added for it; the `blocks` vocabulary above is
unchanged. This sentence exists so a `codec` scope is not added later without a decision.

**RH07 checks (amendment 17, informative).** The check set stays agent-owned: the ids below are
recorded so RH07's tickets and consoles agree on vocabulary, **not** so a consumer can key on them,
and renaming one later needs no amendment. Each uses only the existing statuses, fields and
`blocks` scopes above.

| id | new or existing | what it reports |
|---|---|---|
| `runtime_endpoint` | existing | the Engine API socket the agent found. Its `summary` and `remediation` name the detected engine and socket rather than Docker's alone, and never tell the operator to run Quasar as root. An unreachable or ambiguous socket is `fail` (with the agent-enforced `host` block it already carries), never a fall-back to another engine. **Ambiguous** means only this: `DOCKER_HOST` and `CONTAINER_HOST` are both set and name different endpoints. A single configured or default socket is never ambiguous, even when other engines are installed on the host. |
| `runtime_engine` | new | the engine, its version and engine mode the agent identified (the `register` engine facts in words). `pass` when identified; `warn` when the combination is an experimental or unsupported **engine profile**, naming it. Never `blocks`. |
| `runtime_cdi` | existing | how GPUs reach containers: CDI, or `--gpus` on a rootful Docker engine that reports no CDI. On an NVIDIA host whose engine can inject the GPU by neither, `fail`, naming the missing host preparation. Since the engine's own answer is evidence, on a host where every usable GPU is NVIDIA the one `runtime_cdi` check may carry `blocks` (`host`). |
| `runtime_cdi_gpu<N>` | new | on a **mixed** host (NVIDIA beside another vendor), one check per NVIDIA GPU instead of a blocking `runtime_cdi`: the same meaning for that GPU, and it may carry `blocks` with scope `gpu` and that GPU's `gpu_index`. The other GPUs stay schedulable. `<N>` is the GPU's `capacity.gpus[].index`, as for codec probes. |
| `uinput` | existing | the agent can open `/dev/uinput` for writing. On a rootless engine the fix is host preparation's device rule, never running as root. |
| `input_device_access` | new | the host rule that gives the Quasar user the input devices Quasar creates, and only those, is in effect, so they can be passed into sessions without `mknod`. `fail` names host preparation. It may carry `blocks` (`host`), so a session with dead input is refused rather than started, **only when it rests on evidence**: an input device the agent itself created, observed with the Quasar user's access (or the existing input host probe). A check that only reads rule files is a proxy and carries no `blocks`. |
| `homes_root_writable` | existing | on a rootless engine, writable by the Quasar user, with session files mapped to it. The fix never re-owns files recursively. |
| `engine_restart_on_boot` | new | the engine will start Quasar's containers again at boot. On Podman its boot restart service is enabled (rootful: the system `podman-restart.service`; rootless: the Quasar user's, plus lingering). On rootless Docker the Quasar user's Docker service is enabled and lingering is on. `fail` names the host preparation. `skip` only on rootful Docker, whose system daemon applies restart policies itself. |
| `engine_healthchecks` | new | on Podman, the engine can run container health checks (rootless: a systemd user session for the Quasar user; rootful: systemd as init). `fail` names the fix. `skip` on Docker. |
| `media_reachability` | existing id, **new method** | evidence from **real media-path traffic** replaces the reading of host firewall rules, in every engine mode, and needs no new message. The traffic must **originate off the host** and arrive at one of the host's own ICE candidates: a remote WebRTC peer's connectivity checks, observed during a real session over the existing signaling relay. Traffic the host sends to itself (loopback, its own address, a container on the same host) never crosses the host firewall and proves nothing. `source` is `runtime`. `pass` means a remote peer reached this host; behind a stateful firewall its checks may have been let in as replies to the host's own, so the `summary` must not claim the media port range is open. `fail` only when the remote peer's candidates were received over signaling, ICE ran to failure, and no connectivity check from that peer arrived at any host candidate; it carries the firewall fix for the media port range. A session that ended before ICE finished, or one that connected through any candidate, is inconclusive for `fail`. Before any such session, or when a result is inconclusive, the last definitive result or `unknown`, per the amendment 11 rule above — **never `warn`**. Never `blocks`, as before. |
| `xid_visibility` | existing | an **optional diagnostic**: `skip` under the clarification above when the host keeps the kernel log restricted and the agent was not given access to it. |
| `console_card`, `console_input`, `console_sound`, `console_terminal`, `console_udev`, `console_ddc` | redefined by amendment 19 | console mode's grants for direct display; see "Console checks" below. (Before amendment 19 the console row was `console_display`, `console_audio` and `console_ddc`, for the retired local-display path.) |

**Console checks (amendment 19, informative).** A console session's container is given the
console GPU's card node, the allowed input devices (the whole input directory, with a
device-cgroup rule for the input major so a device plugged in later opens, on an engine that can
apply one), the sound device and the host's udev data; the agent itself holds the console's
virtual terminal.
What the agent cannot grant is a readiness check that names the missing grant, so a
half-configured host explains itself instead of failing a launch. Like every check id these are
the agent's to choose; they are recorded so tickets and consoles agree on vocabulary.

| id | what it reports |
|---|---|
| `console_card` | the agent can pass the console GPU's card node to the console container, and no other process holds DRM master on it (a holder is `fail`, naming it). |
| `console_input` | the allowed input devices, and the input directory, can be passed in, and the agent's user can open them. A rootless engine applies no device-cgroup rule, so there a device plugged in later opens through the host's own access grant alone. |
| `console_sound` | the host's sound device can be passed in. |
| `console_terminal` | the agent can hold the console's virtual terminal in graphics mode for the session's life. |
| `console_udev` | the host's udev data can be passed in, so hotplugged monitors and input devices reach the desktop. The host's udev control socket is deliberately not passed (root in the container could steer the host's udevd through it); the image makes the placeholder libudev looks for. |
| `console_ddc` | monitor power control over DDC, which tells a powered-off monitor from an unplugged one. Optional: `skip` when the host was not prepared to grant the i2c nodes (amendment 17's clarification of `skip`). |

All of them report `skip` while console mode is off for the host, and none carries `blocks`: they
never affect a streamed session, and the agent refuses a console launch itself when a grant is
missing. The default app's ability to run direct is a seventh console check, but the **control
plane** evaluates it, because only the control plane knows the app's `runtime_spec`; it is served
with the console config (`control-api.md` §Console mode), not reported here.

### `heartbeat` — liveness + live utilization
```json
{
  "type": "heartbeat",
  "running_sessions": ["<session_id>"],
  "ts_unix_ms": 1735689600000,
  "gpu_vram": [ { "index": 0, "used_mb": 1840, "free_mb": 30928 } ]
}
```
Sent every `heartbeat_interval_ms`. Updates `hosts.last_heartbeat_at`. `running_sessions` lets
the control plane reconcile its view against the agent's ground truth (detect orphans both ways).
Missing N consecutive heartbeats ⇒ host `offline`, its sessions `failed`, reservations released.
For RH05 idle waiting, an explicit `running_sessions` array is the current
agent's complete list of its live control-plane-managed sessions on this
socket, including local-only console sessions that still have control-plane
session rows. The existing orphan-stop rule in §Reconnection continues to
apply to unknown IDs; their presence blocks idle until confirmed absent,
without treating them as a new class of authorized local session.
The control plane accepts the list into internal `host_idle_inventory` only
when the authenticated connection incarnation matches the pending or complete
journal gate. An absent/null list, stale heartbeat, lost socket or older agent
is unknown for idle status, never an empty list. Assigned, starting and
stopping control-plane rows are counted separately because they may not yet
or no longer appear in this running list. The later executor must recheck
quiescence locally before durable acceptance; the heartbeat alone is advisory.

`gpu_vram` *(NEW, #383, optional, additive)* — a live per-GPU memory sample, `index` matching the
GPU's index in the `capacity` report. `used_mb` / `free_mb` are each **optional**: an omitted or
null value means the agent could not measure that figure, which is materially different from
zero, and the control plane must treat it as unknown rather than as "full". An agent that omits
`gpu_vram` entirely is simply an agent that predates this field.

Sources: AMD reads `<sysfs device>/mem_info_vram_used`; NVIDIA runs one
`nvidia-smi --query-gpu=pci.bus_id,memory.used,memory.free` for all GPUs. On an AMD APU
`mem_info_vram_total` is the BIOS UMA carve-out rather than a real pool, so the reported figures
are honest but not representative of where the workload's memory lives — consumers must not
assume the sample bounds a session's actual usage.

The control plane stores these on `gpus` (`schema.md`) and uses them for the live free-VRAM
admission veto (`control-api.md` §Admission control). Two properties are contractual:

- **The sample is advisory, not a reservation.** Encode slots remain the only race-safe
  reservation. A sample is a point-in-time observation and two launches a second apart see the
  same one.
- **Unknown or stale telemetry must fail open.** A missing field, a missing sample, or a sample
  older than the control plane's freshness window means the veto abstains and encode slots decide
  alone. An agent whose sampler breaks must never be able to strangle its own host.

Sampling must not delay the heartbeat. `nvidia-smi` can block for seconds on a loaded or
Xid-faulted GPU, and a heartbeat stalled past the read deadline marks the host offline and reaps
its sessions — so the agent samples off the control path and attaches whatever result is already
available.

### `session_state` — lifecycle callback (the authoritative progress signal)
```json
{
  "type": "session_state",
  "session_id": "<uuid>",
  "state": "running",
  "detail": "pipeline live; webrtcbin offer ready",
  "error": null
}
```
`state` is one of the **`schema.md` session states** the agent can report:
`starting`, `running`, `stopping`, `stopped`, `failed`. (`pending`/`assigned` are control-plane
states; the agent enters the picture at `starting`.) The control plane writes the `sessions`
row, stamps `started_at`/`ended_at`, and **releases the GPU reservation** when the agent reports
`stopped`/`failed`. `error` is set (string) only with `failed`.

> *(Amendment 46, #749, pre-approved by the operator 2026-10-23: a session that will boot an app container reports its first `running` with detail `app booting`, so no client sees a `running` session before its app has started booting. A session with no app container, a parked session and a console session report `running` with another detail, as before. The JSON above is an example of the latter.)*

> *(first-run-experience §S5, additive, 2026-08-09)* `session_state` may also carry two optional
> fields, both present only on a terminal report that warrants them:
> - **`reason_code`: string** — a machine-readable classification of a terminal failure, an open
>   string. Defined values: `"app_exited_early"` (the app container exited before it ever presented
>   a frame — #463); *(amendment 108)* `"app_never_presented"` and `"answer_rejected"`
>   (`control-api.md` §Session lifecycle fields). *(Amendment 108 erratum, review 2.)* An agent sends `"answer_rejected"` on the
>   `failed` report of a session it fails because it rejected the client's SDP answer or transport
>   parameters (an incompatible codec is one cause); the control plane copies `reason_code` to
>   `sessions.failure_code` in the transaction that writes the `failed`. *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
>   `"library_drive_unavailable"`: the agent could not mount a library drive it was sent. That
>   report also carries **`library_drive`: `{ "id", "reason" }`**, the drive and one enumerated
>   word, *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* and for two of those words `path` (§`session_assign`, `library_drives`, "The failure"). An agent sends this value only on
>   the `failed` report of a session it was sent `library_drives` for. The control plane accepts
>   it only for such a session and only when it commits `failed` for that report; otherwise it
>   discards the value and the payload. When it accepts, it builds the user's text from those
>   two, *(Erratum to amendment 143, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* never from `path`, which only the admin sees, and discards the
>   report's `error`, `detail` and `app_log_tail`
>   (`control-api.md` §Library drives, "At launch"). **Never load-bearing for lifecycle**: state transitions key on `state` alone,
>   never on `reason_code`. *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation: one exception, "Amendment 123" below.)*
>   *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
>   Also defined: `"client_never_connected"`, on the `failed` report of the idle reap of a session
>   no client's media transport ever connected to (`control-api.md` §Session lifecycle fields,
>   "`idle_timeout` on a session no client attached to").
> - **`app_log_tail`: string** — the app container's own captured log tail, newline-joined,
>   oldest first, bounded to roughly the last 100 lines. Captured continuously while the
>   container ran, because app containers run `--rm` and the daemon has already discarded the
>   lines by the time anyone looks otherwise — this is the only surviving copy of the decisive
>   output (e.g. "Steam needs to be online to update").
>
> *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* With `library_drive` there are three, and it is
> omitted on every other report in the same way.
>
> Both are omitted (not `null`) on every other report and on every pre-amendment agent — an older
> control plane simply never sees the keys. See `schema.md` `sessions.failure_code` /
> `sessions.app_log_tail` for the stored form (the wire spells the classification `reason_code`;
> the column is `failure_code`).

> **RH05 #344 — initial Steam managed-home seed evidence.** A capable agent
> may add `home_seed` to a second `session_state{state:"starting"}` report
> immediately after the initial app launch has finished its pre-launch home
> provision decision. The runner's first `starting` report precedes
> provisioning and has no `home_seed`; the provision result report follows it
> before `running` or any swap callback:
> `{"mode":"reflink"|"copy"|"cold"|"existing","reason":"<code>"}`.
> `reflink` means a forced reflink clone actually completed; `copy` means a
> full copy completed and has **no reflink storage saving**. Both require
> `reason:"seeded"`, an authorized matching published template, and an absent
> or empty unambiguous managed home. `existing` requires
> `reason:"existing_home"` and means a nonempty managed home was preserved.
> `cold` means no template content was installed and ordinary launch can
> continue. Its reason is one of `template_unavailable`, `source_disabled`,
> `host_templates_disabled`, `host_setting_invalid`, `policy_unavailable`,
> `storage_unavailable`, `clone_failed`, or `policy_changed`. The field is
> scoped to the official adopted `steam` image with one identifiable managed
> home mount; non-Steam apps, zero/ambiguous managed-home mounts and
> pre-provision terminal failures omit it. Ambiguity never licenses creation
> or rewriting an uncertain home or a claim of a cold outcome. For a cold
> report, the agent must prove the destination is an absent/empty safe new
> home and that optional seeding installed no content. A failed clone may
> report `cold/clone_failed` only after partial content is removed and the
> destination is proven empty. Unproven cleanup fails the launch safely and
> omits the field. `storage_unavailable` is permitted only when the home
> destination is safe and empty but optional template storage is unavailable;
> inability to provision the home destination itself omits the field and
> follows the existing launch failure path. The field is absent for swaps and
> describes the **initial launch only**, even if a later swap changes the app.
>
> Classification precedence: determine one safe managed-home mount and inspect
> it first. A nonempty existing home reports `existing/existing_home` regardless
> of policy or template state. For a new empty home, source disabled wins over
> host permission; malformed host permission wins over a disabled permission;
> missing/revoked policy (`policy_unavailable`) wins over template/storage
> absence; an authorized but missing/incompatible template reports
> `template_unavailable`. After a clone starts, `policy_changed` or
> `clone_failed` describes the abort only when safe empty cleanup is proven.
> No reason reveals a path or free text.
>
> No path, user identifier, image reference, command output, or free-text
> reason is sent. The field is observational: it proves neither app
> presentation nor image/host readiness or home-claim materialization.
> Identical reports may be repeated on reconnect. Older agents omit it and
> retain ordinary launch behavior; an older control plane ignores the optional
> field. A report with no field does not imply a cold launch.

> **Amendment 39 — `runtime_held` and `launch_progress` (#759).** *(Approved in principle by the
> operator 2026-10-18; text reviewed before landing.)* Two optional fields, sent only by an agent
> that advertised `parked_sessions_v1` (§`register`) and omitted on every other report. An older
> control plane ignores both.
> - **`runtime_held: true`** rides on the `stopped` report (`detail: "game exited"`) of a play
>   session that ended because its Steam game exited while the launch helper was attached, when
>   the agent keeps that session's runtime: the Steam container, compositor, encode and WebRTC
>   tail. The runtime waits for a `session_assign` that adopts it (§`session_assign`,
>   `adopt_session_id`). The agent holds a runtime only for a `stream_only` session whose
>   `session_assign` carried `kind`. A control plane that predates this amendment never sends
>   `kind`, nor does one with `steam_warm_enabled` off, so those sessions end exactly as before.
>   - The agent sends no `stopping` for that session before this report: the session goes from
>     `running` to `stopped` in this one report (the old viewer's `bye` still goes first). A
>     `stopping` before it always means the control plane asked for the stop.
>   - The session itself has ended. The report is an ordinary `stopped`: the control plane ends
>     the row and its reservation as for any `stopped`.
>   - A held runtime is not a session. It is not listed in `heartbeat.running_sessions` and has no
>     idle reap, and its old viewer's peer connections closing ends nothing.
>   - The agent releases it (tears it down as it tears down a stopped session; the app container
>     gets its normal stop window) at once on a `session_stop` for the ended id, and by itself 30 s
>     after the report if no `session_assign` adopting it has arrived. A release sends no further
>     report, because the id is already `stopped`, with one exception: the RH05 terminal proof.
>   - The `runtime_held` report is not RH05 terminal proof (§`register`,
>     `terminal_home_cleanup_v1`), because the runtime's source container is still running when
>     it is sent. An agent that advertised `terminal_home_cleanup_v1` sends that proof once a
>     release's cleanup is verified: one qualified terminal `session_state{stopped}` for the ended
>     id, as for any session it holds.
>   - The `runtime_held` report does not retire the id. The agent retires it, and sends its
>     qualified terminal, only once a release's cleanup is verified. An adopted id counts as live
>     while its runtime lives on under the adopting session: a `session_stop` for it touches
>     nothing and is answered with no terminal. It is retired with that runtime's last session; a
>     later `session_stop` for it is answered with the qualified terminal, as for any retired id.
> - **`launch_progress: {"step":"shaders","percent":42}`** rides on
>   `session_state{state:"running", detail:"app booting"}` while Steam processes the target game's
>   Vulkan shaders. `step` is `"shaders"`, the only value. `percent` is an integer from 0 to 100:
>   Steam's own figure, as the launch helper read it from Steam's shader log. The agent sends it
>   when the value changes, at most once a second, and only while the app is booting: after
>   `app booting` and before `app presented`, including the boot that follows an in-place swap
>   (§`session_swap_app`). It comes from inside the app container, which untrusted game code
>   shares, so it is a hint for display only and never a lifecycle input. A report without it
>   does not clear it; `app presented` does (`control-api.md` §Warm Steam, "Shader progress").

> **Amendment 108 — `end_reason` and `swap_id` (accreleus/quasar-protocol#87).** Two optional
> fields, sent only on a connection where `session_lifecycle_v1` was advertised and echoed
> (§`register`), omitted on every other report. An older control plane never echoes, so never sees
> them.
> - **`end_reason`: string** on the report that ends the session as the agent saw it: the first
>   `stopping` the agent sends by itself, or the terminal `stopped`/`failed` when it sends no
>   `stopping`. One of the agent's subset of `control-api.md` §Session lifecycle fields:
>   `launch_failed`, `signaling_failed`, `stream_unsustainable`, `game_exited`, `app_exited`,
>   `idle_timeout`, `client_disconnected`, `agent_restarted`, `other`. Omitted when the agent is
>   answering a `session_stop` (the control plane already wrote its reason). The control plane
>   keeps the first reason it recorded; a later one is ignored. Like `reason_code`, never
>   load-bearing for lifecycle.
>   *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation: one exception, the row's `end_reason` is read together with
>   `reason_code` for one transition, "Amendment 123" below.)*
>   *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
>   The idle reap of a session no client's media transport ever connected to sends no `stopping`:
>   its `failed`, sent once the session is torn down, carries `end_reason: idle_timeout`
>   (`control-api.md` §Session lifecycle fields, "`idle_timeout` on a session no client attached
>   to"). Every other idle reap sends `stopping` first, as before.
>   *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1862: the sentence "sends no `stopping`" above is
>   amended. It holds on a connection without `idle_reap_stopping_v1`. With it, this reap sends
>   `stopping` first too: "Amendment 123" below.)*
> - **`swap_id`: string (uuid)** on every report of a swap's progress or resolution: `swapping`,
>   the success report, `swap failed; rolled back`, and a `failed` or ending report caused by the
>   swap. It echoes the `swap_id` of the `session_swap_app` being reported.
>   *(Amendment 108 erratum, review 2.)* On such a connection:
>   - **The success report is `session_state{state:"running", detail:"swap complete"}`** carrying
>     the `swap_id`, for a container swap as for an in-place one. It is the only report that commits
>     a swap. `app booting` and `app presented` are never a swap resolution, even when the agent
>     sends them before `swap complete`.
>   - The control plane applies a stamped resolution only when its `swap_id` is the session's
>     **in-progress** swap (`last_swap.outcome = "in_progress"`), compared and changed in the one
>     write that resolves it. A resolution naming any other swap, a duplicate of one already
>     resolved, and an unstamped resolution are dropped and counted; none changes the session.
>   - A refusal (`ack{ok:false}`) is correlated by its command `id` to the `swap_id` the control
>     plane sent with it, and resolves that swap `rejected` by the same compare. The control plane
>     holds that correlation in memory; after a control-plane restart the unresolved swap is ended by
>     the sweep as before.
>
>   - **Lifecycle reports are never dropped.** The compare decides only whether a report changes
>     the swap (`last_swap`, `generation`, `app_id`). A `stopping`, `stopped` or `failed` report
>     always drives the session's state as any such report does, even after the swap it names was
>     already resolved (an in-place swap that cannot launch B sends `stopping` then `stopped`: the
>     first resolves the swap `other`, the second ends the session).
>   - **The resolution mode follows the dispatch.** A swap sent with a `swap_id` resolves only by a
>     report stamped with it (or its refusal `ack`); an unstamped report never resolves it, even
>     on a later connection without the capability. If no stamped resolution arrives, the
>     unresolved-swap sweep ends it as before. A swap sent without a `swap_id` (a connection
>     without the capability) resolves by unstamped reports as before.
>
>   On a connection without the capability nothing else changes.

> **Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation — the never-connected idle reap reports `stopping`
> (accreleus/quasar#1862).** *Additive: one capability (§`register`) and one report, which an
> agent already sends for every other idle reap. No new field or value.* It amends one sentence
> of the erratum to amendment 117 above ("The idle reap of a session no client's media transport
> ever connected to sends no `stopping`"): that sentence now holds only on a connection without
> the capability. The reason for it is unchanged there: a control plane without the capability
> stores a `failed` that follows a `stopping` as `stopped`.
>
> On a connection where `idle_reap_stopping_v1` was advertised and echoed, an agent that decides
> the idle reap of a session no client's media transport ever connected to sends, in this order:
> 1. `session_state` with `state: "stopping"` and `end_reason: "idle_timeout"`, at once, before it
>    tears anything down. `detail` is free text as on any `stopping`; no `error`, no
>    `reason_code`.
> 2. No other `session_state` for the session while it tears it down (the app's stop window and a
>    cloud sync at exit included). Metrics, lifecycle snapshots and trace events continue as for
>    any stopping session.
> 3. The `failed` of the erratum, unchanged: `error: "idle: transport never established"`,
>    `reason_code: "client_never_connected"`, and the RH05 terminal proof where the agent sends
>    one. It may repeat `end_reason: "idle_timeout"`; the control plane keeps the first.
>
> The agent sends the `stopping` only on a connection that echoed the capability. On one without
> the echo it sends none and the `failed` alone follows. A `stopping` raised while the agent holds
> no connection waits for the next one and follows the same rule there, so it can reach the control
> plane after the teardown began; the `failed` still follows it.
> The `failed` is the same report either way; what a reconnect between
> the two reports does to the row is in `control-api.md` §Session lifecycle fields ("The agent's
> connection ends during the teardown"). Every other report is unchanged: the idle reap of a
> session that streamed sends `stopping`, then a `failed` with no `reason_code`; a held game
> exit sends no `stopping`.
>
> **The `stopping` carries no `error` and no `reason_code`.** Both stay on the `failed` alone:
> "`error` is set (string) only with `failed`" and `reason_code` is "present only on a terminal
> report" (above), and `schema.md` keeps `sessions.failure_code` "NULL ... for every non-failed
> session". So the control plane has the code and the text only from the `failed`.
>
> **A `session_stop` during this teardown changes nothing.** The control plane sends one when a
> client stops the session (`DELETE /v1/sessions/{id}`) or when it repeats a stop. The agent acks
> it, as it acks a repeated stop of any session it is already tearing down, and still sends the
> `failed` with `reason_code: "client_never_connected"`, not a `stopped`. A `session_stop` that
> arrives before the agent decides the reap is an ordinary stop: the agent sends no idle-reap
> report at all.
>
> **`reason_code` and the row's `end_reason` are read for this one transition.** The rule above,
> "state transitions key on `state` alone, never on `reason_code`", gets one exception: the
> control plane stores this `failed` as `failed` although the row is `stopping`, and tells it
> from every other `failed` on a `stopping` row by `reason_code: "client_never_connected"`
> together with the row's `end_reason` (`control-api.md` §Session lifecycle fields, "With
> `idle_reap_stopping_v1`"). No other transition reads either.

### `session_lifecycle` — the agent's lifecycle snapshot of one session (amendment 108)
> *Additive amendment (accreleus/quasar-protocol#87, signed off 2026-12-08). A new upstream
> message, sent only on a connection where `session_lifecycle_v1` was advertised and echoed
> (§`register`). Fire-and-forget like `session_metrics` (no `ack`). It carries no session-state
> authority: `session_state` remains the only progress signal.*

```json
{
  "type": "session_lifecycle",
  "session_id": "<uuid>",
  "swap_id": null,
  "revealed": true,
  "reveal_reason": "app_drawn",
  "needs_user": null,
  "app_launch_state": "game_running",
  "app_boot_timeout_s": 300,
  "reveal_cap_s": 180
}
```
A **full snapshot**, never a delta: every key is always present, and each message replaces the
previous one whole.
- **`swap_id`** — the stamp: the `swap_id` of the last `session_swap_app` the agent **received**
  for this session; `null` before any. The control plane uses it, and only it, to tell which
  generation the snapshot describes (`control-api.md` §Session lifecycle fields, "Swap fencing"):
  while a swap is in flight its snapshots carry the new stamp, which the control plane drops, so
  nothing the agent reports mid-swap reaches the session read.
- **`revealed`** / **`reveal_reason`** — whether the agent lets the current generation be shown,
  and why: `app_drawn`, `needs_user`, `reveal_cap`, `swap_budget`, `no_launch_helper`, `other`;
  `reveal_reason` is `null` exactly when `revealed` is `false`. Once `true` for a generation it
  stays `true` until the next swap completes; the first snapshot of a new generation (case 3
  below) starts at `false`.
- **`needs_user`** — `null` or `{ "reason": "sign_in" | "steam_guard" | "cloud_conflict" | "eula" |
  "install" | "other" }` while the launch waits on the user inside the stream. Cleared (`null`) by
  the next snapshot once it no longer applies.
- **`app_launch_state`** — as `session_metrics.app_launch_state` (the normative enum), or `null`
  when the app image reports none.
- **`app_boot_timeout_s`** / **`reveal_cap_s`** — the agent's boot budget and reveal cap that apply
  to the current generation, in seconds; `null` when off or not applicable.

**When it is sent:**
1. whenever any value above changes;
2. after every registration, once for each session the agent holds;
3. after a swap completes (after its success report on the same connection, so the control plane
   has committed it): a fresh snapshot for the new generation, `revealed: false` until the new app
   may be shown;
4. after a swap is rolled back, or the agent refuses one (`ack{ok:false}`): the stamp reverts to the
   last **committed** `swap_id` (`null` if none) and the agent resends the snapshot of the app it
   still runs.

Untrusted parts: `needs_user`, `app_launch_state` and the reveal come partly from inside the app
container, which game code shares, so they are display hints, never access control.

**Control-plane handling.** A snapshot is accepted only from the current authenticated connection
of the session's assigned host, and stored whole together with that connection's epoch. It is
accepted **by `swap_id` alone**: the stamp must equal the committed `swap_id` (`null` before the
first committed swap). A snapshot stamped with an in-flight swap, or with anything else, is dropped
and counted, never stored, so a snapshot taken during a swap can never become valid when that swap
commits. No counter or timestamp is compared. A stored snapshot derives as absent when its stamp is
not the committed `swap_id` or when the connection that wrote it is no longer the host's current
one (until the reconnected agent resends, case 2 above). A snapshot for a terminal session, or for
one the agent's host does not hold, is dropped.

An agent that restarted and can no longer tell which swap a surviving session last received sends
no snapshot for it; that session's reveal then follows the control plane's backstop
(`control-api.md` §Session lifecycle fields, "Reveal backstop") until its next swap.

### `media_client` — a WebTransport client attached to a session, or left it (amendment 121, accreleus/quasar#1867)
> **Amendment 121, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation.** *Additive. A new upstream message, sent only on a
> connection where `media_client_v1` was advertised and echoed (§`register`). Fire-and-forget (no
> `ack`). It carries no session-state authority and changes nothing about the session: it only
> feeds `attachment` on the session read (`control-api.md` §`attachment`).*

```json
{
  "type": "media_client",
  "session_id": "<uuid>",
  "transport": "webtransport",
  "state": "attached",
  "token_hash": "<hex sha-256>"
}
```
- **`transport`** — always `"webtransport"`. A WebRTC client is not reported: the control plane
  holds its signaling socket and sees it attach and leave itself.
- **`state`** — `"attached"` or `"detached"`.
- **`token_hash`** — the hash of the transport token a connection's `hello` redeemed: the
  `wt_token_hash` the control plane gave the agent (`session_assign`, `session_transport_token`),
  lowercase hex. It names the connection. Required on `attached`, and on a `detached` that ends
  a connection, which says by it which `attached` it ends. Omitted on a `detached` that reports
  a session with no client (cases 1 and 4).

**When it is sent:**
1. `detached` with no `token_hash`, once for each WebTransport session the agent is assigned
   (`session_assign`), one it cannot serve included, after the `ack` and before any `attached`
   for it: no client has attached. No latency is promised: the session reads `null` until it
   arrives.
2. `attached`, once, when the agent accepts a `hello` (`transport-webtransport.md` §Hello), in the
   step that spends the token. A `hello` that takes the session over from another connection
   (§Takeover there) is an `attached` like any other.
3. `detached` with that connection's `token_hash`, once, when a connection whose `hello` was
   accepted ends, whatever ended it: the client closed it, it went quiet, a takeover displaced
   it, a rebuild sent it away.
4. after every registration: exactly one message for each live WebTransport session the agent
   holds, one it cannot serve included. `attached` with the `token_hash` of the session's
   client, or `detached` with no `token_hash` for a session with no client. The session's client
   is the connection of the last `hello` accepted, until that connection ends. A connection it
   displaced is never the client again: when the newest has ended and a displaced one is still
   closing, the session has no client. The control plane knows nothing of a session on a new
   connection until this message (below), and a message this one covers is not sent after it.

For one session the agent sends these in the order the events happened, so a takeover reads
`attached` (the new connection) then `detached` (the displaced one). It sends each promptly. A
session that has ended owes no `detached`: the control plane forgets a session's client with the
session.

**Control-plane handling.** A `media_client` is accepted only from the current authenticated
connection of the session's assigned host, by the check §Signaling relay applies to an agent's
`signaling`; one for a session that host does not own is dropped. It is also dropped when
`transport` or `state` is a value the control plane does not know, when an `attached` has no
`token_hash`, when a `token_hash` is not 64 lowercase hex digits, and when the session is not
`assigned`, `starting` or `running`, is parked, or was not assigned `transport: "webtransport"`.

For each WebTransport session the control plane keeps what the host's reports on its **current**
agent connection last said: nothing yet, no client, or one client (its `token_hash`).
- `attached` — that client is the session's client.
- `detached` with a `token_hash` — no client, only when that `token_hash` is the kept client's.
  Any other changes nothing: a session with nothing kept stays "nothing yet", and a displaced
  connection's `detached` that arrives after the new connection's `attached` never clears the new
  one.
- `detached` with no `token_hash` — no client.

A repeat of what is kept changes nothing. While nothing is kept for a session on the host's
current connection the control plane knows nothing of its client, and the session read says so
(`attached: null`). A session leaves "nothing yet" only by an `attached` or a `detached` with no
`token_hash`; from then on the read says what is kept. An `attached` whose device the control
plane fails to look up (its own storage failed) puts the session back to "nothing yet": the client
kept before it is no longer the session's. A `detached` with no `token_hash` that the control
plane cannot check for the same reason is dropped.

That record is held in memory, with the agent connection that reported it. When a host's agent
connection ends, every session of that host is back to "nothing yet", and the agent's messages
after its next registration (case 4) say again where each one stands. A control-plane restart is
the same case: every agent reconnects and reports.

`token_hash` is used for one thing: to find the device the token was minted under (`schema.md`
`session_tokens.device_id`). An `attached` whose hash matches no transport token of that session is
still an attach, under no device. **`token_hash` is never serialized to any client**, on any route.

### `ack` — reply to a downstream command
```json
{ "type": "ack", "id": "<command-id>", "ok": true, "error": null }
```
`ok:false` with `error` means the agent rejected/failed the command (e.g. cannot satisfy the
launch spec). The control plane then transitions the session to `failed` and releases the
reservation. An `ack` only confirms *receipt/acceptance*; actual progress comes via
`session_state`.

### `session_metrics` — per-session telemetry (P4-01)
> *Additive, observability amendment. A new upstream message; it changes no existing
> message shape, and the control plane that predates it simply ignores an unknown `type`.
> It is **fire-and-forget like `heartbeat`** (no `ack`), and carries **no** session-state
> authority — `session_state` remains the only progress signal. Telemetry is observability,
> never access control.*

Emitted by the agent **once per `running` session, on the `heartbeat_interval_ms` cadence**,
carrying only **host-observable** numbers from the GStreamer pipeline. (The browser's own
`getStats()` telemetry does **not** travel through the agent — the client posts it straight
to the control plane, `control-api.md` `POST /v1/sessions/{id}/stats`. The two sources are
kept distinct and reconciled in `session_metrics.source`, `schema.md`.)
```json
{
  "type": "session_metrics",
  "session_id": "<uuid>",
  "ts_unix_ms": 1735689600000,
  "window_ms": 5000,
  "fps": 59.8,
  "bitrate_kbps": 14820,
  "encode_ms": 4.6,
  "encode_ms_p50": 4.4,
  "encode_ms_p95": 5.2,
  "source_fps": 60.0,
  "compositor_fps": 60.0,
  "compositor_pts_delta_p50_ms": 16.67,
  "compositor_pts_delta_p95_ms": 16.72,
  "interpipe_queue_level_max": 1,
  "interpipe_queue_dwell_p50_ms": 0.08,
  "interpipe_queue_dwell_p95_ms": 0.16,
  "interpipe_queue_drops": 0,
  "rtp_fps": 60.0,
  "rtp_bitrate_kbps": 15040,
  "frames_encoded": 299,
  "frames_dropped": 1,
  "app_launch_state": "game_running",
  "bytes_used": 123456789,
  "render_width": 1280,
  "render_height": 720,
  "ui_scale": 1.5
}
```
- **Lightweight fields (always present):** realized `fps`, actual `bitrate_kbps`, mean
  `encode_ms` over the window (from the encode pad-probe FIFO — *timing only*, no overlay
  write), `frames_encoded`, `frames_dropped`. `window_ms` is the aggregation period — it
  **equals the emit cadence** (`heartbeat_interval_ms`) so windows are contiguous and
  non-overlapping. These are the always-on signal the design promised — collectible with **no
  overlay stamping**, so the default hot path is unchanged (the Phase-0 invariant; see `P4-03`).
  The exact `metrics` JSONB keys are enumerated in `schema.md`'s field dictionary — implementers
  use those names verbatim. Browser-side capture-to-display telemetry uses RVFC `captureTime`
  when available; it is not strict abs-capture-time RTP-extension evidence until the browser
  records SDP/RTP wire proof (`control-api.md`). No host-side overlay is used.
- **Correlated stage-budget fields (Wave 4.1):** `source_fps` is the delta-sampled cadence of
  new buffers committed by the mapped fullscreen application's top-level Wayland surface;
  `compositor_fps` and compositor PTS-delta p50/p95 measure frames emitted by
  `waylanddisplaysrc` before caps normalization and interpipe. Cursor, popup, subsurface, and
  configure-only commits do not increment `source_fps`. Maximum interpipe queue level, queue dwell p50/p95 and drop count; encode-time
  p50/p95; and RTP access-unit fps plus wire bitrate. Optional percentile fields are omitted
  in an empty window. Counters and maxima are per-window, bounded, and observational only.
- **The field dictionary of record is `docs/session-trace/metrics.json` in the quasar repo — the
  *metric manifest*.** Every key of this message is listed there with its unit, the clock its
  value sits on (`host_monotonic`, `gst_pts`, …), the window it summarises, the estimator that
  produced it and the key carrying its sample count. Three traps this message carries that no key
  name reveals, all now written down there: `compositor_pts_delta_p50_ms`/`_p95_ms` are **nominal**
  PTS spacing off the shared pipeline clock (a flat ~16.668 ms at 60 fps however badly the realized
  cadence jitters — `probe_compositor_frame_interval_p95_ms` is the realized one);
  `frames_dropped` here is **encoder-side**, detected by a 500 ms pending-FIFO timeout because no
  hardware or software H.264 encoder exposes a dropped-frame property, and shares its name with a
  completely different client-side key; and `window_ms` and `bytes_used` travel on this message but
  are **not written into the stored `metrics` JSONB** at all. Keys documented in this section that
  no agent has ever emitted are named as such in the manifest rather than left to look absent.
  *(Amendment 39, #759: this named `app_launch_state` as specified and implemented nowhere. Agents
  have emitted it since quasar#731; see the key below.)*
- **`app_launch_state`** *(optional string)* — coarse in-container application launch
  state, when the app image reports one:
  `"starting" | "client_only" | "game_running" | "game_exited"`.
  `starting`: the app container is up but the application has not finished its own
  startup. `client_only`: an intermediary client (e.g. the Steam client) is up but the
  target title is not running. `game_running`: the target title is running (and, where
  the image can tell, foreground). `game_exited`: the target title ran and has exited.
  **Omitted entirely** when the image does not report launch state — absence means
  *unknown*, and consumers MUST treat absence and `"unknown"`-like values identically
  (fall back to transport-level readiness). It is a **hint and a metric, never a
  session-state authority and never access control**: `session_state` remains the only
  progress signal, and a session MUST function identically if the field never appears.
  Detection is best-effort by construction (launcher-shim titles, out-of-tree
  executables, and client quirks produce false negatives); consumers MUST NOT fail a
  session on its value. An unrecognized value is treated as absent, not an error.
  *(Amendment 39, #759, approved in principle by the operator 2026-10-18; text reviewed before
  landing.)* Emitted since quasar#731 for a session whose app container runs the in-container
  launch helper (a derived Steam tile), in every sample once the helper has reported. The control
  plane does not store this key: its stored `metrics` object omits it. It keeps the
  `app.launch_state` trace event (§`session_trace_event`) as a `session_trace_events` row instead.
  *(Amendment 108:)* it also holds the last sample's value in memory, as the session read's
  fallback when there is no valid `session_lifecycle` snapshot (lost on a control-plane restart).
- **`bytes_used`** *(optional, P5-03)* — last reported managed-home usage in bytes: the
  agent's post-session measurement of the session's home directory (the `local` driver
  measures the host path under the effective `QUASAR_HOME_ROOT`; `volume`-driver usage is
  measured the same way via the mounted path). Emitted **once**, in the pre-terminal sample
  just before the session goes `stopped`, and omitted from every other sample and whenever
  the effective home root is empty. The control plane updates `user_homes.bytes_used` on
  receipt (`schema.md`); freshness is **advisory** — a quota, if ever added, is enforced
  against the last report, and storage usage is visibility-only today (`control-api.md`).
  *Documented here as doc-drift repair: this field has been on the wire since P5-03; no
  wire change.*
- **`render_width` / `render_height` / `ui_scale`** *(optional, session-display-update)* — the
  compositor's **current** app-facing `wl_output` logical mode and `preferred_scale`, present
  **only when non-default**, i.e. render size ≠ the session's pinned stream size, or
  `ui_scale ≠ 1.0` — same omit-when-default convention as the other optional correlated fields
  above. Set by `session_assign` (default = stream size / `1.0`) and moved only by
  `session_display_update` (§`session_display_update`). **These fields are the ONLY
  authoritative readback of the live render resolution / UI scale** — neither value lives in
  `session_state`, the `Session` resource, or the `sessions` table (both are agent-held,
  ephemeral state); a consumer that wants to know the current render size or UI scale reads the
  latest `session_metrics` sample, or otherwise trusts its own last-acked value. *(Amendment 84,
  accreleus/quasar#996: the control plane caches the last-known values from these samples and
  serves them on the `Session` resource as `stream.render_width` / `render_height` / `ui_scale`;
  the samples stay the authority. No wire change here.)*
- **`stream_width` / `stream_height`** *(optional, session-display-stream, approved 2026-08-16)* — the
  encoder's **current** external/streamed size, present **only when non-default**, i.e. ≠ the
  session's launch size — same omit-when-default convention as `render_width`/`render_height`
  above. Set by `session_assign` (default = launch size) and moved only by
  `session_display_update`'s `stream_width`/`stream_height` (§`session_display_update`). This is
  the **authoritative** readback the control plane's `Session.stream.external_width`/
  `external_height` in-memory cache is populated from (`control-api.md`); the cache is a
  convenience, this sample is the source of truth.
- **`external_resize_supported`** *(bool, session-display-stream, approved 2026-08-16)* — whether this session's
  encoder can live-resize the stream at all. **Always present from a capable agent** (unlike the
  omit-when-default fields above, this one is a capability flag, not a value that has a default to
  omit); **absent from an older agent**, which a consumer treats as *unknown*, not `false`.
  Readback surfaces as `Session.stream.external_resize_supported` (`control-api.md`).
- **`ladder_speed_bias`** *(int, optional)* — the SPT-08 ladder's current encoder
  speed-bias rung (0 = the session's configured quality posture). **Present only when
  non-zero**; absent means the baseline posture, never "unknown". Signal-only for the
  control plane: nothing server-side reacts to it.
- **`ladder_res_rung`** *(int, optional)* — the ladder's current EXTERNAL
  resolution rung index into the session's aspect family (`0` = the launch size).
  **Present only when non-zero.** The rung's realized pixel size is still reported by
  `stream_width`/`stream_height`; this is the ladder's own index, which is what makes a
  step distinguishable from a manual PATCH landing on the same size.
- **`external_owner`** *(string, optional, `"auto" | "pinned"`)* — who currently
  owns the external size. `"auto"` = the ABR ladder may move it; `"pinned"` = a user or
  admin set it via `PATCH /v1/sessions/{id}/display` and the ladder will not move it.
  **Present only alongside `stream_width`/`stream_height`** (at the launch size there is
  nothing to own). An agent that omits it on a non-default size is pre-ladder: treat the
  size as `"pinned"`, since only a manual PATCH could have moved it.
- **(approved 2026-08-16) `ladder_fps`** *(int, optional)* — the ladder's realized target
  frame rate when the fps rung has stepped below the session's launch fps. **Present only
  when below the launch fps.** Emitted since the fps rung shipped (2026-08-17); absent on
  hosts where the rung is disabled or inert.
- **`console_mode`** *(object, optional, console-mode-switch amendment, approved by the
  owner 2026-10-03, #445)* — `{"width", "height", "refresh_millihz"}`, the **physical
  display mode a local console session's display runs at**, as the DRM mode names it
  (`refresh_millihz` is the exact timing, `143981`, not the whole-hertz pipeline rate).
  **Present in every window once the agent knows it** — a `local_only` console with a
  connected display knows it from launch — and **absent on a streamed session**, which has
  no local display; absence therefore means "not a local console", never "unknown".
  Moves when the app running in the session picks another mode in its own display
  settings: the agent moves the monitor and the compositor to it without restarting the
  app, and the next sample reports the new mode. Readback surfaces as
  `Session.stream.console_mode` (`control-api.md`); `session_assign.stream` keeps the launch
  mode and never changes. The host side needs no new downstream message: the request
  reaches the agent from inside the session (the compositor's `wlr-output-management`), so
  this is the whole wire delta. *(Amendment 19)* Under direct display the desktop sets the mode
  itself and the agent moves nothing: `console_mode` is the console connector's current mode,
  read by the agent and reported as a read-only fact, with the same presence rule.
- **(approved 2026-08-17) `abr_floor_kbps`** *(number, optional)* — the ABR governor's
  **current** lower bound in kbit/s, when the adaptation ladder has moved it off the floor
  the session launched with. **Present only when ≠ the launch floor**; absent therefore
  means "the floor this session launched with", never "unknown" — the same
  omit-when-default convention as `ladder_fps` above. The companion to
  `abr_setpoint_kbps`: without it a consumer cannot tell a setpoint that was *chosen* from
  one that is *pinned at the floor*, because since the floor-follows-rung amendment the
  floor is not a session constant. *(Amendment 75, accreleus/quasar#1375, 2026-11-14.)* The
  control plane's stream-health evaluation (AS10-06) judges `abr_setpoint_kbps` against this
  floor when a sample carries it, and against the resolved rung's `abr_floor_kbps`
  (`sessions.stream_profile_id`) when it is absent; a change of this floor between samples
  restarts the below-floor clock. It is also stored verbatim into the metrics JSONB for the
  diagnostic bundle and soak reports.
- **`abr_link_rate_kbps`** *(number, optional; amendment 79, accreleus/quasar#1434,
  2026-11-16)* — the ABR governor's **unclamped link rate** in kbit/s at drain time: what the
  receiver reports show the link carrying, before the floor clamps it into the setpoint. A level,
  like `abr_setpoint_kbps`. **Present only while the governor runs its per-report loop** (a
  WebTransport session in `smooth`); absent otherwise, and from an older agent, meaning "not
  measured", never zero. When a sample carries it, the control plane's stream-health evaluation
  judges **this rate** against the floor instead of `abr_setpoint_kbps`, with the same
  comparison: a sample is below the floor when the value is **at or below** it (the floor being
  the sample's `abr_floor_kbps`, or the resolved rung's when the sample has none, amendment 75).
  The setpoint cannot go under the floor, so a session pinned there was always "at or below";
  the unclamped rate is above the floor whenever the link carries more. So a session held at the
  lowest rung's floor on a link that carries more is not ended, and one whose link carries the
  floor or less is ended after the same 3 minutes. A sample without it is judged on
  `abr_setpoint_kbps` as before. Stored verbatim into the metrics JSONB.
- **`wt_fec_overhead_pct`** / **`wt_fec_kbps`** *(number, optional; amendment 85,
  accreleus/quasar#1302, 2026-11-16)* — the FEC repair the agent sent in the window
  (`transport-webtransport.md` §FEC): repair datagram payload bytes as a percent of the video
  payload bytes sent in the same window, and as a rate in kbit/s. **Present in every window of a
  WebTransport session whose `hello_ack.fec` named a scheme**, `0` for a window that sent no
  repair; absent otherwise (WebRTC, FEC not negotiated, an older agent), meaning "no FEC", never
  zero. Signal-only for the control plane. Stored verbatim into the metrics JSONB.
- **`encoder_forced_keyframes`** *(integer, optional; Amendment 113, accreleus/quasar#1694, #1446, #1755, additive, signed off 2026-12-14 (delegated sign-off, reported to the owner))* — cumulative for the
  session: keyframes the encoder produced off its GOP schedule (the encoder's own, counted from its last keyframe), whatever asked for them (a client's
  keyframe request, a bitrate write on an encoder that restarts its GOP on one, a resolution step).
  A keyframe due on the schedule is not counted, even when a request arrived for it. Absent on an
  encoder that cannot tell the two apart, on a PyroWave session (every frame is intra), and on an older agent, meaning "not measured", never zero.
  Signal-only for the control plane. Stored verbatim into the metrics JSONB (a cumulative
  metric-manifest entry, source agent); a control plane that predates it drops it.
- **(approved 2026-08-19) host-stage latency probe keys** — eleven optional numeric
  fields, emitted only while the node-agent's host-stage latency probe is enabled
  (`QUASAR_LATENCY_PROBE=1`, or the `latency_probe` host setting — Live class). All
  values are milliseconds on the host monotonic clock, aggregated over `window_ms`.
  The nine stage keys are absent when the probe is off **and** absent for any window in
  which that stage collected no sample — absent means "not measured", never zero (the
  `abr_floor_kbps` convention):
  - **`probe_capture_to_enc_in_p50_ms`** / **`probe_capture_to_enc_in_p95_ms`** — per-frame
    elapsed from the compositor element's src pad push to the encoder's sink pad,
    correlated on buffer PTS (interpipe boundary + leaky queue + GPU convert/scale).
  - **`probe_enc_out_to_send_p50_ms`** / **`probe_enc_out_to_send_p95_ms`** — encoder src
    pad to that frame's access unit leaving the post-`rtpbin` egress seam (immediately
    before SRTP). Differs from `probe_pay_to_send_*` by the parser + payloader cost.
  - **`probe_pay_to_send_p50_ms`** / **`probe_pay_to_send_p95_ms`** — first RTP packet of
    an access unit at the payloader to that access unit's marker packet at the egress
    seam (RTP session processing, TWCC insertion, pacer).
  - **`probe_pts_to_emit_p50_ms`** / **`probe_pts_to_emit_p95_ms`** — pipeline clock time
    at the compositor src pad push minus the buffer's PTS (mapped through base time): the
    compositor's own internal hold.
  - **`probe_compositor_frame_interval_p95_ms`** — p95 wall-clock interval between
    consecutive buffers at the compositor src pad (realized cadence; contrast
    `compositor_pts_delta_p95_ms`, which is PTS-derived and reports the nominal).
  - **`probe_send_desyncs`** / **`probe_pts_unmatched`** *(number, optional)* — the
    probe's own diagnostic counters for the window: encoder-src entries dropped without a
    pair (depth cap or age bound), and encoder-input buffers whose PTS the compositor ring
    did not hold. **These two deliberately break the absent-means-not-measured
    convention:** they are present whenever the probe is armed, *including as `0`*,
    because a zero is the machine-readable statement "this stage is healthy" and absence
    is the statement "the probe is off". Without them a sparse stage has no reason.

  Authority: none. Observability only — no control-plane behaviour, classifier input,
  scheduling decision, or ABR action may key on them; a control plane that does not
  recognise them ignores them, as with every other additive `session_metrics` field.
  Design + measurement: quasar `docs/superpowers/specs/2026-08-18-latency-probe-design.md`,
  `docs/reports/2026-08-18-latency-probe/REPORT.md` (host share of glass-to-glass = 5.4 ms).
- The control plane writes a `session_metrics` row with `source='agent'` (`schema.md`).
  A malformed or unparsable message is dropped without dropping the connection. A sample whose
  `session_id` is not currently `running` on this host (e.g. it arrived as the session went
  terminal) is **dropped, not stored** — metrics never resurrect or alter a session.

### `session_trace_event` — host-side discrete trace marker (ST-01)
> *Additive, observability amendment. A new upstream message; it changes no existing message
> shape, and a control plane that predates it simply ignores the unknown `type`. Unlike
> `session_metrics` (heartbeat cadence) this is **event-driven** — sent when the event happens,
> not on a clock. It is **fire-and-forget** (no `ack`), carries **no** session-state authority
> (`session_state` remains the only progress signal), and is host-ownership validated exactly like
> `session_metrics`. Telemetry is observability, never access control.*

Emitted by the agent when a host-side trace event occurs during a `running` session — an in-session
ABR retarget, a launcher↔game source swap completing, an encoder frame-drop burst, or a host
`webrtcbin` ICE/connection transition. The discrete counterpart to the periodic `session_metrics`
samples; the control plane joins the two on one timeline for the diagnostic bundle (`control-api.md`).
```json
{
  "type": "session_trace_event",
  "session_id": "<uuid>",
  "ts_unix_ms": 1735689600000,
  "event": "abr.retarget",
  "payload": { "from_kbps": 14000, "to_kbps": 11000, "reason": "gcc_downshift" }
}
```
- **`type`** is the WS message discriminator (`"session_trace_event"`). **`event`** is the trace
  event type from the agent allow-list (`abr.retarget`, `pipeline.source_swapped`,
  `encoder.drop_detected`, `webrtc.state_changed`, `app.launch_state`, `caps.negotiated`,
  `sdp.answer_applied`, `encoder.stall`, `host.xid`, `host.gpu_fault` — `trace-format.md` §3.2). **`payload`** is the
  per-type object (`trace-format.md` §3). `ts_unix_ms` is the agent wall-clock at the event (same
  convention as `session_metrics.ts_unix_ms`).
- **`webrtc.state_changed` — Connected/Completed both mean established.** ICE may jump
  `Checking → Completed`, skipping `Connected`; a reader treats both as transport-established.
- **`app.launch_state`** — emitted on each launch-state transition, with
  `payload = {"state": "<new state>", "appid": "<provider app id, when known>"}`.
  Event-driven counterpart of `session_metrics.app_launch_state` (same authority
  caveats: observability only).
- The control plane writes a `session_trace_events` row with `source='agent'` (`schema.md`) after
  validating host ownership (`GetSessionHostState`). A malformed or unparsable message is dropped
  without dropping the connection. An event whose `session_id` is not currently `running` on this
  host is **dropped, not stored** — events never resurrect or alter a session (identical posture to
  `session_metrics`).

**Negotiation, stall and host-fault events (approved by Michael 2026-08-23; additive; new
upstream trace event types).**
> *Additive amendment to this message. No existing field changes and no existing event type
> changes shape; the addition is five `event` values. An older control plane stores them like
> any other event, or ignores them — the forward-compatibility rule in `trace-format.md` §3.1
> already covers an unrecognised type.*

Each is emitted on the **reliable lane** (the agent's ordered lifecycle channel, the treatment
`session.effective_media` and `diag.*` get) rather than the bounded, droppable diagnostics lane.
The reason is the same for all five: each one is the *only* statement of a fact, and a dropped
copy leaves a stale or absent record that reads as the opposite of what happened.

| `event` | when | payload |
|---|---|---|
| `caps.negotiated` | every time the encode branch (re)negotiates | `trigger` (`"launch"` \| `"rung_step"` \| `"scale_rebuild"` \| `"encoder_restart"` \| `"source_swap"` \| `"codec_switch"` *(amendment 55: a switch between PyroWave and the standard codec, paired with a `codec.switched` event)*), `encoder_factory` (string\|null), `codec` (`"h264"`\|`"h265"`\|`"av1"`\|null), `profile` (string\|null — the LIVE value), `level` (string\|null), `encoder_sink_caps` / `encoder_src_caps` / `payloader_src_caps` (string\|null), `size` (`{w,h,fps}`) |
| `sdp.answer_applied` | after a remote **answer** applied successfully | `pc` (`"video"`\|`"audio"`), `m_lines` (array of `{mid, kind, codec, port, direction, rejected}`), `rejected_count` (int), `ice_ufrag_changed` (bool, optional) |
| `encoder.stall` | encoder output silence ≥ the host's stall threshold while input keeps arriving, and again on recovery | `phase` (`"detected"`\|`"recovered"`), `reason` (`"no_output"`\|`"input_starved"`\|`"negotiation"`), `since_ms` (int, on `detected`), `stalled_ms` (int, on `recovered`) |
| `host.xid` | the NVIDIA kernel driver recorded an Xid fault | `code` (int), `pci` (string\|null), `pid` (int\|null), `name` (string\|null), `text` (string, ≤256 chars), `ts_unix_ms` (int) |
| `host.gpu_fault` | a non-NVIDIA GPU fault the kernel recorded (amdgpu ring timeout / reset) | `vendor` (`"amd"`), `text` (string, ≤256 chars), `ts_unix_ms` (int) |
| `codec.switched` *(amendment 55)* | the codec sent to the session's media client changes between PyroWave and the standard codec, and when a wanted PyroWave is not started at a `hello` | `from` (wire codec\|null: null at a connection's first configuration), `to` (wire codec), `reason` (`codec-pyrowave.md` §Switching codec: `launch`, `reconnect`, `rtt_too_high`, `client_no_decoder`, `congestion`, `client_decode_error`, `encoder_error`, `webrtc`; an open string), `config_id` (int\|null: the WebTransport configuration, null for a WebRTC peer), `target_kbps` (int\|null: the PyroWave rate in force when `to` is `pyrowave`) |

- *(Amendment 55)* `caps.negotiated.codec` may also read `"pyrowave"`. `codec.switched` rides the
  reliable lane like the rest of this table. On ingest the control plane updates the session's
  `pyrowave` record (`schema.md` `sessions.pyrowave`), observability only, like
  `transport_fallback_reason`; the trace allow-list (`trace-format.md`) gains the type.
- **`caps.negotiated` is NOT a replacement for `session.effective_media`.** That message keeps
  its exact shape and its one-shot, first-offer semantics. This event exists because a one-shot
  snapshot stops being true: a scale-stage rebuild renegotiates the branch, and on the Vulkan
  path every resolution rung step is an encoder restart. After the first step the snapshot
  describes caps that no longer exist.
- **`sdp.answer_applied` is the success counterpart of `webrtc.remote_description_failed`.** An
  answer can apply cleanly and still refuse media: `port: 0` or `direction: "inactive"` on an
  m-line the agent offered to send. `rejected: true` marks exactly that, and `rejected_count > 0`
  means that media will never flow on that PeerConnection even though nothing failed.
- **`host.*` events belong to the HOST, not to a session.** The kernel does not know which
  session's work faulted, so the agent emits the same event **once per running session** and not
  at all when no session is running. A reader must treat two sessions reporting the same
  `host.xid` as one fault seen twice, never as two faults. Host-ownership validation is
  unchanged: the control plane still drops an event whose `session_id` is not `running` here.
- **Authority: none.** Like every other `session_trace_event`, these are observability. No
  session state, scheduling decision, ABR action or admission choice may key on them.

**`transport.rtp_mtu_shrunk` (amendment 81, accreleus/quasar#1152, 2026-11-16).**
> *Additive: one new `event` value on this message. No existing field or event changes. An older
> control plane stores it like any other event (`trace-format.md` §3.1).*

Emitted on the **diagnostics lane** (droppable, like `abr.retarget`) each time a WebRTC session's
RTP packet size steps down mid-session because the client's path drops full-size packets. Each
step takes 100 bytes off, at least 3 s apart, until the floor of 900 bytes (the bottom of the
`QUASAR_RTP_MTU` range, 900 to 1436); the last step may be shorter, and the size never goes back
up. So the number of steps depends on the starting size: three from the default 1200, six from
1436.

| `event` | when | payload |
|---|---|---|
| `transport.rtp_mtu_shrunk` | each live RTP MTU step | `from` (int, bytes, the size before), `to` (int, bytes, the size after), and the NACK counts of the window that decided the step: `nacked_large`, `lost_large`, `sent_large` (packets larger than `from` − 100 bytes; `lost_large` counts those NACKed a third time), `nacked_small`, `sent_small` (packets under the 900-byte floor), all ints. Packets in between count in neither. The counts are those of the stream the client NACKed most in that window (the media stream; RTX is never NACKed) |

A dropped copy is visible: the next step's `from` is not the last stored `to`. Authority: none,
as for every event here.

**`diag.*` — on-demand capture results (session-capture, approved by Michael 2026-08-23).**
> *Additive amendment to this message. No existing field changes; the addition is a family of
> `event` values and the handling rules that go with them. An older control plane stores a
> `diag.*` row like any other event and simply never prunes differently — the exemption below
> is a control-plane behaviour, not a wire field.*

The single result of a `session_capture` command (§`session_capture`) rides this message, with
`event` one of `diag.pipeline_dot` | `diag.encoder_props` | `diag.burst_stats`, `ts_unix_ms` the
agent wall-clock at **completion**, and this payload:
```json
{
  "capture_id": "<uuid, echoed from the command>",
  "kind": "pipeline_dot",
  "encoding": "gzip+base64",
  "content_type": "text/vnd.graphviz",
  "data": "<base64 of the gzip stream>",
  "bytes": 48213,
  "compressed_bytes": 6104,
  "original_bytes": 48213,
  "truncated": false,
  "duration_ms": 42
}
```
- **`encoding`** is `"gzip+base64"` (the payload is in `data`) or `"json"` (the payload is the
  object in `json`, used for small results). `content_type` names what the decoded bytes are.
- **`bytes`** is the uncompressed size **after** any truncation, `original_bytes` the size
  before it, `compressed_bytes` what is actually on the wire. `truncated` says which of the two
  a reader is holding.
- **`error`** *(string, optional)* — present only when the capture was **accepted** and then
  failed (deadline, element gone). The event is still emitted: a capture that acked `ok` always
  terminates in an event, so a poller never has to distinguish "still running" from "lost".
- **Three handling rules, all control-plane side:**
  1. **Reliable lane, never coalesced.** A `diag.*` event is persisted **synchronously**, the
     same treatment `session.effective_media` already gets — diagnostic-queue saturation must
     not be able to erase the one artifact an admin explicitly asked for.
  2. **Exempt from the rolling prune.** The 1 h per-session window that reaps ordinary trace
     events (`trace-format.md` §6) excludes `type LIKE 'diag.%'`, and so does the terminal
     prune. A capture is deleted with its session's `ON DELETE CASCADE` and by nothing else —
     an admin who captures a pipeline graph and then stops the session must still be able to
     read it.
  3. **Bounded on the wire.** The control plane rejects a `session_trace_event` whose payload
     exceeds **1 MiB** — belt and braces beside the agent's own `budget.max_bytes`, because the
     exemption above means a `diag.*` row lives as long as the session does. The cap is on the
     JSON payload, not on `compressed_bytes`, and the two are deliberately far apart: a capture
     at the 256 KiB byte budget is base64-encoded on the wire (×4/3 ≈ 350 KiB) inside a JSON
     object, so a cap set at the budget itself would reject a perfectly legal maximum capture.
- Host-ownership validation, the drop-never-fatal posture, and the "never session authority"
  rule are exactly as for every other `session_trace_event` — a `diag.*` event from a host that
  does not own the session is dropped, and no capture ever moves a session.

### `image_state` — managed-image pull/remove progress (image-management P2)
> *Additive amendment. A new upstream message; an older control plane ignores the unknown
> `type`. Fire-and-forget (no `ack`), image-presence authority only — it never touches
> sessions.*

Sent on every state transition of a managed image on this host, and throttled during a pull
(at most every 2 s or per ≥5 % progress delta, whichever is coarser — never per docker layer
event).
```json
{
  "type": "image_state",
  "image_id": "steam",
  "version": "2026.08.07",
  "state": "pulling",
  "progress_pct": 42,
  "bytes": 1234567,
  "error": ""
}
```
- **`state` ∈ `{absent, pulling, ready, failed}`** for prebuilt images. (`building` is reserved
  for the template-build amendment — a P2 control plane accepts it in the schema CHECK but no
  P2 agent sends it.)
- **`progress_pct`** (0–100, int) and **`bytes`** (downloaded so far) are best-effort and only
  meaningful while `pulling`; `bytes` on `ready` is the image's on-disk size when cheaply known,
  else omitted/0.
- **`error`** is non-empty only when `state = "failed"` and is a short operator-readable
  message ("insufficient disk: 3.2 GiB free, image needs ~9 GiB", "registry auth denied",
  "manifest not found"), never a raw docker error blob.
- The control plane upserts `host_images(host_id, image_id)` from this message. Unknown
  `image_id` (not in `image_catalog`) is dropped, not stored.

### `release_state` — platform-release apply progress (amendment 2, #104/#114)
> *Additive amendment. A new upstream message; an older control plane ignores the unknown
> `type`. **Fire-and-forget (no `ack`)**, exactly like `image_state`. It carries **no session
> authority** and no image-catalog authority — it says only what one apply on this host is
> doing.*

Sent on every state transition of an in-flight `release_apply` on this host, and **at most once
every 2 s** while a state persists (a pull produces many docker layer events and none of them is
a state change). Correlated by `request_id` — **the id the control plane minted and sent**, never
one the agent invents, so a state message maps to exactly one
`platform_apply_attempts` row (`schema.md`) even across an agent reconnect.

```json
{
  "type": "release_state",
  "request_id": "7a1f6f1e-2c33-4a58-9a5e-0b6b0f7a1c22",
  "state": "recreating",
  "reason": null,
  "components": [
    { "name": "node-agent",
      "image": "ghcr.io/accreleus/quasar/quasar-node-agent",
      "digest": "sha256:9f2c...<64 lowercase hex>" }
  ],
  "previous": [
    { "name": "node-agent", "digest": "sha256:1b7e...<64 lowercase hex>" }
  ],
  "output": "",
  "started_at": "2026-09-05T11:04:02Z",
  "updated_at": "2026-09-05T11:04:31Z",
  "finished_at": null
}
```

- **`request_id`** *(uuid, required)* — the `release_apply` this describes. A `request_id` the
  control plane does not recognise is **dropped, not stored** (same posture as an unknown
  `image_id` on `image_state`).
- **`state`** *(string, required)* — one of **`pending` | `pulling` | `recreating` | `verifying` |
  `succeeded` | `failed`**. Exactly the states the updater's result file carries (#113 prototype
  finding 2). **Monotonic**: a state never goes backwards, and `succeeded` / `failed` are
  terminal. *(Wording amended by amendment 14, #353; no value changes.)* `pending` = the host's
  actor (its **updater** on a `registry` host, its **recovery actor** on an `owned` host) accepted
  the request and has not started; `pulling` = fetching the component digests; `recreating` = the
  actor is **replacing** a component's container — the old one is being taken out of service and the
  new one created and started (on an `owned` host the old container is stopped and **kept**, with
  its restart policy disabled, until the new one is verified); `verifying` = the new container is
  up and the actor is checking post-state (running, and healthy or health-less) rather than trusting an exit code. For a request
  naming several components the state stays **monotonic over the whole request**: `pulling` until
  the first container is taken out of service, then `recreating` — including while a later
  component is pulled, replaced or verified — and `verifying` only once the last component is
  being verified.
- **`reason`** *(string or null, required)* — **non-null exactly when `state` is `"failed"`**, and
  then exactly one identifier from the closed vocabulary below. It is a **stable identifier the
  admin UI maps to text**, never a sentence, for the same reason amendment 1's
  `EligibilityReason` is: wording improves in the client without a contract change. A control
  plane meeting an unrecognised identifier stores and renders it verbatim rather than dropping the
  message.
- **`components`** *(array, required)* — what was requested, echoed back so a state message is
  self-describing: `name` (`"node-agent"`, or since amendment 14 also `"recovery-actor"`), `image`
  (repository reference, **no tag and no digest**) and `digest` (`sha256:` + 64 lowercase hex).
  Same shape and same order as the `release_apply` command's `components`.
- **`previous`** *(array, required)* — the digest each component was on **before** this apply:
  `{name, digest}`, `digest` **`null`** when the updater could not determine it (never omitted).
  **Present in every `release_state`, in every state — not only on failure.** It is what makes the
  manual restore recipe copy-paste from any observation, and it is what a later
  `POST /v1/admin/platform/hosts/{id}/revert` reads back (`control-api.md`). This is prototype
  finding 5 made a contract: the previous digests do restore a half-failed stack, but something
  has to drive the restore, so the digests must already be recorded when the restore is needed.
- **`output`** *(string, required)* — the **last 8192 bytes** of the failing step's combined
  stdout/stderr, truncated from the **front** at a line boundary (the error is at the end), `""`
  when there is nothing to report. Non-empty only for `failed` in practice. **It never contains a
  credential or an environment value**: the actor never echoes a container's environment or a
  secret file, and where it names a setting it names it, never its value.
- **`started_at` / `updated_at` / `finished_at`** *(RFC3339 UTC)* — when the updater accepted the
  request, when this state was written, and when it became terminal (`null` until then).
- **`restored`** *(boolean, optional, additive — amendment 9, #185/#188)* — `true` on a `failed`
  message when the **updater put the previous digests back itself** after the new agent container
  failed its health wait (`recreate_failed`, `never_started` or `unhealthy` on a node-agent apply),
  so the host is on the digests in `previous` again and its old agent is the one sending this
  message — replayed on its reconnect, because the agent that carried the apply out is gone. The
  control plane records a `kind: auto_revert` attempt beside the failed one (`control-api.md`
  §"Self-update hardening"). Absent or `false` means nothing was restored; an older agent never
  sends it, and an older control plane ignores it. The restore's own outcome is in `output`: the
  failed container's last log lines (which is where `health-bind-failed` lands), then one line
  saying the previous digest came back up — or that the restore also failed, in which case
  `previous` is the manual recipe as before.
  *(Amendment 14, #353, ADR 0004 amendment:)* on an `owned` host the recovery actor restores a
  failed **`recovery-actor`** component too (a successor that never verified is removed and the
  previous actor re-enabled). In a request naming several components, `restored` refers to **the
  component whose replacement failed**: components earlier in the list that were already verified
  stay on their new digests, later ones were never touched, and the control plane's `auto_revert`
  row names only the restored component (`control-api.md` §"RH06").

**`reason` — the closed vocabulary.** These are the same identifiers the `release_apply` `ack`
uses when it rejects (§`release_apply`), deliberately: an attempt that failed at the ack and one
that failed inside the updater are the same row on the admin surface, and one vocabulary means
they can be rendered by one mapping.

| reason | meaning |
|---|---|
| `updater_absent` | there is no **updater** on this host's stack — no socket to hand the request to. Nothing here can recreate a container, so the apply has no actor. (Ack rejection; also emitted if the socket is proven gone mid-apply.) *(Amendment 14:)* on an `owned` host, no recovery actor socket is mounted in this agent's container; the identifier is unchanged. |
| `busy` | an apply is already in flight on this host. **Single-flight per host: refuse, never queue.** (Ack rejection.) |
| `invalid` | the command was un-actionable on its face — an empty `components` list, an unknown component `name`, a component naming **`control-plane`** (see §`release_apply`), a `request_id` that is not a uuid, an `image` carrying a tag or a digest. (Ack rejection.) |
| `namespace_rejected` | a component `image` is outside the registry namespace this host will pull platform images from. Reported specifically rather than as `invalid`, because it is the one rejection an operator can fix by configuration. (Ack rejection, or the updater's own allowlist.) |
| `digest_malformed` | a `digest` is not a well-formed `sha256:` + 64 lowercase hex. (Ack rejection, or the updater's own check.) |
| `pull_failed` | at least one component digest could not be pulled (registry unreachable, auth denied, manifest not found, or the "mismatched image rootfs and manifest layers" that a digest published without a tag behind it produces). |
| `recreate_failed` | the new container could not be created or started; `previous` is the restore recipe. *(Amendment 14:)* on an `owned` host the old container is **kept**, stopped, until the new one is verified, so the recovery actor restores it without a pull (`restored`). |
| `never_started` | the recreate produced a container that **never started** (`State.StartedAt` is zero). Distinguished from `unhealthy` because it is the one failure in which nothing the new image would have done can have happened — for the control-plane target that is what makes an automatic restore safe (`control-api.md`; ADR 0002 holds because no migration can have run). A node-agent apply that fails this way, or `recreate_failed` / `unhealthy`, **is restored by the updater** since amendment 9 (#185/#188) — it carries no migrations, and the failure is not hidden: the message says `restored: true` and the control plane records the restore as its own attempt. |
| `unhealthy` | the new container started and then did not reach running-and-healthy within the updater's wait timeout. It ran; assume it did whatever it does. |
| `updater_unreachable` | the updater's socket could not be reached, or its result file for this `request_id` stopped advancing or disappeared. "I cannot see the actor", as distinct from `updater_absent`'s "there is no actor". *(Amendment 14:)* on an `owned` host, the recovery actor's socket did not answer, or its status for this `request_id` stopped advancing; the identifier is unchanged. |
| `timeout` | the apply did not reach a terminal state within the deadline. Emitted by whichever side observes it first; the control plane writes it on the attempt when no terminal `release_state` arrives (`control-api.md`). |
| `unsupported` | **written by the control plane, never sent on this wire** — no `ack` arrived within the ack timeout, so this agent build predates this amendment. Listed here because it shares the attempt's `reason` column and one client-side mapping. |
| `signature_missing` | the host is configured to **require** a signed release (`QUASAR_UPDATER_SIGNATURE_MODE=require`) and this release publishes no signature over its manifest, or, under `verify` (the default), the request names a release version and that release publishes no signature. Distinguished from `signature_invalid` because it is the one signature refusal that says nothing is wrong with the release except that it is unsigned — only that this host will not take a release without a signature. **Appended by amendment 5 (#120); see the note below. Widened to `verify` by amendment 94 (accreleus/quasar#621).** |
| `signature_invalid` | the release's manifest signature did not verify: a bad signature, a key outside `QUASAR_UPDATER_TRUSTED_KEYS`, a signed manifest that does not name the very digests this request asks for, a signature that could **not be fetched** at all, or a host told to verify with no trusted keys configured. All of these are one identifier on purpose — each is "this host cannot establish that these digests are the ones that were signed", and the updater's `output` carries which. **Fail closed: "could not tell" is never reported as "unsigned".** **Appended by amendment 5 (#120); see the note below.** |
| `recipe_unsupported` | *(appended by amendment 14, #353)* the recovery actor does not carry the **recipe revision** a requested image declares (ADR 0008). Found after the pull and **before anything is stopped**, so nothing changed. Reachable only by an apply that moves an image without the recovery actor that supports it — the control plane moves the actor first (§`release_apply`). |
| `owner_conflict` | *(appended by amendment 14)* a container that looks like a Quasar platform service is on this machine but does not carry this installation's ownership labels (a leftover Compose stack, a definition a manager holds). The recovery actor never acts on a container it did not create, so it refuses and changes nothing; its `output` names the container. (Ack rejection when known at submission; otherwise before any stop.) |
| `backup_failed` | *(appended by amendment 14)* **control-plane target only**, a migrating release on a Quasar-owned database: the pre-update dump could not be taken (the dump failed, or the machine has too little free space for it). Refused **before** the old control plane is stopped, so nothing changed. Never sent on this wire — the control-plane target is applied over its own machine's local socket — and listed here because it shares the attempt's `reason` column and one client-side mapping, like `unsupported`. |
| `backup_unconfirmed` | *(appended by amendment 14)* **control-plane target only**, a migrating release on an operator-supplied (external) database, applied without the operator's confirmation that a current backup exists (`control-api.md` `external_backup_confirmed`). Refused at admission, so nothing changed. Never sent on this wire, for the same reason as `backup_failed`. |
| `interrupted` | *(appended by amendment 14)* the recovery actor, the container engine or the machine restarted part-way, **before** the old container had been taken out of service, and on its next start the recovery actor settled the attempt as **nothing changed** (the partial new container is removed). It is never retried on its own; the operator or the unattended schedule starts a new attempt. An interruption **after** the old container was stopped is not this reason: the actor continues to verification and reports the ordinary outcome, restoring on failure. *(Clarification, #362.)* In a request naming several components, `interrupted` describes the component being replaced when the restart came: that component was not changed and later ones were never touched, while components earlier in the list that were already replaced and verified stay on their new digests (ADR 0004 amendment, "one service per failure"), and `output` names them. For the recovery actor's own component, its old container counts as taken out of service once the running actor has released the machine's lease to its successor. |
| `rolled_back` | *(Amendment 136, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1870: appended)* **control-plane target only**: the update succeeded, and the operator's `restore` then put back the database from before it and the control plane that database matches. The one reason that says the update itself succeeded. Never sent on this wire, for the same reason as `backup_failed`. When it is recorded, and what `output` says: `control-api.md` §"Migrating updates", "A restore undoes the update it goes back below". |

**The five amendment-14 reasons are appended** after the two signature reasons, so no existing
identifier changes position, and they are emitted only for an `owned` host or an owned
control-plane machine: a `registry` host's updater never produces them. `interrupted` is a
`failed` state with this reason, not a new state — the state vocabulary is unchanged. A consumer
that predates them keeps the standing rule: **store and render an unrecognised identifier
verbatim**, never reject the message. Amendment 14 also confirms `signature_missing` and
`signature_invalid` as members of this vocabulary on an `owned` host, where the recovery actor
performs ADR 0003's verification exactly as the updater does; nothing about them changes.

**The two signature reasons are appended.** Signature verification is **on by default** since
amendment 94 (accreleus/quasar#621): the recovery actor verifies under `verify` against the org's release key
unless an operator set `QUASAR_UPDATER_SIGNATURE_MODE=off` (ADR 0003; `docs/configuration.md`
"Release trust"), so a stock instance may emit either: `signature_missing` when a request names
a release version that publishes no signature, `signature_invalid` when a signature does not
verify or cannot be fetched. They are appended to the end of the vocabulary
rather than grouped with the other pre-pull refusals so that no existing identifier changes
position, and a consumer that predates them keeps the contract's standing behaviour for an
identifier it does not recognise: **store it and render it verbatim**, never reject the message.

**The agent relays; it does not author.** Every field above except the message framing comes from
the **recovery actor's status** for this `request_id`, read over the agent socket. The agent
emits a `release_state` on change; it keeps no apply state of its own and performs **no session
logic** at any point. The recovery actor's journal is on its machine-state volume, so an agent
restart mid-apply loses nothing: the reconnecting agent reads it again. Neither the socket nor
the journal is frozen — see `schema.md` §"Not frozen: the updater's local socket".
After the contract step the word **updater** in `updater_absent`, `updater_unreachable` and
`updater_present` means the host's recovery actor; the identifiers are unchanged.

**On reconnect, the agent re-emits the current state of every request id the recovery actor
still reports for it**, immediately after `register` — the same reconciliation posture `register`'s
`images` snapshot has. A control plane that missed frames catches up without asking.

**A successful node-agent apply is usually never reported by the agent that started it, and the
control plane must not wait for one.** The recreate kills the process that was sending these
messages; the `succeeded` state is recorded by the recovery actor while the agent that would
read it has just been replaced. **The real success evidence is the NEW agent's `register`** carrying the requested
release's `source_commit` in amendment 1's identity fields. The control plane therefore treats a
`register` from that host, arriving after the attempt started and reporting the requested
`source_commit`, as the attempt's success — exactly as prototype finding 2 established for the
control-plane target, where the same thing is true of the control plane's own boot. A late
`release_state{state:"succeeded"}` for an attempt already resolved that way is a no-op, not a
conflict.
*(Amendment 14:)* when the request also named `recovery-actor`, that `register` must also report
the release's commit as `recovery_actor_source_commit`. When it named **only** `recovery-actor`, the
agent was not replaced, so the relayed terminal `release_state` is the outcome, and the agent's
re-`register` after it (§`register`) refreshes the host's recorded actor identity.

**Session consequence, stated on the wire because it is not obvious:** recreating the agent
**kills every session on the host** (prototype finding 3). The `quasar-sess-*` / `quasar-pulse-*`
siblings survive the recreate untouched and are then force-removed by the new agent's startup
orphan sweep, so nothing is orphaned and the apply is safe to retry at any time — but the sessions
are gone. Draining to zero sessions first is the **control plane's** job, done before it sends
`release_apply` at all (`control-api.md`); the agent never checks, waits, or refuses on this
basis. *(Amendment 14:)* replacing the **recovery actor** alone ends no session; replacing the
agent still ends them all, on an `owned` host exactly as on a `registry` one.

### `library_drive_check_result` — what a library check found (accreleus/quasar#1887)
> *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* *Additive. A new upstream message, sent only as the answer
> to a `library_drive_check`.*

```json
{ "type": "library_drive_check_result", "check_id": "<uuid>", "ok": true, "free_bytes": 182536110080 }
{ "type": "library_drive_check_result", "check_id": "<uuid>", "ok": false,
  "reason": "unexpected_files", "names": ["config", "userdata"] }
{ "type": "library_drive_check_result", "check_id": "<uuid>", "ok": false,
  "reason": "owner_mismatch", "count": 12 }
```
- **`check_id`** *(uuid, required)*: the command's.
- **`ok`** *(boolean, required)*: `true` only when every test of §`library_drive_check` passed.
- **`reason`** *(string)*: on `ok: false` only, and always there: the word of the first test that
  failed.
- **`names`** *(array of 1 to 5 strings)*: with `unexpected_files` only: the first names in byte
  order, each decoded as UTF-8 with every invalid sequence and every character of general category
  `Cc` or `Cf` replaced by U+FFFD, and cut to at most 255 bytes at a character boundary.
- **`count`** *(integer, 1 to 1000)*: with `owner_mismatch` only: how many entries have another
  owner. Counting stops at 1000.
- **`free_bytes`** *(integer)*: with `ok: true` only: the space free to an unprivileged process on
  the folder's filesystem. Omitted when the agent could not read it.

A key that does not apply is omitted, never `null`. The message carries no path: paths and causes
go to the agent's log only.

**The control plane** takes the first result for a check it still waits for, and only from the
connection it sent the check on; any other is discarded. A result whose shape is not the above, or
whose `reason` is not a word of §`library_drive_check`, counts as `helper_failed`.

---

## Messages — control → node (downstream)

### `registered` — reply to `register`
```json
{
  "type": "registered",
  "host_id": "<uuid>",
  "node_secret": "<issued-on-enrollment-only>",
  "heartbeat_interval_ms": 5000
}
```
`node_secret` is present only on first enrollment; omitted on subsequent reconnects.

*(Amendment 108.)* `"session_lifecycle_v1": true` is present when the agent advertised the
capability in this connection's `register` and the control plane implements it; absent otherwise.
An older control plane never sends it, so a newer agent stays on the pre-amendment wire.

*(Amendment 121, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation.)* `"media_client_v1": true` is present when the agent
advertised the capability in this connection's `register` and the control plane implements it;
absent otherwise.

*(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation.)* `"idle_reap_stopping_v1": true` is present when the agent
advertised the capability in this connection's `register`, the control plane implements it, and
this `registered` carries `"session_lifecycle_v1": true`; absent otherwise. An older control plane
never sends it, so a newer agent sends no `stopping` for that reap.

### `session_assign` — reserve + prepare (control plane has already reserved in Postgres)
The scheduler has picked this host+GPU and written the reservation to the `sessions`/`gpus`
rows (`state=assigned`) **before** sending this. Assign tells the agent to prepare the session
(pull image, allocate, be ready to start). Kept distinct from `start` so the scheduler's
reserve→prepare→go-live steps are real (P1-6), even though at N=1 `start` may follow immediately.
```json
{
  "type": "session_assign",
  "id": "<command-id>",
  "session_id": "<uuid>",
  "gpu_index": 0,
  "app": {
    "image": "ghcr.io/quasar/app-foo:latest",
    "args": [], "env": {}, "mounts": [], "gpu": true
  },
  "stream": {
    "width": 1920, "height": 1080, "fps": 60,
    "bitrate_kbps": 15000, "h264_profile": "constrained-baseline", "codec": "h264"
  },
  "resources": { "vram_mb": 1024, "encode_slots": 1 },
  "video_topology": "stream_only"
}
```
`app` mirrors `apps.runtime_spec`; `stream` mirrors the `sessions` launch-param columns;
`resources` mirrors the reserved amounts. The agent must not exceed `resources` (it's the
budget the control plane reserved). `gpu_index` maps to the agent's local GPU enumeration
(same index it reported in `capacity`).

`video_topology` is an additive per-session output plan:

- `stream_only` (default when omitted): encode plus WebRTC; no local display output.
- `local_only`: a **console session** *(amendment 19)*. The app container is the whole session:
  its desktop drives the host's display directly, with the card node, input devices, sound
  device and udev event stream the agent grants it. The control plane reserves zero encode slots
  and creates no signaling token, and the agent builds no compositor, encoder, RTP, WebRTC or
  audio pipeline for it. The app must declare `direct_display` (below); the agent refuses a
  `local_only` assignment whose `app` does not, with `ack{ok:false}`.

`dual_output` (local display plus a WebRTC stream from the same source) is **retired by
amendment 19**: a console session is never streamed. A control plane never sends it; an agent
may refuse it with `ack{ok:false}`.

The field is assignment-scoped. `console_config.enabled` advertises/configures host console
capability but does not by itself put ordinary browser sessions on a physical display.

> *(amendment 19, additive)* The `app` object may carry an optional **`direct_display`: bool**
> (omitted ⇒ `false`), copied from `apps.runtime_spec.direct_display`: the app's image can run
> as a console session, driving the display itself. The agent sets one variable on a console
> container that puts the image's launcher into direct mode; an image without the key only
> knows the nested, streamed entry. The control plane offers only apps with the key as a
> console's default app, and reports a default app without it as a failed console readiness
> check rather than launching it (`control-api.md` §Console mode).

> *(AS10-04, additive)* The `stream` block may carry an optional **`abr_floor_kbps`: int**
> (kbit/s, omitted ⇒ `0`). When the session was launched from a stream profile (AS10-01) the
> control plane resolves the profile's ABR floor from its catalog and sends it here, so the
> agent's in-session ABR governor never starves below the profile's stated minimum. The ABR
> *ceiling* stays the profile's nominal bitrate = the existing `bitrate_kbps` (no separate
> ceiling field). **Omitted or `0`** (a legacy/tier/override launch, or an older control plane)
> ⇒ the agent falls back to its env/ratio-derived floor (`QUASAR_ABR_FLOOR_KBPS`, else `ceiling
> × QUASAR_ABR_FLOOR_RATIO`) exactly as before. Additive — no existing field or shape changes.

> *(multi-codec, additive)* The `stream` block may also carry an optional
> **`codec`: `"h264" | "h265" | "av1"`** (omitted, or empty, defaults to `"h264"`): the single
> video codec the agent encodes and offers as the one video codec in SDP. The control plane resolves
> it server-side at launch (profile codec preference, clamped by the host's reported `codecs`, the
> launching device's decode probe, and decode-failure history; guaranteed H.264 floor) and stores it
> in `sessions.codec` (`schema.md`). `h264_profile` applies to the `h264` codec only and is ignored
> for `h265`/`av1`. An `h265`/`av1` value the host cannot encode is a hard session-launch failure
> reported via `ack{ok:false}` (the agent never silently substitutes a different codec, which would
> desync `sessions.codec` from reality); the control plane will not send such a value because it has
> already clamped against the host's `codecs` set. Omitted (legacy/tier launch, or an older control
> plane) ⇒ H.264, so every pre-multi-codec session and older agent is unaffected. Additive; no
> existing field or shape changes.
>
> *(amendment 12, #296 — the guarantee narrows to the assigned GPU)* The control plane sends only
> a `codec` in the **assigned GPU's** codec set — `capacity.gpus[gpu_index].codecs`, or the host's
> `codecs` when that GPU reported none — not merely one in the host's union. The agent's
> `ack{ok:false}` for a codec it cannot encode on that GPU is unchanged, and remains the check
> behind the control plane's own. No shape changes.

> *(microphone capture, additive, 2026-08-02)* The `stream` block may also carry an optional
> **`mic`: bool** (omitted ⇒ `false`). When `true`, the agent adds a `recvonly` Opus
> transceiver (clock-rate 48000) to the audio webrtcbin **before** the first offer, decodes the
> client's microphone track, and plays it into the session's PulseAudio sidecar `quasar_mic`
> sink, whose remapped source (`quasar_mic_src`) the app container records for voice chat (see
> `signaling.md` §Microphone m-line). The control plane sends `true` only when the instance
> setting `mic_capture_enabled` is on **and** the client requested a microphone at launch
> (`control-api.md` `POST /v1/sessions` `mic`). Omitted/`false` (older control plane, feature
> disabled, or not requested) ⇒ today's single-m-line audio offer, byte-identical wire.
> `local_only` topology has no WebRTC pipeline and ignores the flag. The agent reports the
> microphone state in its `session.effective_media` trace payload (`mic`:
> `"off" | "negotiated" | "active"`). Additive; no existing field or shape changes.

> *(amendment 54, accreleus/quasar#1026, additive)* `session_assign` may carry
> **`transport`: `"webrtc" | "webtransport"`** (omitted ⇒ `"webrtc"`): the transport the
> control plane's stream plan chose (`control-api.md` §Transport). With `"webtransport"` it also
> carries **`wt_token_hash`** (lowercase hex SHA-256 of the transport token's UTF-8 bytes) and
> **`wt_token_expires_at`** (RFC 3339), the first transport token, which the agent accepts in a
> WebTransport `hello` (`transport-webtransport.md` §Authentication and tokens). The agent
> keeps every unexpired token hash it is given for the session, accepts each once, and forgets
> them when the session ends. It reads `wt_token_expires_at` on its own clock with an allowed
> skew of 15 s.
>
> A `"webtransport"` session is the same session: the codec, `h264_profile`, ABR, the encoder
> and the microphone grant are unchanged, and the agent **still accepts a WebRTC peer** for it
> through §Signaling relay, which is the client's fallback. Only one client receives media at a
> time (§Signaling relay, "One media client"). `local_only` ignores the field. The control plane
> sends `"webtransport"` only to an agent whose `capacity.transports` lists it; an agent that
> cannot serve it now (its listener is down) answers `ack{ok:true}` and the client falls back,
> because the session itself is sound.

> *(amendment 55, accreleus/quasar#1050, additive)* `session_assign` may carry **`pyrowave`**,
> the grant to encode PyroWave for this session's WebTransport client (`codec-pyrowave.md`):
> ```json
> "pyrowave": { "wanted": true, "target_kbps": 200000, "floor_kbps": 100000, "max_rtt_ms": 5 }
> ```
> - **Present only when the control plane's stream plan allowed PyroWave**
>   (`control-api.md` §Ultra-low latency (PyroWave)): `transport` is `"webtransport"` and the
>   assigned GPU's codec set lists `pyrowave`. Absent ⇒ the agent never encodes PyroWave for the
>   session.
> - **`wanted`**: the stream plan wants PyroWave for this session: the user picked it, or
>   *(amendment 58)* Auto picked it on a `prefer` profile. The agent's per-session *wanted* flag
>   starts here (`codec-pyrowave.md` §Switching codec), and the agent treats both the same.
> - **`target_kbps`**, **`floor_kbps`**, **`max_rtt_ms`**: the rate target, the step-down floor
>   and the round-trip gate (`codec-pyrowave.md` §Rate, §Link). The agent seeds its rate estimate
>   at `target_kbps` at every switch on, and starts the floor timer no earlier than the first
>   `feedback` after it (§Rate, "Seeding", "Step-down").
> - `stream.codec` is still the session's **standard codec**, never `pyrowave`; `stream.bitrate_kbps`
>   and `abr_floor_kbps` are the standard codec's. A WebRTC peer always gets the standard codec.
> - Resources are unchanged: one encode slot. The agent runs one encoder at a time for the
>   session's one media client.

> *(amendment 56, accreleus/quasar#1066, additive)* `session_assign` may carry **`compat_tools`**,
> the tools to mount and the effective compatibility-tool mapping for a Steam-family session
> (`control-api.md` §Compatibility tools, "What the session receives"):
> ```json
> "compat_tools": {
>   "mount": ["GE-Proton11-12-x86_64"],
>   "entries": [
>     { "appid": "0", "name": "proton_10", "forced": false },
>     { "appid": "1145360", "name": "GE-Proton11-12-x86_64", "forced": true } ] }
> ```
> - **Sent only to a connection that advertised `compat_tools_v1`**, only for a Steam-family app,
>   never for a template preparation run. `mount` holds at most 32 names; `entries` may be empty and
>   holds at most 1001 entries; each appid appears at most once, and appid `"0"` (the fleet
>   default) is never `forced`.
> - **The mounts.** For each name in `mount` that its install record holds, the agent bind-mounts
>   that one tool's directory **read-only** *(Amendment 132, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation,
>   accreleus/quasar-protocol#29 item 15: `nosuid,nodev` is not required; extraction already refuses device
>   nodes and clears setuid and setgid, `control-api.md` §Trust rules T5)* at
>   `/opt/quasar/compatibilitytools/<name>` in the app container, and nothing else from the tools
>   directory: a tool not in `mount` (a disabled one still awaiting removal) is invisible to the
>   session. A name its record does not hold is skipped and logged. The sources are agent-owned and
>   outside the managed-home root, so they are not `app.mounts` entries, are not subject to
>   `QUASAR_APP_MOUNT_ALLOW`, and do not take part in finding the managed-home mount (a preset
>   mount under the home root fails that with `ambiguous managed-home mounts`,
>   accreleus/quasar#1064). The control plane never sends a host path. The session keeps these
>   mounts for its whole life.
> - **The environment.** The agent sets two keys, replacing any value in `app.env`:
>   `STEAM_EXTRA_COMPAT_TOOLS_PATHS=/opt/quasar/compatibilitytools`, and
>   `QUASAR_COMPAT_TOOLS`, the entries as space-separated `<appid>=<name>` tokens, with `!`
>   appended for a forced entry (`0=proton_10 1145360=GE-Proton11-12-x86_64!`; empty when there
>   are none). The Steam image's launch wrapper consumes `QUASAR_COMPAT_TOOLS`.
> - **Validation.** The agent re-checks every entry: `appid` is `0` or matches
>   `^[1-9][0-9]{0,9}$`, `name` matches `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`, and a name is either
>   a Valve name (`^proton_(experimental|hotfix|[0-9]{1,3})$`) or a tool it actually mounted for
>   this session. It drops an entry that fails and logs it; it never fails the assignment for it.
>   If no tool could be mounted it removes `STEAM_EXTRA_COMPAT_TOOLS_PATHS` and keeps only the
>   Valve entries.
> - **Adoption.** A `play` session that adopts a parked runtime (`adopt_session_id`) keeps the
>   mounts and environment the parked session started with; the control plane only lets a claim
>   adopt when that is still correct (`control-api.md` §Compatibility tools, "Hot Loading").
> - While any live non-parked session on the host has a tool mounted, the agent defers removing
>   that tool (`in_use`); a tool being installed is staged outside the tools directory and appears
>   in it by one atomic rename.
> - Absent ⇒ no mount and neither key is touched: byte-identical to an agent without the
>   amendment.

> *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* `session_assign` may carry
> **`library_drives`**, the session's scheduled set of library drives (`control-api.md` §Library
> drives, "At launch"):
> ```json
> "library_drives": [
>   { "id": "<drive uuid>", "host_path": "/mnt/disks/games",
>     "folder": "4b0c2f3e-9a51-4e0b-8c1d-2f6f0a7d9e11", "container_path": "/mnt/games",
>     "created": false } ]
> ```
> - **Sent only to a connection that supports drives**, only when the scheduled set is not
>   empty, never for a template preparation run. At most 4 entries, in `container_path` order.
>   `id` is the drive's id, for the agent's reports and log. `host_path` is the drive's **root**
>   on this host. `folder` is the one directory name in the root that this session gets: a UUID
>   in canonical lowercase form
>   (`^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`) that the control
>   plane minted at random. The agent does not interpret it and cannot tell whose it is.
>   `created` says whether the directory has been made: `false`, the agent makes it; `true`, it
>   must already be there. **The root itself is never bound into an app container.**
> - **No drives, no change.** When `library_drives` is absent the agent adds no bind and does
>   not add, replace or remove `QUASAR_LIBRARY_DRIVES`, on an assign, an adoption and a swap
>   alike. The control plane never sends it empty.
> - **It is not an `app.mounts` entry**, because the agent has to know it is a drive: it prepares
>   the folder and tells the image. It takes no part in finding the managed-home mount.
> - **When.** The agent acknowledges `session_assign` and `session_start` without touching a
>   drive. Everything below runs after it has accepted the start, in the time the session has to
>   reach `running`, and a failure is a `failed` `session_state`, never an `ack{ok:false}`.
>   The agent starts the app container only after every entry has passed, and reports `running`
>   only for a session whose drives are bound.
> - **The agent's checks, in this order, for every entry before anything is created.** It trusts
>   the control plane for the folder name and for `created`, and for nothing else.
>   1. *Shape.* At most 4 entries; `id` is a UUID; `folder` matches the grammar above; `created`
>      is a boolean; `host_path` and `container_path` pass path rules 1–7 of `control-api.md`
>      §Library drives, "Path rules", rule 7 applied across the entries. The bytes are the UTF-8
>      the JSON strings decode to, counted and compared as they are; the agent rewrites nothing.
>   2. *Sources.* `host_path` is not equal to, under or containing its homes root, its template
>      root, its compatibility-tools directory, the source of any `app.mounts` entry of this
>      assignment, or the source of any bind the agent itself adds to the app container. Each
>      path is compared as written, after lexical cleaning only (repeated `/`, `.` components
>      and a trailing `/` removed); the agent resolves nothing for this comparison.
>      *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* The same holds for every reserved name (one
>      in this command's `reserved_roots` or one the agent holds), because an alias of the root
>      arrives there and is not marked as one; one that fails is reported with the first drive's
>      `id` and with `path`, that name as sent ("The failure", below).
>   3. *The session's complete mount set.* `container_path` is not equal to, under or containing
>      the destination of anything the app container will have mounted: every `app.mounts`
>      entry (the managed home and a shared Steam library among them); the compatibility-tools
>      mount; every mount, device and tmpfs the agent itself adds or the runtime needs for that
>      session (GPU and input devices, driver volumes and library directories, `/run/udev`, the
>      display and sound sockets, the launch helper's socket, shared memory); and every volume
>      the image declares. Both sides of each comparison are normalized first (repeated `/`, `.`
>      components and a trailing `/` removed). Rule 6's reserved trees are refused in check 1
>      whether or not this session mounts anything there.
>   4. *Its mount policy.* `host_path` gets the verdict a session's read-write mount of it would
>      get: it must lie under a `:rw` entry of `QUASAR_APP_MOUNT_ALLOW`. The host decides which
>      of its paths a session sees; an admin token alone cannot expose a host directory.
> - **The drive identity.** A drive has **one identity: the uid and gid that own its root.**
>   Every id in this bullet is a host id, the one the host's kernel records on a file, whatever
>   a container's mapping calls it. The agent reads the owner with one no-follow stat of the
>   root, made with no capability, and does nothing else to the root or the folder until the
>   identity is settled. It refuses (`identity`) when the uid or gid is 0, when it cannot
>   establish the mapping, or when the ids the app's processes run as after the image's
>   entrypoint has dropped privileges (its effective `PUID` and `PGID`, the agent's defaults
>   included) do not map to that uid and gid. The image's entrypoint may run as the container's
>   uid 0 before that drop; it is image code, and no code from a home or a drive runs before it.
>   The helper runs as the drive identity with an empty capability set and no new privileges,
>   and never as host uid 0, whatever its uid is called inside its container.
> - **The helper.** The agent prepares every entry through an isolated helper, the library scan
>   helper's pattern (`control-api.md` §Library folders and scan mounts): a container on the
>   agent's own image that reaches the roots of this assignment and nothing else of the host,
>   with no network and no devices, running as "The drive identity" says. It has 30 s for the
>   assignment.
>   - *The root.* A directory *(Erratum to amendment 143, signed 2026-12-26 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* (a symlink at the
>     root's own path is not detected, because the engine follows it when it binds the root:
>     "A drive root is declared by its real path" below), owned by the drive identity, with no group or
>     other write bit (`mode & 022 == 0`). The operator makes it so. Anything else is
>     `root_unsafe`. The helper's own bind of a root holds outcome 4: a root that does not
>     exist is `root_unsafe`, whichever step finds it missing, and nothing is created.
>   - *The marker.* `.quasar-library-drive` directly in the root: a regular file, checked
>     without following a symlink. The operator creates it once. An unmounted disk leaves an
>     empty mount point with no marker, so nothing is ever created on the disk underneath.
>   - *The folder, `created: false`.* The helper creates `<root>/<folder>`, mode `0700`, with
>     one exclusive create that follows no symlink and fails if the name exists in any form. A
>     name that already exists is `folder_exists`: **a freshly minted folder that is already on
>     disk is refused, never adopted.** Nothing else is created. A session the agent prepares a
>     second time (it no longer holds it) after the helper already made the folder fails
>     `folder_exists` too, by design; a repeat for a session the agent still holds starts no
>     second preparation.
>   - *The folder, `created: true`.* The helper creates nothing. `<root>/<folder>`, opened
>     without following a symlink, must exist (`folder_missing`), be a directory and be owned by
>     the drive identity (`folder_unsafe`).
>   - The helper never changes the owner or mode of anything that exists.
> - **No other bind of the root.** After an entry's root and marker have passed and before its
>   folder is created or bound, *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* **no app container of this
>   host's agent has a mount whose source is equal to, containing or under a reserved name, other
>   than a drive's own bind of a folder, as the agent recorded it on that container.** The sources
>   are the ones the engine reports, compared by name (`control-api.md` §Library drives, "Which
>   names are compared"). Any reserved name counts, not only this root, because the list does not
>   say which alias is whose. That covers every app container the agent finds on its
>   engine under its ownership label, whichever agent process started it: a live session's, a
>   held or parked runtime's, and one that outlived its session in any other way. One the engine
>   has created and not yet started counts; one that has exited does not. A container
>   without this installation's ownership label is not found (`reserved_roots`, "A drive root
>   is declared by its real path"). It is judged
>   on the containers the engine has at that moment, and not on anything the control plane
>   recorded: a runtime the control plane
>   believes ended is found here. If one exists, or the agent cannot read the sources of them all,
>   the session fails (`root_in_use`) and nothing is created. The agent's own helpers run no app
>   code and are not app containers. It holds again for every container a swap builds
>   (§`session_swap_app`); the session's own earlier container has only a drive's own bind and so
>   does not count.
> - **What must be true of the bind.** For each entry the agent binds `<root>/<folder>` at
>   `container_path` in the app container. *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* **It tells the
>   engine all of this, in a form the engine enforces:**
>   1. the bind is read-write;
>   2. it is not recursive: no mount at or below the folder on the host is visible through it;
>   3. its propagation is private;
>   4. its source must exist. A missing source is never created, on any engine the agent
>      advertises on, and the session fails (`bind_failed`).
>
>   **Once the engine has created the container, and before the agent starts it, the agent reads
>   back what the engine reports of it.** If a bind's source, destination or one of the four is
>   reported otherwise than it was asked for, the container is not started and the session fails
>   (`bind_unverified`). What the engine does not report rests on what it was told. The agent
>   SHOULD also set `nosuid` and `nodev` where the engine takes them as options of the bind, and
>   never sets them by a privileged step. They are not required: a folder is only ever mounted into
>   its own user's sessions, and app containers cannot make device nodes. An operator who wants
>   them everywhere mounts the drive's disk that way. A session gets its own folder and never the
>   directory above it; that bind, not the folder's mode, is what separates users, since
>   sessions share one identity. The session keeps these binds for its whole life.
> - **The environment.** With at least one drive the agent sets two keys in the app container,
>   replacing any value in `app.env`: `QUASAR_LIBRARY_DRIVES`, the `container_path` values in the
>   order sent, joined by `:` (`/mnt/games:/mnt/games2`); and `QUASAR_LIBRARY_DRIVES_LAUNCH`, the
>   session's id. **`QUASAR_LIBRARY_DRIVES_LAUNCH` is the agent's key**: an agent of this
>   amendment removes any value of it that `app.env` supplies, from every app container, and
>   sets it only as above. The Steam image's launch wrapper adds only when
>   `QUASAR_LIBRARY_DRIVES_LAUNCH` is set: it then adds each path of `QUASAR_LIBRARY_DRIVES` to
>   the user's `libraryfolders.vdf` if no entry names it, and notes each path it added in a
>   record of its own in the home. The wrapper edits the file as the app user, after the
>   privilege drop, and follows no symlink at `libraryfolders.vdf` or at its record. A
>   `QUASAR_LIBRARY_DRIVES` without that key came from the catalog, not from this launch, and
>   the wrapper ignores it. **At every start, with or without the key, the wrapper removes from
>   `libraryfolders.vdf` each entry whose path is in its record and is not a path of this
>   launch**, and drops it from the record: a session that carries no drive, or no longer
>   carries one, does not leave Steam pointed at a path that is now something else's. Removing
>   an entry deletes no game. The wrapper reads and writes both files as the app user, after
>   the privilege drop, opens nothing at a recorded path, and ignores a record line that is not
>   a path in the container-path grammar. The record is the user's own file: this is tidiness, not
>   isolation, and an image without the wrapper step leaves the entry. The agent never opens a
>   file in a home or on a drive for this.
> - **The failure.** If any check, the identity, the helper or a bind fails for any entry, the
>   agent runs no app code and fails the session: `session_state{state:"failed",
>   reason_code:"library_drive_unavailable", library_drive:{id, reason}}` (§`session_state`).
>   It never drops an entry and never starts the session with fewer drives than it was sent.
>   `id` is the failing entry's and `reason` is one of: `invalid` (check 1),
>   `overlaps_host_root` (2), `overlaps_mount` (3), `not_allowed` (4), `identity`,
>   `root_unsafe`, `marker_missing`, `root_in_use`, `folder_exists`, `folder_missing`,
>   `folder_unsafe`,
>   `folder_failed` (the create failed for another cause), `helper_failed` (the helper could not
>   run or timed out), `bind_failed`, `bind_unverified`, and `changed` (an adoption whose drives
>   differ, below). `error` is the fixed string `library drive unavailable`, and no `detail` or
>   `app_log_tail` is sent: the path and the cause go to the agent's log only. The control
>   plane writes what the user reads. *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* One exception: when the
>   `reason` is `overlaps_host_root` or `root_in_use`, `library_drive` also carries `path`, the
>   reserved name that failed, byte for byte as it was sent (the first, when several fail); it is
>   absent when no name failed, as when the sources could not be read. The
>   agent cannot tell which drive a name belongs to; the control plane can, and tells the admin
>   (`control-api.md` §Library drives, "At launch"). It names no other path.
> - **Adoption.** A session that adopts a runtime (`adopt_session_id`, a claim or a park)
>   compares the `library_drives` it was sent with the set the runtime was built with, by `id`,
>   `folder` and both paths; `created` is not compared. Equal, both absent included: it keeps
>   the runtime's binds and its environment as they are and runs no check and no helper.
>   Different: it does not adopt, tears that runtime down as one it does not adopt, builds
>   nothing and fails the session. This comparison comes before the stream comparison. If it was
>   sent `library_drives`, it reports `library_drive_unavailable` with `reason: "changed"` and
>   the `id` of the first entry sent that the runtime was not built with, or of the first entry
>   when there is none. If it was sent none, it reports `failed` with `error`
>   `library drive unavailable` and no `reason_code`. The control
>   plane only sends an adoption for which they are equal (`control-api.md` §Library drives,
>   "Hot Loading"). An agent that builds fresh instead of adopting applies what it was sent, in
>   full.
>
> *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* `session_assign` and
> `session_swap_app` may carry **`reserved_roots`**, an array of at most 64 absolute host paths:
> the roots of this host's library drives, retired ones included (`control-api.md` §Library
> drives, "Reserved roots"), *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* and the aliases of those roots, as
> further entries that nothing marks as aliases: every rule here takes one as a root. It is sent only on a connection that supports drives, on every
> such command while the host has at least one, and omitted otherwise, never sent empty. The
> control plane reads the list when it enqueues the command, not when the session was scheduled.
> The control plane reads the list while it holds the host's row lock and hands commands to a
> connection in the order of those reads.
> - **For every session, whether or not it carries a drive**, the agent refuses a command when
>   the source of any `app.mounts` entry of that command is equal to, under or containing a
>   root in that command's list or a root the agent holds (the last bullet below). Both paths
>   are compared as written, after lexical cleaning only (repeated `/`, `.` components and a
>   trailing `/` removed).
> - *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* **A source under another source.** While the agent has a
>   reserved name to compare with, it also refuses a command in which the source of one
>   `app.mounts` entry is strictly under the source of another that it would mount read-write.
> - **A drive root is declared by its real path.** The agent resolves nothing for this
>   comparison of names, and a reserved root that does not exist on the host is compared as
>   written. A symlink in a reserved root's own path is the operator's responsibility.
>   *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* So is a container without this installation's ownership
>   label, and so is any other name of a drive's directory that is no entry of the list: the agent
>   does not notice it (`control-api.md` §Library drives, "A name nobody declared").
> - *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* **The comparison is made again for every app container the
>   agent builds**: a session's first container, a swap's replacement and a rollback alike, whether
>   or not the session carries a drive, whatever its own command carried, and whether or not the
>   agent held a root when the build began. Once the engine has created the container and before
>   the agent starts it, the source of each `app.mounts` entry, as the engine reports it, is
>   compared with the roots the agent then holds and those of the container's own command, and "A
>   source under another source" is applied to them again. If one
>   is equal to, under or containing such a root, or is under another as that rule forbids, or the
>   agent cannot read the sources, the container is not started and is removed. **An agent that then
>   holds no reserved name, for a command that carried none, compares nothing, reads nothing for
>   this and starts the container.** A session's first
>   container fails the session, with the `failed` the agent reports for an app container it
>   could not start and the fixed `error` below; a swap's replacement is a failed swap and
>   rolls back as any other; a rollback that fails it fails the session the same way.
> - The agent refuses the command when `reserved_roots` holds more than 64 entries, or an entry
>   that is not an absolute path in the form path rule 1 of `control-api.md` §Library drives
>   requires.
> - A scan job carries no `reserved_roots`: the library scan helper's read-only binds are
>   outside this rule. This is safe because the helper reads only folders the scanned home's
>   vdf maps, and a folder name is served to no user; a scan that enumerates a mount would need
>   this rule.
> - The refusal of a command for a name, and the failure of a container by the comparison made
>   again, carry the fixed `error` `a mount of this app is not allowed on this host`, with no
>   drive classification (the session may carry no drive), `detail` or `app_log_tail`. The path,
>   the root and the cause go to the agent's log only.
> - A drive's own bind of a folder is not an `app.mounts` entry and is not subject to this.
> - The agent holds every root in the list of the latest `session_assign` or
>   `session_swap_app` it received on this connection (none when that command carried no list),
>   and every root sent as a drive's `host_path`, from that `session_assign` until that
>   session's runtime is gone. No other command changes what it holds.

> *(first-run-experience §S2, additive, 2026-08-09)* The `app` object may also carry an optional
> **`network`: `"none" | "bridge"`** — the docker network mode for the app container.
> This is a **per-app requirement, not a host setting**: app containers default to `--network
> none` (correct for almost everything), but Steam's first boot must reach the internet to
> download `steamui.so` or it clean-exits and the session dies as "media path interrupted"
> (#463). The control plane resolves it server-side (`apps.runtime_spec.network`, else the app's
> runtime preset's `network` column, `schema.md`) and sends the winner here — **the agent does no
> merging**. Omitted/`null`/empty ⇒ the agent's existing host fallback chain
> (`QUASAR_CONTAINER_NETWORK`, else `none`) — byte-identical behaviour for every older control
> plane and every app that states no preference.
>
> Accepted values: **`none` | `bridge`**. Anything else fails the session via `ack{ok:false}` with
> a message naming the offending value; the agent never passes an unrecognised string to the
> container runtime.
>
> **`host` is not accepted over the wire**, and this is deliberate rather than an oversight.
> `--network host` does not widen the container's reach — it removes the network namespace, so the
> app shares the host's stack: every service on host loopback (the control plane, Postgres, the
> docker proxy, any admin-only port an operator assumed a tenant workload could not reach) becomes
> reachable, and the container can bind host ports itself. This field is portable — the control
> plane resolves it from an app's `runtime_spec` or a runtime preset materialized from a catalog
> image manifest authored on another machine — so honouring `host` here would let a manifest
> dissolve the isolation boundary on every host that installs it.
>
> The agent **does** accept `host` from its own `QUASAR_CONTAINER_NETWORK` environment knob, which
> is set by the operator of that specific machine and travels nowhere. The asymmetry is the point:
> host networking stays a host-administration decision and never becomes an app property. An agent
> that receives `"host"` in `AppSpec.network` must reject the session even when its own knob is set
> to `host`. The control plane constrains the value at earlier layers too (the `runtime_presets.network`
> `CHECK`, the admin API's `400 validation_failed`, and P5 manifest install validation) — this is
> the agent's **independent backstop**, because the wire is not a trusted input regardless of how
> many earlier layers exist. Additive; no existing field or shape changes.

> **Amendment 39 — parked sessions and adoption (#759).** *(Approved in principle by the operator
> 2026-10-18; text reviewed before landing.)* Two optional top-level fields, sent only to an
> agent that advertised `parked_sessions_v1` (§`register`). A control plane with this amendment
> sends `kind` on every assign to such an agent while `steam_warm_enabled` is on, and omits it
> while the switch is off, so with the switch off no runtime is held and a game exit ends as
> before. Additive; no existing field or shape changes.
> ```json
> { "type": "session_assign", "id": "<command-id>", "session_id": "<play uuid>", "gpu_index": 0,
>   "kind": "play", "adopt_session_id": "<parked uuid>",
>   "app": { "...": "..." }, "stream": { "...": "..." }, "resources": { "...": "..." },
>   "video_topology": "stream_only" }
> ```
> - **`kind`**: `"play"` or `"parked"`. Omitted means `"play"`. A **parked** session is a warm
>   Steam that nobody watches (`control-api.md` §Warm Steam). Its `app` is the Steam parent app
>   with `STEAM_STARTUP_FLAGS=-silent`: no game and no Big Picture. Its `video_topology` is always
>   `stream_only`. For a parked session the agent:
>   - builds it as it builds a play session, but expects no viewer. There is no idle reap, and no
>     app-boot watchdog, because a `-silent` Steam may never draw a window.
>   - mounts the launch helper although `STEAM_STARTUP_FLAGS` names no appid. The helper starts
>     in watch-only mode and arms on its first `launch`.
>   - reports `starting` → `running` as for any session, and neither `app booting` nor
>     `app presented`.
>   - never ends it on its own for a game exit. It ends on `session_stop`, or as any session ends
>     when its container or pipeline fails.
> - **`adopt_session_id`**: a parked session, or a play session that ended with `runtime_held`
>   (§`session_state`), whose runtime this session takes over. The control plane has already
>   ended that row.
>   - **The agent decides the adoption at `session_start`; a `session_assign` alone never
>     adopts.** Until then the runtime runs on under the adopted id, so an assign that is lost,
>     refused or followed by a `session_stop` leaves it there. The agent sends no non-terminal
>     report under `session_id` before it has adopted the runtime or holds none under the adopted
>     id: a fresh build first waits for the declined runtime's teardown, and fails the session if
>     that teardown does not finish. The control plane moves the managed-home hold on that first
>     report (`control-api.md` §Warm Steam, "Claim").
>   - **The agent adopts the runtime when it holds it on `gpu_index`.** The compositor, app
>     container, encode and WebRTC tail are kept and re-labelled `session_id`. From then on every
>     report for it (`session_state`, `session_metrics`, trace events, signaling,
>     `heartbeat.running_sessions`) carries `session_id`. Nothing more is sent under the adopted
>     id until its runtime has ended (above).
>   - **Otherwise it builds the session fresh from `app`**, exactly as for an assign without the
>     field (after an agent restart, with the container gone, or when the runtime is on another
>     GPU). An adoption therefore never fails because the runtime was lost. A runtime the agent
>     holds under the adopted id but does not adopt is torn down as if `session_stop` had arrived
>     for it, before the fresh build uses the managed home.
>   - **It does not adopt** when `stream.codec`, `stream.fps`, `stream.bitrate_kbps`,
>     `stream.h264_profile` or `stream.mic` differs from what the runtime was launched with (the
>     launch values, not what ABR has moved the bitrate to), or `stream.width` / `stream.height` is
>     larger than the runtime's launch size: it tears that runtime down and builds fresh. The
>     control plane checks the same before it claims (`control-api.md` §Warm Steam, "Claim"); this
>     is the agent's backstop.
>   - *(Amendment 59, accreleus/quasar#1133.)* **An agent that advertised `adopt_restream_v1`**
>     compares instead only `stream.mic`, and `stream.width`, `stream.height` and `stream.fps`
>     against the size and frame rate the runtime was **built** with (an earlier adoption does not
>     lower them). It does not adopt when `stream.mic` differs or any of the three is larger; it
>     tears that runtime down and builds fresh, as above. Otherwise it adopts whatever
>     `stream.codec`, `stream.h264_profile` and `stream.bitrate_kbps` say. On `session_start`,
>     before step 1 below and before the runtime is re-labelled `session_id`, it moves the warm
>     runtime to the play session's stream:
>     (a) it sets the encoder's target bitrate to `stream.bitrate_kbps` and restarts ABR from it,
>        as at launch;
>     (b) when `stream.fps` differs from what the runtime encodes, it moves the encoded frame
>        rate to it live, as the ABR frame-rate ladder does (never above the built rate);
>     (c) when `stream.codec` or `stream.h264_profile` differs from what the runtime encodes, it
>        replaces the encoder and the media tail after it (parser, payloader, and `webrtcbin` or
>        the WebTransport sender) with ones built for the new values. The compositor, the app
>        container and Steam keep running. The old encoder reaches `NULL` and has released its
>        hardware encode session (NVENC, VCN or VA) and its VRAM **before** the new encoder is
>        built: the session reserves one encode slot, never two. When the old effective encoder
>        is NVENC, `QUASAR_NVENC_DEFER_TEARDOWN` keeps its meaning: the old pipeline is parked as
>        at a session end, and the new encoder is not started until that deferred teardown has
>        completed. That teardown waits until the host holds no live encode lease, so **an
>        adoption whose old encoder is NVENC is never done warm while another encoder is live on
>        that host**: the agent takes the failure branch without trying (c), step `nvenc_drain`.
>        It never destroys the NVENC session early: the NVIDIA driver has a use-after-free when an
>        encoder is destroyed while another is live.
>
>     **Advertising `adopt_restream_v1` promises (a)–(c).** An agent that cannot do one of them
>     for a given adoption takes the failure branch below; it never adopts on the old encoder, so
>     the session's `codec` and `h264_profile` are always what is encoded.
>
>     **A codec change across encoder families is never done warm.** What the compositor emits is
>     fixed when it is built, by the effective encoder's family: `memory:VulkanImage` NV12 for the
>     Vulkan encoders, `memory:CUDAMemory` BGRA for NVENC, system-memory RGBx for VA, I420 for
>     `openh264enc`. When the new codec's effective encoder is of another family than the old one
>     (for example H.264 on Vulkan to HEVC on NVENC, on a host where Vulkan HEVC is disabled), the
>     agent takes the failure branch without trying (c), step `encoder_family`. The Vulkan
>     encode-ring depth is not such a setting: it is pinned once for the whole agent process at
>     start, from the host's Vulkan HEVC knob, so every Vulkan session on a host that encodes HEVC
>     on Vulkan already runs at depth 2.
>
>     **One deadline covers (a)–(c): 5 s from `session_start`** (provisional, to be measured on
>     the lab by accreleus/quasar#1133). If they have not finished by then the agent aborts the
>     step in flight and takes the failure branch, step `deadline`. An encoder that step had
>     created is released, as in (c), before the fresh build starts, so the one-slot rule holds.
>
>     **Signaling during (a)–(c).** The new viewer has no offer yet: step 4's offer is made after
>     them, for the new tail. An `answer`, `ice` or `restart_ice` for `session_id` that arrives
>     before that offer is dropped (logged at DEBUG); the client answers step 4's offer, and that
>     offer also satisfies a `restart_ice`.
>
>     From then on the play session's `stream` is the runtime's: ABR's ceilings, a later park on
>     exit and the next adoption's `mic` compare read it. Only the built size and frame rate stay
>     as they were. When the play session's `stream` matches what the runtime encodes, none of
>     (a)–(c) runs.
>
>     **If any of (a)–(c) fails, or is not tried (above)**, the runtime is torn down as a declined
>     runtime: terminal proof under the adopted id, before any report under `session_id`. The
>     agent then builds the session fresh from `app`, exactly as for a runtime it does not adopt,
>     and logs `adopt_restream_failed` at WARN with the step (`bitrate`, `fps`, `encoder`,
>     `encoder_family`, `nvenc_drain`, `transport` or `deadline`) and the error. No game was launched in the
>     runtime: step 1 below has not run. The control plane sees an ordinary fresh build
>     (`starting`, then `running`); no field reports the failure, and the session's stream values
>     are still right, because the fresh build uses them.
>
>     **A deterministic (c) failure is remembered for the connection epoch.** When (c) fails on an
>     element or caps error, or the encoder refuses to be created, the agent records the GPU, the
>     new `stream.codec` and the new `stream.h264_profile`. A later adoption that needs (c) for
>     the same three builds fresh at once, without trying it, whoever's session it is: the record
>     describes the hardware and the driver, not a user. A `deadline` miss and an `nvenc_drain`
>     are never recorded, because they depend on load. A reconnect clears the record. Nothing is
>     sent for it.
>
>     An agent that did not advertise the capability compares as the bullet above says, and does
>     none of (a)–(c).
>   - *(Amendment 106, accreleus/quasar#1214.)* **An agent that advertised
>     `adopt_restream_transport_v1`** (and so `adopt_restream_v1`) also adopts when the adopting
>     session's `transport` (omitted ⇒ `"webrtc"`) differs from the assigned `transport` of the
>     session whose runtime it adopts (the one `adopt_session_id` names; a parked session's is always
>     `"webrtc"`), and moves the runtime to it, after (a)–(c) and still before step 1 below and the
>     re-label. A client fallback leaves a session's assigned transport unchanged: a
>     `"webtransport"` play whose client fell back to WebRTC still counts as `"webtransport"`.
>     (d) **to `"webtransport"`**, when the agent serves WebTransport for this session (its
>        listener is up and it holds the token hash this `session_assign` carried): it attaches a
>        WebTransport sender to the runtime's encoded video and its Opus audio, beside the WebRTC
>        tail, which stays as the client's fallback (amendment 54). **To `"webrtc"`**: it releases
>        any WebTransport sender the runtime still carries; that runtime's last client already
>        ended with its session. Neither direction touches the encoder or the compositor: both
>        transports carry the session's one encoded stream (`transport-webtransport.md`
>        §Relationship to the invariants). When (c) also runs, the tail it builds is already the
>        adopting session's transport's, and (d) is that part of (c).
>
>     A `"webtransport"` assign that the agent cannot serve now is not a failure: the adoption goes
>     on with no WebTransport sender, and the client falls back, exactly as for a fresh session
>     (amendment 54, "an agent that cannot serve it now … answers `ack{ok:true}`").
>
>     **PyroWave.** When the assign also carries `pyrowave` with `wanted: true`, (d) attaches the
>     PyroWave branch too (`codec-pyrowave.md`), as at launch. What the compositor emits is fixed
>     when it is built (above, "A codec change across encoder families"), and a PyroWave grant
>     changes it on the Vulkan path (BT.709 conversion for PyroWave's zero-copy input). So **a
>     PyroWave adoption is done warm only when the runtime's compositor was built as a launch with
>     a PyroWave grant on the same effective encoder would build it** (in practice: a runtime a
>     PyroWave play left behind). Otherwise the agent takes the failure branch without trying (d),
>     step `transport`. A grant with `wanted: false` needs no branch: the runtime is adopted and the
>     grant kept, as at launch. A WebRTC adoption releases any PyroWave branch with the sender.
>     Such a runtime keeps its PyroWave frame source through every rebuild of its encode tail, so a
>     later PyroWave adoption of it finds one. PyroWave encodes the compositor's frames ahead of
>     any restream's scaling or frame-rate change. So for adopted PyroWave, `hello_ack.video` gives
>     the compositor feed's width, height and fps, not the restreamed stream's. The `PWV1Header`
>     carries that same frame rate, and every SOF carries the matching dimensions
>     (`codec-pyrowave.md` §`hello_ack`). The per-frame budget divides by that feed fps, not by the
>     play's launch fps (`codec-pyrowave.md` §Rate, "Clamp"). The control plane still computes the
>     target from the play's launch plan. An agent that has no frame source, or cannot state its
>     size, takes the failure branch, step `transport`.
>
>     **The sender belongs to the session, not to the runtime** (accreleus/quasar#1197). The agent
>     registers a WebTransport sender under the id the client presents in `hello`: on an adopted
>     runtime the play `session_id`, never the id the runtime was built under. The session's
>     accepted token hashes are held under that id from its `session_assign`, whether the agent
>     adopts or builds fresh. The agent keeps the session's token records, with their expiry and
>     single-use state, across the adoption and every later rebuild of the runtime's encode tail
>     while the session holds it ((c) of this adoption, or any later encoder restart). A rebuild
>     closes an attached WebTransport connection as a lost connection, and the client reconnects
>     onto the new tail (`transport-webtransport.md` §Authentication and tokens, "Reconnect"). The
>     registration ends when the session ends, as for any session, even when its runtime lives on
>     held or parked.
>
>     **Timing.** Once the agent holds the assignment, an otherwise valid `hello` for `session_id`
>     is answered `session_not_ready`, without consuming its token, while the adoption, a fresh
>     build after a declined adoption, or a rebuild of the encode tail is pending. The client
>     retries it within the token's TTL (`transport-webtransport.md` §Hello). The agent serves the
>     staged sender only after the adoption has committed (the runtime is re-labelled
>     `session_id`) and the sender is usable. A sender staged for an adoption the agent declined is
>     never served; the client's retry reaches the fresh build. The ordinary `auth_failed` and
>     `session_ended` rules apply throughout: an unknown, expired or consumed token is
>     `auth_failed`, and a session that is stopping or ended is `session_ended`. Transport readiness
>     is independent of `ready_to_reveal` (`control-api.md` §Session lifecycle fields). Step 4
>     below is unchanged: the agent sends its fresh offers for the WebRTC tail whatever the
>     transport, and for a `"webtransport"` session they serve a client that falls back, as on a
>     fresh session.
>
>     **One deadline covers (a)–(d):** the same 5 s from `session_start`. Its expiry is logged as
>     step `deadline`. **If (d) fails, or is not tried (PyroWave, above)**, the agent takes
>     amendment 59's failure branch, with its teardown and fresh-build rules: the runtime is torn
>     down as a declined runtime and the session is built fresh, on its own transport. A failure of
>     the transport work is logged as step `transport`, also when that work is done inside (c), and
>     is never recorded for the connection epoch: it depends on the listener and the runtime, not
>     on the GPU and the driver. The logged error is `compositor-incompatible`, `feed-missing` or
>     `config-unproducible` for the matching PyroWave failure, or the actual attachment error for
>     any other transport failure.
>
>     **Advertising `adopt_restream_transport_v1` promises (d)** in both directions and the
>     registration rule above. An agent never adopts a `"webtransport"` session onto a runtime it
>     serves only over WebRTC while it could serve WebTransport: it does (d) or takes the failure
>     branch. An agent that did not advertise the capability does not do (d). The control plane
>     compares the same two assigned transports. It never claims across transports on a host whose
>     current connection did not advertise the capability (`control-api.md` §Warm Steam, "Claim",
>     check 4), nor parks a `"webtransport"` play's runtime there (`control-api.md` §Warm Steam,
>     "Park on exit"). For an adoption across transports, in either direction, it sends
>     `session_assign` and `session_start` only on a connection that advertised the capability,
>     even when the claim or the park read it on an earlier one. When the dispatch connection lacks
>     it, the session takes the existing assign or start failure path, with its cleanup
>     (`control-api.md` §Warm Steam, "Claim").
>   - **A play session on an adopted runtime.** On `session_start` the agent:
>     1. sends the launch helper `launch <appid>`, the appid being the one after `-applaunch` in
>        the play `app`'s `STEAM_STARTUP_FLAGS` (read as for a derived tile today), or
>        `bigpicture` when the flags name none;
>     2. reports `starting`, then `running` with detail `app booting` in one `session_state` *(amendment 46)*, and holds `app presented` until the game's
>        window shows, Steam needs the user, or the reveal cap passes, as for a Steam tile launched
>        with the helper;
>     3. resets the display to the new viewer's defaults, so the adopting session starts with
>        the new viewer's display, not the old viewer's: an old viewer's render override is
>        dropped (the render size follows the stream again), and the UI scale returns to its
>        default. It moves the render size and the stream size to the play session's
>        `stream.width` / `stream.height` when either differs from the runtime's current one
>        (its current render size, that override included, and its encoded size), as a
>        `session_display_update` carrying both would. An encoder that cannot resize live keeps
>        the held size, and `session_metrics` reports what is encoded;
>     4. sends a fresh `offer` for each peer connection under `session_id`, unasked, as it answers
>        `restart_ice` (§Signaling relay). The new viewer is a new peer. When a transport last
>        negotiated with the ended session's viewer, the agent replaces it and sends one further
>        `offer` for that `pc`, as amendment 27 describes (`signaling.md` §Mid-session
>        reconnection).
>
>     The app-boot watchdog starts at the adoption. *(Amendment 117, accreleus/photon#113, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation, a
>     clarification: this said the idle window starts there too.)* The idle window starts when
>     the game the adoption launches first presents, as at a launch (`control-api.md` §Session
>     lifecycle fields, "`idle_timeout` on a session no client attached to"); until then the
>     app-boot watchdog is the bound.
>     *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
>     Whether a client's media transport ever connected is counted for the adopting session
>     from its adoption: one that connected for the ended session does not count.
>   - **A parked session on an adopted held runtime.** The game is not relaunched, the helper
>     returns to watch-only, and the session runs as any parked session.
>   - `resources` is the budget the runtime already had. An adopting session reports no
>     `home_seed`: nothing is provisioned.

> **Amendment 49 — Region and Input values (#845).** *(Approved in principle by the operator
> 2026-10-26; text signed off before landing.)* The control plane sets nine keys in the env of every
> `app` it sends in a `session_assign` or `session_swap_app`: `TZ`, `LANG`, `LC_TIME`,
> `LC_NUMERIC`, `LC_MONETARY`, `LC_MEASUREMENT`, `LC_PAPER`, `XKB_DEFAULT_LAYOUT` and
> `XKB_DEFAULT_VARIANT` (`control-api.md` §Region and Input settings). The agent passes them to the
> app container like any other env key. No field or message changes. The agent also:
> - **builds the session's keymap from them.** When it builds a session's compositor, the keymap
>   is the layout in `XKB_DEFAULT_LAYOUT` with the variant in `XKB_DEFAULT_VARIANT`; with no
>   `XKB_DEFAULT_LAYOUT` it is `us`, as today. A keymap that does not build falls back to `us`
>   with a warning and never fails the session. A swap keeps the session's keymap. A `local_only`
>   session has no compositor; its container still gets the keys.
> - **does not adopt a runtime started with other values.** Beside the `stream` checks above, it
>   does not adopt when any of the nine keys in `app.env` differs from the value the runtime's
>   container was started with (a key absent from both is equal): it tears that runtime down and
>   builds fresh. The control plane does not compare them before it claims, so this check is the
>   only one.
>
> An agent without this amendment passes the keys to the container, keeps the `us` keymap, and
> adopts as before.
>
> *(Amendment 49 note, #902, signed off 2026-10-28.)* An agent replaces a keyboard layout and
> variant pair it cannot find in its own keyboard data with `us` and an empty variant, and logs one
> warning, before the app container or the compositor sees the pair. The adoption compare uses the
> replaced values.

### `session_start` — bring the pipeline up
```json
{ "type": "session_start", "id": "<command-id>", "session_id": "<uuid>" }
```
The agent realizes the assigned `video_topology`, then reports
`session_state: starting` → `running`. Once `running`, the agent's `webrtcbin` is the offerer and
the signaling relay (below) can carry the offer to the client for `stream_only`.
For `local_only`, `running` means the console session is **displaying** *(amendment 19)*: its
container is alive, its desktop holds the display on the console card, and a frame is on screen.
A still desktop is displaying. No offer is emitted.

*(Amendment 88, accreleus/quasar#1451, 2026-11-16, erratum.)* A stop can reach the agent between
the `session_assign` ack and `session_start`, and the agent then drops the pending assignment.
So while a stop of the session is in its grace (it began less than the `session_stop` ack
timeout ago), the control plane does not send `session_start`, and an `ack{ok:false}`
to a `session_assign` or `session_start` sent before the stop does not fail the session: the
session is already `stopping` and ends `stopped` with the stop's reason, as `control-api.md`
§`DELETE /v1/sessions/{id}` says. A start whose ack is lost or times out is not a refusal and
changes nothing here. No message changes.

### `session_stop` — teardown + release
```json
{ "type": "session_stop", "id": "<command-id>", "session_id": "<uuid>", "reason": "user_requested" }
```
`reason` ∈ `user_requested | idle_timeout | host_draining | admin | error | entitlement_revoked`.
The agent tears down and reports `session_state: stopping` → `stopped`. The reservation is
released when `stopped` arrives. *(Amendment 123, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation: a `session_stop` that arrives
during the never-connected idle reap's teardown is followed by that reap's `failed` instead,
§`session_state`, "Amendment 123".)* *(Amendment 23, #503, signed off by the operator 2026-10-10:
`entitlement_revoked` is sent when the session's owner lost access to its app, `control-api.md`
§Derived tiles. Additive: `reason` is informational, and an agent tears down the same way
whatever its value. A stop the agent did not take is sent again, §Reconnection &
reconciliation.)*

*(Amendment 124, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1880. No message, field, value or capability is new.)*
**The teardown bound.** An agent gives one session end **90 s** in all. The clock starts when
the agent receives the first `session_stop` for a session it runs, or when it decides the end
itself (an idle reap, a peer that left, a game that exited, a drain), whichever comes first. A
repeated `session_stop` does not restart it. It is one deadline for the whole teardown, which
every step inherits: ending the client's transports, the wait for a game to quit and finish its
exit cloud sync, the app container's stop, the pipelines. It is not a limit per step.
- **The cloud-sync wait gives way.** The wait for a Steam game to quit and finish its exit cloud
  sync is at most 30 s, as before, and at most what the deadline leaves once the container
  stops after it are kept back: two stops of the configured window
  (`QUASAR_APP_STOP_TIMEOUT_SECS`, 10 s by default) and 12 s, so 32 s by default. An agent with
  the default window that reaches the teardown within 28 s of the stop therefore waits the
  whole 30 s. One that reaches it later waits less, down to nothing: that is a stop which
  arrived while the agent was inside an app swap, which it finishes or abandons first. So does
  one with a window above 24 s; from 39 s the kept-back time takes the whole deadline, and the
  forced stop below can cut the window short. The game is still asked to quit, and the
  container stop that follows gives it that stop's own window.
- **At the deadline**, checked on each heartbeat while the agent is connected, an agent whose
  teardown has not finished stops the session's app containers itself, by the engine's stop and
  then its kill, and asks again every 30 s until the teardown has finished: a teardown stuck
  before its launch can still start a container. This is what takes the home's
  mount away when the teardown is stuck somewhere else.
- **What it reports.** Nothing new and nothing early. The terminal `session_state` is sent only
  when the teardown has in fact finished, and with `terminal_home_cleanup_v1` only when the
  cleanup is proven, as before. Until then the session stays in `heartbeat.running_sessions`.
  The deadline never makes an agent report `stopped` or `failed` for a session whose encoder,
  pipelines or containers may still exist: an explicit `running_sessions` list without a session
  is the agent's statement that it holds nothing of that session, unless it reported the
  session's runtime held (`runtime_held`).
- **What the bound is not.** It is not a promise that the terminal report arrives within 90 s.
  A teardown stuck where the agent cannot interrupt it (an encoder or pipeline call that does
  not return) stays listed until the agent restarts, whose boot sweep removes what is left. What
  the control plane does with a session that stays `stopping` is in `control-api.md` §Session
  lifecycle fields, "The teardown bound".
- **A held runtime** (amendment 39) that is released is torn down under the same deadline. It is
  not listed, as before.
- **An agent without this amendment** keeps no deadline on the whole teardown. The control
  plane's side is the same for it.

*(Amendment 39, #759, approved in principle by the operator 2026-10-18; text reviewed before
landing.)* `reason` also takes `parked_expired | parked_evicted | parked_superseded`, which stop a
parked session: its idle deadline passed, a launch needed its room, or its user launched an app
outside its Steam family (`control-api.md` §Warm Steam). Informational like the rest: the agent
tears down the same way, and the app container gets its normal stop window, so a cloud sync in
progress can finish. A `session_stop` for a play session that ended with `runtime_held` releases
the held runtime at once (§`session_state`).

### `session_transport_token` — a new transport token (amendment 54, accreleus/quasar#1026)
```json
{ "type": "session_transport_token", "id": "<command-id>", "session_id": "<uuid>",
  "wt_token_hash": "<hex sha-256>", "wt_token_expires_at": "2026-11-06T12:01:00Z" }
```
Sent for each token minted by `POST /v1/sessions/{id}/transport-token` (`control-api.md`). The
agent adds the hash to the session's accepted tokens, exactly like `session_assign`'s, and answers
`ack{ok:true}`; it answers `ack{ok:false}` for a session it does not hold. **The control plane
returns the token to the client only after the `ack{ok:true}`**, so a client never presents a
token its agent has not been given. A swap, a display update or a takeover does not invalidate a
token. An agent that never listed `"webtransport"` in `capacity.transports` is never sent this
message.

### `session_pyrowave` — withdrawn (amendment 58, accreleus/quasar#1059)
Amendment 55 defined `session_pyrowave`, the relay of a mid-session "Ultra-low latency" toggle.
Amendment 58 (owner review 2026-11-07, pre-approved) withdraws it before any build implemented
it: 0.6 decides PyroWave only at launch, and switching a running session on to PyroWave is
deferred to 0.6.1, under its own amendment. The control plane never sends it, and an agent need
not handle it (it treats it as any unknown downstream `type`). The agent's
own switches (`codec-pyrowave.md` §Switching codec) are unchanged.

### `session_swap_app` — swap the source app, transport stays live (P2-02)
Tells the agent to swap a `running` session's **source container** behind its interpipe boundary
while the encode + `webrtcbin` tail (and thus the WebRTC transport) stay up. `app` is the same
`AppSpec` shape as `session_assign.app`.
```json
{
  "type": "session_swap_app",
  "id": "<command-id>",
  "session_id": "<uuid>",
  "app": { "image": "ghcr.io/quasar/game-bar:latest", "args": [], "env": {}, "mounts": [], "gpu": true }
}
```
The control plane has already validated ownership, swappable state, and that the new app **fits
within the held reservation** (`control-api.md`) before sending this — the agent does not re-check
the budget; it must keep the swapped container within the same `resources` the session was
assigned.

*(Amendment 108.)* On a connection where `session_lifecycle_v1` was advertised and echoed,
`session_swap_app` also carries **`"swap_id": "<uuid>"`**, minted by the control plane when it
accepted the swap (`control-api.md` `POST /v1/sessions/{id}/swap`). It differs from `id`, which
correlates the `ack`: `swap_id` names the swap in the agent's `session_state` reports
(§`session_state`) and in its `session_lifecycle` stamp. An older agent never receives it.

**Ack semantics (swap-specific — differs from assign/start).** The agent replies
`ack{ id, ok, error? }`:
- `ack{ok:true}` — the agent accepted the swap and will attempt it; progress comes via
  `session_state`.
- **`ack{ok:false, error}` — the agent rejected the command (e.g. it does not hold this session,
  or the spec is unusable). The session is left running the *previous* app and stays `running` —
  the swap is a no-op.** This is the load-bearing difference from `session_assign`/`session_start`,
  where `ack{ok:false}` fails the session *(amendment 88: unless a stop of that session is in its
  grace, §`session_start`)*: **a rejected swap never fails the session.** The control
  plane surfaces the swap as failed to the caller but does not change session state.

**`session_state` callbacks during a swap** (top-level `state` stays `running` throughout — swap
does not change the reservation; see `schema.md`):
- `session_state{ state:"running", detail:"swapping" }` — swap in progress.
- *(On a `session_lifecycle_v1` connection the success report is `swap complete` only, §`session_state`,
  amendment 108 erratum; the generic form below is the legacy rule.)*
- `session_state{ state:"running", detail:"<running detail>" }` — **swap succeeded**; the new app
  is the source. The control plane sets `sessions.app_id` to the new app on this callback.
- `session_state{ state:"running", detail:"swap failed; rolled back" }` — swap failed but the
  agent **restored the previous app**; the session keeps running it. `app_id` is unchanged. (Per
  the state machine, `error` is set only with `failed`, so the failure reason rides in `detail`.)
- `session_state{ state:"failed", error:"<reason>" }` — swap failed and the previous app could
  **not** be restored; the session is terminal and its reservation is released (the normal `failed`
  path). **Roll back when possible; only fail the session when rollback is impossible.**

**RH05 #341 managed-home recovery hold:**
These running swap callbacks do not echo the
`session_swap_app.id`, so a repeated or out-of-order completion or rollback
cannot prove which managed-home target operation has finished. The control
plane retains a durable target-claim hold across such callbacks and synthetic
session reaping **only when the dispatching connection epoch advertised
`terminal_home_cleanup_v1`**. The original assigned home has the same
conditional hold. Only proven no-delivery before socket handoff, a matching
negative ack on the same command connection epoch, a terminal `session_state` from that
capability's authenticated owner-host connection for the exact historical
session, or audited repair may clear a hold. An ack timeout is not rejection;
a late negative ack after control-plane restart has no in-memory command-to-
hold correlation. Older agents do not create new RH05 holds and their terminal
reports do not certify cleanup; their claim remains marked as historically
unprotected.
*(Amendment 108:)* on a `session_lifecycle_v1` connection the resolutions carry `swap_id` and so do
name their swap; the hold rules above are unchanged and stay keyed on `terminal_home_cleanup_v1`.

> **Amendment 39 — `in_place`: Steam game A to Steam game B in one Steam (#759).** *(Approved in
> principle by the operator 2026-10-18; text reviewed before landing.)* One optional field,
> `"in_place": true`, sent only to an agent that advertised `parked_sessions_v1` (§`register`),
> and only when the session's current app and `app` are two derived tiles of one Steam parent
> (`control-api.md` §Warm Steam, "Quick switch"). It asks the agent to keep the container and
> switch games inside the running Steam. A is the appid after `-applaunch` in the running app's
> `STEAM_STARTUP_FLAGS`; B is the one in `app`'s.
> 1. The agent reports `session_state{state:"running", detail:"swapping"}`.
> 2. The launch helper sends `WM_DELETE_WINDOW` to the window whose `STEAM_GAME` is A, as a player
>    closing it would. If A's process tree has not ended 20 s later, it sends the tree SIGTERM,
>    then SIGKILL 10 s after that. A's exit does not end the session.
> 3. The agent waits for Steam to finish A's exit cloud sync, up to 60 s.
> 4. The helper runs `launch <B>`. Once it has, the agent reports `swap complete`, and the control
>    plane commits `app_id` on it as for any swap. The agent then reports `app booting` and holds
>    `app presented` as for a launch (§`session_assign`, adoption step 2).
> 5. If B cannot be launched, there is nothing to roll back to, because A is gone. The session
>    ends `stopping` → `stopped` with `detail: "game exited"`. The agent never reports
>    `swap failed; rolled back` for an in-place swap.
>
> - The steps are bounded, so `swap complete` or the session's end follows the ack within 100 s.
>   That is inside the control plane's 2-minute limit on an unresolved swap (`control-api.md`
>   §Derived tiles).
> - The agent swaps in place only when it holds the session's launch helper and `app` differs
>   from the running container's spec in `STEAM_STARTUP_FLAGS` alone. Otherwise it does today's
>   container swap, as an agent that ignores the field does.
> - Ack semantics are unchanged: `ack{ok:false}` leaves A running and the session `running`.
> - No container starts or stops, so the swap stays within the held reservation and the managed
>   home it already holds.

> **Amendment 116 — a swap keeps the session's library drives (accreleus/quasar#1831).**
> *(Amendment 116, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* `session_swap_app` carries no
> `library_drives`, as it carries no `compat_tools`. It may carry `reserved_roots`, applied to
> the target's `app.mounts` as on an assign (§`session_assign`, `reserved_roots`); a target that
> fails the comparison of names is `ack{ok:false}`, and *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
> the comparison is made again for every container the swap builds, as `reserved_roots` says, for a
> session with or without a drive and whether or not the swap carried a list.
> - **A session with no drive** hands the target nothing and does not add, replace or remove
>   `QUASAR_LIBRARY_DRIVES` in the target's `app.env`.
> - **A session with drives** gives the target its binds and its two environment keys,
>   replacing any value in the target's `app.env`.
>   - *Before it accepts the swap* the agent runs, for the target: check 3 of §`session_assign`,
>     `library_drives`, for each retained `container_path` against the target's complete mount
>     set; check 2, each retained root against the target's `app.mounts` sources; and the drive
>     identity against the target's effective `PUID` and `PGID`. A failure of any is `ack{ok:false}`: the current app
>     keeps running.
>   - *For every container the swap builds*, the replacement and a rollback alike, the folder
>     is never created: it must pass the helper's root, marker and `created: true` checks
>     again, "No other bind of the root" must hold again, and *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*
>     "What must be true of the bind" is kept for that container as for the first, before the agent
>     starts it. Nothing learned about an earlier container is carried over. A replacement that fails is a failed swap
>     and rolls back as any other. A rollback that fails cannot bring the previous app back, and
>     the session fails with `library_drive_unavailable` and the failed check's reason.
>   - This runs inside the swap's existing bounds.
> - **An in-place swap** builds no container, so nothing is established again and nothing moves.
>
> The control plane accepts only a swap for which keeping the drives is right
> (`control-api.md` §Library drives, "Swaps").

### `session_display_update` — live render resolution / UI scale / external resolution (session-display-update; session-display-stream, approved 2026-08-16)
> *Additive amendment. New downstream message; no existing message, field, or ack contract
> changes. An older agent that does not recognise `session_display_update` treats it as an
> unknown `type` (existing discipline) — wire-silent, exactly like `image_build` on a P2 agent.*
>
> **Amendment — session-display-stream (live external/encoded resolution), additive, approved 2026-08-16 (PR #15)
> 2026-08-16, approved 2026-08-16 (PR #15).** Adds `stream_width`/`stream_height` below. **Approved 2026-08-16 (PR #15).**

Tells the agent to change a `running` session's **compositor-side app-facing presentation**
and/or its **encoded/streamed size**: the app-facing `wl_output` **logical mode** (the "render
resolution" / INTERNAL size the composited scene is produced at) and/or the **UI scale** driven
to toplevels via `wp_fractional_scale_v1`'s `preferred_scale` — unchanged from session-display-
update — and, the **EXTERNAL** (encoder) size the composited scene is upscaled into
before it is streamed.
```json
{
  "type": "session_display_update",
  "id": "<cmd-id>",
  "session_id": "<uuid>",
  "render_width": 1280,
  "render_height": 720,
  "ui_scale": 1.5,
  "stream_width": 1920,
  "stream_height": 1080
}
```
- `render_width` / `render_height` *(int, optional, both-or-neither)* — the new app-facing
  logical mode, in pixels. Omitted (both) ⇒ unchanged.
- `ui_scale` *(number, optional)* — the new `preferred_scale` hint. Omitted ⇒ unchanged.
- **`stream_width` / `stream_height`** *(int, optional, both-or-neither)* — the new
  encoder/external size, in pixels. Omitted (both) ⇒ unchanged.
- **The agent enforces, and rejects out-of-range values for:** `16 ≤ render_width ≤` the
  session's **pinned LAUNCH** width, `16 ≤ render_height ≤` the session's pinned LAUNCH height,
  both **even**; `1.0 ≤ ui_scale ≤ 3.0`. (2026-08-16 amendment: render and external/stream size
  are **independent axes** — render is bounded only by the session's pinned launch size, never by
  the current or any past external size. This replaces the earlier "render ≤ current external,
  never raised past it" rule.)
- **The agent additionally enforces, for `stream_width`/`stream_height`:** both **even**,
  `16 ≤` each `≤` the session's **launch** stream width/height, and — **the load-bearing new
  check** — that its own encoder actually **supports a live resize**. An encoder that does not
  (e.g. a hardware encoder whose driver requires a full re-init to change coded size) rejects
  every `stream_width`/`stream_height` request outright, regardless of value, with
  `ack{ok:false, error:"display_update_rejected: encoder does not support live resize"}`. A
  capable encoder that rejects only because of an out-of-range value follows the same
  `display_update_rejected: <reason>` convention as the render-size rejection above. If the new
  external size lands **below** the current render size, the agent does **not** touch the render
  size — the encoder's scale stage simply downsamples the (unchanged, larger) compositor
  framebuffer into the smaller encoded frame; the app never sees a mode change from a
  stream-only update, and stepping the external size back up later is a passthrough.
- **Encode caps, interpipe, and (absent `stream_width`/`stream_height`) stream `WxH` are NOT
  changed by this message.** Only the compositor's advertised `wl_output` mode and
  `preferred_scale` move by default; the pinned encode resolution, bitrate ladder, and codec are
  exactly as `session_assign` (and any subsequent `session_swap_app`) left them **unless**
  `stream_width`/`stream_height` is present, in which case the coded size — and only the
  coded size, never the bitrate ladder or codec — moves at the **next IDR**. No renegotiation:
  the `webrtcbin`/DataChannel/ICE state is untouched (`signaling.md` unchanged); the client
  `<video>` element follows the new coded size automatically.
- **Ack semantics — same contract as `session_swap_app` (differs from assign/start).** The
  agent replies `ack{ id, ok, error? }`:
  - `ack{ok:true}` — the values (whichever were present) were validated and applied.
  - **`ack{ok:false, error}` — the agent rejected the command (e.g.
    `display_update_rejected: render_height 8 below floor 16`, or
    `display_update_rejected: encoder does not support live resize`). The session is left running
    with its *previous* render size / UI scale / external size and stays `running` — the update
    is a no-op.** A rejected `session_display_update` **never fails the session and never changes
    session state**, exactly like a rejected swap.
- **Ephemeral, agent-held state.** No value here is stored in the `sessions` table; render size
  and UI scale are never exposed on the `Session` resource, while the external size is
  additionally mirrored into an **in-memory, best-effort** control-plane cache
  (`Session.stream.external_width`/`external_height`, `control-api.md`) purely for `GET`
  convenience — the agent remains the sole authoritative holder for all three. The **only**
  authoritative readback for any of them is `session_metrics` (§`session_metrics`, above), never
  `session_state` and never the `Session` resource being treated as a source of truth.
- **Any host may receive this message** — an older agent that does not understand
  `session_display_update` silently ignores it (unknown `type` ⇒ unknown enum variant on
  deserialize, the same wire-silent behavior documented for `image_build`/`config_update`). The
  control plane treats the absence of an `ack` within its normal command timeout as a rejection.
  An agent that recognises `session_display_update` but predates session-display-
  stream ignores unknown `stream_width`/`stream_height` fields on deserialize (additive-field
  discipline) and behaves exactly as a session-display-update-only agent — i.e. it never resizes
  the stream and never sets `external_resize_supported` on `session_metrics`, which a caller
  correctly reads as *unknown*.

### `session_capture` — a bounded, on-demand observation of a live session (session-capture, approved by Michael 2026-08-23)
> *Additive, admin-only, observability-only amendment. New downstream message; no existing
> message, field, or ack contract changes. An older agent that does not recognise
> `session_capture` treats it as an unknown `type` — the existing wire-silent discipline
> (`ControlMsg::Unknown`), exactly like `image_build` on a P2 agent. It carries **no session
> authority**: a capture never changes session state, never touches the media path, and a
> refused or failed capture is a no-op on a still-`running` session.*

Tells the agent to **observe** a `running` session once — arm, gather within a byte **and**
time budget, report as a single upstream `session_trace_event` — and stop. A capture is not a
probe: nothing is inserted into the media path, no pad probe is added, no element is
reconfigured. It reads what the pipeline already is.
```json
{
  "type": "session_capture",
  "id": "<cmd-id>",
  "session_id": "<uuid>",
  "capture_id": "<uuid minted by the control plane>",
  "kind": "pipeline_dot",
  "budget": { "max_bytes": 262144, "max_ms": 10000 },
  "params": { "windows": 20, "window_ms": 250 }
}
```
- **`capture_id`** *(uuid, required)* — minted by the **control plane**, before dispatch, and
  echoed in the result payload. It is the join key between the `202` an admin already holds
  and the `diag.*` event that arrives later; the agent never invents one.
- **`kind`** *(string, required)* — one of `pipeline_dot` | `encoder_props` | `burst_stats`
  (below). **The control plane owns this vocabulary and grows it**; an agent that does not
  know a string nacks `unknown_kind` rather than guessing.
- **`budget`** *(object, required)* — `max_bytes` (the **compressed** payload cap, default and
  ceiling 262144) and `max_ms` (wall-clock arm→done, default 10000, ceiling 30000). The agent
  clamps both to its own ceilings; it never honours a larger number than it can afford.
- **`params`** *(object, optional)* — `burst_stats` only: `windows` (clamped to `1..40`) ×
  `window_ms` (clamped to `100..1000`), and the product additionally clamped to
  `budget.max_ms`. Ignored for the other kinds.

**Ack semantics — same contract as `session_swap_app` / `session_display_update`.** The agent
replies `ack{ id, ok, error? }`, and **a rejected capture never fails the session**:
- `ack{ok:true}` — accepted and armed. The result arrives later as the `diag.*` event; the ack
  is not the result.
- `ack{ok:false, error:"busy"}` — a capture is already in flight for that session.
  **Single-flight per session: refuse, never queue.** One observation at a time is the whole
  cost bound.
- `ack{ok:false, error:"unsupported"}` — this agent build knows the kind but cannot do it
  *here, now* (e.g. the session has no encode pipeline yet).
- `ack{ok:false, error:"unknown_kind"}` — the string is not in this agent's vocabulary.
- `ack{ok:false, error:"no_such_session"}` — the agent does not hold that session.
- **No ack at all ⇒ the agent predates `session_capture`.** An unknown `type` is wire-silent
  (it does not produce an `error` reply), so the control plane's ack timeout is the only
  signal available and it maps that to `501 capture_unsupported` — "rebuild this host's agent",
  not "retry". This is the one deliberate difference from `session_display_update`, where a
  timeout reads as a rejection: a capture mutates nothing, so attributing a silent host to an
  old build costs nothing and names the actual remedy.

**The safety envelope — what a capture may never contain.** These are properties of the
capture, not of any one kind, and they hold for every kind added later:
- **No media.** No pixels, no audio samples, no encoded bitstream, no frame contents.
- **No input.** No key/pointer/gamepad events, no microphone.
- **No credentials or identity.** Never `node_secret`, an enrollment token, a bearer, or the
  environment wholesale. `encoder_props` reads an **allow-list** of property names — never
  "every property on the element" — and elides any string value longer than 256 characters.
- **No filesystem reach.** No path outside the session's own scratch directory is read or
  named.
- **Bounded by construction.** `compressed_bytes ≤ budget.max_bytes`. Over the cap, the agent
  truncates the **uncompressed** text at a line boundary, recompresses, and sets
  `truncated: true` with `original_bytes` — a capture is never allowed to grow past its budget
  by being interesting.

**Kinds.**
- **`pipeline_dot`** — the encode pipeline's graph, `gst::debug_bin_to_dot_data` with
  `CAPS_DETAILS | STATES`. **Deliberately not `NON_DEFAULT_PARAMS`**: element parameters can
  be string properties carrying paths, which the envelope above forbids, and the allow-list
  that makes `encoder_props` safe does not exist for a dot dump.
  `content_type: "text/vnd.graphviz"`, `encoding: "gzip+base64"`.
- **`encoder_props`** — the live encoder snapshot, `encoding: "json"`:
  `{ "encoder_factory", "codec", "properties": { <allow-listed name>: <value> },
  "caps": { "encoder_sink", "encoder_src", "payloader_src" }, "scale_stage"?: {…},
  "ring"?: {…} }`. The same fields the `session.effective_media` snapshot carries, read
  **now** rather than at launch — which is the point: a knob that moved after launch is
  exactly what this answers.
- **`burst_stats`** — a short, dense window series, `encoding: "json"`:
  `{ "window_ms", "windows": [ { "t_ms", "encode_ms": {"n","p50","p95","max","samples":[…≤200]},
  "dwell_ms": {…}, "fps", "bitrate_kbps", "frames_dropped", "queue_level_max",
  "abr_setpoint_kbps", "gcc_estimate_kbps" } … ] }`. Denser than the `session_metrics`
  heartbeat cadence for a bounded stretch, and only when asked — the reason it is a capture
  and not a new always-on metric.

**Result.** Exactly one upstream `session_trace_event` with `event: "diag.<kind>"` (below).
A capture that is accepted and then fails still reports — the same event with `error` set —
so an admin polling on `capture_id` always terminates on something other than a timeout.

### `library_drive_check` — check an existing Steam library in a drive's folder (accreleus/quasar#1887)
> *(Amendment 140, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* *Additive. A new downstream command, sent only on a
> connection that supports drives and advertised `library_drive_check_v1` (§`register`).*

Tells the agent to look at one folder of a library drive into which the operator has moved a Steam
library (`control-api.md` §Library drives, "An existing Steam library"), and to say whether a
session may be given it.
```json
{ "type": "library_drive_check", "check_id": "<uuid>", "drive_id": "<uuid>",
  "host_path": "/mnt/disks/games", "folder": "4b0c2f3e-9a51-4e0b-8c1d-2f6f0a7d9e11",
  "env": { "PUID": "1000", "PGID": "1000" } }
```
- **`check_id`** *(uuid, required)*: minted by the control plane, echoed in the result.
- **`drive_id`**, **`host_path`**, **`folder`** *(required)*: a drive's `id`, root and folder name,
  as in §`session_assign`, `library_drives`.
- **`env`** *(object, required)*: the effective `PUID` and `PGID` of the drive's provider app,
  merged as at launch. Each is a string and is omitted when unset; there is no other key. With them
  the agent tests the drive identity as it would for a session, though there is none.

**The one answer is `library_drive_check_result`. There is no `ack`.** The agent sends exactly one
for every check, on the connection the check came on. When that connection is gone it sends
nothing, then or later.

**The check changes nothing.** It creates, writes, renames and removes nothing on the drive, not
even to test that it could; it starts no app container; and it does not change which reserved roots
the agent holds (§`session_assign`, `reserved_roots`). Two checks may run at once, and beside any
session.

**The tests, in this order. The first that fails is the `reason`.** "As for a session" means
§`session_assign`, `library_drives`.

| `reason` | it fails when |
|---|---|
| `invalid` | an id or `folder` is not in canonical form, `env` is not as above, or `host_path` breaks path rule 1, 2, 4 or 5 of `control-api.md` §Library drives |
| `overlaps_host_root` | `host_path` is equal to, under or containing the agent's homes root, template root or compatibility-tools directory |
| `not_allowed` | the mount policy does not admit `host_path` read-write, as for a session |
| `identity` | the drive identity cannot be settled for `env`, as for a session |
| `root_unsafe`, `marker_missing` | the root or its marker fails, as for a session |
| `folder_missing` | `<root>/<folder>` does not exist |
| `folder_unsafe` | it is a symlink or not a directory, the drive identity does not own it, or its permission bits (`mode & 0777`) are not `0700` |
| `read_only` | the filesystem or the mount it lies on is read-only, read from the host's mount table |
| `not_a_library` | it has no `steamapps` that is a real directory (a symlink is not one); or it has a `libraryfolder.vdf` that is not a regular file of at most 1 MiB; or `steamapps` directly holds no regular file named `appmanifest_*.acf` that the helper can open for reading |
| `unexpected_files` | it directly holds anything but `steamapps` and `libraryfolder.vdf` |
| `owner_mismatch` | an entry at most three levels below it is not owned by the drive identity's uid and gid (`steamapps` is the first level, a manifest the second, `steamapps/common/<game>` and `steamapps/compatdata/<appid>` the third) |
| `helper_failed` | the helper could not run or timed out, or the agent could not establish one of the above |

- **`owner_mismatch` comes first where it is the cause.** When a test of `not_a_library` fails only
  because the helper may not open an entry that another owner has, the answer is `owner_mismatch`.
- **The helper** is the one a session's drives are prepared by, as the drive identity, with an
  empty capability set, no network and no devices, and the same 30 s. Here its bind of the root is
  read-only and not recursive, so it sees what a session would: a mount at or below the folder does
  not show, and a library that is only mounted there is `not_a_library`.
- **What it reads.** Names, types, owners, modes and sizes, following no symlink, and of the root
  only the root itself, the marker and the folder. It opens a manifest to see that it can and reads
  nothing in it: a manifest's `LastOwner` is a Steam account id. A `libraryfolder.vdf` is not read
  either: its content id is Steam's.
- **What it does not find:** a wrong owner deeper than three levels, a game whose directory is a
  symlink or another mount, a file with a second hard link outside the folder (changing the
  library's owner changes that file's owner too), and another Steam that uses the library.
- **What stays with the launch:** `root_in_use` and *(Amendment 143, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* "What must be
  true of the bind", which are about an app container, and every comparison with an alias, which the
  check is not sent. Every launch also repeats the tests of the root, the
  marker, the folder and its owner.

### `config_update` — push host override knobs (host-runtime-settings-admin)
> *Additive amendment. New downstream message; no change to any existing message. Fire-and-
> forget — no `ack` is expected. An older agent that does not recognise the `type` ignores it
> (existing discipline for unknown message types).*
>
> **Amendment — #194 (host_settings env precedence): `settings` is now SPARSE.** It previously
> carried the *full resolved knob block* (override-or-catalog-default for every key). That made
> the catalog default authoritative over the agent's `QUASAR_*` env: a GPU host with
> `QUASAR_ENCODER=nvenc` and **no** admin encoder override received `encoder: "openh264"` (the
> catalog default) and silently did software encode. `settings` now carries **only the host's
> explicit overrides**; the agent overlays them onto its **env-derived baseline**. Resolution
> precedence is **stored-override → agent env → catalog default**. No message shape change (still
> `{type, settings}`); only the *content* (sparse) and the agent's overlay semantics (onto env,
> re-based each push) change. Requires sign-off (frozen interface).

Delivers the host's **sparse override block** to the agent: only the knobs an admin has
explicitly set via `PATCH /v1/admin/hosts/{id}/settings`. A knob that is **not** present keeps
the value the agent derived from its own `QUASAR_*` environment (its baseline). The agent
re-derives that baseline and overlays the overrides on **every** push, so clearing an override
(it disappears from the block) reverts the knob to the agent's env value — never to the catalog
default. An empty `settings` (`{}`) means "no overrides" and the agent runs purely on its env.

The control plane sends `config_update`:
1. **Once, immediately after `registered`** — so the agent has its override snapshot before any
   session is assigned, without a synchronous REST fetch.
2. **Again on every admin `PATCH /v1/admin/hosts/{id}/settings`** that changes a live-class
   knob — the agent re-derives its env baseline, overlays the overrides, and applies the result
   to the next session build.

```json
{
  "type": "config_update",
  "settings": {
    "encoder": "va",
    "gop": 120
  },
  "console_config": {
    "enabled": true,
    "output_id": "card0:DP-4",
    "input_devices": "auto",
    "auto_start_on_display": true,
    "default_app": "<uuid|null>",
    "default_user": "<uuid|null>"
  }
}
```
- **`console_config`** *(NEW, CM-01, optional, additive; trimmed by amendment 19)* is the host's
  resolved console-mode configuration (`schema.md` `console_config`; `control-api.md`
  `PATCH /v1/admin/hosts/{id}/console-config`). **Absent ⇒ console mode disabled** — an agent
  that never receives it behaves exactly as today. The node-agent reads this block **instead of**
  the spike's `QUASAR_LOCAL_DISPLAY` env hardcode (env retained as a dev/bootstrap fallback only).
  Unlike `settings`, `console_config` is the **full resolved object** (not sparse) — the control
  plane applies defaults before sending. It is **not restart-class**: it applies on the next
  session build, and a live change to `auto_start_on_display` re-arms the agent's hotplug
  watcher on receipt — no agent restart. The six fields:
  - `enabled` — console mode on for this host.
  - `output_id` — the output pick: a card-scoped id from `capacity.console_capabilities.outputs`
    (`card0:DP-4`), meaning "this card, and launch when this connector has a monitor"; `null`
    is automatic (any connected output). The desktop picks the mode itself.
  - `input_devices` — `"auto"` (every input device) or an explicit list of `/dev/input/event*`
    paths: the allowlist of devices passed into the console container.
  - `auto_start_on_display` — launch the console session when the output has a monitor.
  - `default_app` — the app the console session runs (`apps.id`, or `null`).
  - `default_user` — the owner of auto-started console sessions (`users.id`, or `null`); the
    agent does not act on it.

  *(Amendment 19)* `connector`, `mode`, `compositor`, `audio_output`, `stream`, `stream_audio`,
  `grab`, `auto_connect_controller` and `fullscreen` are retired: the desktop owns its mode,
  audio output and input, and a console session is never streamed. **The agent ignores any key
  it does not know**, so a retired key from an older control plane is harmless.
- **`capacity.console_capabilities.outputs`** *(Wave 3.2, optional, additive)* is the typed DRM
  inventory. Each output is card-scoped (`id`, `card`, associated `render_node`, connector and
  connection state) and contains exact DRM mode timing identity (`width`, `height`, integer
  `refresh_millihz`, preferred/interlaced flags, pixel clock and totals). Legacy
  `connectors: string[]` remains for hotplug and older-control-plane compatibility.
  *(Amendment 47, #782, pre-approved by the operator 2026-10-23: once the agent has its console configuration, `connectors` lists the connected outputs whose monitor did not read as powered off, or as showing another input, over DDC/CI; an output that `outputs` reports connected but `connectors` leaves out is one the agent read as off. Before its first console configuration the agent reports no `connectors`. The control plane may stop an auto-started console session whose monitor has read off for a grace period.)*
- **`settings`** is the host's **sparse override map** — only admin-set knobs appear. Keys absent
  from the map are left at the agent's env baseline. A nullable knob that an admin clears is
  simply omitted (not sent as `null`). The agent recomputes `RuntimeSettings::baseline()` (env)
  then overlays this map on each push, so the result is `env ← overrides`, not a full replace.
  The admin API's `resolved` response field still reports the *display* view
  (catalog-default ← overrides); it does not reflect the agent's env (the control plane does not
  see it). The agent's effective config is surfaced via the `capacity` message's
  `effective_settings` field (host-observability amendment above) and returned as `effective`
  in `GET /v1/admin/hosts/{id}/settings`.
- **Live-class knobs** (`abr_enabled`, `gop`, `slices`, etc.) take effect on the **next session
  build**. Running sessions are never modified mid-life — the pipeline is static once built.
- **The `settings` block is an OPAQUE passthrough of the control plane's knob
  catalog.** This document deliberately does not enumerate the keys — the catalog is the
  contract (`GET /v1/admin/config/catalog`, `control-api.md`), and knobs are added there
  without a protocol amendment. The 2026-08-16 adaptation wave adds `abr_mode` (enum
  `off|protective|smooth`, which **supersedes** the lossy `abr_enabled` bool — `false` ⇒
  `off`, `true` ⇒ defer to `abr_mode`) plus the `abr_ladder*` family; all are live-class
  and all reach the agent through this same block with no message-shape change.
- **Restart-class knobs** (`encoder`, `render_node`, `cuda_device`) are read at the agent's
  **first session build** (inside the `ensure_gst_init` call, which runs the `gst::init` process-
  wide `Once`). A `config_update` carrying a new restart-class value after sessions have already
  run cannot retro-actively change them — those values are latched for the process lifetime.
  Changing them requires the `restart` command below (the admin PATCH triggers it).
- **Env baseline is authoritative absent an override.** If the agent has not yet received a
  `config_update` when its first session is assigned (race window on a newly enrolled agent), it
  runs on its env-var baseline — and that same baseline is the floor under every push. An existing
  deployment that never touches `PATCH /v1/admin/hosts/{id}/settings` behaves exactly as its
  `QUASAR_*` env dictates (this is the #194 fix: the catalog default no longer overrides env).

### `restart` — graceful agent exit to apply restart-class config (host-runtime-settings-admin)
> *Additive amendment. New downstream command; no change to any existing message. Unlike
> session commands, `restart` is handled directly in the agent's WS receive loop (not in
> `handle_control`) so the ack can be flushed before exit.*

Instructs the agent to acknowledge and then exit cleanly. The container's restart policy
(typically `always` or `unless-stopped`) restarts the process, which re-registers with the
control plane and receives a fresh `config_update` — so the new process builds its first
session with the updated encoder/render-node/CUDA-device.

Only used for **restart-class knobs** (`encoder`, `render_node`, `cuda_device`), because those
are read once inside `ensure_gst_init` (which calls the process-wide `gst::init` `Once`) and
cannot be changed in a running process without a restart.

```json
{ "type": "restart", "id": "<cmd-id>" }
```
**Ack semantics.** The agent replies immediately before exiting:
```json
{ "type": "ack", "id": "<cmd-id>", "ok": true }
```
The agent flushes the ack frame, then calls `std::process::exit(0)` (or equivalent). The
control plane should not treat the subsequent WS disconnect as a fault — it is the expected
outcome and sets `hosts.pending_restart = true` until the agent reconnects. On reconnect, the
agent re-registers, the control plane sends `config_update` with the new settings, and
`pending_restart` is cleared.

Running sessions are **not** forcibly stopped by the `restart` command. Operators who want a
clean cut should drain the host first (`POST /v1/hosts/{id}/drain`, `control-api.md`) before
changing a restart-class knob.

### `image_ensure` — pull a prebuilt catalog image onto this host (image-management P2)
> *Additive amendment. A new downstream command; an older agent silently ignores the unknown
> `type` (existing discipline).*

Reserve/prepare semantics like `session_assign`: the agent acks acceptance immediately, then
does the pull asynchronously and reports progress via `image_state`.
```json
{
  "type": "image_ensure",
  "id": "<command-id>",
  "image_id": "steam",
  "registry_ref": "ghcr.io/accreleus/quasar-steam:sha-969cc14ea168",
  "version": "2026.08.07"
}
```
- Agent replies `{type:"ack", id, ok:true}` (accepted — not "done") and starts/continues the
  pull. An ensure for an `(image_id, version)` already in flight or already `ready` is
  **idempotent**: ack, no second pull, current state re-emitted via `image_state`.
- `ack{ok:false, error}` only when the command is un-actionable on its face (malformed ref,
  managed-image support disabled on this agent). Runtime failures (disk, registry, network)
  are reported as `image_state{state:"failed", error}` after an `ok:true` ack.
- **`registry_ref` is a concrete immutable ref** (a `sha-` tag or digest), never a floating
  tag — "ensure" is deterministic and re-runnable.
- The agent checks free disk on the docker data filesystem **before** pulling and fails fast
  with a readable `image_state` error when headroom is insufficient.
- The agent records `image_id → registry_ref` so `image_remove` and the `register` `images`
  report can speak in `image_id` terms.

### `image_remove` — best-effort removal of a managed image (image-management P2)
```json
{ "type": "image_remove", "id": "<command-id>", "image_id": "steam" }
```
`ack{ok:true}` then a best-effort `docker rmi` of the ref the agent recorded for that
`image_id`; terminal `image_state` follows (`absent` on success, `failed` with a readable
`error` if the daemon refused — e.g. the image backs a container). The agent **never**
force-removes an image backing a live container. An `image_id` the agent has no record of
acks `ok:true` and reports `absent` (already gone — idempotent).

### `image_cleanup_v1` — exact-version cache removal (RH05 #345; proposed amendment)

A current authenticated register advertises `image_cleanup_v1: true` when the agent implements the versioned inventory protocol, exact cleanup command, and durable journal. Capability is independent of inventory completeness: an upgraded agent may advertise support while reporting `image_versions_complete: false`, and cleanup remains disabled until classification succeeds. It reports `image_versions_complete: true` and `image_versions: [{image_id, version, image_ref, runtime_image_id, state, container_referenced?}]` for every known managed version, including prior versions. Each frozen adopted ref (a digest for prebuilt images or a local tag for templates) is bound to its currently verified daemon image ID; a changed binding makes inventory unknown until reconciled. `state` is exactly `present`, `absent`, or `unknown`: present means the exact ref and daemon ID match; absent requires a complete daemon ref scan and a complete all-container scan (including stopped containers) proving no container uses that version's runtime image ID; unknown never authorizes deletion. An agent that provides preview reference evidence includes Boolean `container_referenced` on every `present` entry. It compares the container's resolved daemon image ID (the full `sha256:` ID returned by Docker with `all=true`, including created, exited, paused, dead, and restarting containers) with the entry's full normalized `runtime_image_id`; a container's configured image name or tag is not sufficient. `true` means at least one container uses that exact ID and `false` means none does in the same complete all-container scan used for absence evidence. The field is omitted on `absent` and `unknown` entries. A non-Boolean value, or a value on a non-`present` entry, makes the snapshot malformed and inventory unknown. An older cleanup-capable agent may omit the field on a `present` entry; omission is unknown, never evidence of no references. The control plane makes that candidate ineligible with `unknown_inventory` and a remedy to upgrade the node agent for container-reference evidence, then refresh inventory. No container names or IDs are sent. The value is point-in-time evidence, not a reservation: cleanup still rechecks every container under the per-image operation/launch lock immediately before non-forced removal. Creating or removing a container using a managed runtime image ID counts as an external daemon change; the agent detects it by daemon events or a bounded periodic complete rescan and publishes a new inventory revision when the reference result changes. Lost event observation requires a complete rescan or revocation of completeness. A failed or incomplete container scan revokes completeness and cannot report absent. Missing completeness, missing runtime ID, or an old connection epoch makes inventory unknown. The agent persists version/ref/runtime-ID records before pull/build, retains old records when a new version succeeds, and reconciles them on startup. Unknown daemon images are not classified as managed versions. Legacy `images[]` remains one current version and never proves an older version absent. After register, the agent sends `{"type":"image_versions_state","inventory_revision":"8","image_versions_complete":true,"image_versions":[{"image_id":"steam","version":"2026.08.07","image_ref":"<frozen-adopted-ref>","runtime_image_id":"<daemon-image-id>","state":"present","container_referenced":false}]}` as a complete replacement snapshot (`image_versions_complete`, `image_versions`, `inventory_revision` canonical decimal string) whenever pull/build/cleanup, startup reconciliation, or external daemon change alters known managed inventory. Revisions increase within one authenticated connection; the control plane ignores older revisions/epochs. Completeness is revoked immediately on a failed daemon scan and re-advertised only after a complete scan; a stale last-good snapshot is never current authority. The control plane sends `{"type":"image_inventory_reconcile","id":"<command-id>","identities":[{"image_id":"steam","version":"2026.08.07","image_ref":"<frozen-adopted-ref>"}]}` on capable registration and on history/adoption changes, including every frozen current/previous identity it knows. The agent replies with ack and a fresh `image_versions_state`; the command never authorizes removal. On upgrade from a single-current record, `image_versions_complete` starts false. It becomes true only after a full daemon ref enumeration is reconciled against the durable journal and the control plane's frozen adopted/current/previous identities; every ref in the managed namespaces must be classified or explicitly resolved by operator repair. An empty old journal alone is never completeness proof.

The control plane increments the fence generation when it creates an attempt and sends that **post-increment** generation in every command. Before terminal acknowledgement, the agent treats a duplicate `(attempt_id, generation, exact identity)` as the same journaled operation and starts no new runtime action: a live entry re-reports `removing`, and a terminal refusal repeats the original `ack{ok:false,error}` and terminal `failed` report. After terminal acknowledgement, the retired tombstone makes every later same-ID command refuse with `retired_attempt` and no side effects.

The **new** downstream command is `image_cleanup`:
```json
{"type":"image_cleanup","id":"<command-id>","attempt_id":"<uuid>","image_id":"steam","version":"2026.08.07","image_ref":"<frozen-adopted-ref>","runtime_image_id":"<daemon-image-id>","expected_generation":"7"}
```
Every identity field is required. For a valid, not-yet-retired attempt ID, every **first** definite refusal is durably recorded as terminal `failed` with its original safe refusal code under the agent-wide journal mutex **before** `ack{ok:false,error}` is sent. An already-retired duplicate returns `retired_attempt` without changing the tombstone or the prior terminal outcome. This includes a refusal discovered after the initial journal append or under the per-image lock: it atomically changes `removing` to `failed` before the ack, re-reports terminal failure, and never retries the runtime checks for that ID. If journal persistence fails, the agent sends no definite refusal ack and the control plane keeps the attempt unknown/protective. A refusal guarantees no runtime deletion begins from **that command receipt**; it does not rewrite an earlier receipt's durable result; a first-refusal error is one of `identity_mismatch`, `inventory_unknown`, `reference_in_use`, `operation_busy`, or `unsupported`. `retired_attempt` is only a duplicate reply and never states whether an earlier receipt deleted anything. The agent refuses a mismatched persisted record, changed daemon image ID, incomplete inventory, or pending local launch/image/template work. It journals the attempt before accepting and serializes on the per-image operation/launch lock. Under that lock it checks all containers, including stopped ones, by runtime image ID, and rechecks the exact ref and daemon ID immediately before non-forced `rmi` (`force:false`, `noprune:true`). Launch holds the same lock from final reference check until its container exists or launch fails. No user or template home is deleted.

`ack{ok:true}` accepts or identifies an identical durable in-flight attempt; it never proves removal. The terminal report shape is `{"type":"image_cleanup_state","attempt_id":"<uuid>","image_id":"steam","version":"2026.08.07","image_ref":"<frozen-adopted-ref>","runtime_image_id":"<daemon-image-id>","generation":"7","state":"removed|failed|unknown","reason":null}`. The terminal `image_cleanup_state` echoes attempt ID, exact image/version/ref/runtime ID and generation. It reports `removed` only after a fresh daemon lookup confirms that exact ref absent and no container depends on the target ID; `failed` means either a durable pre-delete refusal (its reason is one of the first-refusal codes above, excludes `retired_attempt`, and proves no delete began from that attempt) or that the ref remains after attempted removal; `unknown` means outcome cannot be established. An absent exact ref is idempotent only after a complete daemon check. On restart the journal is reconciled before new cleanup/launch work. The control plane can send `{"type":"image_cleanup_journal_request","id":"<command-id>","attempt_ids":["<uuid>"]}` to a capable current connection. One agent-wide durable journal mutex covers each cleanup handler's retired-ID check and journal append **before** it enters the per-image operation/launch lock, and each journal request's requested-ID absence check, tombstone append, and snapshot across all connection epochs and startup replay. For each requested ID absent from all active or terminal journal entries, the agent writes a durable retired-ID tombstone before answering. A delayed handler from any socket must acquire this same mutex, see the tombstone, and refuse with `ack{ok:false,error:"retired_attempt"}` before daemon side effects. If a handler journaled first, the snapshot contains its entry; if retirement wins, the handler can never start. Runtime removal stays under the separate per-image lock. Retired-ID tombstones survive process restart and are retained indefinitely; there is no RH05 garbage-collection command or age-based eviction. If the durable journal cannot accept another tombstone, the agent refuses the journal request with `ack{ok:false,error:"operation_busy"}`, reports no authoritative omission, and the control plane keeps the fence protective until the operator repairs journal storage. The journal request ack is sent only after every requested absent ID is durably retired. The agent acks then sends `{"type":"image_cleanup_journal","request_id":"<command-id>","retired_attempt_ids":["<requested-retired-uuid>"],"attempts":[{"attempt_id":"<uuid>","image_id":"steam","version":"2026.08.07","image_ref":"<frozen-adopted-ref>","runtime_image_id":"<daemon-image-id>","generation":"7","state":"removing"}]}`. This is a complete snapshot of all durable unacknowledged journal attempts across **every** connection epoch, plus the exact requested IDs proven retired under the same mutex; states are `removing`, `removed`, `failed`, or `unknown`. A live `removing` entry is not terminal even if a current daemon scan still sees the ref. The agent re-reports terminal `image_cleanup_state` on reconnect until the control plane durably records it and sends `{"type":"image_cleanup_state_ack","id":"<command-id>","attempt_id":"<uuid>","generation":"7"}`; the agent **must** durably retire that attempt ID under the agent-wide journal mutex before acknowledging the terminal ack. It may compact the entry body into a tombstone or retain a flagged retired entry; either form appears in `retired_attempt_ids` on journal request and never authorizes another deletion. A late duplicate then gets `ack{ok:false,error:"retired_attempt"}` before daemon effects, even if the exact ref was re-ensured. Lost acknowledgement is harmless: a repeated terminal report is idempotent. The control plane CASes terminal reports by attempt ID and generation. A changed generation cannot relabel an old report.

Legacy `image_remove` stays unchanged and is only a best-effort current-version operation. RH05 cleanup never sends it. Older agents omit `image_cleanup_v1`, so the unknown new command cannot delete their current image. A new requirement arriving during physical removal remains pending behind the fence; stale ready evidence is suppressed and a current ensure is required before launch.

### `image_build` — build a template catalog image on this host (image-management P4)
> *Additive amendment. A new downstream command; an older agent silently ignores the unknown
> `type` (existing discipline) and so never becomes ready for a template image.*

The template analogue of `image_ensure`. Reserve/prepare semantics are identical: the agent
acks acceptance immediately, then fetches the build context and runs `docker build`
asynchronously, reporting progress via `image_state` — reusing the `building` state P2 already
reserved.
```json
{
  "type": "image_build",
  "id": "<command-id>",
  "image_id": "xfce-desktop",
  "context_url": "https://codeload.github.com/accreleus/quasar-images/tar.gz/<commit-sha>",
  "context_subdir": "xfce-desktop",
  "dockerfile": "Dockerfile",
  "build_args": { "BASE": "..." },
  "local_tag": "quasar-local/xfce-desktop:2026.08.08",
  "version": "2026.08.08"
}
```
- Agent replies `{type:"ack", id, ok:true}` (accepted — not "done") and starts/continues the
  build. A build for an `(image_id, version)` already in flight or already `ready` is
  **idempotent**: ack, no second build, current state re-emitted via `image_state`.
- `ack{ok:false, error}` only when the command is un-actionable on its face (malformed
  `context_url`, disallowed host, managed-image support disabled on this agent). Runtime
  failures (download, extraction, disk, build) are reported as `image_state{state:"failed",
  error}` after an `ok:true` ack.
- Progress rides `image_state{state:"building", progress_pct, ...}`; terminal `ready` (built and
  tagged `local_tag`, `bytes` = image size when cheaply known) or `failed` (short
  operator-readable error, never a raw build-log blob). `progress_pct` for a build is
  best-effort — docker build has only coarse step output, so the agent parses `Step N/M` when
  present and omits `progress_pct` otherwise.
- **`context_url`** is a tarball of the source repo pinned to a **commit sha**, never a floating
  ref — the control plane resolves the catalog ref to a sha at sync, so a template build is as
  deterministic as a digest-pinned pull (the sha is stored in `image_catalog.context_sha`,
  `schema.md`). It is a GitHub codeload tarball for the configured repo; the agent downloads it,
  extracts `context_subdir` as the build context, and builds `dockerfile` within it.
- **`local_tag`** is CP-assigned and deterministic: `quasar-local/<image_id>:<version>`. It is
  **never a registry ref** — a template image is built locally and **never pushed** anywhere. The
  agent records `image_id → local_tag` in the same state map it uses for `image_id → registry_ref`
  (P2), so `image_remove` and the `register` `images` report speak in `image_id` terms exactly as
  for a pulled image. `image_remove` for a template `docker rmi`s the recorded `local_tag`, same
  path as a pulled ref.
- **SSRF containment.** Before downloading, the agent validates the `context_url` host against an
  allowlist (`QUASAR_IMAGE_SOURCE_HOSTS`, default `codeload.github.com,github.com`), requires
  HTTPS, enforces a download **size cap**, and guards tar extraction against path traversal
  (zip-slip) so an entry cannot escape the scratch context dir. A build with insufficient free
  disk fails fast with a readable `image_state` error (a build needs more headroom than a pull),
  and the scratch dir is always cleaned.

### `release_apply` — move this host's agent image to a release's pinned digest (amendment 2, #104/#114)
> *Additive amendment. A new downstream command; an older agent silently ignores the unknown
> `type` (existing discipline) and so is **wire-silent** — see "No ack at all" below, which is the
> whole of how the control plane times it out.*

Reserve/prepare semantics like `image_ensure`: the agent acks **acceptance** immediately, hands
the request to this host's **recovery actor**, over the agent socket, and then relays progress
via `release_state`. The agent never recreates itself directly — a container cannot recreate
itself, which is the entire reason the recovery actor exists (`CONTEXT.md` "Recovery actor"). A
`registry` host (published images started by Compose, with no recovery actor) has nothing that
can replace its containers: its agent reports `updater_present: false`, and the release surface
says `updater_absent`.

```json
{
  "type": "release_apply",
  "id": "<command-id>",
  "request_id": "7a1f6f1e-2c33-4a58-9a5e-0b6b0f7a1c22",
  "release": {
    "id": "<uuid>",
    "version": "0.2.0",
    "source_commit": "1f0c1e0e0c5a9d1b7a2f3e4d5c6b7a8901234567"
  },
  "components": [
    { "name": "node-agent",
      "image": "ghcr.io/accreleus/quasar/quasar-node-agent",
      "digest": "sha256:9f2c...<64 lowercase hex>" }
  ],
  "force": false
}
```

- **`id`** *(required)* — the ordinary command id the `ack` echoes. **Not** the apply's identity:
  it lives as long as the ack does.
- **`request_id`** *(uuid, required)* — the apply's identity, **minted by the control plane and
  persisted before this message is sent**, and the correlation key of every `release_state` that
  follows. It is control-plane-minted rather than agent-minted deliberately: the agent that
  receives this command is normally destroyed by carrying it out, so an id it invented would die
  with it, and neither a reconnecting agent nor a restarted control plane could name the apply
  afterwards. (Prototype finding 2 established the same rule for the control-plane target, where
  the requester's boot is the only reader left.)
- **`release`** *(object, required)* — provenance, so the agent's logs and the updater's result
  file name the thing a human is looking at: the `platform_releases` row `id`
  (`control-api.md` `PlatformRelease.id`), the release's `version` (**`null` on the edge channel**
  — an edge build is a commit, not a version) and its full 40-character `source_commit`.
  **`source_commit` is what the control plane will match the post-apply `register` against**
  (§`release_state`), so it is required and never null. The agent must **not** resolve anything
  from these fields; they are not an alternative identity for the images. ADR 0001: what is
  applied is the digest below and only the digest.
  *(Amendment 14, owner addition on #353:)* a **developer apply** (`control-api.md` §"Developer
  apply") names no release: it carries `release.id` `""` and `release.version` `null`, and as
  `release.source_commit` the commit its images carry. No field or shape changes; a host verifying
  signatures under `require` refuses it `signature_missing`, because it has no version to look up.
- **`components`** *(array, required, non-empty)* — the target component set **for this host**:
  `name`, `image` (a registry repository reference — **no tag, no digest**) and `digest`
  (`sha256:` + 64 lowercase hex), composed by the agent as `image@digest`. Same shape and order as
  the release manifest's `components` (`control-api.md` `ReleaseManifestComponent`).
  **Today it is always exactly one entry, `"node-agent"`.** It is an array rather than a flat pair
  so that a host stack that later gains a second agent-side component needs no new message; it is
  **not** an invitation to send more than the agent knows.
  *(Amendment 14, #353 — the second component arrives.)* On an **`owned`** host the list may also
  name **`"recovery-actor"`**, the image of the recovery actor serving that machine, and **the order
  is significant**: the recovery actor replaces the components **in the order sent**, each one fully
  (replaced and verified) before the next, and **a failure stops the sequence** — later components
  are not touched. Each name appears at most once. The control plane sends `recovery-actor`
  **first** on an apply, when the host's actor is not already on the release (so the actor that
  renders a release's node agent is always that release's actor, ADR 0008), and **last** on a
  revert (the newer actor puts the agent back, then hands itself back). The shapes it sends are
  therefore `[node-agent]`, `[recovery-actor, node-agent]`, `[recovery-actor]` (only the actor is
  behind) and, on a revert, `[node-agent, recovery-actor]`. It never sends `recovery-actor` to a
  host that is not `owned`; an agent that receives one there, or an agent that predates this
  amendment, rejects it `invalid` under the rule below. The actor's image is subject to the same
  namespace and digest rules as the agent's.
- **The control plane NEVER asks an agent to update the control plane.** A `components` entry
  named **`control-plane`** — or any name this agent build does not know — is rejected
  `ack{ok:false, error:"invalid"}`, unconditionally and without contacting the updater. The
  control plane is applied through the updater that sits beside *it*, over that host's local
  socket, and never over this WebSocket; a control plane asking an agent to replace the control
  plane is the shape of a confused-deputy bug and this contract makes it unrepresentable.
  (Related, and enforced on the other side: **the updater never accepts a request naming itself** —
  prototype finding 2.) *(Amendment 14:)* the recovery actor, by contrast, **does** accept a request
  naming itself — it replaces itself by handing over to a successor (ADR 0008) — but the agent
  socket it mounts into the node agent accepts only `node-agent` and `recovery-actor`, so the
  confused-deputy guard holds on both sides: an agent can never ask for the control plane.
- **`force`** *(boolean, optional, default `false`)* — **"the control plane has decided sessions
  may be killed."** It is a statement of a decision already taken, not an instruction, and **the
  agent does no session logic on it or on anything else**: with `force` true or false the agent
  hands the same request to the updater. Draining to zero sessions, counting what is left, and
  choosing to kill N of them are entirely control-plane responsibilities, performed **before** this
  message is sent (`control-api.md` `POST /v1/admin/platform/hosts/{id}/apply`). The field is on
  the wire so the agent's log line and the updater's result record which decision was made — and
  so an agent-side interlock, if one is ever wanted, has the input it would need without a contract
  change. **Recreating the agent kills every session on the host regardless** (§`release_state`).

**Ack semantics — mirroring `image_ensure`.** The agent replies `ack{ id, ok, error? }`, and a
rejected apply **never fails a session and never changes host status**:

- **`ack{ok:true}`** — **accepted, not done.** The updater answered with this `request_id` and the
  work is now detached from this connection. Progress and the outcome arrive later as
  `release_state`; the ack is not the result.
- **`ack{ok:false, error:"<reason>"}`** — rejected on its face. `error` is **one identifier from
  the `release_state` `reason` vocabulary** (§`release_state`), and at the ack it is one of
  **`updater_absent`** (no updater on this stack), **`busy`** (an apply is already in flight —
  single-flight per host: refuse, never queue), **`invalid`** (malformed, empty, or a component
  this agent must not apply, including `control-plane`), **`namespace_rejected`** (an `image`
  outside this host's platform-image namespace) or **`digest_malformed`** — and, on an `owned` host
  since amendment 14, **`owner_conflict`** when the recovery actor refuses at submission because a
  container it did not create is in the way. Runtime failures — pull,
  recreate, health — are **not** ack failures: they follow an `ok:true` ack as
  `release_state{state:"failed", reason}`, exactly as `image_ensure`'s runtime failures follow via
  `image_state`.
- **An apply for a `request_id` already in flight or already terminal is idempotent**: ack
  `ok:true`, no second apply, current state re-emitted as `release_state`. Same rule as an
  `image_ensure` for an image already `ready`.
- **No ack at all ⇒ this agent predates the amendment.** An unknown downstream `type` is
  wire-silent (it produces no `error` reply), so the control plane's **ack timeout is the only
  signal** — this is the `image_ensure` "unsupported until next register" logic, made explicit:
  - The ack timeout is **10 s**.
  - On timeout the control plane records the attempt `failed` with reason **`unsupported`** and
    **does not retry** — a silent host is an old build, and the remedy is "update this host's agent
    another way", not "try again". The admin surface answers `501 apply_unsupported`
    (`control-api.md`).
  - The host is then treated as **not supporting apply until its next `register`**, at which point
    the flag is cleared and an apply may be attempted again. A `register` is the only thing that
    clears it, because a `register` is the only evidence that the build changed.
  - Contrast with `session_display_update`, where a timeout reads as a rejection: an apply that was
    never received changed nothing, so attributing silence to an old build costs nothing and names
    the actual remedy — the same call `session_capture` makes.

### `host_remove` — remove an owned GPU host's platform services (amendment 14, #353)
> *Additive amendment. A new downstream command; an older agent silently ignores the unknown
> `type` and is wire-silent, exactly as for `release_apply`. It is the **remove request** of
> #352 decision 24: the console's "remove host" for a GPU host (D12) is carried out by that
> host's recovery actor, and this is how the request reaches it.*

```json
{ "type": "host_remove", "id": "<command-id>", "request_id": "3c0a6f2e-8d1b-4f7e-9a55-2b8e1c0d9f41" }
```

- **`id`** *(required)* — the ordinary command id the `ack` echoes.
- **`request_id`** *(uuid, required)* — minted by the control plane, for the same reason as
  `release_apply`'s: the recovery actor is idempotent on it, so a re-sent command after a lost ack
  is the same removal, not a second one.
- **What it does.** The agent hands the request to its recovery actor over the agent socket as a
  **remove** of this machine's platform services, in the fixed order **node agent, then recovery
  actor**. The actor stops and removes the node agent's container, records in the seed's state
  file that this installation is uninstalled (so the seed does not re-create it, ADR 0007), then
  removes itself. It removes containers and nothing else, exactly as the operator `uninstall`
  command without `--purge` does: data stays on the machine, and the seed stays wherever the
  operator's manager put it. The message carries no component list: a GPU host's removal always
  means exactly these two, and the socket the agent holds may name nothing else.
- **Only for an `owned` GPU host.** The agent rejects `ack{ok:false, error:"invalid"}` when its
  host is not `owned`, or when its machine also runs a control plane (a combined host is taken
  apart with the recovery actor's operator `uninstall` command on that machine, never over this
  wire).
- **Ack.** `ack{ok:true}` means the recovery actor accepted the removal. `ack{ok:false, error}` is
  one identifier from the `release_state` `reason` vocabulary: `invalid` (above), `updater_absent`
  (no recovery actor socket in this container), `updater_unreachable` (the socket did not answer)
  or `busy` (a replacement is in flight; single-flight, refuse, never queue). No ack within the
  10 s ack timeout means the agent predates this amendment and nothing was removed.
- **No `release_state` follows.** The agent that would relay progress is the first thing removed.
  The evidence of a completed removal is that the host's connection closes and never
  re-registers; a removal that fails part-way leaves the host visibly still there (online, or
  offline with its recovery actor present), and the recovery actor's own `uninstall` command on
  the machine finishes it. A removal is **not** a platform-release attempt and produces no
  `platform_apply_attempts` row.
- **Draining is the control plane's job**, done before it sends this command: the agent does no
  session logic, and removing the agent ends every session on the host. The admin route that sends
  it is `control-api.md` `POST /v1/admin/platform/hosts/{id}/remove`. Forgetting the host's row
  afterwards is the existing `control-api.md` `DELETE /v1/hosts/{id}`, which requires the host to be
  offline.

---

## Signaling relay (ties P1-A to P1-D)
WebRTC signaling is a **control-plane** responsibility (architecture §"Control plane"), but the
SDP offer/ICE originate at the node agent's `webrtcbin`. So the control plane **bridges**: the
browser connects to the control-plane signaling WebSocket (authenticated by the single-use
session token, see `signaling.md`), and the control plane relays each signaling message to/from
the assigned node over *this* agent connection, tagged with `session_id`. The node never needs a
public address — the control plane is the single ingress (essential for NAT/K8s).

A `signaling` envelope wraps the signaling message (`offer`/`answer`/`ice`/`restart_ice`/
`bye`/`error`):
```json
// control -> node (client's answer / ICE / restart_ice; an attach itself sends nothing: Amendment 131, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)
{ "type": "signaling", "session_id": "<uuid>", "msg": { "type": "answer", "sdp": "..." } }
{ "type": "signaling", "session_id": "<uuid>", "msg": { "type": "ice", "candidate": { "candidate": "...", "sdpMid": "0", "sdpMLineIndex": 0 } } }
{ "type": "signaling", "session_id": "<uuid>", "msg": { "type": "restart_ice", "pc": "video" } }

// node -> control (host is the offerer; forwarded to the browser)
{ "type": "signaling", "session_id": "<uuid>", "msg": { "type": "offer", "sdp": "..." } }
{ "type": "signaling", "session_id": "<uuid>", "msg": { "type": "ice", "candidate": { "candidate": "...", "sdpMid": "0", "sdpMLineIndex": 0 } } }
```
The inner `msg` is exactly what `signaling.md` defines — the relay adds only the `session_id`
routing tag, and on some frames the `attachment_id` below.

*(Amendment 111, accreleus/quasar#1781; consolidated text signed off
2026-12-19 by the owner.)* The control plane mints an opaque `attachment_id` for each client signaling
WebSocket it accepts, except one it refuses under row R1c.
*(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*
It never reuses one within a session; it need not be unguessable or unique
across sessions. It puts that id on the envelope of every `answer` it relays from that socket.
The node records the id, with the control-plane connection that carried it, only once it has
applied the answer successfully on a live connection. A `transport_failed` the node sends
carries the id of the attachment it is for, on that connection. The control plane drops a
`transport_failed` without a valid id before anything else. It delivers a frame that carries an
`attachment_id` only to the socket the id names, checked at the moment of the write: that socket
must still be the session's current one. It never buffers such a frame or moves it to another
socket, and dropping one never fails the session. When its connection to the control plane
ends, the node drops every id recorded with it, together with any report not yet written to it.
The id never reaches the client, is not a secret and grants nothing. A node or control plane
that does not know the field ignores it. The rows are in `signaling-transport-failed.md` (§2.1
H1–H14, §2.2 R1, R1b, R1c and R2–R13).
```json
// control -> node
{ "type": "signaling", "session_id": "<uuid>", "attachment_id": "<opaque>", "msg": { "type": "answer", "pc": "video", "sdp": "..." } }
// node -> control
{ "type": "signaling", "session_id": "<uuid>", "attachment_id": "<opaque>", "msg": { "type": "transport_failed", "pc": "video", "reason": "ice_failed" } }
```

Input events and clock-sync (`input.md`) ride the WebRTC DataChannel directly
peer-to-peer (browser ↔ node `webrtcbin`); they do **not** traverse this relay.

When a replacement signaling WebSocket attaches to an already-running session, the node emits
fresh offers for its live video and audio peer connections **on request**: the client sends
`restart_ice` per peer connection (`signaling.md`) and the node answers it. Corrected 2026-09-08
(#128) — this paragraph previously said the control plane notifies the node on attach and the
node then offers unprompted. There is no such notification: an attach that sends nothing is inert
at the node, which is what makes the signalling-only re-attach in `signaling.md` safe. No
container or media pipeline restart is implied either way.

*(Amendment 27, #535, signed off by the operator 2026-10-11.)* The node's offer in answer to
`restart_ice`
comes from the transport that peer connection already has. When the answer to it is from a
peer other than the one that transport last negotiated with, the node does not apply it: it
replaces that peer connection's transport and sends one further `offer` for the same `pc`,
unasked (`signaling.md` §Mid-session reconnection, amendment 27, has the rule and its bounds).
The application is not restarted and the encoder element is kept. When ABR is on and the
encoder takes live writes, bitrate and CPB return to their launch values; the speed bias
returns to 0 on encoders that have one; fps and size return to launch only where the ladder
had moved them, and a size a person pinned is kept. On the Vulkan path a size restore restarts
the encoder session. With ABR off, or an encoder that takes no live writes, nothing is written.
Nothing in this envelope changes, and the control plane relays that offer like any other. The
control plane forwards no frame from a signaling socket once a later attach has displaced it.

*(Amendment 54, accreleus/quasar#1026.)* **One media client per session, across both
transports.** The agent streams to one client at a time; the last one to authenticate wins, a
WebRTC peer under amendment 27's rule or a WebTransport client by its token
(`transport-webtransport.md` §Takeover). When a WebTransport client takes over from a WebRTC
peer, the agent stops that peer's media and sends, in this envelope,
`{ "type": "error", "code": "taken_over", "message": "…" }`; the control plane relays it to the
client holding signaling and then closes that WebSocket with `4410` (`signaling.md`). When a
WebRTC peer takes over from a WebTransport client, the agent closes the WebTransport client
with `bye {reason: "taken_over"}` and close code `4410`. At most 6 takeovers of one session in any
60 s, counted across both transports. A WebTransport session's media, input, ping and pong never
traverse this relay.

*(Amendment 39, #759, approved in principle by the operator 2026-10-18; text reviewed before
landing.)* A play session on an adopted runtime sends its first viewer a fresh offer for each
peer connection, unasked, under the play session's id (§`session_assign`, `adopt_session_id`).
The control plane relays and buffers it as it does a first offer. Nothing in this envelope
changes.

## Reconnection & reconciliation
- On agent reconnect, the control plane trusts the agent's `heartbeat.running_sessions` /
  fresh `capacity` as ground truth for that host: sessions the control plane thinks are
  `running` but the agent doesn't list are marked `failed` (reservation released) *(amendment 99,
  #1697: one in `stopping` whose stop had started is ended `stopped`, keeping its `state_detail`;
  a `stopping` one stopped before it started follows amendment 23's re-send below)*; sessions the
  agent runs but the control plane lost are stopped (`session_stop`) — the control plane is the
  scheduling authority.
- *(Amendment 23, #503)* A stop the agent did not take is re-sent. When a heartbeat still lists
  a session that went `stopping` more than 10 s ago, the control plane sends `session_stop`
  again with `reason: "error"`, and on each later heartbeat until the agent stops listing it.
  A control plane that restarted since does not wait out the 10 s. An agent already tearing
  the session down treats the repeat as a no-op. The same re-send goes to a session that was
  stopped before it started and that the agent does not list: an agent that advertises
  `terminal_home_cleanup_v1` answers `stopped` for an id it never recorded (§`register`),
  which releases the reservation. No message or field changes.
- *(Amendment 54, accreleus/quasar#1026)* Transport tokens are not re-sent after an agent
  reconnects: they live 60 s. A client whose `hello` is refused mints a fresh one, and its
  `session_transport_token` reaches the reconnected agent.
- If the agent connection is lost for longer than the heartbeat-miss threshold, the host goes
  `offline` and all its non-terminal sessions become `failed`. This is the multi-host failure
  model at N=1. *(Amendment 99, accreleus/quasar#1697:)* except a `stopping` session, which ends
  `stopped` keeping its `state_detail`, never `host_lost` (`schema.md` failure invariant 3). No
  message or field changes.

## Phase 1 simplifications (revisit, do not bake in workarounds)
- One agent connection per host process; the control plane addresses sessions by `session_id`.
- Enrollment is a shared token; mTLS/SPIFFE is the Phase 3/4 upgrade (same message shape).
- The scheduler is trivial (one host, one GPU) but the assign/reserve/release path is the real
  one — N=1 is one row, not a special case.


## Steam preparation source policy (2026-09-06, Quasar #145)

Additive extension approved by the operator on 2026-09-06; the operator expressly
waived the separate Opus review for this extension. This does not change library
source enablement, discovery, session assignment, or the meaning of host settings.

### Capability and authoritative snapshot

A capable agent adds `"source_policy_versions":{"steam_preparation":1}` to
`register`. Version 1 promises policy enforcement for both template production
and consumption, live disable/cancellation, revision checks and status reporting.
Every registration replaces the capability advertisement and clears the previous
connection's acknowledgement; omission means unsupported, not retained support.

RH05 #344 adds the independent optional
`"source_policy_versions":{"steam_preparation":1,"template_publish_permit":1}`
advertisement. The new key promises that the agent uses the authenticated,
run-scoped final publication check in `control-api.md` after warmup verification
and safe teardown. It retains the claimed run's opaque token and connection
epoch; only a current `200 {"authorized":true}` immediately before local
policy lease commit and atomic publication allows a template to become ready.
The permit is not cached or reused, and a failed check leaves ordinary cold
launch available. An older agent omitting the new key retains existing warmup
and launch behavior, but its preparation is displayed as
`publication_protection:"limited_protection"` even when it reports a ready
template. It never silently claims RH05 selected-safe publication.
The capable agent echoes the claim token on every `template.warmup` job report.
A missing or stale token cannot close the current claimed run or confer
verified protection; older agents and other jobs use the existing report shape.

The control plane sends the following optional block in `config_update`, alongside
`settings` and `console_config`, immediately after registration, after policy or
adopted-identity changes, and on reconnect:

```json
{
  "type": "config_update",
  "settings": null,
  "source_policies": {
    "steam_preparation": {
      "revision": "8",
      "enabled": true,
      "images": [{
        "image_id": "steam",
        "registry_ref": "ghcr.io/accreleus/quasar-steam@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "version": "2026.09.02"
      }]
    }
  }
}
```

The digest above is an illustrative placeholder, not an installable image.
`source_policies` is distinct from the sparse administrator host override map in
`settings`. A source-only update sends `settings:null` to preserve the current
host override map; `{}` would explicitly clear that map. Each Steam block is a full authoritative snapshot. Unknown source
keys are ignored. `images` contains at most one adopted eligible image; an empty
array withdraws eligibility. Keep the eligible identity when disabled so the
agent can describe preserved templates. Revision is a positive canonical decimal
string, not a JavaScript number. Image version is nonempty and at most 256 bytes.

Initial eligibility requires the adopted prebuilt catalog entry `steam`, provider
`steam`, managed-home runtime, and the exact repository
`ghcr.io/accreleus/quasar-steam` with a lowercase SHA-256 digest. HOME/WorkingDir,
a similar image name or a repository-prefix match is insufficient. Catalog offers
do not replace the adopted version. The agent independently validates image ID,
repository, digest and exact local ready version before work; policy never accepts
arbitrary executable commands, host paths or credentials.

*(Amendment 56, accreleus/quasar#1066.)* The rule above is unchanged for source policies. One
separate, narrow path admits executable content outside an image: GE-Proton release assets
installed by the `compat_tools.converge` job under the trust rules T1–T8 (`control-api.md`
§Compatibility tools), held in the agent-owned tools directory and mounted read-only into
Steam-family sessions. It carries no URL, command, host path or credential from the control plane
(only a release tag and a SHA-512 the control plane recorded),
never reaches a template or a managed home, and admits nothing else.

On one connection, lower revisions are ignored and identical snapshots are
idempotent. Different content at the same revision or malformed policy revokes
preparation/consumption authorization and reports a feature error without ending
user sessions. On reconnect, revoke the old connection's authorization and accept
the first valid snapshot as authoritative, including a lower revision after an
intentional database restore. Later `config_update` messages lacking this optional
block preserve that connection's snapshot. Before the first valid policy or while
disconnected, no new preparation or template seeding is authorized; ordinary cold
launch remains usable.

### Host permissions and commit boundaries

Effective production is eligible identity AND enabled source policy AND host
warmup permission. Consumption independently uses host template permission.
Absent or empty `QUASAR_TEMPLATE_WARMUP` / `QUASAR_HOME_TEMPLATES` grants permission;
recognized explicit false opts out, and malformed nonempty values deny the
corresponding activity with an invalid-setting reason. Source off wins over an
explicit host true. Environment changes require agent recreation; the source
switch is live and independent of discovery/import.

Close admission before acknowledging a disabled policy. Cancel active background
preparation through the existing cancellation mechanism. Every queued/running job
must check current image identity and revision before starting, at phase boundaries
and immediately before atomic publication. The final filesystem commit is serialized
against policy changes; a lengthy copy must not block receipt of disable. A home
seed that has not committed must similarly recheck authorization before installation.
Do not undo committed homes, erase templates, or stop active user sessions.
Changing the effective home/template roots invalidates the store and clone probe.

The existing `template.warmup` job params gain `policy_revision` (decimal string)
alongside `image_id`, `registry_ref` and `version`. Jobs cannot authorize themselves.
Dispatch requires a connected version-1 agent acknowledging the current policy;
recheck when handing out work, not only when enqueuing. Stale work is skipped or
cancelled through existing job outcomes, never published. Reconcile eligible
already-adopted images on enable, upgrade and reconnect, using the existing
serialized, deduplicated warmup lifecycle and user-session priority.

### Capacity acknowledgement and status

A capable agent adds optional `source_preparation` to `capacity`:

```json
{
  "source_preparation": {
    "steam": {
      "policy_revision": "8",
      "images": [{
        "image_id": "steam",
        "registry_ref": "ghcr.io/accreleus/quasar-steam@sha256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
        "version": "2026.09.02",
        "preparation_enabled": true,
        "consumption_enabled": true,
        "state": "preparing",
        "reason": "none",
        "template": null,
        "clone_mode": "copy",
        "clone_reason": "The template and home paths do not support reflink",
        "detail": "Preparing Steam in the background"
      }]
    }
  }
}
```

The revision acknowledges an applied snapshot, independently of work completion.
A present block replaces the feature snapshot; `images:[]` clears its image rows.
Omission in a later capacity message means unchanged. Bind reports to the
registered authenticated connection, never an agent-supplied host ID. Validate
revision, exact adopted identity, at most one image row, typed fields and bounded
text (1,024 characters for each human-readable field); reject malformed reports.
Store receipt time on the control plane. Emit on policy application, preparation
phase or terminal changes, store changes and reconnect via the capacity loop.

Agent states are `waiting_image`, `queued`, `preparing`, `ready`, `deferred`,
`failed`, `disabled`. Reasons are `none`, `source_disabled`,
`host_warmup_disabled`, `host_templates_disabled`, `host_permissions_disabled`,
`host_setting_invalid`, `image_not_ready`, `host_busy`, `storage_unavailable`,
`stale_policy`, `preparation_failed`. Both effective booleans must be explicit.
`ready` requires a published template matching the adopted digest/version, not an
image download or historical job success. `template` is null or
`{registry_ref,version}`; `clone_mode` is null, `reflink`, or `copy`, based on a
probe using actual source/destination paths. Copy fallback is not preparation
failure. Never include secrets, user identities or home paths.

An old agent cannot enforce this source switch: the control plane does not dispatch
new preparation to it, and the administrator sees unknown effective state and
upgrade-required guidance. Its existing environment may still allow consumption.
A new agent connected to an old control plane receives no policy and uses cold
homes. Upgrade control plane first, then agents; never claim a saved desired switch
was applied to unsupported or disconnected hosts.

## RH05 host configuration execution journal (Quasar #334)

This additive amendment governs typed host settings and reviewed idle apply. Existing
`register`, `registered`, `config_update`, `capacity`, `restart`, and session messages
retain their shapes unless an optional field is specified below. In particular,
`config_update` remains the carrier for `console_config` and `source_policies` on
RH05-capable connections. For those messages `settings:null` means **preserve** the
current settings snapshot; `settings:{}` clears the legacy sparse overrides
for keys still owned by the legacy writer (all keys on an old connection).
Omission of `settings` also preserves the snapshot. The Steam source-policy
revision and acknowledgement rules above remain independent of RH05.
On version 2 connections, each complete non-null legacy settings map carries a
`settings_delivery_id` UUID. Re-sending an ID must carry the identical map;
a changed map gets a new ID. Older agents ignore the optional ID.

### Capability and connection identity

An agent advertises `"config_policy_versions":{"typed_settings":2,
"execution_journal":1,"idle_apply":1,"preparation_observation":1,
"deployment_baseline":1},"config_policy_groups":["idle_timeout_secs"]` on
`register`, alongside the existing `source_policy_versions` object. Each
version member is independently versioned; omission means unsupported.
*(Amendment 51, #656.)* `"recovery_release":1` means the agent takes
`config_policy_release` (§Releasing an uncertain restart record).
`typed_settings:2` requires a sorted, unique `config_policy_groups` array of
group keys: `hardware` owns `encoder`, `render_node` and `cuda_device`;
every other catalog key names its own group. The advertisement is replaced on
each authenticated registration; the accepted echo binds writer ownership for
that connection.
The control plane ignores unknown names and echoes its provisional accepted
subset in `registered`; it persists that set as confirmed ownership only after
the agent fsyncs its durable ownership marker and acknowledges it on the
current authenticated connection. The agent binds ownership **only** to the
validated echo. An absent echo means no newly typed-owned
groups and a legacy settings map is accepted subject to durable prior
ownership. An empty array owns no new typed groups. An invalid or missing
advertisement with version 2 permits no typed offers and legacy delivery only
for groups the agent has never durably typed-owned.
If an echo is present but invalid, the agent applies **no** non-null legacy
settings on that connection, preserves its prior overlay, reports
`ownership_echo_invalid` as a bounded `config_policy_feature_error`, then
closes the connection with exponential reconnect backoff. The
control plane treats that report as unresolved ownership and blocks admission.
The control plane accepts a group only when it is known and the agent advertised
`execution_journal:1`, `deployment_baseline:1`, and (for the catalog-defined restart scope)
`idle_apply:1`. The agent rejects an echo unless it is a sorted, unique subset
of its own advertised group array. Rejected echoes grant no new typed ownership.
Version 1 was never released. A `typed_settings:1` advertisement grants no
typed ownership or offers, and such an agent must accept the legacy map.
#335 moves to version 2 before integration. A version 2 agent may
advertise only the groups it implements or retains durably; #335 initially advertises only
`idle_timeout_secs`, and #336 expands the set. The control plane supports
version 2; version 1 and unknown versions do not imply support for it.
Typed execution requires `execution_journal:1`; a restart-scope offer also
requires `idle_apply:1`. Preparation observation is separate. Deployment-source
offers also require `deployment_baseline:1`; the control plane reports an
otherwise typed-capable group lacking that member as `upgrade_required`.
An agent includes every group with a started nonterminal local attempt in its
advertisement even if it no longer implements new offers for that group. The
control plane echoes a known such group for recovery and ownership protection
regardless of new-offer capability. If that group cannot execute a new offer,
the agent reports `group_execution_unavailable` in a bounded
`config_policy_feature_error` with the group name. The control plane parks
the obligation as `upgrade_required` and sends no further offer for that group
on this connection. A new registration may retry after capability returns.
It does not send non-null legacy settings on an RH05
connection until complete authenticated journal inventory resolves this set.

A version 2 agent advertises a group only after it has durably seeded that
group's active snapshot from the last complete legacy overlay it applied for
those keys, including deployment-baseline resolution for absent keys. The seed
is the catalog-typed value actually latched by the running process, including
restart-class keys; receipt of an overlay alone is insufficient. It is
**unverified** RH05 state, never applied proof. Until a verified snapshot
exists, the durable seed is the active snapshot for manual restart retention
and the one safe recovery target. Its digest is bound in a
`{"kind":"seeded_group_digest","id":"<sha256>"}` prerequisite in place of
`last_verified_group_digest`. The seed digest is lowercase SHA-256 of RFC 8785
canonical JSON for `{group,resolved_settings}`, where `resolved_settings` is
the full catalog-typed active group map (including permitted JSON nulls).
The agent reports it in authenticated journal inventory `active_snapshots`;
the control plane cannot invent it from legacy display projections. Verified recovery to that seed reports
`recovered` with the original failure, never `applied` for the desired
candidate. A seeded restart-scope group shows `pending` and needs idle
approval for its first RH05 verified apply. An agent upgraded from a
version without a durable legacy overlay first advertises an empty group array;
the control plane sends the full legacy sparse map (including `{}`), the agent
fsyncs it before applying it, then reconnects when the host is session-idle to
advertise its now-seeded groups. This seed reconnect is bounded to one automatic
retry per process boot; afterward it remains pending with an actionable remedy.
A version 2 agent atomically fsyncs **every** accepted complete legacy overlay
before applying it. Adding a group in a later agent version uses the latest
such durable overlay before
the group enters the advertisement. The control plane cannot switch a group
to the typed writer merely because the binary claims implementation support.
After validating an accepted group echo, the agent fsyncs an
`ever_accepted_typed` marker for each newly owned group before applying a
typed offer. This marker survives reconnect and process restart; a seed alone
does not set it. There is no automatic handback in RH05.

On **every** version 2 connection the control plane sets its 0087 per-host
settings gate to the current connection UUID, completes authenticated journal
inventory, then sends one **initial** complete legacy-owned settings map, including
`{}`, with a fresh `settings_delivery_id`. The agent fsyncs the complete map
before applying it, composes the legacy and durable typed snapshots, and sends
a current-connection capacity with `config_policy_legacy_map_applied_id` equal
to that ID. The control plane clears only that connection's gate
after the exact ID arrives on its still-current authenticated socket. Earlier
capacity may report baseline and GPU observations but cannot lift the gate;
a later report omitting the ID does not reclose a cleared gate. A
lost map, failed fsync, wrong ID, displaced socket, or interrupted seed leaves
admission gated. The agent accepts no session assignment or local launch
before map application and complete journal reconciliation. With no durable
legacy overlay, it advertises an empty group set and makes its bounded idle
reconnect to advertise seeded groups only after the map is applied. The
settings seed is distinct from `capacity_detection`, which continues to report
only GPU detection.
Before 0089, #335 consumes the complete paged inventory for its supported
next-session group. Finished `applied`, `recovered` and `revoked_unstarted`
entries are history, never orphans; their high-water revision still fences
offers. A matching unfinished entry is tracked on this connection until a
durable terminal report; a different unfinished entry, or any `uncertain`
entry, keeps admission gated with a repair remedy. A different unfinished
entry may clear that gate after its safe durable terminal report arrives on
the current connection and its active snapshot is reconciled; an `uncertain`
entry cannot clear it this way. The agent journal is #335's durable
execution-start record. The control plane records pending intent in the 0087
group row and writes applied revision/digest/evidence only after matching
verified active readback. Once 0089 exists, the durable attempt and journal
reconciliation rows replace this limited connection-memory handling.
Later legacy edits send new complete maps with new delivery IDs. They do not
reclose the already cleared initial admission gate; their application remains
visible through a later effective report and never counts as RH05 proof.
While the initial gate is closed, a changed complete map supersedes the stored
`settings_delivery_id` under the host lock before send. Only the latest ID
may clear that gate; an earlier acknowledgement is stale. The control plane
may retransmit an identical map with the same ID after a bounded wait, or
close the socket and renegotiate. The agent applies and acknowledges a
retransmitted ID idempotently. A lost map or acknowledgement is never inferred
from a later capacity report.

For an authenticated registration the control plane adds two required UUID strings
to `registered` when it supports RH05. It also echoes accepted
`config_policy_groups` for version 2:

```json
{
  "type": "registered", "host_id": "<uuid>", "heartbeat_interval_ms": 5000,
  "boot_incarnation": "<uuid>", "connection_incarnation": "<uuid>",
  "config_policy_groups": ["idle_timeout_secs"]
}
```

`boot_incarnation` is newly minted on **every control-plane process start**;
`connection_incarnation` is newly minted for each authenticated agent WebSocket.
The existing enrollment-only `node_secret` rule is unchanged. An old control plane
omits the identities, in which case the agent accepts no RH05 grant. A control
plane without the version 2 group echo grants no new typed ownership; the agent
still protects its durably owned groups and accepts legacy values only for
never-owned keys. A new control
plane sends no RH05 offer unless the advertised versions and these identities
were established on the current connection. The authenticated socket, not a JSON
host ID, determines the reporting host.

On a version 2 connection, `capacity.config_policy_accepted_groups` is a
sorted, unique array exactly equal to the valid `registered` echo. The agent
sends it only after fsyncing every newly owned group's
`ever_accepted_typed` marker. The control plane compares it with its
current-connection echo before storing confirmed accepted groups and extending
the host's durable ever-owned union; a missing, malformed, mismatched or
displaced-socket acknowledgement leaves ownership unresolved and admission
gated. A later capacity can retry the same acknowledgement. For an
empty echo the array is `[]`. The separate
`capacity.config_policy_legacy_map_applied_id` is the exact UUID of the
current connection's complete `config_update.settings` delivery. It is sent
only after that map was fsynced and applied, and is required before admission
on every version 2 connection. Neither
field is inferred from `effective_settings`, report order or an agent's claimed
binary version. An old control plane ignores these additive capacity fields.

Feature errors outside a specific offer use the agent-to-control-plane message
`{"type":"config_policy_feature_error","code":"ownership_echo_invalid",
"group":null,"connection_incarnation":"<uuid>"}`. A rejected legacy key
uses `code:"attempt_conflict"` and its group name. An agent that retains a
group but cannot run a new offer sends `code:"group_execution_unavailable"`
with that group, which parks the obligation as `upgrade_required` for this
connection without retrying. If an offer races ahead of this report, the
agent rejects it before durable acceptance with the same code and group;
that rejection also parks the obligation for this connection. `group` is null or a known
group key; `code` is a bounded token, and the authenticated socket determines
the host. These reports are operational diagnostics, never application proof.
The control plane processes messages from each authenticated socket serially
in receive order; in particular, a fresh `capacity.deployment_settings`
report sent before a baseline-change rejection is ingested first.

The control plane selects **one settings writer per key on each connection**.
A legacy or version 1 agent receives sparse `config_update.settings` as before.
For version 2, the control plane sends typed offers only for currently
confirmed capable groups and sends the full sparse legacy override map for
**never-owned** keys in `config_update.settings`. When constructing the
initial map before acknowledgement, it also excludes groups in the current
connection's provisional echo. A group is typed-owned when
it is in the provisional echo, current confirmed echo **or** durable ever-owned set; a
smaller echo cannot return it to the legacy writer.
That map is a projection of saved choices: explicit becomes its legacy value,
deployment is absent. Automatic has no legacy projection; an unowned Automatic
key is omitted, falls back to deployment through the legacy writer, and its group is
`upgrade_required`. Other unowned explicit overrides are still sent, including
on the first connection. No unsupported choice is claimed applied.
The agent atomically replaces the legacy-owned overlay on each such map (including
`{}`), re-resolving cleared keys from its deployment baseline, while preserving
the durable active snapshots of typed-owned groups. It then composes the two
disjoint sets before session launch. If a map contains a typed-owned key, the
agent filters and rejects that key with `attempt_conflict`, applies the
independent never-owned keys, and acknowledges its delivery ID only after
that filtered map is durably applied. Neither writer may silently overwrite
the other's keys. `settings:null` or omission preserves both
sets while `console_config` and `source_policies` continue on `config_update`.
A group that has ever become typed-owned remains durably typed-owned on that
agent until an explicit verified handback protocol is introduced; RH05 defines
no automatic handback. This includes a group with no open attempt and one with
a started nonterminal attempt. A missing or smaller echo never authorizes
legacy writes to its keys. The agent filters out and rejects those keys with
`attempt_conflict` while applying independent unowned keys from the legacy map;
it preserves the typed group's active snapshot and reports the disagreement.
From #335 onward the marker and active-snapshot store are group-generic: an
older version 2 binary must restore and compose every durable active snapshot
whose catalog keys it understands, even when it cannot execute new offers for
that group. It advertises every sticky group for ownership reconciliation.
An unknown catalog key in a sticky group prevents admission rather than
silently falling back to the deployment value.
The control plane does not project a pending typed desire into a legacy map
for such a group after a downgrade. A control plane unable to echo a durable
typed group requires re-upgrade or explicit operator repair; it cannot claim
that group's desired value applied. Before complete journal inventory, it
sends no non-null legacy settings and treats ownership as unresolved. An
`uncertain` attempt retains its protective admission hold across rollback.
On a control plane without RH05 registration identities, the agent uses the
older full legacy map only for keys that have never been durably typed-owned;
sticky typed groups retain their active snapshot and reject their legacy keys.
It accepts no typed grant from that control plane. The control plane never sends
a legacy `restart` command for a typed-owned group; never-owned keys
retain their established legacy restart behavior. Legacy
`capacity.effective_settings` remains an informational effective map and is
never RH05 application evidence.
If a pre-RH05 agent, a version 1 agent or an agent advertising an unknown
`typed_settings` version reconnects to an RH05 control plane after a group became
typed-owned, it cannot restore that group's durable active snapshot. The
control plane withholds admission, omits its pending desired value from the
legacy map, and shows `upgrade_required` with an actionable re-upgrade or
repair remedy. A pre-RH05 control-plane downgrade cannot enforce this rule
and is outside the supported schema-floor rollback path.
Any legacy or standalone restart on **any** connection takes the same
host-wide operation lock as typed candidate activation and recovery. The agent
rejects it while **any-scope** attempt is `accepted`, `activating`,
`awaiting_startup`, `verifying`, `failed` with recovery undecided,
`recovery_verifying`, `recovery_awaiting_startup` or `uncertain`. It replies
`ack ok:false` with `attempt_conflict` and does not exit. The control plane also
refuses to send it while any such open/uncertain attempt exists. Neither
side may use a legacy restart to interrupt a started RH05 attempt.

### Offer, result, revocation, and inventory wire

All RH05 revisions and journal sequences are **canonical nonnegative decimal
strings** (zero only where a revision or sequence may begin at zero): no sign,
leading zero except `"0"`, fraction, exponent, or JSON number. IDs below are
UUID strings; digests are 64 lowercase hexadecimal SHA-256 characters.
`content_sha256` is the SHA-256 digest of the UTF-8 RFC 8785 canonical JSON
serialization of `{group,scope,revision,settings,resolved_settings}`. The
`settings` object records each choice as
`{"source":"automatic"}`, `{"source":"deployment"}`, or
`{"source":"explicit","value":<catalog-typed JSON value>}`;
`resolved_settings` contains the exact effective value proposed for every key
in that group, including deployment and automatic resolutions. The agent
identifies a candidate by `(revision, content_sha256)`, not revision alone: a
fresh attempt at the same revision with a different digest after a changed
deployment baseline is valid only if all current prerequisites pass **and**
`group`, `scope` and `settings` are byte-identical to the journaled candidate
at that revision. *(Amendment 137, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1801)* Only
deployment-resolved and automatic-resolved values in `resolved_settings` and their
prerequisite facts may differ. *(Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1875: the
codes as the agent answers them; this replaces "any other equal-revision difference is
`attempt_conflict`".)* Changed choices on a fresh attempt return `revision_conflict` when no earlier check refuses the offer. Reusing
an attempt ID with different content returns `attempt_conflict`.
A changed device or driver fact may give the same `settings` another resolution at the same
revision, and the agent checks that resolution against its own as for any offer.
A revision below the agent's high-water mark is rejected.
The journal retains `(group,scope,settings)` at each group's high-water
revision across terminal results, revocation and compaction; a digest alone
cannot enforce the equal-revision fence.
The attempt ID still fences replay of an already accepted attempt, and a
restored high-water revision is never lowered. The agent
independently resolves and validates the candidate; a content or resolution
mismatch rejects the offer before acceptance. `prerequisites_sha256` binds the
reviewed evidence and prerequisite identities in the offer's `prerequisites`
array. Each fact is `{"kind":"<kind>","id":"<id>"}` with nonempty UTF-8
strings containing neither NUL nor LF. Include only facts required by the
group: relevant agent image digest, driver identity, accessible device
identities, required passing host-probe result IDs, and last verified group
digest (or seeded group digest before first verification). Every restart
approval includes exactly one `{"kind":"accepted_attempts","id":"<sha256>"}`
fact for that group. Its ID is the lowercase 64-character hex SHA-256 of the
group's complete durable set of accepted attempt records, sorted bytewise by
lowercase 36-character hyphenated attempt UUID. Encode each record as that
UTF-8 UUID, one NUL byte, its current journal phase, one LF byte; concatenate
and SHA-256 the bytes. The empty set hashes the empty
byte sequence. *(Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1865:)* on the control-plane side the
set also holds each journal entry an administrator accepted as restored history
(`control-api.md` "Accepting restored journal history"), with the phase its record holds;
the agent's computation is unchanged. An attempt once accepted stays in that set while a
changed entry of it awaits review; no approval is built then, because the journal gate is not
complete. Current phases are `accepted`, `activating`, `awaiting_startup`,
`verifying`, `applied`, `failed`, `recovery_verifying`,
`recovery_awaiting_startup`, `recovered`, `uncertain`, and *(amendment 51)*
`released`. An unknown phase,
missing record, or incomplete inventory makes the fact indeterminate and
blocks approval. An agent rejects a missing or mismatched fact before durable
acceptance, including when the grant claims the empty set but its journal has
an accepted attempt. The agent also refuses a new grant while any restart
attempt of any group
in its journal remains open. Accepted records cannot be pruned in RH05. If a
complete authenticated inventory omits an accepted record known to the control
plane, the host remains quarantined; omission is never revocation. Simultaneous
loss of both the database and agent journal is outside the supported restore
guarantee. The control plane constructs the
fact only from complete authenticated current-connection inventory, never
from a partial or restored database alone. An approval never offered to the
agent is fenced by the control-plane-only `approval_review_id` and is not an
agent prerequisite. Sort facts bytewise
by `(kind,id)`; encode each as UTF-8 `kind`, one
NUL byte, UTF-8 `id`, one LF byte; concatenate and SHA-256 that byte stream.
When any choice has `source=deployment`, include exactly one additional fact
`{"kind":"deployment_baseline","id":"<sha256>"}`. Its ID is the 64-character
lowercase SHA-256 of RFC 8785 canonical JSON for a map containing **only** this
group's keys whose source is deployment, with their parsed catalog-typed
baseline values. A nullable key may carry JSON `null`; a missing, invalid or
indeterminate needed value prevents an offer. Unknown extra reported keys are
excluded. The control plane may use only a valid baseline reported on the
authenticated current connection to resolve those choices and construct an
offer or approval preview. The agent checks the baseline fact against its
**current pre-policy baseline**, then independently resolves each deployment
choice before it accepts the offer. A changed baseline rejects an unstarted
grant with `deployment_baseline_changed`; the agent sends a fresh `capacity`
baseline **before** the rejecting `config_policy_state` on the same ordered
socket. On that rejection the control plane invalidates its stored baseline
only if the relevant group projection still hashes to the rejected offer's
baseline fact; a newer report already ingested remains current. An offer never
silently substitutes a different candidate. The baseline fact proves only
resolution, not application.
The agent recomputes the digest and independently checks each exact fact
against current accessible-device inventory and probe evidence immediately
before durable acceptance. Any changed, missing, or indeterminate fact rejects
the grant without activation; sysfs presence alone cannot satisfy device
accessibility. Scope is `next_session` or `restart`. Expiry is an RFC3339 UTC
instant.
For Automatic hardware, `accessible_device.id` is lowercase SHA-256 of UTF-8
`gpu\0<N>\0<render_node>\0<driver_identity>\n`, where `<N>` is the
canonical non-negative decimal `capacity.gpus[].index` without leading
zeros, `<render_node>` is the exact
nonempty `capacity.gpus[].render_node`, and `<driver_identity>` is the exact
nonempty `capacity.gpus[].driver_identity`; all three are copied verbatim
from the same authenticated `capacity` message into the connection-fenced
`host_hardware_evidence.gpus` projection. Generic retained GPU columns do
not authorize Automatic review.
Invalid fields leave Automatic unresolved. The agent and
control plane reject NUL in any field; `\0` denotes byte 0x00 and `\n`
denotes byte 0x0A in these encodings. `host_probe_result.id` is lowercase SHA-256 of UTF-8
`media_probe_gpu<N>\0<accessible_device.id>\0<connection_incarnation>\0host_probe\0pass\n`,
where `media_probe_gpu<N>` is an RH05 Automatic-only exception to the
general readiness rule that consumers do not key on check IDs: the agent
MUST keep this exact ID for its GPU media-floor probe. `<N>` in that ID
binds the check to `capacity.gpus[].index` and, when `blocks` is present,
must equal `blocks.gpu_index`. A renamed or missing check leaves Automatic
unresolved. Codec checks such as `media_probe_gpu<N>_av1` never qualify.
The device ID is the lowercase digest above and the connection ID is
the lowercase hyphenated UUID from this socket's `registered.connection_incarnation`
(§registration, above), freshly minted by the control plane and bound by the
agent to this authenticated WebSocket. A grant on another socket cannot
recompute this fact and is rejected. The
passing readiness check still carries a nonempty ASCII RFC3339 `observed_at`
from this agent process, but that timestamp is not in the fact ID; repeated
passes on the same device during one connection do not invalidate a waiting
approval. The reported last **definitive** result remains authoritative under
the existing host-probe retention rule: an inconclusive later attempt keeps
the prior pass and original `observed_at`; any subsequently reported status
other than `pass` makes this fact unavailable.
Both fact objects are included in the sorted `prerequisites` and its digest.
For a restart group, `seeded_group_digest.id` or
`last_verified_group_digest.id` is exactly the current active snapshot
digest carried in that group's authenticated inventory; its kind selects the
fact kind. Before durable acceptance the agent recomputes this fact from its
own current active snapshot, as well as both hardware facts from its
accessible device inventory and
current retained definitive media host-probe result for that GPU immediately
before accepting the grant. That reported result must be `pass`; an
inconclusive later attempt does not clear a retained pass, while any
subsequently reported non-pass result rejects the old passing fact.
It rejects a path it cannot open or a result whose device identity no longer
matches, even if the control plane saw a later database receipt time. The
agent retains the device identity used by the probe and rejects a result from
an earlier agent process incarnation. The
control plane uses database receipt times only to exclude pre-connection
reports; its clock and the agent's probe clock are not compared.

```json
{
  "type": "config_policy_offer", "attempt_id": "<uuid>", "host_id": "<uuid>",
  "boot_incarnation": "<uuid>", "connection_incarnation": "<uuid>",
  "group": "hardware", "revision": "12", "content_sha256": "<sha256>",
  "scope": "restart", "expires_at": "2026-09-23T09:00:00Z",
  "prerequisites_sha256": "<sha256>",
  "prerequisites": [
    {"kind": "accessible_device", "id": "<device-identity>"},
    {"kind": "agent_image_digest", "id": "<sha256>"},
    {"kind": "driver_identity", "id": "<driver-identity>"},
    {"kind": "host_probe_result", "id": "<passing-result-id>"},
    {"kind": "last_verified_group_digest", "id": "<sha256>"}
  ],
  "settings": {
    "encoder": {"source": "automatic"},
    "render_node": {"source": "automatic"}
  },
  "resolved_settings": {
    "encoder": "va", "render_node": "/dev/dri/renderD128"
  }
}
```

An offer is a **grant**, not an execution record. The agent checks its authenticated
current connection, boot and connection incarnations, host ID, capability, expiry,
revision, digest and current prerequisites. A stale grant from an earlier boot or
connection, changed prerequisite, wrong host, unsupported capability, or changed
content is rejected without activation. Before serving journal inventory on a
new authenticated connection, the agent fences acceptance on every older
connection and boot incarnation. That fence is checked immediately before
durable acceptance, so an old queued grant cannot become accepted after
current-connection inventory proves its ID absent. A duplicate `attempt_id` with identical
content returns the journaled phase/result; a different digest or identity for
that ID is `attempt_conflict`. A restart-scope offer also requires zero assigned,
starting, running and stopping sessions (including local sessions), no conflicting
preparation, and a final agent-side check under the same launch exclusion used
for acceptance. Missing inventory is uncertainty, not zero.

```json
{
  "type": "config_policy_state", "attempt_id": "<uuid>",
  "host_id": "<uuid>", "group": "hardware", "revision": "12",
  "content_sha256": "<sha256>", "scope": "restart",
  "grant_boot_incarnation": "<uuid>",
  "grant_connection_incarnation": "<uuid>",
  "journal_sequence": "4", "phase": "accepted",
  "active_scope": null, "evidence": null, "error": null
}
```

`awaiting_startup` and `recovery_awaiting_startup` use this same
`config_policy_state` shape with a new `journal_sequence`, null
`active_scope` and null `evidence`. For example:

```json
{
  "type": "config_policy_state", "attempt_id": "<uuid>",
  "host_id": "<uuid>", "group": "hardware", "revision": "12",
  "content_sha256": "<sha256>", "scope": "restart",
  "grant_boot_incarnation": "<uuid>",
  "grant_connection_incarnation": "<uuid>",
  "journal_sequence": "6", "phase": "awaiting_startup",
  "active_scope": null, "evidence": null, "error": null
}
```

For the recovery restart, the same message has
`"phase":"recovery_awaiting_startup"` and the next journal sequence. Its
historical grant identity and requested revision/digest remain unchanged.

`config_policy_state` is sent on the **current authenticated connection**; the
`grant_*` fields identify the historical grant and are retained across reconnect
or process restart. Phases are `accepted`, `activating`, `awaiting_startup`,
`verifying`, `applied`, `failed`, `recovery_verifying`,
`recovery_awaiting_startup`, `recovered`, `uncertain`,
`revoked_unstarted`, and *(amendment 51)* `released`, which follows only
`uncertain`. The control plane's `offered` phase means a grant was
sent, not accepted. Each state carries the same attempt identity and an increasing
`journal_sequence` per attempt. A repeated sequence with byte-identical content
is idempotent; conflicting content at one sequence is rejected. A higher sequence
may advance to a forward-reachable later journal phase after intermediate
reports were lost on a disconnected socket. The agent treats `failed` and
`uncertain` as open for new-grant exclusion until durable proof of the
authorized recovery decision or resolution; ambiguity fails closed. The control plane
accepts state only from the host's current authenticated connection for a matching
durable attempt or during the full inventory reconciliation below. An older group
revision cannot advance a newer desired group; a result for one group cannot
advance another. `error` is null or a typed reason and bounded detail.

`accepted` means execution started durably, **not** that the choice applied.
`applied` requires `active_scope` equal to the requested scope and `evidence`
containing the verified resolved values, revision and content digest readback,
agent process identity, observation time, and evidence IDs. For `next_session`,
the readback is the active next-session snapshot; existing sessions are unchanged.
For `restart`, it is post-restart startup proof for the requested group. A socket
send, generic `ack`, validation, pre-startup effective map, or disconnected
historical report is not applied proof.

To cancel an unstarted grant, the control plane first fences further dispatch in
its durable ledger, then sends:

```json
{
  "type": "config_policy_revoke", "attempt_id": "<uuid>",
  "host_id": "<uuid>", "boot_incarnation": "<uuid>",
  "connection_incarnation": "<uuid>", "content_sha256": "<sha256>"
}
```

The agent serializes revocation and durable acceptance under one journal lock.
It replies with `config_policy_state` at `revoked_unstarted` or at its recorded
`accepted` or later phase. A revoked ID cannot later accept a delayed offer.
If the response is lost, cancellation stays pending and admission restricted
until inventory proves which side won. After acceptance, revocation cannot undo
execution; cancellation waits for a safe terminal or recovery outcome.

On every reconnect, boot, and restore reconciliation, the control plane requests
the **complete** authenticated journal, including entries absent from its database:

```json
{
  "type": "config_policy_journal_inventory_request", "inventory_id": "<uuid>",
  "boot_incarnation": "<uuid>", "connection_incarnation": "<uuid>",
  "cursor": null
}
```

```json
{
  "type": "config_policy_journal_inventory_page", "inventory_id": "<uuid>",
  "snapshot_id": "<uuid>", "cursor": null, "next_cursor": null,
  "revision_high_water": {"hardware": "12"},
  "active_snapshots": {"hardware": {"kind": "seeded", "digest": "<sha256>"}},
  "entries": [
    {
      "attempt_id": "<uuid>", "host_id": "<uuid>", "group": "hardware",
      "revision": "12", "content_sha256": "<sha256>", "scope": "restart",
      "grant_boot_incarnation": "<uuid>",
      "grant_connection_incarnation": "<uuid>",
      "journal_sequence": "4", "phase": "accepted",
      "active_scope": null, "evidence": null, "error": null
    }
  ]
}
```

The first request has `cursor:null`; each later request repeats the returned
`next_cursor`. All pages use one stable `snapshot_id` and include **every**
durable attempt, including terminal and revoked entries; `next_cursor:null`
marks completion. A page is bounded to at most 256 entries. The agent must keep
the snapshot stable until completion or return an error that restarts inventory
from the beginning. `revision_high_water` is the durable per-group maximum
revision of every offer the agent has recorded, including terminal or revoked
attempts; each value uses the decimal-string rule above. It is present and
identical on every page, even when `entries` is empty.
For version 2, `active_snapshots` is required on every page, including an
empty `{}`; omission is a malformed page. It is identical on every page.
Each group value is
`{"kind":"seeded"|"verified","digest":"<sha256>"}` for its current durable
active snapshot; a group without one is absent. A seeded digest uses the
canonical form above; a verified digest is its verified `content_sha256`.
After each complete inventory, an `applied` row remains a historical result
until the agent's current active snapshot is compared. A different digest
moves the group to `pending`. A matching **verified** active snapshot on the
current connection restores `applied` when its digest and revision match the
current desired candidate; a matching seed never establishes applied proof.
The control plane rejects changed snapshots, high-water maps, active snapshot
maps, skipped cursors, duplicate entries with conflicting content, or a page from any connection other
than the current authenticated one. It does not treat a partial inventory as
empty or complete. Live states received during inventory are reconciled by
attempt ID and sequence after the complete snapshot; they never excuse a missing
page. Only a completed inventory permits scheduling and restriction reconciliation.
Historical grant IDs identify origin; current socket authentication authorizes
the inventory and cannot be replaced by the historical IDs in JSON.

Conformance cases include: lost initial legacy map, failed overlay fsync,
stale/mismatched delivery ID and displaced-socket capacity; crash between
ownership-marker fsync and acknowledgement with either component rolled back
first; smaller echo for an ever-owned group; legacy map conflicting on one
typed key while independent keys still apply; offline deployment edit with
null digest followed by baseline resolution; baseline change racing an offer
without discarding an already ingested newer report; equal-revision changed
deployment digest versus changed settings; restart refused during every started
phase of either scope; and database restore with the agent high-water mark
above the database revision. Tests use real Postgres and durable temporary
journals for the persistence and ordering claims.

### Durable start, restart recovery, and database restore

Execution starts **only** after the agent has atomically published and fsynced an
`accepted` journal record containing attempt ID, approved digest, validated
candidate and the last verified snapshot, before activation or restart. The
control plane records `started` only on that durable state or complete inventory.
Loss of its report never authorizes another grant for the same operation.
An accepted attempt is completed at most once; re-delivery reports its recorded
state instead of activating again.

For an intentional candidate restart, the agent fsyncs `awaiting_startup`
**before** requesting process exit. On the first boot finding that marker,
the journal bootstrap **first fsyncs `verifying`**, consuming the marker before
loading or initializing the candidate runtime, and only then reads back
startup state. It reports `applied` only if that readback shows the
candidate active and verification succeeds. A failed readback or verification
marks the original attempt `failed` before recovery. A boot finding bare
`activating` or `verifying` also marks it `failed`: a crash during readback
or verification cannot consume `awaiting_startup` again or activate the
candidate a second time. The marker alone is never application proof.

Deployment-source **desired** values re-resolve from the current process's
pre-policy baseline; the last verified active snapshot remains separately
latched until a new candidate is verified. At startup verification, after
fsyncing `verifying`, a changed
deployment-baseline projection for the approved group fails the attempt with
`deployment_baseline_changed` before loading or claiming the candidate applied.
The agent retains the original failure and follows the single safe recovery
path to the last verified snapshot. On any other agent process restart, a
changed baseline projection makes affected desired groups pending again; a
restart-scope change requires a newly reviewed idle approval. A manual restart
does not authorize the changed desired candidate. A next-session group may
reconcile independently after current-connection baseline evidence arrives.

After original failure, the agent may make **one** recovery activation of the
exact last verified group, only when safe. It fsyncs `recovery_verifying`
**before** activation. If recovery requires an intentional process restart,
it fsyncs `recovery_awaiting_startup` before requesting exit. On the first
boot finding that marker, the agent **first fsyncs `recovery_verifying`**,
consuming the marker before loading or initializing the recovery runtime,
and only then reads back startup state. It verifies the
last verified group only if that readback shows the group active, without
another activation. A failed readback or verification marks the attempt
`uncertain`. A boot finding bare `recovery_verifying` also marks it
`uncertain` and performs no second recovery activation: a crash during
readback or verification cannot consume `recovery_awaiting_startup` again.
Fresh verification reports `recovered` alongside the
original failure; it never marks the requested choice applied. Failed
recovery or missing proof becomes `uncertain` and retains protective
admission. Recovery cannot replace a platform image or repair a binary,
runtime or mount. Unrelated safe edits remain separate for later reconciliation.
The agent serializes candidate activation, recovery activation and any other
restart-scope policy attempt under one host-wide operation lock. It refuses a
new restart-scope offer while an accepted attempt awaits recovery or remains
uncertain, even if the control-plane ledger was restored from an older backup.

Every control-plane restart changes `boot_incarnation` and expires **all
unstarted** approvals before dispatch. Every agent reconnect invalidates old
connection-bound unaccepted grants. Saved policy survives. A supported database
restore stops the stack first and starts a new boot incarnation; a live rewind
has no guarantee. Admission stays protected until full journal inventory and
owner-scoped restriction reconciliation finish, because the database backup may
predate an agent's accepted record and omit both attempt and restriction. The
control plane reconstructs an inventory-only attempt only if its durable identity
and content match surviving policy; otherwise it quarantines the orphan and
keeps the host restricted for operator repair. It never replays an old approval
row or assumes an absent database row means execution did not start.
*(Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1865.)* That repair exists for one case: an
administrator may accept, as restored history, final (`applied`, `recovered`, `released`)
restart entries the database has no attempt or approval row for (`control-api.md`
"Accepting restored journal history"). Nothing is sent to the agent and its journal is not
changed. The control plane never accepts such an entry by itself.
After restore, it compares surviving per-group revisions with the complete
agent `revision_high_water` map before issuing new offers. Where a restored
revision would reuse or precede a journaled revision, it assigns a fresh
revision above that high-water mark and recomputes `content_sha256`, because
revision is part of the digested candidate. Historical accepted attempts keep
their original revision and digest; reseeding never reactivates them.
*(Amendment 138, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation, accreleus/quasar#1875: bounds of that rule.)* The control
plane does this when it has read a complete inventory that nothing else blocks, before any
offer on that connection and before it reconciles restart entries, so also when those then
quarantine the host. A group is reseeded when its desired revision is below its own mark
("precede"). A group whose desired revision equals its mark, the mark being above 0, reuses a
journaled revision; it is reseeded when the host's policy revision is below the largest mark,
or when every key of the group has an explicit choice and no journal entry of that group and
revision carries the group's content digest. An ordinary reconnect has that entry and reseeds
nothing. A group at its mark with an automatic or deployment choice is not reseeded while the
host's policy revision is not behind: its digest also covers resolved values, so the inventory
cannot show whether the journaled choices differ. Changed choices return `revision_conflict`.
A next-session group fails. For restart scope, confirmed nonacceptance ends the attempt as
`revoked_unstarted` and leaves the group pending. Saving again takes a revision above the
mark. The fresh revision is one above the larger of the host's policy revision and
the largest mark, and the host's policy revision becomes it. A group in status `uncertain` is
not reseeded. A reseeded restart
group needs a fresh review and approval; an unstarted approval of its old revision is ended.
No setting value changes. A mark that is not a canonical unsigned 64-bit decimal makes the page invalid and closes the
connection. A mark above BIGINT, that leaves no revision above
it, or that is more than 2^32 above the host's policy revision is not adopted: nothing is
written and the journal gate stays pending on that connection. An honest agent's mark never
exceeds a revision the control plane issued, so only a broken or hostile agent meets this.

An idle operation owns only its admission restriction. It releases that hold
after confirmed nonacceptance or a safe terminal/recovered outcome; manual and
platform holds remain independent. An uncertain started attempt retains its
protective hold until explicit repair (amendment 51). A waiting
operation never kills sessions to reach idle and has no deadline that does so.

*(Amendment 51, #656.)* `uncertain` is final: a later journal entry for that
attempt quarantines the inventory rather than replacing it, so no journal of the
attempt's own execution ends this hold. It ends only by an administrator's
explicit repair (`control-api.md` "Releasing a recovery hold"), which reaches the
agent as `config_policy_release` below and returns as the one later entry the
control plane accepts, `released`. The control plane never clears the hold on
its own or by elapsed time.

*(Amendment 86, accreleus/quasar#968.)* An `applied` entry in an inventory whose active snapshot
for the group is not `verified` with the entry's digest is not a safe terminal outcome for
admission: the control plane keeps the attempt's hold as a `recovery` hold, which only that same
explicit repair ends (or a later inventory that carries the proof). The control plane ends it on
its own side and never sends `config_policy_release` for an `applied` attempt; the agent changes
nothing.

#### Releasing an uncertain restart record (amendment 51, #656)

```json
{
  "type": "config_policy_release", "attempt_id": "<uuid>",
  "boot_incarnation": "<uuid>", "connection_incarnation": "<uuid>"
}
```

The control plane sends `config_policy_release` only to an agent that advertised
`config_policy_versions.recovery_release:1` and was granted the `hardware`
restart group on the current connection, and only after that connection's
complete journal inventory is reconciled. It sends it again after every later
reconciliation, and when the administrator repeats the request, until the
agent reports the attempt `released`. An agent without the capability never
receives it; its release stays pending.

Under the host-wide operation lock the agent:

- replies `config_policy_feature_error` with `code:"stale_release_request"`
  when `boot_incarnation` or `connection_incarnation` is not its current one;
- replies `code:"release_refused"` unless its journal holds `attempt_id` as a
  restart-scope record in `uncertain` or `released`;
- for an `uncertain` record, fsyncs it as phase `released` at the next journal
  sequence, keeping its grant identity, revision, digest and error, and only then
  replies `config_policy_state` with that phase and sequence (`active_scope` and
  `evidence` null). If that write fails it replies `code:"journal_write_failed"`
  and keeps reporting `uncertain` until a boot reads whichever write held;
- for a `released` record, replies the same `config_policy_state` again
  without writing.

None of these feature errors asks for a reconnect. `released` activates nothing
and proves nothing: the running configuration stays as it was, unverified, and
the active snapshot does not change. It is final and open for nothing: it does
not exclude new restart-scope offers, it does not hold session readiness (an
`uncertain` record does), and a boot leaves it as it is. Inventory pages list it
like every other record.

**Existing-behavior amendment.** The older `config_update` and `restart`
paragraphs above describe the legacy settings writer. For a typed-owned group,
legacy PATCH still stores policy intent, but the RH05 offer/result path alone
executes settings and proves application. Unowned groups retain the legacy
writer and its restart behavior. A legacy `restart_confirm` does not approve
RH05 idle apply for a typed-owned group. This amendment does not change console
or Steam source policy delivery.

## RH06 contract step (amendment 14, #353) — in force (RH06-15, #367)

> Written beside the expand step above, so the whole change was reviewed and signed once (#352,
> owner decision 1: the standing approval covers "the retirement half delivered with the
> Compose-updater retirement ticket"). **In force** since the change that retired the Go updater
> (RH06-15, #367), which made the edits listed here in the same change as the code.

1. **§Auth / enrollment — the static token is removed.** `auth.enrollment_token` redeems a minted
   token or a machine's single-use local enrollment token and nothing else. The control plane no
   longer reads a fleet-wide static value, so a `register` presenting one fails `auth_failed`
   like any other unknown token. The "or the fleet-wide static value" alternative and its
   deprecation note are deleted.
2. **§`release_state` — the Compose wording retires.** `recreating` loses its "on a `registry`
   host the updater recreates the service" clause, `recreate_failed` loses its compose sentence,
   `output` loses its `.env` sentence, and "the updater's result file" stops being named as the
   relay source. After the step the word **updater** in `updater_absent`, `updater_unreachable`
   and `updater_present` means the host's recovery actor; **the identifiers are unchanged** and are
   never renamed, because they are stored, rendered and mapped by every consumer.
3. **§`release_apply`** — "hands the request to this host's updater" reads "recovery actor". A
   `registry` host (published images started by Compose, with no recovery actor) has nothing that
   can replace its containers once the Go updater is gone: its agent reports
   `updater_present: false`, and the release surface says `updater_absent`.
4. **Nothing is removed from any message shape or vocabulary.** `install_mode: "registry"` stays a
   value an agent may report, and every identifier this document defines stays reserved: none is
   deleted, and none is ever reused with another meaning.
