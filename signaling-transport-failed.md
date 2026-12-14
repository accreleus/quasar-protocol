# Amendment 111, consolidated: the host reports a failed media transport

**Status: DRAFT, not signed.** Signed off `<DATE>` by `<SIGNER>`.
accreleus/quasar#1781, accreleus/quasar-protocol#93.

This file is part of `signaling.md` (amendment 111) and of `agent-api.md` §Signaling relay. It
replaces amendment 111 as signed on 2026-12-13, its three errata and the restart-offer bound;
§7 lists exactly what. Order: invariants (§1), state tables (§2), prose derived from them (§3),
shapes (§4), paths through the tables (§5, §6), history (§7). **The tables are normative.** The
prose restates them; where the two differ, the tables govern and the prose is corrected.

It adds a host → client `transport_failed`, an `accepts` list and an `offer_seq` echo on
`answer`, `offer_seq` on `offer`, and an `attachment_id` on the relay envelope between control
plane and host. No close code or API route changes.

## 0. Terms

- **Attachment.** One client signaling WebSocket that the control plane accepted for a session.
  **`attachment_id`**: an opaque string the control plane mints for each attachment. It never
  reaches a client. It is not a secret and grants nothing.
- **Transport `T`.** The host's WebRTC transport (one `webrtcbin`) for one `pc`. Amendment 27
  replaces it. The *current* transport is the one serving that `pc` now.
- **Applied answer.** An answer the host hands to `T` as its remote description under the existing
  rules. These are **not applied**:
  - a new peer's answer that makes amendment 27 replace `T`;
  - a late answer that makes `T` offer again (amendment 27);
  - an answer from a displaced peer;
  - a duplicate, once `T` is back in `stable`;
  - an answer naming a superseded `offer_seq` (row O2);
  - an answer refused under amendment 27's bound;
  - an answer that fails to parse or apply.
- **Binding of `T`.** The `attachment_id` of the last answer applied to `T`, kept only if that
  answer's `accepts` lists `transport_failed`.
- **DTLS established.** On `T` (host) or on a peer connection `P` (client): its DTLS handshake has
  completed at least once. It stays true for the life of that `T` or `P`.
- **Media owner.** `T` is the media owner when it is current and no WebTransport client holds the
  session (amendment 54).
- **Episode (client).** Runs from the first sign of media loss until media is received again on a
  current peer connection whose DTLS is established. "Media" is as amendment 110 defines it: RTP,
  or replies on the input channel.
- **Old, new.** A control plane, host or client released before or after this amendment. No
  released version sends, stamps or declares anything this amendment adds.

## 1. Invariants

Each invariant is a property of the tables in §2. Each names the test that checks it.

- **I1.** A client that never sent `accepts` on its current attachment never receives
  `transport_failed`. This holds in every version mix: control plane, host and client each old or
  new, including a live downgrade.
  *Test:* for every row of §5 and §6, a client that sent no `accepts` on its current socket
  receives no frame of a type it did not declare.
- **I2.** No sequence makes a client rebuild more than once per host transport failure.
  *Test:* fail one transport. Interleave late answers, `restart_ice`, socket replacements and
  lost messages in every order. The client starts at most one rebuild for that failure.
- **I3.** Losing any single message leaves the client no worse than amendment 110.
  *Test:* drop each message of each path in §5 in turn. The client still recovers through
  amendment 110's own detection, and no later than without this amendment.
- **I4.** The host never needs knowledge of browser sockets beyond the attachment id it was
  handed.
  *Test:* the host's state (§2.1) holds no socket identity except `attachment_id` values copied
  from envelopes, and no host row reads relay state.

## 2. State tables

Columns: **state**, **event**, **sent**, **recorded**, **dropped**. Rows are numbered; §3, §5 and
§6 cite them. "—" means nothing.

### 2.1 Host, per `pc` transport `T`

Per transport: `bind` (an `attachment_id`, or none), `told` (the `attachment_id` the last report
went to, or none), `failed`, `dtls`. Per `pc`: the restart gate (rows G) and `seq` (rows O). Per
session: the idle deadline (rows D).

