# Signaling protocol (Phase 0)

WebRTC signaling between the browser **client** and the **host** (the `spike/host` app; later the node agent). Transport: a single WebSocket. Encoding: JSON, one message object per WebSocket frame, discriminated by `type`.

## Roles
- The **host is the offerer.** It has media to send (one video track, optionally one audio track) and it creates the input **DataChannel** as part of the offer. This keeps the client a thin answerer.
- The **client answers** and attaches the incoming track to a `<video>` element. It sends input on the DataChannel the host created.

## Handshake
```
client                         host
  | ---- WS connect --------->  |
  |                             |  (creates PeerConnection, video track,
  |                             |   DataChannel "input"; createOffer)
  | <--- {type:"offer"} ------- |
  | ---- {type:"answer"} -----> |
  | <--> {type:"ice"} <-------> |   (trickle ICE, both directions)
  |                             |
  | ====== media + DataChannel flowing ======
```

> **Note (#509, 2026-08-26) — ICE servers are not signaled here.** The STUN/TURN servers a client
> configures its `RTCPeerConnection` with arrive on the signaling **coordinates** (`control-api.md`
> `SignalingCoords.ice_servers`), which the client already holds before it opens this WebSocket.
> That is the only moment the list can be applied, since the peer connection is constructed from
> it. **No message in this contract changes**: this file stays a relay of host↔client
> offer/answer/ICE, and a host with no STUN of its own still offers host candidates exactly as
> before.

## Messages

Host -> client:
```json
{ "type": "offer", "sdp": "<SDP string>" }
{ "type": "ice",   "candidate": { "candidate": "...", "sdpMid": "0", "sdpMLineIndex": 0 } }
```

Client -> host:
```json
{ "type": "answer", "sdp": "<SDP string>" }
{ "type": "ice",    "candidate": { "candidate": "...", "sdpMid": "0", "sdpMLineIndex": 0 } }
```

Either direction (optional, diagnostics):
```json
{ "type": "error", "message": "..." }
{ "type": "bye" }
```

*(Amendment 42: a host `error` may also carry `code` and `pc`; §Why a takeover gets no media.)*

*(Amendment 111: the host may also send `transport_failed`, an `offer` may carry `offer_seq`,
and an `answer` may echo it and carry `accepts`. The rules are in
`signaling-transport-failed.md`.)*

**New host → client types (amendment 111).** A host sends a host → client message type added
from amendment 111 on only to the current attachment whose applied answer listed that type in
`accepts`, because deployed clients end the session on a type they do not know. Each amendment
that adds such a type names it as its `accepts` value, and follows the attachment delivery rules
in `signaling-transport-failed.md` (rows H1–H5 and R2–R6). A client lists only the types it
handles; a host ignores an `accepts` value it does not know.

### `pc` field — separate audio/video PeerConnections (amendment, #304)

The `offer`, `answer`, and `ice` messages gain an **optional** `pc` field identifying which
PeerConnection the message belongs to:

```json
{ "type": "offer", "pc": "video", "sdp": "<SDP string>" }
{ "type": "offer", "pc": "audio", "sdp": "<SDP string>" }
{ "type": "answer", "pc": "video", "sdp": "<SDP string>" }
{ "type": "answer", "pc": "audio", "sdp": "<SDP string>" }
{ "type": "ice", "pc": "video", "candidate": { ... } }
{ "type": "ice", "pc": "audio", "candidate": { ... } }
```

- `pc` is `"video"` or `"audio"`. The **video** PeerConnection carries the video track and the
  `"input"` DataChannel; the **audio** PeerConnection carries the host→client audio track and,
  when negotiated, the client→host microphone m-line (see the microphone amendment below).
- `pc` is **optional**. When absent, the message belongs to the `"video"` PeerConnection (this
  is the pre-amendment behaviour — a single PeerConnection carrying video + audio + DataChannel).
  This keeps the field backwards-compatible: an old client that doesn't send `pc` still works
  with a host that only creates the video PeerConnection.
- Splitting audio into a separate PeerConnection eliminates browser A/V clock-coupling latency:
  Chrome's NetEQ + RTCP SR A/V sync pulls video playout toward the audio jitter buffer, inflating
  video latency by ~15ms even with 10ms Opus frames and `mode=synced` jitter buffers (measured on
  Quasar, issue #304 Phase 0). Separate PeerConnections give the browser no audio track to couple
  against on the video PC, reclaiming that floor.
- The host creates **two** `webrtcbin` instances (one per PeerConnection). Each fires its own
  `on-negotiation-needed` → its own offer, and its own ICE candidates. The single-offer guard is
  per-webrtcbin (each negotiates exactly once). *(Amendment 27, #535, signed off by the operator
  2026-10-11: that is a rule about
  one `webrtcbin`, not about what a client receives. A `webrtcbin` sends its offer again on
  `restart_ice`, and a `pc` can be served by a second `webrtcbin` after the first, so a client
  can receive more than one `offer` for a `pc`. §Mid-session reconnection.)*
- The `"input"` DataChannel is created on the **video** webrtcbin only. Input latency is unaffected
  by audio jitter buffer behaviour.
- Both PeerConnections use the same STUN/TURN config. ICE gathering runs in parallel for both.
- An audio-disabled session (`QUASAR_AUDIO_DISABLED=1` on the agent) creates only the video
  PeerConnection; no `pc: "audio"` messages are sent.

### Microphone m-line on the audio PeerConnection (amendment, 2026-08-02)

When a session is launched with microphone capture granted (see `control-api.md`
`POST /v1/sessions` `mic` and `agent-api.md` `session_assign` `stream.mic`), the host's
`pc:"audio"` offer carries **two** audio m-lines instead of one:

1. the existing host→client audio m-line (host `sendonly`), and
2. a client→host microphone m-line (host `recvonly`), Opus, clock-rate 48000.

Rules:

- The mic m-line is present in **every** audio offer of the session or in none, always under
  the same mid. Microphone availability is decided at launch and never changes mid-session.
  *(Amendment 27, #535, signed off by the operator 2026-10-11. This read "the **first** (and
  only) audio offer" and "the
  single-offer-per-PeerConnection rule is unchanged". A session can carry more than one audio
  offer, §Mid-session reconnection; the slot a client claimed on one is the slot the next one
  offers, so its `sendonly` answer stands and it claims nothing again.)*
- The client answers the mic m-line with `sendonly` (its perspective). It MAY answer with no
  live track attached and attach/replace the microphone track later
  (`RTCRtpSender.replaceTrack`); enabling/disabling the mic mid-session is a client-local
  track operation and produces **no signaling messages**.
- A session launched without mic (or on a host/instance where the feature is disabled)
  produces exactly today's single-m-line audio offer — the pre-amendment wire is unchanged.
- Message vocabulary, `pc` values, and all other signaling rules are unchanged.
- An audio-disabled session (`QUASAR_AUDIO_DISABLED=1`) has no audio PeerConnection and
  therefore no microphone path.

### The answer's `a=fingerprint` (amendment 29, 2026-10-13)

**The answer's `a=fingerprint`.** The host checks the certificate a client presents in the DTLS
handshake against the `a=fingerprint` of that client's `answer`, separately for each `pc`. A
client that fails is still sent media, and nothing it sends reaches the host: no `"input"`
DataChannel, no microphone, no RTCP feedback. The host reports no error. To pass, the answer
MUST:
- carry an `a=fingerprint` for every m-section that is not `a=inactive`, in that section or at
  session level. An answer without one is rejected, like any answer the host cannot apply
  *(amendment 30, below, says what the client sees)*.
- state the digest of the DER encoding of the certificate that peer connection presents in
  DTLS, in the first `a=fingerprint` line of the first m-section of its BUNDLE group, or, if
  that section has none, in the first session-level line. Further `a=fingerprint` lines are
  ignored.
- write that line as `a=fingerprint:sha-256 <digest>`: the algorithm name in lower case
  (`sha-1` and `sha-512` are also accepted, `sha-384` is not), one space, then each digest byte
  as two upper-case hexadecimal digits, bytes separated by `:`, and nothing after the last
  byte.

This is the syntax RFC 8122 defines and what browsers send. The check is made once, when DTLS
connects. *(Amendment 30, below: once per transport, and how a client recovers.)*

*(Amendment 29, signed off by the operator 2026-10-13. Context, not part of the rule: browsers
already answer this way, so the browser wire is unchanged. The check is made by a host built
with GStreamer 1.28.8 (accreleus/quasar#569) or later; 0.4.1 and earlier do not make it. The
host does not yet report a failed check: accreleus/quasar#577.)*

### An answer the host cannot apply, and a failed fingerprint check (amendment 30, 2026-10-13)

This adds to amendment 29, above. No message, field or close code is added.

**An answer the host cannot apply.** The host's WebRTC library refuses some answers when they
are applied; one with no `a=fingerprint` is one of them. The host sends the client no `error`
and no other message for it. *(Amendment 42: on a transport that replaced another it now sends one; §Why a takeover gets no media.)*
What follows depends on the transport that `pc` is on:
- **The transport the session launched with.** The session ends `failed`, the cause in its
  `error_message`, and the signaling WebSocket closes with `4404`.
- **A transport that replaced it** (amendment 27). The session keeps running and the
  WebSocket stays open. The client gets no media on that `pc`. A peer whose transport was
  replaced for that client stays cut off. With no peer connected on `pc:"video"`, the session
  ends when the host's idle window passes (120 s by default).

An answer with no `a=fingerprint` names no peer, so the host does not take it for a new
peer's and replaces no transport for it: it goes to the transport that `pc` already has, and
the rule above applies to that transport.
*(Amendment 43 replaces this paragraph; see below.)*

> **Amendment 43 — an answer that names no peer (#591), signed off by the operator 2026-10-21. Changes behaviour; no shape changes.**
> An answer that names no peer (no `a=ice-ufrag`, or no `a=fingerprint`) is not applied to a transport that has already negotiated with a peer. The host drops it, sends the client nothing, and the session and that peer's stream are unaffected. If the transport has no peer yet (the first answer it receives), the host applies it, and an answer the host cannot apply ends the session as above.

**A failed check.** The check belongs to one transport. The host does nothing about a
failure: it does not end the session or close the transport. An answer that states another
fingerprint is another peer's to the host (amendment 27) and is not applied to that
transport, so a client MUST NOT count on a later answer to make it pass. A client that
corrects its answer is checked again only on a new transport, which it gets as any new peer
does: with new peer connections and `restart_ice` for each `pc` (§Mid-session reconnection,
"PeerConnection loss"), after which the host replaces the transport and sends one further
`offer` (amendment 27).

**Hash names.** The answer MUST name `sha-1`, `sha-256` or `sha-512`, and SHOULD name
`sha-256`. `sha-384` fails the check on the current host. Any other name, `sha-224` included,
is outside what this contract guarantees.

The host logs a warning when a transport's peer fails the check. The client is still told
nothing, and the log line is not part of this contract.

*(Amendment 30, signed off by the operator 2026-10-13. Context, not part of the rule: RFC
8122 also registers `sha-224` and `sha-384`. The warning is logged by a host built with
accreleus/quasar#577 or later; amendment 29's note that the host does not yet report a failed
check holds for earlier builds.)*

### Why a takeover gets no media (amendment 42, #566) *(Signed off by the operator 2026-10-21.)*

> **Amendment 42 — the host tells a taking client why it gets no media (#566). Additive: two
> optional fields on the existing `error` message; no new message, and no close.** A host
> `error` may carry `code` and `pc`:
> ```json
> { "type": "error", "pc": "video", "code": "takeover_abandoned", "message": "…" }
> { "type": "error", "pc": "video", "code": "takeover_rate_limited", "message": "…" }
> ```
> The host sends one to the client that holds signaling, once per answer, when:
> - **`takeover_abandoned`:** on a transport that replaced another for this client (amendment
>   27), the client's answer cannot be applied, or, on `pc:"video"`, it rejects the video
>   m-line (port 0 or `a=inactive`). A browser that cannot decode the session's codec answers
>   this way; the client can tell that case from its own answer.
> - **`takeover_rate_limited`:** the host ignored the client's answer as a new peer's because
>   that `pc` is past amendment 27's bound (6 in 60 s). A late answer from the peer the host
>   already streams to gets none.
>
> Nothing else changes: the session keeps running, the WebSocket stays open, and the client
> gets no media on that `pc`. `pc` absent means `"video"`. `code` is an open string: a client
> treats an `error` with no `code`, or a `code` it does not know, as before. `message` is for a
> person and is not part of the rule. The control plane relays the message unchanged.

### WebTransport sessions (amendment 54, accreleus/quasar#1026) *(Pre-approved by the owner 2026-11-06.)*

> **Amendment 54 — the second transport. Additive: one `code` value on the existing `error`
> message; no new message, field or close code.**
> - **Bypassed, not changed.** A session whose transport is WebTransport
>   (`transport-webtransport.md`) needs no SDP, ICE or DataChannel while that transport carries
>   it. The launch response still carries this protocol's coordinates for every session, and a
>   client whose WebTransport connect fails falls back to this protocol unchanged.
> - **One media client across both transports.** When a WebTransport client takes over a
>   session from a WebRTC peer, the host sends the client holding signaling
>   `{ "type": "error", "code": "taken_over", "message": "…" }`, and the control plane closes
>   that WebSocket with `4410` after relaying it. The client treats it as `4410`: it does not
>   mint a token or reconnect. A client that does not know the `code` still gets `4410`.
> - **Tokens do not cross.** `/v1/signal` refuses a WebTransport transport token with `4401`,
>   like any token it did not mint for signaling.

## Phase 0 simplifications (revisit later)
- No authentication on the WebSocket. Phase 1 puts signaling behind the control plane with an authenticated, single-use session token in the connect URL.
- One client per host process. Multi-session is the node agent's job (Phase 1+).
- STUN/TURN: host-local / LAN needs neither. For WAN testing, configure a STUN server in the PeerConnection config on both ends; TURN is a Phase 3 concern.

---

# P1-D — Authenticated signaling (Phase 1, FROZEN)

In Phase 1, signaling sits **behind the control plane**. The Phase 0 message shapes above are
**unchanged** — P1-D adds only an auth + routing layer around them. This is additive; the
`offer`/`answer`/`ice`/`bye`/`error` objects and the host-is-offerer handshake are identical.
Co-defined with `control-api.md` (mints the token) and `agent-api.md` (relays the messages).

> **Amendment — P2-02 (launcher↔game swap): signaling is UNCHANGED.** The app-swap operation
> (`control-api.md` `POST /v1/sessions/{id}/swap`, `agent-api.md` `session_swap_app`) swaps a
> session's source container **behind** the encoder via a GStreamer interpipe boundary while the
> encode tail and `webrtcbin` stay up. There is **no new offer, no answer, no ICE restart, and no
> new DataChannel** — the same PeerConnection carries the same media track and input DataChannel
> across the swap; only the pixels flowing into the encoder change. This "no renegotiation" is the
> **defining constraint** of swap (it is what makes it seamless to the browser): if the P2-07
> implementation ever finds it needs to renegotiate, that is a contract change — **stop and
> escalate** (Opus + sign-off), do not add a signaling message to make swap work. No shape on this
> page changes. See `docs/phase2/P2-02-contract-app-swap.md`.

## What changes vs Phase 0
1. **The WebSocket endpoint is the control plane, not the host.** The browser connects to the
   control plane's signaling endpoint (`wss://<control-plane>/v1/signal`), the same origin it
   uses for the control API. The node agent is never contacted directly (architecture
   invariant #1); it has no public address.
2. **The connect URL carries a single-use session token.** The token is minted by
   `POST /v1/sessions` (`control-api.md`) and passed as a query parameter:
   ```
   wss://<control-plane>/v1/signal?token=<single-use>
   ```
   It is a query param (not a header) because browser `WebSocket` cannot set headers. The token
   is single-use, short-TTL, and bound to one session — exposure in a URL is acceptable given
   those properties; it is not a bearer credential and grants nothing after first use.
3. **The control plane validates, consumes, and bridges.** On connect, before any signaling
   message flows, the control plane:
   - hashes the token and looks it up in `sessions.signaling_token_hash` (`schema.md`);
   - rejects (close code **4401**, see below) if not found, expired
     (`signaling_token_expires_at < now()`), already used (`signaling_token_consumed_at` set), or
     the session is terminal;
   - **atomically** sets `signaling_token_consumed_at = now()` (single-use enforced here — a
     second connect with the same token is rejected);
   - looks up the session's assigned host and **relays** signaling to/from that node agent over
     the persistent agent-API connection (`agent-api.md` §Signaling relay), tagging each message
     with `session_id`.

   The browser ↔ control-plane leg speaks the **exact Phase 0 messages**; the control-plane ↔
   node leg wraps them in the agent-API `signaling` envelope. Neither the client nor the node's
   `webrtcbin` needs to know the relay exists.

## Authenticated handshake
```
browser                         control-plane                         node-agent
   | -- WS connect ?token= ----->  |                                      |
   |                               |  validate + consume token (schema)   |
   |                               |  resolve session -> assigned host     |
   |                               | -- signaling{session_id, ...} ------> |  (relay opens)
   |                               | <- signaling{session_id, offer} ----- |  (host is offerer)
   | <----- {type:"offer"} ------- |                                      |
   | ------ {type:"answer"} -----> | -- signaling{session_id, answer} ---> |
   | <----> {type:"ice"} <-------> | <----> signaling{session_id, ice} <-> |  (trickle, both ways)
   |                               |                                      |
   | ===== media + input DataChannel: browser <-> node webrtcbin (peer-to-peer) =====
```
After ICE establishes, media and the input DataChannel (`input.md`) flow **peer-to-peer**
between the browser and the node's `webrtcbin` — they do **not** traverse the control-plane
relay. Only signaling does. (NAT traversal for the media path is STUN now, TURN in Phase 3, per
the Phase 0 note above — unchanged.)

## Token lifecycle (single-use, repeatable per session)
- **Mint:** `POST /v1/sessions` generates a cryptographically random token, stores its SHA-256 in
  `signaling_token_hash` with `signaling_token_expires_at = now() + TTL` (default **60 s**),
  returns the plaintext once in the launch response.
- **Connect:** first valid WS connect consumes it (`signaling_token_consumed_at` set
  atomically). The signaling session lives as long as the WebSocket; closing the WS ends
  signaling but not the media session (that's the session lifecycle, `control-api.md` /
  `agent-api.md`).
- **Reconnect mint:** an authenticated owner may call
  `POST /v1/sessions/{id}/signaling-token` while the session is `assigned`, `starting`, or
  `running`. Each call creates a new independently single-use token; it does not create, stop, or
  reschedule the session.
- **Reuse/expiry/invalid:** rejected with a WS close. One token ⇒ one signaling attempt; a
  reconnect obtains a fresh token for the same session.

## Mid-session reconnection
Two bounded recovery paths are defined:

- **Transient media-path loss, signaling still connected.** The answerer sends
  `{ "type":"restart_ice", "pc":"video" }`. The host, as offerer, sends a new `offer` for that
  PC; the normal answer/trickle flow follows. Audio may be requested independently with
  `pc:"audio"`. Duplicate requests are idempotent while negotiation is in progress *(amendment 111,
  `signaling-transport-failed.md` rows G and R8, says when that ends and what a duplicate gets)*.

  *(Amendment 27, #535, signed off by the operator 2026-10-11: this said the host "performs an
  ICE restart". It does not.)* The
  offer comes from the transport that PC already has: the same SDP session one version on,
  with the **same** ICE credentials, and the host gathers no new candidates. The host's WebRTC
  library ignores the request to restart ICE, so a client must not count on `restart_ice` to
  change the host's side of the path; it is the way to ask for an offer. A request that arrives
  before a transport has made its first offer is absorbed: that offer answers it.

  *(Erratum to amendment 117, accreleus/quasar#1839, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* **The host's
  candidates after a later offer.** A transport's first `offer` is followed by its candidates as
  the host gathers them. After each `offer` a transport sends that is not its first, the host
  sends again every `ice` message that transport has sent so far:
  - **Which offers.** Every offer made for `restart_ice`, for a late answer (amendment 27) or
    for a session that adopts the runtime and keeps the transport (amendment 39;
    `signaling-transport-failed.md` G10), and an offer sent again unchanged while it awaits its
    answer (`signaling-transport-failed.md` G5). Not a transport's first offer, amendment 27's
    further offer from a new transport included: its candidates are new and are trickled once.
  - **What is sent.** Each `ice` message as it was first sent, in the same order, once per such
    offer: candidates of every type (host, server-reflexive and relayed), and the
    end-of-candidates message (an `ice` whose `candidate` string is empty) if the transport has
    sent it. No field is added and nothing marks a repeat. A host may bound what it repeats per
    transport; a client MUST NOT count on any repeat.
  - **Order.** They follow the offer they belong to and never precede it. A candidate the
    transport gathers after it made that offer is trickled as before and may arrive before,
    between or after the repeats, the end-of-candidates message included; it is repeated after
    the next such offer.
  - **The relay** forwards a repeat, and keeps it for a session with no socket attached, as any
    `ice`.
  - **The client.** It adds each `ice` in arrival order to the peer connection for that `pc`,
    as it does any `ice`: behind the offer it followed and never after a later offer. An `ice`
    that followed an offer the client superseded (amendment 27) is dropped. After amendment 27's
    further offer, candidates repeated behind the earlier offer belong to a transport the host
    has closed; that offer's new credentials retire them, and the end-of-candidates message with
    them. One the peer connection already holds changes nothing: a repeat is not an error, and a
    client MUST NOT end or rebuild anything because of one.
  - **An older host** sends no candidate twice. A client cannot tell and need not;
    `control-api.md` §`POST /v1/sessions`, "Holding the first attach", says what a client that
    never received the first copies can then expect.

  *(Amendment 110, accreleus/quasar-protocol#94; errata, accreleus/photon#64 and #93.)* This path is
  for transient loss: the host's ICE is still alive. Once the host's ICE has failed (consent
  expiry, about 29 s without connectivity), `restart_ice` cannot recover the peer connection,
  and a client SHOULD NOT send it, at once or on a back-off: it takes the PeerConnection-loss
  path below at once (new peer connections, `restart_ice` for each). The client cannot see
  the host's ICE state; amendment 110 says how it judges it.
- **Signaling loss with the media path intact.** Added 2026-09-08 (#128). Signaling and media are
  independent: media and the input DataChannel are answerer↔host, so they keep flowing while the
  control plane is away. A client whose signaling socket closes while its peer connections are
  still carrying media SHOULD mint a replacement token, open a new signaling WebSocket, and
  **keep its existing peer connections**. It MUST NOT send `restart_ice` on that attach — the host
  re-offers only on an explicit request, and media that never stopped needs no renegotiation.
  Re-creating the peer connections here ends the session the recovery was meant to save: the host
  observes the transport disappear and stops the session.

  Close codes `4401`, `4404` and `4410` end the in-place re-attach: another attach of the same
  peer connections cannot help once the credential was refused, the session is terminal, or a
  later client owns the signaling. `4410` stays terminal outright. `4401` and `4404` fall through
  to the client's ordinary recovery, which may still mint a fresh token and rebuild — that path is
  unchanged, and for an expired token it can legitimately succeed. A client that had a media
  recovery in flight when signaling dropped SHOULD send one `restart_ice` on the new socket,
  because requests made while the socket was closed were never delivered; a client whose media
  recovery had not yet sent anything MUST NOT, or two ICE-restart offers race. A client that
  takes the host's ICE as failed by then (amendment 110) rebuilds instead.

  *(Erratum, accreleus/quasar#1879, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* **Close code `1003`.** The control plane
  closes a signaling socket with `1003` when a frame the client sent on it is not JSON text (a
  binary frame, invalid UTF-8 or invalid JSON), before it forwards the frame. A frame over the
  size limit is closed with `1009` and is not covered by this rule. The fault is in what that
  client sends, so an attach that behaves the same way is refused the same way. This is an
  exception to the re-attach above: on `1003` a client SHOULD NOT re-attach. It SHOULD end its
  recovery and tell the user, with no further mint and no rebuild; a recovery episode that is
  running (`signaling-transport-failed.md` §0) has then failed, as C15b ends one. It is not this
  rule's case in two places, which stay as they are: on a rebuild's own socket before any host
  frame arrived on it, row C17c governs, as for any other close; on a retired or abandoned socket
  the close is dropped (C11). Client guidance only, and additive: no message, field or close code
  is added, the control plane and the host do nothing new, and a client that re-attaches after
  `1003` as after any other close stays conformant.

- **PeerConnection loss.** The authenticated client mints a replacement token for
  the same session, opens a new signaling WebSocket, recreates its peer connections and sends
  `restart_ice` for each. It is then a new peer to the host and is served as amendment 27
  below describes. The session id, scheduler reservation, container, and application remain
  unchanged.

  *(Amendment 27, #535, signed off by the operator 2026-10-11: the rule as it is. This said
  only that attachment "causes the
  still-running host pipeline to emit fresh offers".)* Whether there is still a session to
  attach to depends on what the host saw of the loss:
  - A client that **closes** its peer connections ends the `"input"` DataChannel's
    association. That is `RTCPeerConnection.close()`, and it is also what a browser does when
    the page unloads or reloads. The host sees the association end within milliseconds, then
    ends the session, after a one-second grace that distinguishes this from a stop already in
    flight:
    `stopped`, `state_detail` `peer disconnected: WebRTC data channel closed`. An attach after
    that gets `4404`, and the mint `409 session_not_reconnectable`. **A reload therefore ends
    the session.**
  - A client whose peer connections were lost **without** being closed (its network path is
    gone) leaves the host streaming to nobody. The session stays until the host's idle window
    passes (120 s by default) or it sees the association end. An attach within that time is
    served.

  *(Amendment 131, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#17. Rows R1, R4, R8, G0–G2 and
  G11 of `signaling-transport-failed.md`; no behaviour change.)* **An attach while the session is
  still starting.** A transport sends its first `offer` unasked. If no signaling socket is attached at that
  moment, the control plane keeps the offer and delivers it to the next one that attaches
  (`control-api.md` §`POST /v1/sessions`, "Holding the first attach", has the bounds). An attach
  by itself never makes the host offer: an offer that an earlier socket received is not sent to a
  later one until that client asks. A client with new peer connections that cannot tell which case
  it is in sends `restart_ice` for each `pc` as it attaches. During startup the first offer answers
  that request; at worst the client gets one more `offer` for that `pc`, which it applies as
  amendment 27 says. The host ignores a request for `pc:"audio"` in a session without audio.

> **Amendment 27 — a peer the host has not negotiated with gets one more offer (#535), signed
> off by the operator 2026-10-11. It changes behaviour; no message, field or close code is
> added.** It says what
> a client receives when it attaches with new peer connections to a session another peer was
> using (a second page or device, or its own rebuild after a loss). It adds no message, field
> or close code. It also corrects the two paragraphs above and two sentences in §`pc` field and
> §Microphone m-line, which promised more than the host does.
> - **Why.** `restart_ice` is one request for two cases, and only the client knows which it
>   is: it kept its peer connections (media recovery, an in-place re-attach), or it made new
>   ones. The host's transport for a `pc` serves one peer for life: its ICE credentials do not
>   change, and its DTLS and SCTP associations belong to the first peer that connected.
> - **When.** The host answers `restart_ice` with an `offer` from the transport that `pc`
>   already has. If the `answer` comes from a different peer than the one that transport last
>   negotiated with (another DTLS fingerprint, or another ICE `ufrag` once DTLS has started on
>   that transport), the host does not apply it. It replaces that `pc`'s transport and sends
>   **one further `offer`** for the same `pc`, which the client did not ask for.
> - **What that offer is** (measured against the host's `webrtcbin`). Another SDP session: a
>   new `o=` session id at version 0, with new ICE credentials and new candidates. The same as
>   the offer before it: the DTLS fingerprint and `a=setup:actpass`, the mids and the order of
>   the m-lines, the payload types, the MediaStream id, the SCTP port and the video SSRC. The
>   audio SSRC and the RTX SSRC differ. To the client it is an ICE restart on a peer connection
>   whose DTLS has not completed.
> - **What the client does.** It applies every `offer` it receives for a `pc` to the peer
>   connection it already has for that `pc`, and answers it. Offers for one `pc` are applied
>   one at a time. An offer that arrives while the answer to an earlier offer for that `pc` is
>   still being produced supersedes that offer; the answer to the superseded offer is not
>   sent. It does not make a new peer connection for it, and an offer it did not ask for is
>   not an error. The candidates it sent before the answer to the offer it actually applied
>   are not used; it trickles the new ones after that answer.
> - **What follows.** DTLS, the `"input"` DataChannel (`pc:"video"`) and media come up on the
>   new transport. The channel is announced once, on that transport; no track is added or
>   removed. The host closes the transport the previous peer was using: that peer receives
>   nothing more, and its leaving afterwards does not end the session.
> - **The same peer.** An answer from the peer a transport negotiated with is applied to it.
>   `restart_ice` in media recovery, and an in-place signaling re-attach, never replace a
>   transport, and are followed by no further offer.
> - **An answer that arrives late.** A client that answered more than one offer from the old
>   transport can have the later of those answers applied to the new one. Its answer to the
>   new transport's own offer then names the ICE credentials it now uses, under the
>   fingerprint it had. No DTLS has started on that transport, so the host reads this as the
>   same peer, not one more: it does not apply that answer, sends the same transport's `offer`
>   again, and applies the answer to that. One more offer, no transport replaced.
> - **Bounds.** One further offer per answer from a new peer. A `pc`'s transport is replaced,
>   or made to offer again by a late answer, at most 6 times in any 60 s. Past that the host
>   ignores such answers until the window clears, and goes on streaming to the peer it has.
>   It sends that client no error and no close *(amendment 42: it now sends an `error`, `takeover_rate_limited`, and still no close)*.
>   An answer whose ICE ufrag is one of the last
>   four peers whose transport on that `pc` was replaced is ignored.
> - **A client written before this amendment.** One that applies offers for a `pc` one at a
>   time and answers only the latest, as the native client does, needs no change. One that
>   handles overlapping offers for a `pc` on independent chains does not follow the rule
>   above; the web client did until this amendment and is corrected with it. One that honours
>   only the first offer on a `pc` answers the old transport's offer and never connects. That
>   is what every client got before this amendment whenever another peer had negotiated
>   first: it is no worse off, and not fixed.
> - **Unchanged:** the message shapes, the close codes (`4410` to the displaced client, which
>   still MUST NOT reconnect), the token lifecycle, and `agent-api.md`'s envelope.

> **Amendment 92 — a reload rejoins its own live session within a peer-rejoin grace
> (accreleus/quasar#1005), signed off by the operator 2026-11-19. Changes the peer-loss end
> rule; no message, field, close code or API route is added.** It supersedes "then ends the
> session, after a one-second grace that distinguishes this from a stop already in flight"
> and "**A reload therefore ends the session.**" in the close/reload bullet above.
> - **A stop in flight is still distinguished first.** The host waits out the existing
>   one-second grace for a stop command that races the association's end; a stop that
>   arrives takes the ordinary clean teardown path.
> - **The peer-rejoin grace.** With no stop in flight, the host does not end the session
>   when the `"input"` DataChannel's association ends. It holds the session for **ten
>   seconds** after that one-second grace and keeps encoding to nobody. The session stays
>   `running`; its session id, scheduler reservation, container and application do not
>   change, and the control plane still mints signaling tokens for it
>   (`control-api.md` §`POST /v1/sessions/{id}/signaling-token`).
> - **A rejoin inside the grace.** A reloaded client knows its session id from its route,
>   mints a token for that session, opens a new signaling WebSocket, recreates its peer
>   connections and sends `restart_ice` for each. The host serves it as amendment 27
>   describes: the attach is a new peer to the host, it replaces the peer's transport, and
>   the session continues. The stream and the application resume on the same session; no
>   new session is created.
> - **A different client.** The grace is time-bounded, not identity-based: signaling
>   carries no device identity, so every attach inside the grace is a new peer. A
>   different client is served by amendment 27's existing rules, unchanged: a live peer
>   is displaced with close `4410`, and a peer past the replacement bound is refused with
>   `takeover_rate_limited`. After the grace it is refused as before (`4404`, mint
>   `409 session_not_reconnectable`).
> - **The grace expires.** If no attach arrives, the host ends the session on the same
>   clean teardown path as before: `stopped`, `state_detail` `peer disconnected: WebRTC data
>   channel closed`, with no `error_message`. An attach after that gets `4404`, and the
>   mint `409 session_not_reconnectable`.
> - **Unchanged.** The message shapes, the close codes, the token lifecycle, amendment
>   27's bounds, and the idle window for a peer whose connections were lost without
>   being closed (an attach within that window is still served).

> **Amendment 110 — after ICE has failed, a client rebuilds its peer connections
> (accreleus/quasar-protocol#94, accreleus/quasar#1775), signed off by the owner 2026-12-08.
> Client guidance only: no message, field, close code or host behaviour changes. Erratum
> (accreleus/photon#64), signed off by the owner 2026-12-08: what decides is the host's ICE,
> judged as below. Second erratum (accreleus/photon#93), signed off by the owner 2026-12-12:
> a client MAY also rebuild on media silence it detects itself while its peer connection
> still reads `connected`.** It says which of the paths above a client takes once the host's
> ICE has **failed** on a peer connection it kept.
> - **The condition.** What decides is whether the **host's** ICE has failed: it does after
>   consent expiry (about 29 s without connectivity in the lab measurement). The client
>   cannot see that, so it judges it from its own side. *(Erratum, accreleus/photon#64: this rule read "a client whose
>   peer connection's ICE state is `failed`" alone. Some ICE stacks report `failed` long
>   before the host's ICE fails, and a `restart_ice` then recovers the same transports.)*
>   The client's ICE state is `RTCPeerConnection.iceConnectionState` in a browser and
>   `webrtcbin`'s `ice-connection-state` in GStreamer. In the first case below the aggregate
>   connection state is not it: it also reads `failed` for DTLS, which the browser client
>   reports as its own failure. *(Refined by amendment 111, `signaling-transport-failed.md` C15,
>   C15b and §7: for a browser the trigger is `iceConnectionState` `failed`, or `connectionState`
>   `failed` while `iceConnectionState` is not `connected`/`completed` or while an ICE restart is
>   pending — where a lapsed (C4l) or error-answered (C5) `restart_ice` is not pending, and neither
>   C17's replacement ladder nor any `restart_ice` it sent on that replacement counts as pending for
>   C15; `connectionState` `failed` with ICE `connected`/`completed` and no restart pending remains a
>   DTLS failure reported as the client's own failure with no rebuild, C15b.)*
>   - **A stack whose ICE `failed` follows a sustained outage** (a browser, which reports
>     `disconnected` first): the client takes `failed` as the host's ICE having failed.
>     Browser timing varies and can come before the host's ICE fails; the rebuild still
>     recovers, at the cost of a replaced transport.
>   - **A stack that reports `failed` during outages `restart_ice` still recovers**, whether
>     or not it also reports `disconnected` (GStreamer's libnice reports no `disconnected`,
>     and reported `failed` in 10 s lab drops that then recovered in place): `failed` alone
>     does not decide. The client takes the host's ICE as failed once its video peer
>     connection's ICE or connection state is `failed` **and** it has received no media for
>     a bound a little under the host's consent window. Media is RTP, or replies on the
>     input channel, since a static screen sends no RTP; the native client uses 25 s,
>     measured from the last media received. Media received before the rebuild is chosen
>     clears the `failed`; once chosen, the rebuild is finished. Until then the client keeps
>     the `restart_ice` path. The bound runs across a lost signaling socket: on a
>     replacement socket the client checks it before sending a `restart_ice` for the old
>     peer connection.
>   - **A stack whose ICE never leaves `connected`** *(second erratum, accreleus/photon#93)*.
>     A browser can keep the video peer connection's ICE state, connection state and DTLS
>     at `connected`, with the selected candidate pair `succeeded`, through an outage that
>     fails the host's ICE. Neither case above then fires, and the client stays on the
>     `restart_ice` path, which cannot recover it. So a client MAY also take the host's ICE as
>     failed when it has detected media silence on the video peer connection itself (media
>     as above) **and** the `restart_ice` attempts it makes for that stall are spent without
>     media returning, even while every state reads `connected`. It then rebuilds as the rule
>     below says. The `failed` cases above are unchanged. The native client already ends in
>     the same rebuild: its ICE stack reports `failed` during an outage, so its silence bound
>     decides. *(Lab measurement 2026-12-12, browser client, the video peer connection's path
>     dropped for 30 s: the browser stayed `connected` throughout; the host's ICE failed
>     about 29 s in; three `restart_ice` at about 6, 14 and 27 s were answered with offers
>     but brought no media. Without a rebuild, video stayed frozen after the drop lifted
>     while the session read `running`. Rebuilding once the attempts were spent, about 45 s
>     in, brought video back about 48 s in. Whether the host should report a failed
>     transport is a separate question, accreleus/quasar#1781; this erratum changes no host
>     behaviour.)*
>   - **The video peer connection decides** (it carries the input channel). An audio-only
>     failure keeps the `restart_ice` path; a rebuild recreates every `pc`.
> - **The rule.** Once the client takes the host's ICE as failed, it SHOULD NOT send
>   `restart_ice` on that peer connection, neither at once nor on a retry back-off, and
>   cancels any such retry pending. It takes the PeerConnection-loss path at once: a fresh token, a new signaling socket, new peer connections for every `pc`
>   and `restart_ice` for each. A rebuild already in progress, or a signaling re-attach
>   already under way, is not doubled: the client makes one attach at a time. A later state
>   change on a peer connection being replaced does not put the client back on the
>   in-place path. The attach is a new peer to the host and is served as amendment 27
>   describes (and within amendment 92's grace if the host saw the association end).
> - **Why `restart_ice` cannot recover it.** The host never restarts ICE (amendment 27: the
>   same credentials, no new candidates; its `webrtcbin` ignores the request to restart ICE).
>   Once the host's ICE is failed too (consent expiry, about 29 s into an outage in that
>   measurement), an offer from that transport does not bring it back. The host cannot stand a new
>   transport in for it either: a client that keeps its peer connection keeps its DTLS
>   association, and a new host transport's DTLS never comes up under it (measured with a
>   `webrtcbin` peer: no RTP, no input channel). So media-recovery `restart_ice` still never
>   replaces a transport (amendment 27, "The same peer").
> - **Transient loss is unchanged.** `restart_ice` on the kept peer connection stays the path
>   for transient loss: ICE `disconnected`, a media stall the client detects itself, or an
>   early `failed` inside the bound above. A stall whose `restart_ice` attempts are spent in
>   silence may end in a rebuild (second erratum, above). At most one `restart_ice` per `pc`
>   is unanswered on a signaling socket. *(Refined by amendment 111, `signaling-transport-failed.md`
>   C4l and §7: an independent 15 s timer after the write with no offer and no error lapses the
>   request, matching the host gate's 15 s lapse in G7, so the next request is not a second
>   unanswered one and the lapsed request is no longer pending for C15.)*
> - **Cost of not following it.** Measured with the native client in the lab
>   (accreleus/quasar#1775): the host's ICE reached `failed` about 29 s into the measured
>   30 s client network drops; recovery through a `restart_ice` back-off and then a rebuild took about 60 s, where
>   the rebuild alone took about 1 s.
> - **A client written before this amendment** that keeps retrying `restart_ice` after the
>   host's ICE has failed can still recover by rebuilding while the session is reconnectable (the idle window,
>   amendment 92's grace, amendment 27's bounds); it recovers later, or not at all if its
>   back-off outlasts those.

> **Amendment 111 — the host reports a failed media transport; `restart_ice` offers are
> bounded and answers name their offer (accreleus/quasar#1781, accreleus/quasar-protocol#93).
> Signed off by the owner 2026-12-13, with three errata. Consolidated text signed off
> 2026-12-19 by the owner. The whole amendment is now `signaling-transport-failed.md`,
> which replaces the text that stood here and its errata (its §7 lists what changed).**
> - **What it adds.** A host → client `transport_failed`. An `accepts` list and an `offer_seq` echo
>   on `answer`, and `offer_seq` on `offer`. An `attachment_id` on the relay envelope, between
>   control plane and host only (`agent-api.md` §Signaling relay). No close code or API route.
> - **Invariants.** A client that never sent `accepts` on its current attachment never receives
>   `transport_failed`, in any version mix. No sequence makes a client rebuild more than once per
>   host transport failure; the failures of one generation's transports count as one. Losing
>   `transport_failed` preserves all amendment 110 detection branches and retry accounting within
>   the episode deadline, and on the video-only reference row a lost report still triggers the
>   rebuild no later than amendment 110; a lost message that only a report-triggered rebuild sends
>   reaches the bounded replacement recovery (C17, C15). The host needs no knowledge of browser
>   sockets beyond the attachment id it was handed.
> - **In short.**
>   - The host reports a failed transport once per attachment, on an ICE failure the host observed
>     after it had observed that transport's DTLS complete (never on delivery-evidence loss), and
>     only to the attachment whose declaring answer it last applied to that transport.
>   - The control plane delivers the report only to that socket while it is current, and never
>     buffers it.
>   - A client acts on it only on its current socket, once DTLS was established on its current
>     peer connection. It then rebuilds once, within one recovery deadline that runs across
>     attempts and ends on media on the current video peer connection (or when the deadline passes,
>     the session ends at the host, or the client is taken over).
>   - A failed video transport of the selected owner — or, on a class (a) transport (since it became
>     current, an RTCP receiver report for the sent video has advanced on an earlier one), loss of video-delivery
>     evidence for longer than the detection window
>     `max(floor, 2 × max(last observed RR interval, the host's configured RTCP interval))`
>     (host-documented `floor`; informative: 30 s from accreleus/quasar#1781) while the host is
>     sending video on that transport and ICE reads `connected` or `completed` — starts the session's peer-loss
>     idle window at detection (`now + idle window`, on whichever branch detects first; a later
>     indication does not move a running deadline), unless that window is disabled. Only a routed
>     current video transport of the selected owner (class (a): advancing receiver reports within
>     the detection window (after a loss, only a report received after its detection counts), never
>     ICE, DTLS or connection state alone — clearing both the deadline and `failed` (whether or not
>     a deadline runs) so a later ICE failure or evidence loss re-arms from detection; class (b), no receiver report for the sent video
>     advanced on an earlier one since it became current: ICE and DTLS connected, video kept, host sending, only while its
>     ICE has never failed — once its ICE has failed it never leaves `failed` while class (b), so
>     after an ICE failure only a successor transport, a WebTransport takeover, an adoption, or
>     promotion to class (a) on its first receiver report that advances on an earlier one, which may then clear on evidence, clears
>     the deadline; never reaped for lack of receiver reports; and because the host cannot tell a
>     rebuild's new transport from another viewer's takeover, a class (b) transport that
>     becomes the selected owner's current transport from its first applied answer clears a running
>     deadline under class (b) while its own ICE has never failed), a WebTransport takeover, or an
>     adoption clears it. An audio-only failure starts none, and a host sending no video expects no
>     delivery evidence.
>   - The restart gate and the control plane's drop of a redundant `restart_ice` are stated as
>     one rule with one owner, the host.
>   - Amendment 110's client rule is refined in two places: C15/C15b's browser trigger
>     (`connectionState` `failed` while ICE is not `connected`/`completed` or while an ICE restart
>     is pending — where a lapsed (C4l) or error-answered (C5) `restart_ice` is not pending, and
>     C17's replacement ladder does not count; DTLS exclusion preserved as C15b) and C4l's
>     independent 15 s timer lapse of an unanswered `restart_ice`.
>   - The state tables in that file are normative.

Clients use bounded retry/backoff and expose cancellation. A terminal session returns `409
session_not_reconnectable`; an unavailable host remains distinguishable through close code 4500.
The `restart_ice` request is additive; all existing offer/answer/ICE shapes remain valid.

## WebSocket close codes (control plane → browser)
Application close codes in the 4000–4999 range so the client can react precisely:
| code | meaning |
|---|---|
| `4401` | token invalid / expired / already used |
| `4404` | session not found or terminal (`stopped`/`failed`); *(amendment 23, #503)* also a session that is `stopping` |
| `4409` | session not yet assigned to a host (retry shortly) |
| `4410` | this attachment was taken over by a later attach, or *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* lost to one that was minted later (terminal for this client: render "session taken over elsewhere"; do NOT mint a replacement token or reconnect) |
| `4500` | relay to node agent unavailable (host offline) |
A normal end is code `1000`; the Phase 0 `{type:"bye"}`/`{type:"error"}` diagnostic messages
still apply in-band before close.
*(Erratum, accreleus/quasar#1879, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* `1003`: a frame this client sent was not
JSON text; see §Mid-session reconnection, "Close code `1003`".

Attach is explicit takeover: signaling tokens are single-use but not single-active, the last
attach for a session wins (amendment 133, below, says which is the last), and the displaced connection is closed with `4410` (added 2026-08-25;
previously this path closed with `1000`, which a client cannot distinguish from an ordinary
hang-up — auto-recovering from it produced a two-tab displacement loop). A client that does not
recognise `4410` falls into its unrecognised-code handling, same as before the amendment.

> **Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation (accreleus/quasar-protocol#100): the last mint wins. A
> behaviour change of the relay; no message, field, close code or route is added.**
> - **The rule.** An attach displaces the session's current socket unless that socket's token was
>   minted later than its own. In that case the new socket is closed `4410`, before any host frame
>   reaches it, and the current one is not touched. With no current socket, any valid token
>   attaches. The refused attach has consumed its token. Rows R1 and R1c, and "Mint order" in §0,
>   of `signaling-transport-failed.md` are normative.
> - **Why.** The control plane can finish an attach after the client gave up on it and made another.
>   It then displaced that client's live socket, and the session ended there as taken over.
> - **What a client does.** Nothing new, for a client that makes one attach at a time (amendment
>   110) and so uses its tokens in the order it minted them. A client SHOULD NOT attach with a token
>   minted before one it has already attached with: it would be refused. A `4410` on the socket it is attaching
>   with or using is a takeover, also when it is the first thing to arrive there. On a socket whose
>   handshake it abandoned it is dropped (`signaling-transport-failed.md` C11).
> - **WebTransport** is unchanged: the agent takes the last valid `hello`, and transport tokens are
>   not compared with signaling tokens.

## Phase 1 simplifications (revisit, not workarounds)
- One signaling WebSocket per session; the control plane fans messages by `session_id`.
- Token in the URL query (browser `WebSocket` header limitation); single-use + short-TTL is the
  mitigation. A subprotocol-based scheme can replace it later without touching message shapes.
- The relay is in-process at N=1 (one control-plane instance, one node). Horizontal scale routes
  by the agent connection that owns the session's host — no message-shape change.
