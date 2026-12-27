# Input protocol (Phase 0)

Input events travel **client -> host** over the WebRTC **DataChannel** named `input`. The same channel carries clock-sync pings used for latency measurement (ticket T7).

Encoding: JSON, one object per channel message, discriminated by `t`. (A compact binary encoding is a later optimization — keep JSON for Phase 0 debuggability.)

DataChannel transport: the agent-offered channel is **reliable + ordered** by default (`ordered:true`, the SCTP default retransmission). The original Phase-0 **unreliable + unordered** configuration (`ordered:false, maxRetransmits:0`) is retained as an A/B fallback via `QUASAR_INPUT_CHANNEL_MODE=legacy` on the agent. Both configurations coexist; the wire shapes are identical. Clock-sync pings tolerate loss under either mode.

> **Amendment (input-jitter investigation, 2026-06):** the reliable+ordered default was validated against the Moonlight common-c input path, which also sends relative mouse packets reliably (`ENET_PACKET_FLAG_RELIABLE`). A late or dropped relative-motion sample is more costly to perceived smoothness than the small head-of-line delay of reliable delivery, because the agent now coalesces bursty arrivals into one uinput write per ~1 ms (see Host-side batching below), so a dropped sample leaves a gap the batching cannot reconstruct.

## Coordinate + code conventions
- Relative motion (`dx`,`dy`) is in compositor pixels: the host applies it unscaled. That is the streamed resolution unless the render or external size has moved (`control-api.md` `PATCH /v1/sessions/{id}/display`). *(Amendment 52, #898.)*
- Absolute motion (`x`,`y`) is normalized `0.0..1.0` across the streamed surface.
- Scroll (`dx`,`dy`) is in high-resolution wheel units.
- Mouse buttons use Linux input codes: left `0x110` (BTN_LEFT), right `0x111`, middle `0x112`.
- Keys use **Linux evdev keycodes**. The client maps `KeyboardEvent.code` -> evdev keycode (a static lookup table; lives in the client). The host passes the evdev code straight to the compositor.
- Gamepad: button/axis indexing follows the **W3C Standard Gamepad** layout from the browser Gamepad API. The host maps this to the virtual pad it presents for the message's controller number (§Gamepad index, amendment 80) (Phase 0 may map to compositor input directly; Phase 1 routes through inputtino so a containerized game sees a real evdev device).
- Unknown fields on any message MUST be ignored by the host. The host deserializes with `serde_json` which ignores unknown keys by default; clients MUST tolerate forward-compatible additive fields. This amendment relies on that rule (see `mm` below).

## Messages (client -> host)
```json
{ "t": "mm", "dx": 4,   "dy": -2 }                      // mouse move, relative
{ "t": "ma", "x": 0.51, "y": 0.42 }                     // mouse move, absolute (normalized)
{ "t": "mb", "button": 272, "pressed": true }           // mouse button (272 = 0x110 left)
{ "t": "ms", "dx": 0, "dy": 120 }                       // scroll
{ "t": "k",  "code": 30, "pressed": true }              // key (evdev code; 30 = KEY_A)
{ "t": "gp", "i": 0, "buttons": [0,1,0,...], "axes": [0.0,-0.3,...] } // gamepad state on change
```

### `mm` optional instrumentation fields (additive amendment, 2026-06)
A client MAY attach two optional fields to a relative-mouse-move message for input-jitter correlation:
```json
{ "t": "mm", "dx": 4, "dy": -2, "seq": 17, "tc": 123456.7 }
```
- `seq` (number, optional): per-session monotonic message counter, wraps allowed. Used to detect gaps/reordering on the agent side.
- `tc` (number, optional): client monotonic timestamp in milliseconds (e.g. `performance.now()` in the browser). Used to correlate send/receive timing. *(Erratum, accreleus/quasar#1876, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: this no longer says it is the same clock as the `ping`'s `tc`.)*

Both fields are **optional**. A sender MAY omit them entirely; the host MUST treat absence as "not instrumented" and continue normally. A sender MUST NOT make correctness depend on the host reading them — they are observational only. The host ignores these fields on the live input-injection path; they are consumed only when input-trace logging is enabled (`QUASAR_INPUT_TRACE=1` on the agent). The wire shape of `mm` is otherwise unchanged: `dx` and `dy` are required and keep their Phase-0 meaning.

## Messages (host -> client) — gamepad force-feedback (PROPOSAL P-GP-FF, additive)

> **Status: PROPOSAL — not yet implemented on either side.** Additive, optional,
> backwards-compatible: a client that ignores these degrades to no force-feedback; a host
> that never sends them changes nothing. Carried on the same `input` DataChannel (video PC),
> reverse direction. `i` matches the `player` index in the capability report's
> `controllers[]` (`native-client.md`); a host MUST only send what that controller's
> advertised `rumble`/`haptics` capabilities accept.

```json
{ "t": "rumble", "i": 0, "low": 0.6, "high": 0.3, "duration_ms": 200 }
{ "t": "haptic", "i": 1, "left_trigger": { "mode": "resist", "start": 0.2, "strength": 0.8 },
                  "right_trigger": { "mode": "off" } }
```
- `rumble`: dual-rumble; `low`/`high` are `0.0..1.0` motor intensities (low-frequency /
  high-frequency), `duration_ms` bounded (host clamp 5000). A new `rumble` for the same `i`
  replaces the previous one; `low=high=0` stops immediately.
- `haptic`: DualSense adaptive-trigger effects; trigger objects are forward-extensible
  (`mode` discriminated: `off | resist | weapon | vibrate`, parameters per mode). Clients
  without trigger haptics ignore the message (or actuate rumble-equivalent if they choose).
- Unknown-field / unknown-`t` tolerance applies in both directions (see conventions above) —
  this proposal relies on the existing rule for the client side too: clients MUST ignore
  unknown `t` values received on the input channel.

## Clock sync + latency (T7)
Ping/pong over the same channel establishes the client<->host clock offset so glass-to-glass and interactive latency can be estimated.

*(Erratum, accreleus/quasar#1876, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation; it states the DataChannel `pong` as hosts
already send it, with no wire change.)* `tc` = the client's own clock in ms when it sent the
`ping`; `ts` = the host's wall clock when it answered, in integer Unix-epoch milliseconds.
```json
// client -> host
{ "t": "ping", "id": 17, "tc": 123456.7 }
// host -> client
{ "t": "pong", "id": 17, "ts": 1762400000123 }
```
The `tc` echo in a DataChannel `pong` is OPTIONAL, and current hosts do not send it. A client MUST
pair a DataChannel `pong` with its `ping` by `id`, and keeps its own send time.

The WebTransport `pong` has another shape: there `ts` is the agent's monotonic clock, `tc` is
echoed, and the wall clock is a separate field, `tw` (`transport-webtransport.md` §Ping and pong).

Offset (host clock minus client clock; add it to a client Unix-epoch time to get host time) ~= `ts - (sent + RTT/2)`, where `sent` is the client's own Unix-epoch time in ms when it sent the `ping`; RTT from matched ping/pong. Combine with a frame-index overlay on the video (rendered host-side, read client-side on decode) to attribute latency to encode / network+pacing / jitter buffer / decode+display.

### `pong.frames`: the host's frame counters
> **Amendment 122, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation** (accreleus/quasar#1868). Additive: one optional object on
> the host's `pong`. It lets a client tell a host that stopped producing video from a transport
> that stopped delivering it. The same object rides the WebTransport `pong`
> (`transport-webtransport.md` §Ping and pong).

```json
{ "t": "pong", "id": 17, "ts": 1762400000123, "frames": { "captured": 48211, "encoded": 48207 } }
```

*(Erratum, accreleus/quasar#1876, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: this example showed a `tc` and a monotonic
`ts`; it now shows the DataChannel `pong` of §Clock sync. `frames` is unchanged.)*

- `frames.captured` (unsigned integer): video frames the session's capture has produced, counted
  from a start the host chooses (a session that adopts a warm runtime may start above zero).
- `frames.encoded` (unsigned integer): video frames that have left the encoder of the stream the
  session's client is sent, counted from the same kind of start. On a session streaming PyroWave
  (`codec-pyrowave.md`) that is the PyroWave encoder, otherwise the session's H.264, H.265 or AV1
  encoder.

Both members are present whenever the object is. A host that cannot count encoded frames for a
session omits `frames` rather than send a counter it is not counting. Neither ever decreases within one
session, across an app swap, a size or rate step, a codec switch and a rebuilt encoder alike. The
value itself means nothing, only its change between two `pong`s; and the two are counted at
different points, so a client compares each with its own earlier value, never one with the other.

What a client may conclude from two `pong`s of one session:

- **`encoded` is larger in the later one, and no video arrived between them:** the host's encoder
  is producing video. Over one pair the newest frames can still be on their way, because a `pong`
  can overtake them; over several pairs, with `encoded` larger each time and still no video, what
  keeps it from this client is after the encoder: the host's sender (which may be holding video
  back from this client, as after a take-over or until a key frame), the transport or the path.
- **`captured` is larger and `encoded` is not:** the host captured frames that had not left its
  encoder by the later `pong`. Over one pair that can be a frame still being encoded; over several
  it is a host whose encoder is stalled or being rebuilt.
- **Neither is larger:** nothing, by itself. A host makes no promise about how often it produces a
  frame, and an unchanged screen may produce none.

This object changes no other rule. Nothing in amendment 111 reads it: the rows of
`signaling-transport-failed.md` (C13, C15 among them) and every client rule there are as they
were, and no rule of this document or of `signaling.md` depends on it.

**Mixed versions.** There is no negotiation. A host that predates this amendment sends `pong`
without `frames`, and a host MAY omit it from any `pong`; a client reads a missing `frames` as
"not reported" and concludes nothing from it. A client that predates this amendment ignores the
field (§Coordinate + code conventions: a client tolerates additive fields).

## Host-side mapping (reference)
The host translates each message to a compositor input call (`gst-wayland-display`):
- `mm` -> pointer_motion(dx,dy);  `ma` -> pointer_motion_absolute(x*w, y*h)
- `mb` -> pointer_button(button, pressed);  `ms` -> pointer_axis(dx,dy)
- `k`  -> keyboard_input(code, pressed)
- `gp` -> diff against last state; emit button/axis changes

### Gamepad index *(Amendment 80, accreleus/quasar#1428, 2026-11-16)*
`gp.i` is the controller number, `0` to `3`; a `gp` without `i` is number `0`.
- **The client numbers its controllers densely.** A controller takes the lowest free number when
  it connects (the first connected is `0`) and frees it when it disconnects. The client never
  sends a platform index as is: the browser's `Gamepad.index` is a sparse slot, so a lone
  controller can report `1`. A lone controller is therefore always `0`. Before freeing a number,
  the client SHOULD send one `gp` for it with every button and axis at rest, so nothing stays
  held on the host.
  *(Erratum, accreleus/quasar#1528, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under
  the owner's delegation; it states what "numbers its controllers densely" already requires and
  what the web client does, with no wire change.)* When a controller disconnects, every
  controller numbered above it moves down one number. Before renumbering, the client SHOULD
  send one all-rest `gp` for the number the disconnected controller held and for each higher
  number in use, unless the host already holds that number at rest. It then sends the full
  current state of each controller that moved, under its new number, even if that state has
  not changed.
- **The host keeps one virtual pad and one last state per number it presents**, diffs a `gp` only
  against the last state of the same number, and never feeds two numbers into one pad. It
  presents pads `0` to `n − 1`, all created with the session's app container, because the
  container's device set is fixed when it is created. A pad that gets no input reads as a
  connected controller at rest.
- **The node agent presents `n` pads, set per host from `1` to `4` (default `1`).** It drops a
  `gp` whose number is `n` or higher, and logs the first drop of each number per session. `n` is
  fixed when the app container's devices are created and holds through a take-over and a
  reconnect. A session that adopts a runtime (`agent-api.md` §`session_assign`,
  `adopt_session_id`) has that runtime's `n`, even if the host's setting has changed since; one
  built fresh has the host's current `n`. The client is not told `n` or that a `gp` was dropped;
  it numbers and sends as above whatever `n` is. No wire change. *(Amended,
  accreleus/quasar#1466, ADR 0015, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under
  the owner's delegation: this bullet read "presents one pad, `0`"; at the default the host
  behaves as before.)*

No message shape changes. Mixed versions: a host from before amendment 80 merges every number
into its one pad, so two controllers still overwrite each other there; a host at `n = 1` drops
every number but `0`. A web client from before
it sends `Gamepad.index`; ADR 0002 moves the control plane, which serves the web client, before
any host, so an amended agent meets an amended web client. A native client numbers densely too.

## Host-side relative-mouse batching (Moonlight-derived, 2026-06)
The agent coalesces bursty relative-mouse arrivals into a single uinput write per ~1 ms window, decoupled from both the browser render clock and per-arrival injection. This smooths the bursty per-message uinput cadence that was the dominant cause of perceived mouse steppiness (the streamed video appeared smooth while input felt jittery).

- A dedicated flush thread (`quasar-rel-flush`) accumulates integer relative deltas into a pending buffer and writes one `REL_X`/`REL_Y`/`SYN_REPORT` frame per window.
- Fractional motion is accumulated across `mm` messages and only the integer part is emitted (`trunc()` toward zero), carrying the fractional remainder forward — so 0.4+0.4+0.4 → 1, not 0+0+0 (per-message `round()` quantizes inconsistently and was a secondary steppiness source).
- Non-`mm` events (button/key/scroll/abs) drain any pending motion synchronously before being injected, so a click always lands at the cursor position the user saw.
- `QUASAR_INPUT_BATCH_MS` (default `1`, `0` = disabled → per-arrival writes with fractional accumulation still active) configures the window.
- The batching is purely host-side: the wire shape is unchanged, no new messages are introduced, and a browser that sends `mm` per-arrival (the Phase-0 behavior) is fully compatible.