**Eligibility and the report**

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| H1 | any | An answer is applied to `T`. Its envelope carries `attachment_id` `A`, and its `accepts` lists `transport_failed`. | A report, if H5 now holds. | `bind := A`. | — |
| H2 | any | An answer is applied to `T` without both of those. | — | `bind := none`. | The previous binding. |
| H3 | any | An answer is not applied. | What the existing rules send: a re-offer, amendment 27's further offer, `takeover_rate_limited`, or nothing. | Nothing in `bind` or `told`. | The answer's `accepts` and `attachment_id`. |
| H4 | `failed` false | `T`'s ICE reaches `failed`. | A report, if H5 now holds. | `failed := true`. | — |
| H5 | `T` is current and the media owner; `failed`; `dtls`; `bind = A`; `told` ≠ `A` | Condition, checked after H1 and H4. | `transport_failed` for this `pc`, in an envelope carrying `A`, on the control-plane connection that carried the binding answer. | `told := A`. | — |
| H6 | `dtls` false | `T`'s DTLS completes. | — | `dtls := true`. | — |
| H7 | any | `restart_ice` for this `pc`. | Rows G only. Never a report. | — | — |
| H8 | any | Amendment 27 replaces `T`. | Amendment 27's further offer. | The new transport starts with `bind` and `told` none and every flag false. | All of `T`'s state, its binding included. |
| H9 | any | A WebTransport client becomes the media owner (amendment 54). | — | `bind := none` on every WebRTC transport of the session. | Those bindings. |
| H10 | any | A runtime is adopted (amendment 39). | As amendment 39. | `bind := none` on its transports. | Those bindings. |
| H11 | any | The host's connection to the control plane ends. | — | `bind := none` on every transport of every session. | Those bindings, and every report not yet written to that connection. |
| H12 | `failed` | Any further ICE or DTLS change on `T`. | — | — | — |

**The restart gate (per `pc`; H8 resets it).** The gate built for accreleus/quasar#1774, unchanged.
A host released before it makes a new offer for every request.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| G1 | idle; `T` has sent its first offer | `restart_ice` | — | `asked` from now; ask `webrtcbin` for an offer. | — |
| G2 | `T` has not sent its first offer | `restart_ice` | — (that first offer answers it) | — | The request. |
| G3 | `asked`; the offer has not left | `restart_ice` | — | `joined`. | — |
| G4 | `asked`; the offer has left | `restart_ice` | That offer again, byte for byte, with the same `offer_seq`. `webrtcbin` is not touched. | — | — |
| G5 | `asked`; the offer has left | An answer is applied (H1, H2), or a new peer's answer is refused under amendment 27's bound. | — | idle. | — |
| G6 | `asked`, 15 s since asked | — | If `joined`: one new offer at once (G1). | idle, or `asked` again if `joined`. | The unanswered offer. The next request gets a new one. |
| G7 | any | A late answer makes `T` offer again (amendment 27). | That offer (O1). | `asked` from now. | — |

**`offer_seq`**

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| O1 | any | A new offer for this `pc` leaves. A G4 resend is not new. | The offer, with `offer_seq` = `seq` + 1. | `seq := seq + 1`. Per `pc`, for the session's life on the host, across H8. | — |
| O2 | any | An answer arrives whose `offer_seq` is not `seq`. | — | Not applied (H3). It is not a new peer and does not count toward amendment 27's bound. | The answer. |
| O3 | any | An answer arrives without `offer_seq`. | As amendment 27. | — | — |

**The idle deadline (per session)**

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| D1 | no deadline | The current video `T`, as media owner, reaches ICE `failed`. | — | deadline := now + the idle window (§PeerConnection loss, 120 s by default). | — |
| D2 | deadline | A signaling attach, an offer, an answer, an amendment 27 replacement, an event from a retired transport, or an amendment 92 rejoin. | — | Deadline kept. | — |
| D3 | deadline | Any of: the current video transport has established ICE and DTLS and the host routes the negotiated video to it; a WebTransport client becomes the media owner; the runtime is adopted. | — | Deadline cleared. | — |
| D4 | deadline | The deadline passes. | The session ends on the peer-loss idle path, with that path's `end_reason` and `state_detail`. | — | — |
| D5 | any | A WebRTC transport fails while a WebTransport client is the media owner. | — | — | The event. |
| D6 | deadline | The current `"input"` DataChannel association ends. | Amendment 92: its stop-in-flight check and its rejoin grace. | A rejoin keeps the deadline. | — |

### 2.2 Control-plane relay, per client signaling socket `S`

Per socket: `A(S)`, whether `S` is the session's current socket, and `awaiting[pc]`.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| R1 | — | `S` is accepted for a session. | The frames buffered for the session. None carries an `attachment_id` (R5). | Mint `A(S)`. `S` becomes current, and the previous socket is displaced (`4410`). `awaiting[pc] := true` for each `offer` among those frames. | — |
| R2 | `S` current | A host frame without `attachment_id`. | It, to `S`. | `awaiting[pc] := true` if it is an `offer`. | — |
| R3 | no socket current | A host frame without `attachment_id`. | — | Buffered, as today. | — |
| R4 | `S` current | A host frame with `attachment_id` = `A(S)`. | Its inner message, to `S`. | — | — |
| R5 | any | A host frame whose `attachment_id` is not the current socket's, or with no socket current. | — | MAY be counted. | The frame. It is never buffered. |
| R6 | any | A host `transport_failed` without `attachment_id`. | — | — | The frame. |
| R7 | `S` current | A client `answer`. | It, with `attachment_id` = `A(S)` on the envelope. `accepts` passes unchanged. | `awaiting[pc] := false`. | — |
| R8 | `S` current; `awaiting[pc]` | A client `restart_ice` for `pc`. | — | `awaiting[pc] := false`. | The request, once. |
| R9 | `S` current; `awaiting[pc]` false | A client `restart_ice` for `pc`. | It. | — | — |
| R10 | `S` current | Any other client frame. | It. | — | — |
| R11 | `S` displaced | Any client frame. | — | — | The frame (as today). |
| R12 | any | The host's connection ends or is replaced. | `4500` on the client's next frame (as today). | — | — |

### 2.3 Client, per peer connection `P` for one `pc`

These rows bind a client that declares `transport_failed`. Per peer connection: `dtls(P)`, and
`restart(P)`, which is `idle`, `requested` or `answering`. Per session: `replacing`, the episode
deadline `E`, and the audio wait `W`.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| C1 | `P` current; `S` current | An `offer` for this `pc` on `S`. | — | `restart := answering`. Apply it: one at a time, and a later offer supersedes it (amendment 27). | — |
| C2 | `answering` | The answer is ready. | `answer`, echoing `offer_seq` if the offer had one, with `accepts: ["transport_failed"]`. | `restart := idle`. | — |
| C3 | `idle`; `S` open | An attempt of the episode is due (the client's own ladder). | `restart_ice` for this `pc` on `S`. | `restart := requested`, from the moment it was written. | — |
| C4 | `requested` or `answering`, or `S` not open | An attempt is due. | — | The attempt counts as spent. | — |
| C5 | `requested` | An `offer` or an `error` for this `pc` arrives on `S`. | C1, or the error's own handling. | `restart` leaves `requested`. | — |
| C6 | any | A new signaling socket replaces `S`. | At most one `restart_ice` per `pc` (§Signaling loss). | `restart := idle` for the new socket. | — |
| C7 | not `replacing`; `S` current; `dtls(P)` for video | `transport_failed` for `"video"` on `S`. | Rebuild: amendment 110's PeerConnection-loss path. | `replacing := true`. Starts an episode if none runs. | — |
| C8 | not `replacing`; `S` current; `dtls(P)` for audio | `transport_failed` for `"audio"` on `S`. | — | `W := now + 10 s`. | — |
| C9 | `W` set | The video peer connection goes idle (no input sent for a few seconds), or `W` passes, whichever comes first. Socket state does not matter. | As C7. | `replacing := true`. `W` cleared. | — |
| C10 | any | `transport_failed` for a `pc` on a socket that is not current, or with `dtls(P)` false for that `pc`'s current `P`, or while `replacing`. | — | — | The report. |
| C11 | `replacing` | Anything for a replaced `P`, or anything on a replaced socket: an `offer`, `ice`, a report, an answer still being produced, an attempt that falls due. | Nothing for that `P`, on any socket. | — | All of it. |
| C12 | episode runs | A rebuild starts, an answer is sent, DTLS is established, or a socket is replaced. | — | `E` unchanged. | — |
| C13 | episode runs | Media arrives on a current `P` with `dtls(P)`. | — | The episode ends. Attempts reset. | — |
| C14 | episode runs | `E` passes. | The attempt in progress ends. | The episode has failed. The client reports it and starts no further attempt for it. | — |
| C15 | not `replacing` | Amendment 110's own condition: `failed` with the silence bound, or silence with the attempts spent. | As C7. | As C7. | — |
| C16 | holding after `takeover_rate_limited` (amendment 42) | A report becomes actionable (C7, C9). | The rebuild, at once. | — | — |

## 3. Rules

These restate §2 by actor.

### Host

- **Eligibility** (H1–H3, H8–H11). The host may send `transport_failed` for a transport only to
  the attachment whose answer it last applied to that transport, and only if that answer listed
  `transport_failed` in `accepts`. Nothing carries over:
  - Every applied answer replaces the binding. An answer without `accepts` clears it.
  - A replaced transport (amendment 27) takes its binding with it.
  - An in-place takeover before DTLS (amendment 27, same certificate) applies the taker's own
    answer. The taker is bound only by what it declares.
  - A WebTransport client taking the media, an adoption, and the end of the host's
    control-plane connection drop bindings.
- **The report** (H4, H5, H12). When the transport's ICE reaches `failed`, or when a binding is
  made on a transport whose ICE has already failed, the host sends one report. Three conditions
  apply:
  - The transport is current and the media owner.
  - Its DTLS was established.
  - No report has gone to that attachment for this transport yet.

  It sends the report once, at that moment, on the connection that carried the binding answer.
  It never resends one or holds one for later. A report not yet written when that connection
  ends is dropped (H11). This matters because the host's session events outlive a control-plane
  connection: a queued report would otherwise reach a control plane that does not check it.
- **No report in reply to `restart_ice`** (H7). A request gets an offer or nothing, under rows G.
- **The restart gate** (G1–G6) is the gate built for accreleus/quasar#1774, stated here as
  contract.
  - The host makes at most one restart offer per `pc` at a time.
  - A request that arrives while that offer is being produced joins it.
  - A request that arrives after it left gets the same offer again, byte for byte.
  - After 15 s the gate lets go, and the next request gets a new offer. If a request joined an
    offer that never left, the host makes one new offer at once.
  - A request is never held back while an offer exists. So a replacement socket always gets an
    offer within one round trip, well inside amendment 92's rejoin grace.
- **`offer_seq`** (O1–O3). Each new offer for a `pc` carries the next number. The numbering is per
  `pc`, for the session's life on the host, and runs on across transport replacements. A resend
  keeps its number. An answer naming another number is dropped and records nothing. An answer
  without the field is handled as before.
- **The idle window** (D1–D6). The idle deadline is the session's, not a transport's.
  - It starts when the current video transport, as media owner, reaches ICE `failed`.
  - Attaches, offers, answers, replacements and rejoins leave it running.
  - It is cleared when the current video transport is routed again, when a WebTransport client
    takes the media, or when the runtime is adopted.
  - When it passes, the session ends on the peer-loss idle path, unchanged.
  - The host does not tear down or replace a failed transport by itself (amendment 110, "Why
    `restart_ice` cannot recover it").

### Control plane

- **One `attachment_id` per accepted socket** (R1). It goes on the envelope of every `answer`
  relayed from that socket (R7). It never reaches a client.
- **Delivery of a frame that carries an `attachment_id`** (R4–R6). The relay delivers such a frame
  only to the socket it names, and only while that socket is current. It never buffers one. It
  drops a `transport_failed` that has no id.
- **The relay's `restart_ice` drop** (R1, R2, R8, R9). Released control planes already do this;
  it is stated here as contract.
  - The relay drops a client's `restart_ice` for a `pc` once, when an offer for that `pc` was
    written to the same socket and no answer for that `pc` has been read from it since.
  - That offer reached the client, so it serves the request.
  - The host would have answered the same request with that same offer (G4), unless 15 s had
    passed since it was asked (G6). In that case a compliant client is still answering that offer
    and sends no request (C3), so the drop changes no outcome for it. A client that cannot apply
    the offer loses one request: the next one is relayed. The host's gate stays the only owner of
    the restart bound.
  - Neither side may add a rule that needs to see every request. For example, a host "burst"
    that answers nothing for a while after an offer, served later by a reissue, would break the
    equivalence.
- Everything else is relayed as today. The control plane MAY count reports it drops. Surfacing
  `transport_failed` in the API or the admin views is left to a later amendment.

### Client

- **Declaring** (C2). A client that handles `transport_failed` lists it in `accepts` on every
  answer, and follows §2.3. An answer without the list unbinds it (H2). A client lists only the
  types it handles.
- **Acting on a report** (C7–C10).
  - The report counts only if it arrives on the current socket and DTLS has been established on
    the current peer connection for that `pc`. Having answered is not enough.
  - A `"video"` report means the host's ICE has failed, which is amendment 110's condition. The
    client rebuilds at once: no further `restart_ice` on those peer connections, every `pc`
    rebuilt, one attach at a time.
  - An `"audio"` report means `restart_ice` cannot bring audio back. The client may wait for the
    video peer connection to go idle first, for at most 10 s from receipt, whatever happens to
    signaling meanwhile. Then it rebuilds.
  - A report that does not count is dropped. Amendment 110's own detection is unchanged and still
    applies: a declaring client keeps it running (C15).
- **A replaced peer connection is silent** (C11). Once the client chooses a rebuild, it sends
  nothing for the old peer connections on any socket. That covers answers still being produced
  and attempts falling due. It ignores everything that arrives for them or on a replaced socket.
- **The `restart_ice` ladder** (C3–C6).
  - At most one request per `pc` is outstanding on a socket. It is outstanding from the moment it
    is written to an open socket until an `offer` or an `error` for that `pc` arrives on that
    socket, or a new socket replaces it.
  - The client does not request while it is producing an answer for that `pc`.
  - No other spacing applies.
  - An attempt that falls due while the client cannot send counts as spent. So the ladder
    measures time in recovery, not requests sent, and amendment 110's "attempts spent" stays
    bounded in time whatever the host or the relay do.
- **The episode deadline** (C12–C14). Each episode has one finite deadline `E`, chosen by the
  client and no longer than 120 s, the host's default idle window.
  - Starting a rebuild, sending an answer, reaching DTLS and replacing a socket do not reset or
    extend it.
  - Only media received on a current, DTLS-established peer connection ends the episode.
  - When `E` passes, the client stops recovering and reports the failure.
- **A takeover hold** (C16). An actionable report does not wait out a `takeover_rate_limited`
  hold.
  - A hold for the same `pc` cannot coexist with an actionable report. The refused answer bound
    nothing (H3), and its peer connection reached no DTLS.
  - A hold for another `pc` does not limit this one: amendment 27's bound is per `pc`.
  - If the rebuild is refused again, amendment 42 applies, inside `E`.
- **A replacement socket that does not renegotiate** (C6, C15, row A5). Such a socket is not
  bound, because no answer was applied on it. Amendment 110's own detection is the normative way
  for that client to learn of a failure. A client that had a media recovery in flight sends one
  `restart_ice` (§Signaling loss). If its answer is applied, the new socket is bound.

### Every actor

- **New host → client types.** A host sends a host → client message type added from this
  amendment on only to a bound attachment, under rows H1–H5 and R4–R6, because deployed clients
  exist that end the session on a type they do not know. An amendment that adds such a type names
  it as an `accepts` value.
- **Unknown values.** A host ignores an `accepts` value it does not know. A client reads an
  unknown `reason` as `ice_failed`. Adding a `reason` value needs an amendment.

## 4. Shapes

```json
{ "type": "offer", "pc": "video", "offer_seq": 7, "sdp": "<SDP string>" }
{ "type": "answer", "pc": "video", "offer_seq": 7, "accepts": ["transport_failed"], "sdp": "<SDP string>" }
{ "type": "transport_failed", "pc": "video", "reason": "ice_failed" }
```

`pc` follows §`pc` field: absent means `"video"`. On the relay (`agent-api.md` §Signaling relay):

```json
// control -> node: every answer
{ "type": "signaling", "session_id": "<uuid>", "attachment_id": "<opaque>", "msg": { "type": "answer", "pc": "video", "sdp": "..." } }
// node -> control: a report
{ "type": "signaling", "session_id": "<uuid>", "attachment_id": "<opaque>", "msg": { "type": "transport_failed", "pc": "video", "reason": "ice_failed" } }
```

A node and a control plane that do not know `attachment_id` ignore it. A client that does not
know `offer_seq` ignores it.

## 5. Appendix A: paths for actor × scenario

New control plane and new host. "Declaring", "legacy web" and "legacy native" are the client.
Every legacy client sends no `accepts`. A legacy native client ends its session on an unknown
type; a legacy web client ignores one. A row's path is the sequence of table rows each actor
takes.

| # | Scenario | Client | Host | Relay | Client | Inv. |
|---|---|---|---|---|---|---|
| A1 | First attach | declaring | G2/G1, O1, H1 (bind `A`). Later H6, then H4 → H5. | R1, R2, R7. Later R4. | C1, C2. Later C7, one rebuild. | I1, I2, I3: if the report is lost, C15. |
| A2 | First attach | legacy web | H2 on every applied answer, then H4 with nothing sent. | R1, R2, R7. | Its own amendment 110 detection. | I1 |
| A3 | First attach | legacy native | As A2. | As A2. | As A2. Never sees an unknown type. | I1 |
| A4 | Same-peer socket replacement, one `restart_ice` (recovery in flight) | declaring | G4 or G1. The answer on `B` → H1 (bind `B`). If `T` has already failed, H5 at once. | R1 (`B` current, `A` displaced), R9, R2, R7. Then R4 to `B`. | C6, C3, C1, C2. `dtls(P)` holds for the kept `P` → C7. | I2, I3 |
| A5 | Same-peer socket replacement, no renegotiation | declaring | `bind` stays `A`. H4 → H5 to `A`. | R5 drops it: `A` is not current. | C15: its own detection is normative (h). | I1, I3, I4 |
| A6 | Same-peer socket replacement, either kind | legacy web, legacy native | H2: never bound. | R7, R9. | Its own detection. | I1 |
| A7 | Takeover by another peer after DTLS (amendment 27) | declaring taker; declaring displaced | The taker's answer → H3 → H8: `T` and bind `A` gone. O1 for `T'`, then H1 (bind `B` on `T'`). | R1 displaces `A` (`4410`). R7. | Taker: C1, C2. Displaced: `4410`, nothing more. | I1, I2, I4 |
| A8 | Takeover by another peer after DTLS | legacy taker | H3 → H8, then H2 on `T'`. | As A7. | Taker: nothing new. | I1 |
| A9 | Takeover in place before DTLS (amendment 27, same certificate) | declaring or legacy taker | The taker's first answer → H3 (re-offer) or H1/H2. Its applied answer sets `bind` to `B` (declaring) or none (legacy). Until then `bind` = `A`. | R1 displaces `A`. Any report to `A` → R5. | Declaring: C1, C2. Legacy: nothing new. | I1, I4 |
| A10 | Rebuild after failure | declaring | H4 → H5 to `A`. Then `P2`'s `restart_ice` → G4 or G1 (H7: no report). `P2`'s answer → H3 (new peer: DTLS was established on `T`) → H8 → O1 → H1 (bind `B` on `T'`) → H6. | R4 to `A`. R1 (`B`, displaces `A`), R8 or R9, R7. | C7, C11 (all of `A` and `P1` dropped), C6, C3, C1, C2, C13. A report before `dtls(P2)` → C10. | I2, I3, I4 |
| A11 | Rebuild after failure | legacy web, legacy native | H4: nothing sent. D1 starts the idle window. | — | Rebuild only through its own detection, inside D1's window. | I1, I3 |
| A12 | WebTransport with an idle tail | any | The tail has no applied answer, so `bind` none. A tail failure → D5; H5 fails "media owner". | No socket open. | — | I1, I4 |
| A13 | WebTransport takes the media from a bound WebRTC client | declaring | H9 drops bindings. `error taken_over`. D3 clears any deadline. | Relays the `error`, closes `A` with `4410`. | Ends on `4410`. | I1, I2 |
| A14 | WebTransport after fallback | declaring | WebTransport is closed first (`transport-webtransport.md` §Falling back). G1. The answer → H1 on the tail, or H3 → H8 → H1 on `T'` if the tail had a peer before. Then as A1. | R1 (`F`), R9, R7. | C3, C1, C2, then as A1. | I1, I2 |
| A15 | WebTransport after fallback | legacy web, legacy native | H2: never bound. | As A14. | Its own detection. | I1 |

## 6. Appendix B: version mixes and lost messages

| # | Control plane | Host | Client | Path | Inv. |
|---|---|---|---|---|---|
| B1 | old | old | any | Nothing of this amendment exists. Amendment 110 alone. | I1, I3 |
| B2 | old | new | declaring | No envelope is stamped, so every applied answer → H2 and no report is ever sent. `offer_seq` is relayed verbatim and echoed (O1). | I1, I3 |
| B3 | old | new | legacy | As B2. The legacy client ignores `offer_seq`. | I1 |
| B4 | new | old | declaring | R7 stamps. The old host ignores `attachment_id` and `accepts`, sends no report and no `offer_seq`. The client relies on C15. R8 is unchanged from today. | I1, I3 |
| B5 | new | old | legacy | Nothing new reaches anyone. | I1 |
| B6 | new | new | declaring | §5 declaring rows. | I1–I4 |
| B7 | new | new | legacy | §5 legacy rows: H2, never bound. | I1 |
| B8 | live downgrade, new → old | new | any | The host's connection ends → H11 drops every binding and every report not yet written, including one queued at the moment of disconnect. Then as B2. | I1 |
| B9 | live upgrade, old → new | new | declaring | H11 (nothing bound). New sockets get ids. A client that re-attached without renegotiating stays unbound (A5). | I1, I3 |
| B10 | same version, connection blip | new | declaring | H11, then as B9. | I1, I3 |
| B11 | new | live downgrade, new → old | any | Recreating the node agent ends its sessions. Nothing carries over. Then B4 or B5. | I1 |
| B12 | new | new | live downgrade (a reload into an older client) | A new peer on a new socket: H3 → H8, then H2. Never bound. | I1 |

| # | Lost | Path | Inv. |
|---|---|---|---|
| L1 | The declaring `answer` | Not applied, so no binding. The client is idle (C2). The host's gate lapses (G6). Then C3, C4 and C15. | I3 |
| L2 | `transport_failed` (R5; a dying socket; H11) | C15. | I3 |
| L3 | A `restart_ice` | `requested` until C5 or C6. Attempts are spent (C4). Then C15 and C14. | I3 |
| L4 | An `offer` | As L3. | I3 |
| L5 | The envelope `attachment_id` (a relay that strips it) | H2: unbound. Then C15. | I1, I3 |
| L6 | Nothing lost: a report arrives after the rebuild was chosen | C10 and C11 drop it. | I2 |

## 7. History: what this replaces

- **Amendment 111 as signed by the owner on 2026-12-13**, in `signaling.md` §Mid-session
  reconnection: every bullet from "Why" to "Unchanged". Its idle-window rule is kept as rows D,
  refined as in the unmerged correcting draft (`amend/111-cut`, r2). Its report rule changes:
  - The host no longer sends a report in reply to `restart_ice` (H7).
  - The host no longer sends a report once per transport to whatever socket is attached (H1–H5).
  - The 1 s burst that answered a request with nothing is withdrawn (G4).
  - The client's 15 s spacing between requests is withdrawn (C3, C4).
  - The 15 s lapse is measured from when the offer was asked (G6), as the accreleus/quasar#1774
    gate measures it.
- **Its erratum** (WebTransport scope, signed 2026-12-13): replaced by H9, D3, D5, A12–A15.
- **Its second erratum** (`accepts`, signed 2026-12-13): `accepts` is kept. Two of its rules are
  withdrawn, and the binding is now per transport and attachment (H1, H2):
  - "a replacement socket for the same peer keeps it";
  - "an applied answer from the same peer without `accepts` leaves the record as it is".
- **Its third erratum** (`attachment_id`, drafted on `amend/111-erratum-3`, never merged): the
  envelope field is kept (R1, R7, R4–R6), and so is its "ignore before DTLS" client rule (C10).
  Its delivery rule now also forbids buffering, and it adds H11's rule for reports queued at a
  disconnect.
- **The pointers** to amendment 111 in `signaling.md` §Messages and §Mid-session reconnection now
  point here.
- **The correcting draft** `amend/111-cut` stays unmerged as the fallback of record.

**Unchanged:** every existing message shape, the close codes, the token lifecycle, amendment 27's
transport replacement and bounds, amendment 42, amendment 92's grace, and amendment 110's client
rule. This amendment adds an earlier, stated trigger for amendment 110's rule.
