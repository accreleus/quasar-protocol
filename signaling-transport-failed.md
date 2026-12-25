# Amendment 111, consolidated: the host reports a failed media transport

**Status: signed off 2026-12-19 by the owner.** Three errata. The first, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation: what a client
does when a rebuild has not attached within `R` (C17d), and which `409` ends a session (C14b). It
changes the client rules only.
*(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
The second, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation: any other close of a rebuild's own socket before any frame
arrived on it is a failed attach, as `4401` is (C17c). It changes the client rules only.
*(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
The third, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation: one sentence each on host and relay rules (§7 lists them), and one
correction to a client rule, the 0.6.9 lead's ruling: which failures of the mint C17c retries.
*(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
accreleus/quasar#1781, accreleus/quasar-protocol#93.

**Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation (accreleus/quasar-protocol#100). A behaviour change of the
relay:** of two attaches to one session the one whose token was minted later wins, not the one the
control plane registers later (§0 "Mint order", R1, R1c, A21). No message, field, close code or
route is added, and no client or host rule changes.

This file is part of `signaling.md` (amendment 111) and of `agent-api.md` §Signaling relay. It
replaces amendment 111 as signed on 2026-12-13, its three errata and the restart-offer bound;
§7 lists exactly what. Order: invariants (§1), state tables (§2), prose derived from them (§3),
shapes (§4), traces through the tables (§5, §6), coverage matrix (Appendix C), history (§7). **The tables are normative.** The
prose restates them; where the two differ, the tables govern and the prose is corrected.

It adds a host → client `transport_failed`, an `accepts` list and an `offer_seq` echo on
`answer`, `offer_seq` on `offer`, and an `attachment_id` on the relay envelope between control
plane and host. No close code or API route changes.

## 0. Terms

- **Attachment.** One client signaling WebSocket that the control plane accepted for a session.
  **`attachment_id`**: an opaque string the control plane mints for each attachment.
  - It is never reused within a session: no two attachments of one session carry the same id.
  - It need not be unguessable, or unique across sessions.
  - It never reaches a client, is not a secret and grants nothing.
  - A socket refused under R1c is not an attachment and gets no id. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*
- **Mint order.** *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* The order in which
  the control plane minted a session's signaling tokens; the launch's token is the first.
  - If a mint was requested after another mint of that session had been answered, its token is
    later. A change of any clock MUST NOT alter this, and every control-plane process reads the
    same order (`schema.md` `session_tokens`).
  - Tokens of mints that overlapped may be in either order, or equal.
  - It is not when a token is used, consumed or expires. Transport tokens have no part in it.
- **Control-plane connection.** The host's connection to the control plane (`agent-api.md`). Every
  new connection is a different one, even to the same control plane.
- **Transport `T`.** The host's WebRTC transport (one `webrtcbin`) for one `pc`.
  - *Current*: the one serving that `pc` now.
  - *Retired*: one the host stopped using, for any reason: an amendment 27 replacement, a
    restream, or an adoption.
- **Applied answer.** An answer whose remote-description apply completed successfully on the
  transport that is current at completion, while the control-plane connection that carried it is
  still up. Submitting an answer is not applying it. These are **not applied**:
  - a new peer's answer that makes amendment 27 replace `T`;
  - a late answer that makes `T` offer again (amendment 27);
  - an answer from a displaced peer;
  - a duplicate, once `T` is back in `stable`;
  - an answer naming an `offer_seq` that is not answerable (row O3);
  - an answer refused under amendment 27's bound;
  - an apply that fails;
  - a completion that arrives after its transport was retired or its connection ended.
- **Binding of `T`.** The `attachment_id` and the control-plane connection of the last answer
  applied to `T`. It is kept only if that answer's `accepts` lists `transport_failed`.
- **DTLS established.**
  - On `T` (host): its DTLS handshake has completed. A report needs the host to have observed that
    completion before it observed `T`'s ICE failure. The host records this when the failure is
    observed (H4) and does not revise it for that failure (H12 clears it with `failed`).
    The host may take its stack's aggregate connection state first reaching `connected` as that
    observation; an earlier completion counts from then (known limit 4).
    *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
  - On a peer connection `P` (client): its DTLS handshake has completed at least once.
- **Selected owner (host).** The WebRTC peer the session's media goes to.
  - Per video transport, the host selects the owner when it applies the first answer on that video
    transport that does not refuse the video m-line (port 0 or `a=inactive`). Thus a
    takeover's or rebuild's successor video transport re-selects the owner on its own first such
    answer (A7, A10), and after an adoption the adopting viewer's first such answer selects it.
  - A WebTransport client taking the media clears the selection, and so does an adoption.
  - When a WebTransport client that is the media owner (it took the media, H9, and no answer has
    selected a WebRTC owner since, H13) closes or leaves, nothing is selected: a WebRTC tail stays
    unowned until an answer selects it. A WebTransport client that never took
    the media changes no selection when it closes.
  - The owner's transports are its current video transport and its current audio transport.
- **Retired (client).** A peer connection or socket the client stopped using because it chose a
  rebuild, a socket replaced by a re-attach, or the socket of a WebSocket handshake it abandoned
  (at C7, at C11b, at C14, C14b, C14c, C14d, C17c or C17d, or for a later attempt of the same
  rebuild or re-attach). Retiring is not closing (C7).
  *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
- **Stale `taken_over` (client).** A `taken_over` error on a retired socket `X` that the relay
  wrote before a rebuild of this client, as a new peer, had its answer applied and took the media
  back. An answer from the same peer after a re-attach (C6) NEVER makes a `taken_over` stale (H13
  acts only on a transport's first answer; `transport-webtransport.md` §Takeover lets only a new
  peer displace WebTransport).
  - The relay wrote the `taken_over` while `X` was still current at the relay, so before R1 of
    every later socket of this client, and every offer on a rebuild's socket came at or after that
    socket's R1 (R1, R3).
  - A rebuild's new peer replaces the transport (amendment 27: H3, H8), and the successor
    transport's first applied answer takes the media back from a WebTransport client (H13;
    `transport-webtransport.md` §Takeover). An answer refused with `takeover_rate_limited`
    (amendment 42) or not applied (§0) does not take the media back and does not make a
    `taken_over` stale. One exception: an answer whose apply completes on its transport after
    its control-plane connection ended is not applied (§0), yet does select the owner and so takes
    the media back (H13); a `taken_over` written before it is stale, as for an applied answer.
    *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
    Only `takeover_rate_limited` for `"video"` counts as refusing an answer for
    the stale exception and the revive below: `takeover_abandoned` does not count, because the
    agent displaces the other client before the apply finishes (and amendment 42 also sends it for
    a later answer on a replacement transport), so `takeover_abandoned` does not mean the answer
    replaced nothing. *(Cost: a client whose answer the host abandons continues under amendments 27
    and 42; if the host keeps abandoning its answers, it ends at `E` with a failure report under
    C14 rather than a takeover.)*
  - A stale `taken_over` is dropped in any state (C11), whether `replacing` or not. A non-stale
    `taken_over` on any socket ends the session as today (C11b, C14c, C14d, or the base rule),
    including during a second rebuild.
  - *How the client decides.* The client cannot see the host apply an answer, and an answer it has
    written is applied even if the client then closes its socket and peer connections. So, for the
    client, a `taken_over` on retired socket `X` is stale once a peer connection of a rebuild whose
    C17 came after `X` was retired or abandoned, or that retried its attach (C14b, C17c) on a
    socket opened after `X` was retired or abandoned (or whose attach retry after C17, C14b or
    C17c, abandoned `X`), has written an answer (C2), unless the host refused the last answer that
    rebuild's video peer connection wrote (`takeover_rate_limited` for `"video"`, amendment 42 —
    counting only if it arrives on the socket that answer was written on, and then only for the
    last video answer written on that socket before the refusal arrived; below) before the
    `taken_over` arrived. *(Soundness: a retried attach's peer
    connections negotiated nothing before the retry because C14b/C17c apply only before any frame,
    so every answer they write comes after R1 of a socket opened after `X`, and therefore after
    anything the relay wrote to `X`.)*
  - *Reviving a dropped `taken_over`.* A client that dropped a `taken_over` as stale keeps that
    fact until it learns the outcome of the answers that made it stale. First media on a rebuild's
    video peer connection means that rebuild's answer was applied, and clears the fact.
    `takeover_rate_limited` for `"video"` (amendment 42) means the answer it counts for (below) was
    refused; a `takeover_abandoned` means neither, and the fact is kept. A refusal counts for an
    answer (for both the stale exception above and the revive here) only if it arrives on the
    socket that answer was written on, and then only for the last video answer written on that
    socket before the refusal arrived. A refusal that arrives on any other socket counts for no
    answer: C11 drops it on a retired socket, and on the current socket it is handled under
    amendment 42 (C5, C16) and revives nothing. *(Cost: A refusal the relay delivered to a later
    socket (R3) is not counted, so the dropped `taken_over` is not revived and this client keeps or
    retakes the session, as before this amendment; someone always holds it.)* *(Informative
    residual: an amendment-42 refusal names no answer. This rule credits it to the right answer
    only because the host sends it before any later offer for that `pc` (O1, O3) and the relay
    keeps the order of a session's host frames (R1, R3). A host or relay that reordered them could
    credit it to a later answer and, if that answer was applied, end this client after it displaced
    the other one, leaving nobody holding. Follow-up in accreleus/quasar-protocol#103.)* The dropped
    `taken_over` is revived and acted on as not stale (C14d;
    C11b while a later rebuild is `replacing`) only when, for **every** rebuild that counts for it
    under the rule above and has written an answer, the last answer its video peer connection wrote
    has been refused, and none of those peer connections has written a later answer. An answer that
    is neither refused nor followed by media keeps the `taken_over` dropped, for example one from a
    rebuild that a later rebuild retired before its media arrived. Why this is safe: a refused
    answer was never handed to the transport, so it replaced no media owner and selected nothing.
    Requiring every such answer to be refused means no answer that could have displaced the other
    client is outstanding. If an answer is instead lost or otherwise not applied without such a
    refusal, the rebuild takes the session back under amendments 27 and 42, as a client without
    this amendment would.
- **Episode (client).** A recovery of the video peer connection, bounded by `E`.
  - *Starts* at the first of: a sign of media loss on the current video peer connection
    (amendment 110), an actionable report (C7, C8), or a rebuild chosen for any reason.
    An attach retried before this client has received its first `offer` for the session (a first
    launch, or a first attach to a running session) is not a rebuild, whether or not it keeps its
    peer connections: it starts no episode, C17c does not apply to it, and the client's launch retry
    policy bounds it, not `E`.
    From that first `offer` until the first media arrives on the video peer connection, no episode
    runs unless one of the triggers above occurs; media that has not arrived yet is not by itself a
    sign of media loss, and the client's own launch or first-frame deadline bounds that wait, not
    `E`.
    *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
  - *Ends* when media arrives on the current video peer connection with its DTLS established
    and no audio wait set (C13). Once a rebuild is chosen, or an audio report has set the wait,
    only a peer connection of the rebuild can end it: choosing the rebuild retires the old ones
    (C7, C11) and the rebuild's become current at C17. It also ends when `E` passes (C14), when the
    session ends at the host (C14b), on a takeover (C11b, C14c, C14d), or on a DTLS failure
    reported as the client's own failure with no rebuild (C15b).
  - "Media" is as amendment 110 defines it: RTP, or replies on the input channel. Both ride the
    video peer connection. Media on the audio peer connection neither starts nor ends an episode.
- **Old, new.** A control plane, host or client released before or after this amendment. No
  released version sends, stamps or declares anything this amendment adds.

## 1. Invariants

Each invariant is a property of the tables in §2. Each names the test that checks it.

- **I1.** A client that never sent `accepts` on its current attachment never receives
  `transport_failed`. This holds in every version mix: control plane, host and client each old or
  new, including a live downgrade.
  - *Test:* for every row of §5 and §6, a client that sent no `accepts` on its current socket
    receives no frame of a type it did not declare.
- **I2.** No sequence makes a client rebuild more than once per host transport failure. The
  failures of one generation's transports (its video and its audio transport) count as one
  failure, because one rebuild replaces them all. A rebuild abandoned under C17d, or
  whose sockets all closed before any frame arrived (C14b, C17c; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*),
  is not counted: it answered nothing, so the host never saw a new peer from it. Counted or not, an episode holds at most ⌈E/R⌉ rebuilds (C17, C17d).
  *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
  - *Test:* fail a generation's video transport, its audio transport, or both. Interleave late
    answers, `restart_ice`, socket replacements, the audio wait, amendment 110's own detection and
    lost messages, in every order. The client starts at most one rebuild. Then fail the rebuild's
    own transport, or lose a message inside the rebuild, or fail its attach past `R` (C14b, C17c),
    so that amendment 110's own detection (C15) fires on its peer connections (§6 L1b, L3a–L3c,
    L4): the client starts at most one more, leaving out those not counted above.
- **I3.** Losing `transport_failed` preserves all amendment 110 detection branches and retry
  accounting within E.
  - *Test:* For a signaling message used by both versions, apply the same loss to both and verify
    that the existing fallback is still available within E. For a message sent only by a
    report-triggered rebuild, verify that its loss reaches the bounded replacement recovery in C17
    and C15. The comparison is subject to E and host termination. The video-only reference row
    still requires a lost report to trigger the rebuild no later than amendment 110.
  - *Reference row:* the lab's video-only 4-tuple drop (the video peer connection's path dropped,
    audio untouched; the row amendment 110's measurement used). It must pass three ways:
    - a declaring browser starts its rebuild no later than its own detection (C15) would start
      it, and starts it on the report when the report reaches it first (one message trip after
      the host's ICE failure); video returns;
    - with the report dropped, the browser rebuilds through C15 no later than amendment 110 alone
      would;
    - audio media during the drop neither ends the episode nor resets its attempts.
- **I4.** The host never needs knowledge of browser sockets beyond the attachment id it was
  handed.
  - *Test:* the host's state (§2.1) holds no socket identity except `attachment_id` values copied
    from envelopes, and no host row reads relay state.

## 2. State tables

Columns: **state**, **event**, **sent**, **recorded**, **dropped**. Rows are numbered; §3, §5 and
§6 cite them. "—" means nothing.

### 2.1 Host

Per transport `T`:
- `bind`: an `attachment_id` with its control-plane connection, or none;
- `told`: the set of `attachment_id` values a report for `T` went to;
- `failed`, `dtls` and `dtls_before_failed` (all initially false).

Per `pc`: the restart gate (rows G), and `seq` and `ans` (rows O). Per session: the selected owner
(H13, H14) and the idle deadline (rows D).

**Eligibility and the report**

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| H1 | any | An answer is applied to `T` (§0). Its envelope carries `attachment_id` `A`, and its `accepts` lists `transport_failed`. | A report, if H5 now holds. | `bind := (A, C)`, where `C` is the connection that carried the answer. | If the binding changed: any report to the previous binding not yet written. |
| H2 | any | An answer is applied to `T` without both of those. | — | `bind := none`. | The previous binding, and any report to it not yet written. |
| H3 | any | An answer that is not applied (§0). | What the existing rules send: a re-offer (G8), amendment 27's further offer (G0), `takeover_rate_limited`, or nothing. | Nothing in `bind` or `told`. | The answer's `accepts` and `attachment_id`. |
| H4 | `failed` false | `T`'s ICE reaches `failed`. | A report, if H5 now holds. | `failed := true`, `dtls_before_failed := dtls` (the value of `dtls` as observed at that moment). Then D1, D7 or D8. | — |
| H5 | `T` is current and one of the selected owner's transports; `failed` (ICE failure under H4 only, never D1 evidence loss); `dtls_before_failed` is true; `bind = (A, C)` with `C` up; `A` not in `told` | Condition, checked after H1 and H4 (H1's re-check reads `dtls_before_failed`, never `failed` ∧ `dtls`). | `transport_failed` for this `pc`, with `A` on the envelope, on `C`. | `told := told ∪ {A}`. The report stays tied to `T`, `A` and `C` until it is written: H1, H2 and H8–H11 discard it unwritten. | — |
| H6 | `dtls` false | `T`'s DTLS completes. | — (never a report: if `failed` is already set, no report is sent for that failure, §0 "DTLS established"). | `dtls := true`. `dtls_before_failed` is unchanged (H4 records it, H12 clears it). | — |
| H7 | any | `restart_ice` for this `pc`. | Rows G only. Never a report. | — | — |
| H8 | any | `T` is retired (§0). | What the cause sends: for a successor, its first offer (G0). | The successor starts with `bind` none, `told` empty and every flag false. O2. | All of `T`'s state, any report for `T` not yet written, and any later ICE or DTLS event from `T`, which changes nothing on the successor (D2, D5). |
| H9 | any | A WebTransport client becomes the media owner (amendment 54). | — | The selection is cleared. `bind := none` on every WebRTC transport of the session. D3. | Those bindings, and any report not yet written. |
| H10 | any | A runtime is adopted (amendment 39). | As amendment 39. | The selection is cleared. `bind := none` on its transports. `told` is emptied on its transports: its entries name attachments of the session that ended (§0). *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* G10, D3. | Those bindings, and any report not yet written. |
| H11 | any | A control-plane connection ends. | — | `bind := none` wherever it names that connection. | Those bindings, and every report not yet written to that connection. |
| H12 | `failed` | Any further ICE change on `T` (including an ICE restart that returns `T`'s ICE to `connected` or `completed` while `T` is not routed under its class, D3), or video-delivery receipt evidence returning on `T` (a receiver report for the sent video received after the failure). | — | While `T` is not routed under its class (D3), nothing changes (a further ICE failure while `failed` is set does not re-enter H4 and changes neither `failed` nor `dtls_before_failed`): `T` stays `failed`, for the report and the idle deadline alike, and a running deadline stays running (D2). On a class (a) transport (D3), once `T` has established ICE and DTLS and video-delivery receipt evidence returns (a receiver report for the sent video received after the failure, so `T` becomes routed under class (a)), `failed := false` and `dtls_before_failed := false` whether or not a deadline runs, and D3 clears any running deadline, so a later ICE failure of `T` is H4 again, recording `dtls_before_failed` afresh from the then-current `dtls` (D1; a later evidence loss also re-arms D1 from detection). On a class (b) transport (D3), once `T`'s ICE has failed it never leaves `failed` while it stays class (b), so an ICE change back to `connected` or `completed` alone never clears `failed` or a running deadline — only a successor transport, H9, H10, or promotion to class (a) on the first receiver report on `T` that advances on an earlier one (after which it may clear on evidence under class (a)) clears the deadline. An audio transport has no class. Once its ICE reads `connected` or `completed` and its DTLS is established again, `failed := false` and `dtls_before_failed := false`, so a later ICE failure of it is H4 again; `told` is kept. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | — |
| H13 | any | Per video transport: the host applies the first answer on that video transport that does not refuse the video m-line (including a takeover's or rebuild's successor transport, and after an adoption the adopting viewer's first such answer). | Amendment 54's takeover of a WebTransport client, if one is connected. | The selected owner is that peer. The connection clause of "applied answer" (§0) governs `bind` only; H13 reads the apply on the transport. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | — |
| H14 | A WebTransport client is the media owner: it took the media (H9), and no answer has selected a WebRTC owner since (H13). | That WebTransport client closes or leaves. | — | Nothing is selected. A WebRTC tail stays unowned until H13. The host's idle clock for a viewer who left is unchanged and outside this amendment: the WebTransport departure starts the peer-loss idle window from the moment the client left, and D3 clears it. While nothing is selected, a WebRTC tail sends no report (H5) and its failures are D5. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | — |

**The restart gate (per `pc`; H8, G9 and G10 reset it).** The gate built for
accreleus/quasar#1774, with its existing resets. A host released before it makes a new offer for
every request.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| G0 | — | `T` is built: at session start, by H8, by a restream or by an adoption. | Its first offer, unasked (O1). | — | — |
| G1 | idle; `T` has sent its first offer | `restart_ice` | — | `asked` from now. Ask `webrtcbin` for an offer (O1). | — |
| G2 | `T` has not sent its first offer | `restart_ice` | — (its first offer serves it) | — | The request. |
| G3 | `asked`; the offer has not left | `restart_ice` | — | `joined := true`. | — |
| G4 | `asked`; the offer has not left | The offer leaves. | It. | Cache its wire form: SDP and `offer_seq`. `joined` is kept. | — |
| G5 | `asked`; offer cached | `restart_ice` | The cached offer again, byte for byte. `webrtcbin` is not touched. | — | — |
| G6 | `asked`; offer cached | An answer to it is applied (H1, H2), or a new peer's answer is refused under amendment 27's bound. | — | idle. | — |
| G7 | `asked`; 15 s since asked | — | If `joined`: one new offer at once (G1), even if the first offer left later. | idle, or `asked` again if `joined`. | The cached offer. |
| G8 | any | A late answer makes `T` offer again (amendment 27). | That offer (O1). | `asked` from now. | — |
| G9 | `asked` | The `"input"` association ends and amendment 92's grace starts. | If `joined`: one new offer at once (G1). | idle, or `asked` again if `joined`. | The cached offer. |
| G10 | any | The runtime is adopted (H10). | — (amendment 39's fresh offers) | idle. | The cached offer. |
| G11 | any | `restart_ice` for an audio `pc` the session does not have. | — | — | The request. |

**`offer_seq` (per `pc`).** `seq` is the runtime's counter. `ans` is the `offer_seq` of the current
transport's answerable offer, or none.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| O1 | any | A new offer is created (G0, G1, G7, G8, G9). | It carries `offer_seq` = `seq` + 1. | At creation: `seq := seq + 1`, `ans := seq`. `seq` never resets for the runtime's life: not when a transport is retired (O2 clears only `ans`) and not across an adoption. An offer that is no longer `ans` when it would leave the host need not leave. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | The previous `ans`. |
| O2 | any | `T` is retired (H8). | — | `ans := none`, before the successor's first offer is created. An offer `T` created that has not left when `T` is retired does not leave, and makes nothing answerable. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | — |
| O3 | any | An answer arrives whose `offer_seq` is not `ans`. | — | Not applied (H3). It is not a new peer and does not count toward amendment 27's bound. | The answer. |
| O4 | any | An answer arrives whose `offer_seq` is `ans`. | — | The existing SDP and peer checks decide (amendment 27). | — |
| O5 | any | An answer arrives without `offer_seq`. | — | As amendment 27. | — |

A G5 resend is not new: it keeps its number. G7's lapse alone does not change `ans`: a local
description that is still answerable stays so.

*(Erratum to amendment 117, accreleus/quasar#1839, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* The gate's rows name
offers only. An offer sent under G1, G5, G7, G8 or G9, and amendment 39's fresh offer from a
transport the adoption kept (G10), is followed by `T`'s candidates again
(`signaling.md` §Mid-session reconnection, "The host's candidates after a later offer").

**The idle deadline (per session)**

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| D1 | no deadline; idle window above 0 | The selected owner's current video transport reaches ICE `failed`, or — if it is a class (a) transport (D3) — video-delivery evidence (D3: RTCP receiver reports for the sent video advancing within the detection window) stops for longer than that window while the host is sending video on that transport and its ICE reads `connected` or `completed` (when the host is sending no video on that transport, no evidence is expected, so none is lost; a class (b) transport is never reaped for lack of receiver reports, D3). | — | deadline := `now` + the idle window (§PeerConnection loss, 120 s by default), where `now` is the instant the host detects the loss on whichever branch detects first: on the evidence-loss branch, the detection window passing with no new receipt evidence; on the other branch, the ICE failure. A later indication does not move a running deadline (D2). | — |
| D2 | deadline | Another failure, continued loss of delivery evidence, an ICE state change that leaves the transport not routed under its class (H12, D3), a signaling attach, an offer, an answer, a transport retired, an event from a retired transport, or an amendment 92 rejoin. | — | Deadline kept. | — |
| D3 | deadline | Any of: the selected owner's current video transport has established ICE and DTLS and is **routed** under its transport class below; a WebTransport client becomes the media owner (H9); the runtime is adopted (H10). Transport classes for a video transport: **(a)** a transport on which, since it became current, an RTCP receiver report for the sent video has advanced on an earlier one (so at least two have been seen and an interval has been observed) follows the evidence rule — it is routed only while receiver reports for the sent video advance within the detection window `max(floor, 2 × max(last observed RR interval, the host's configured RTCP interval))` (`floor` is host-documented; informative: 30 s from accreleus/quasar#1781; ICE, DTLS or connection state alone is never evidence); after a loss is detected on it (an ICE failure, or the evidence branch of D1), it is routed again only once a receiver report for the sent video received after that detection advances (H12), and becoming routed under class (a) also clears `failed` and `dtls_before_failed` whether or not a deadline runs (H12) so a later ICE failure or evidence loss re-arms D1 from detection; **(b)** any other transport (since it became current, no receiver report for the sent video has advanced on an earlier one: none, a single report, or only reports that do not advance) is routed while ICE and DTLS are connected, video is kept, and the host is sending — **only while its ICE has never failed (H12)** (an ICE failure on it is handled as an ICE failure, D1, and once its ICE has failed it never leaves `failed` while class (b), so only a successor transport, H9, H10, or promotion to (a) clears the deadline; a peer that never sends receiver reports, has sent only one, or has sent only reports that do not advance is never reaped for lack of them). The first receiver report for the sent video that advances on an earlier one (the second at the earliest) moves a transport from **(b)** to **(a)** permanently, including after an ICE failure (after which it may clear `failed`, `dtls_before_failed` and the deadline on evidence under class (a)). A transport whose statistics the host cannot read is not routed, in either class, while they stay unreadable; that alone starts no deadline and clears none. The host reads no receipt evidence while they stay unreadable, so on a class **(a)** transport a detection window that passes that way is an evidence loss (D1) *(informative: a statistics read that fails, times out or is still in flight)*. Only the selected owner's current video transport clears a deadline, and the host cannot tell a rebuild's new transport from another viewer's takeover (both are new peers, amendment 27), so a class **(b)** transport that becomes the selected owner's current video transport (from its first applied answer, H13) clears a running deadline under **(b)**'s test whenever its own ICE has never failed. *(A successor transport is sent video from its first answer, so receipt evidence follows once the peer sends receiver reports.)* | — | Deadline cleared (on a class (a) transport that became routed under (a), H12 sets `failed := false` and `dtls_before_failed := false` whether or not a deadline runs). | — |
| D4 | deadline | The deadline passes. | The session ends on the peer-loss idle path, with that path's `end_reason` and `state_detail`. *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* A session no client's media transport ever connected to ends `failed` there instead, with the same `end_reason` (`control-api.md` §Session lifecycle fields, "`idle_timeout` on a session no client attached to"). | — | — |
| D5 | any | A transport that is not the selected owner's fails or loses delivery evidence: an unused or unowned tail, a retired transport, or a WebRTC transport while WebTransport carries the media. | — | — | The event. |
| D6 | any | The current `"input"` association ends. | Amendment 92: its stop-in-flight check and its rejoin grace, whether or not a deadline runs. | A rejoin keeps a running deadline. | — |
| D7 | any | Only the selected owner's audio transport fails. | — | No deadline. | — |
| D8 | idle window 0 (disabled) | The selected owner's current video transport reaches ICE `failed`, or — if it is a class (a) transport (D3) — video-delivery evidence (D3) stops for longer than the detection window while the host is sending video on that transport and its ICE reads `connected` or `completed` (when the host is sending no video on that transport, no evidence is expected, so none is lost; a class (b) transport is never reaped for lack of receiver reports, D3). | — | No deadline. | — |

### 2.2 Control-plane relay, per client signaling socket `S`

Per socket: `A(S)`, whether `S` is the session's current socket, and `awaiting[pc]`. R2 is checked
before every other row for a host frame. R1 runs only after the control plane has completed the
WebSocket handshake: it sends the `101`, then consumes the token, then registers `S`. R1 therefore
never precedes the start of the client's handshake, but it is **unordered** with the client's
`open` (for a remote client R1 usually runs before the `101` reaches it, so before `open`, though
R1 can also come after `open` and after C17). Every row holds under both orders. The relay reads
no client frame from `S` before R1 (R1b); R1 MUST complete within the relay's documented
token-consume bound (informative: 15 s in the current control plane), or `S` is closed `4401` or
`4404` (a running session never meets the relay's `4409`), and `R` (C12b) covers one token-consume
bound. Until R1 the previous socket stays current and can receive host frames, `bye`, `taken_over`,
`4404` and `4410`, including after C17.
R1 and R1c are the two outcomes of one step: the relay compares the tokens and registers or refuses
`S` with nothing in between, and what it compares with is the socket that is current at that moment.
Where this file says that R1 runs within a bound or that `S` is closed `4401` or `4404`, R1c's
`4410` is the third outcome, within the same bound. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| R1 | No socket is current, or the current socket's token is not later in mint order (§0) than `S`'s. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* | `S` is accepted for a session (unordered with the client's `open`; see above). | The frames buffered for the session. None carries an `attachment_id` (R6). | Mint `A(S)`, an id no other socket of the session has had. `S` becomes current, and the previous socket is displaced (`4410`). `awaiting[pc] := true` for each `offer` among those frames. | — |
| R1b | `S` accepted for WebSocket (`101` sent), before R1 | The client writes a frame on `S` before R1. | — | The relay MUST NOT read any client frame from `S` before R1 (this is today's behaviour, stated as a requirement). Frames the client sends after `open` and before R1 wait on `S` and are read after R1 under R7–R11, or are discarded if token consume fails and closes `S` with `4401` or `4404` (C14b, C17c). R1 MUST complete within the relay's documented token-consume bound (informative: 15 s in the current control plane), or `S` is closed `4401` or `4404` (a running session never meets the relay's `4409`); `R` (C12b) covers one token-consume bound. | Any waiting client frames if token consume closes `S` before R1. |
| R1c | A socket is current and its token is later in mint order (§0) than `S`'s. | `S` is accepted for a session, as in R1. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* | Close `4410`, to `S` only. No host frame. | `S`'s token stays consumed. No `A(S)`: `S` never becomes current. The current socket keeps its id, its `awaiting` and every frame queued for it; the relay MUST NOT close it, or cut short a write to it, for `S`. | Any client frames waiting on `S`, read and discarded, never acted on. The relay reads them only after it has refused `S`, so R1b still holds, and only until the client answers the close or a documented bound passes (informative: 2 s in the current control plane). A socket closed with client frames still unread can be reset, and the client may then never see the close code: the relay MUST send the `4410` close frame first, and MUST NOT close `S`, or its sending side, until the client answers the close, its connection fails or breaks the WebSocket protocol, or that bound passes. *(Erratum to amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* The host learns nothing of `S`. |
| R2 | any | A host `transport_failed` whose `attachment_id` is missing or invalid (not a non-empty string). | — | — | The frame. |
| R3 | `S` current | A host frame without `attachment_id`. | It, to `S`. | `awaiting[pc] := true` if it is an `offer`. | — |
| R4 | no socket current | A host frame without `attachment_id`. | — | Buffered, as today. | — |
| R5 | — | A host frame with an `attachment_id`, and at the moment of the write (after any handoff between writers) `S` is the session's current socket and the id is `A(S)`. | Its inner message, to `S`, unless `S`'s outbound queue is full. | — | The frame, when `S`'s outbound queue is full: it is dropped, not buffered, and the client's own detection (C15) covers it. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* |
| R6 | any | A host frame with an `attachment_id` that fails R5's check: no current socket, another socket's id, an id no socket had, or `S` displaced before the write. | — | MAY be counted. | The frame. It is never buffered and never moved to another socket. Dropping it never fails the session or the host's connection. |
| R7 | `S` current | A client `answer`. | It, with `attachment_id` = `A(S)` on the envelope. `accepts` passes unchanged. | `awaiting[pc] := false`. | — |
| R8 | `S` current; `awaiting[pc]` | A client `restart_ice` for `pc`. | — | `awaiting[pc] := false`. | The request, once. |
| R9 | `S` current; `awaiting[pc]` false | A client `restart_ice` for `pc`. | It. | — | — |
| R10 | `S` current | Any other client frame. | It. | — | — |
| R11 | `S` displaced | Any client frame. | — | — | The frame (as today). *(Erratum to amendment 111, accreleus/quasar#1909, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* Whether or not a frame arrives, the relay MUST send the `4410` close frame first, unless it has already sent another close frame on `S`, and MUST NOT close `S`, or its sending side, until the client answers the close, its connection fails or breaks the WebSocket protocol, it sends a frame over the size limit (`signaling.md`), or a documented bound passes (informative: 2 s in the current control plane); a connection the relay aborts because a write on it is stalled gets no close frame. The same holds when the relay closes `S` with `4410` after relaying `taken_over`. The size limit ends R1c's wait too. |
| R12 | `S` current | `S` closes. | — | Its registration and `awaiting` are cleared. | — |
| R13 | any | The host's connection ends. | `4500` only when a later client frame needs forwarding and the host is still away (as today). | — | — |

### 2.3 Client, per peer connection `P` for one `pc`

These rows bind a client that declares `transport_failed`.
- Per peer connection: `dtls(P)`, and `restart(P)`, which is `idle`, `requested` or `answering`.
- Per session: the current socket and peer connections, `replacing`, the episode deadline `E`, and
  the audio wait `W`.

Before every write (C2, C3), the client checks that the captured peer connection, socket and, for
an answer, offer are all still current. If any is not, it writes nothing.

| # | State | Event | Sent | Recorded | Dropped |
|---|---|---|---|---|---|
| C1 | `P` current; `S` current | An `offer` for this `pc` on `S`. | — | `restart := answering` (a `requested` exchange ends: C5). Apply it: one at a time, and a later offer supersedes it (amendment 27). | — |
| C2 | `answering`; at the write, `P`, `S` and the offer are still current | The answer is ready. | `answer`, echoing `offer_seq` if the offer had one, with `accepts: ["transport_failed"]`. | `restart := idle`. | — |
| C2b | `answering` | The offer cannot be applied, no answer can be produced, or at the write `P`, `S` or the offer is no longer current. | — | `restart := idle`, unless a later offer for this `pc` superseded this one: then C1 for that offer holds (`answering`). | The offer. |
| C3 | `idle`; `P` and `S` current; `S` open | An attempt of the episode falls due (the client's own ladder). | `restart_ice` for this `pc` on `S`. | `restart := requested`, once the write succeeded. | — |
| C4 | `requested` or `answering` | An attempt falls due. | — | It counts as spent. | — |
| C4l | `requested` | 15 s pass since the write with no C5 (its own timer event; does not depend on a retry attempt falling due). | — | The request is treated as lapsed and `restart := idle`; it is no longer outstanding for amendment 110's "at most one unanswered" (matching the host gate's 15 s lapse, G7), so the next request is not a second unanswered one, and it is no longer pending for C15. | — |
| C4b | `S` not open (signaling lost) | An attempt falls due. | — | The client's own accounting under §Signaling loss: it may hold the attempt until a socket is open (C6, or C14b/C17c), or count it. | — |
| C5 | `requested` | An `offer` or an `error` for this `pc` arrives on `S` for the current `P`. | C1, or the error's own handling. | `restart` leaves `requested` (an error-answered `restart_ice` is no longer pending for C15). Nothing else ends it but C4l's 15 s timer lapse, C6, or a rebuild's retried attach (C14b, C17c; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*). | — |
| C6 | not `replacing` | A new socket replaces `S` for the same peer connections (a signaling re-attach; not a rebuild's retried attach, C14b, C17c; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*). *(Erratum, accreleus/quasar#1879, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* After a close with `1003` a client SHOULD NOT make this re-attach: `signaling.md` §Mid-session reconnection, "Close code `1003`". | — | First `restart := idle`: the old socket's exchanges end. The new socket is current from its `open` (R1 is unordered with `open`; §2.2). Then any `restart_ice` that §Signaling loss permits goes through C3. | Anything queued for the old socket. |
| C7 | not `replacing`; `S` current; the current video `P` has `dtls(P)` | `transport_failed` for `"video"` on `S`. | Rebuild: amendment 110's PeerConnection-loss path. Keep the retired video peer connection open until replacement video is received on the current peer connection, or the recovery episode terminates (C13, C14, C14b, C14c, C14d, or C15b), or the rebuild ends under C11b. Keep it open across a retry within the same episode. C11 still applies to its signaling, timers and media. Sending an answer alone does not permit closing it. | `replacing := true`. The old peer connections and `S` are retired. `W` cleared. An episode starts if none runs (C12b). A signaling re-attach under way, and an earlier rebuild's retried attach still in its back-off, mint or handshake (C14b, C17c), is abandoned. If its socket opens, it is a retired socket (C11): a `4410`, `4404`, `4401` or any other close on it is dropped (C11); a `taken_over` on it is handled by C11b or C14d unless stale (§0; a stale one is dropped under C11). | Their pending work. |
| C8 | not `replacing`; `S` current; the current audio `P` has `dtls(P)`; `W` not set | `transport_failed` for `"audio"` on `S`. | — | `W := now + 10 s`. A repeat, or a socket replacement, does not move it. The host's audio ICE is taken as failed: no further `restart_ice` for audio (amendment 110). An episode starts if none runs (C12b). | — |
| C9 | `W` set; not `replacing` | No input sent on the video peer connection for a threshold the client documents (at most 10 s), or `W` passes, whichever comes first. | As C7. | As C7. | — |
| C10 | any | `transport_failed` on a socket that is not current; or for a `pc` whose current `P` lacks `dtls(P)`; or while `replacing`; or for `"audio"` while `W` is set. | — | — | The report. |
| C11 | any | Anything for a retired peer connection, or on a retired socket: an `offer`, `ice`, a report, an answer still being produced, an attempt or timer falling due, media, a `4410`, a close `4404`, `4401` or any other *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*, or a stale `taken_over` (§0) (except C11b, C14b's `bye`, C14d for a `taken_over` that is not stale, and a `takeover_rate_limited` for `"video"` that counts under §0 for a rebuild's last video answer (kept for §0's stale exception and revive, and acted on only through them)). Until R1 registers the newer socket, a retired socket stays current at the relay and can still receive those frames, including after C17 (§2.2). | No signaling for that peer connection, on any socket. | — | All of it. |
| C11b | `replacing` | Close `4410` on the socket this rebuild retired before the client starts **the first** replacement WebSocket handshake of this rebuild (a later attempt after an abandoned one does not reopen this interval); or, before C17, a `taken_over` error on **any** retired socket (§0 — the socket this rebuild retired, any older retired socket from an earlier rebuild or C6 re-attach, or any socket whose handshake this client abandoned) that is not stale (§0; a stale one is dropped under C11); or a dropped `taken_over` revived under §0 by `takeover_rate_limited` for `"video"` (the last video answer of every rebuild that counts for it refused — each refusal arriving on the socket that answer was written on, for the last video answer written on that socket before the refusal arrived, §0 — with none written since); or, before C17, a `taken_over` error or a close `4410` on the socket of this rebuild's handshake in use (not one it abandoned). | — | On the socket this rebuild retired, a `4410` received before the client starts **the first** replacement WebSocket handshake of this rebuild (a later attempt after an abandoned one does not reopen this interval) ends the rebuild, including when a token was already minted (a `4410` on an older retired socket or on an abandoned socket keeps its narrower rule and is dropped under C11, because it can be this client's own displacement). Discard that token and any pending mint result. A `taken_over` error received before C17 on any retired socket (§0) that is not stale, a dropped `taken_over` revived under §0 while `replacing`, or a `taken_over` error or close `4410` received before C17 on the socket of this rebuild's handshake in use, also ends the rebuild. In either case the client MUST NOT reconnect. A replacement handshake already started is abandoned; if its socket opens, it is retired under §0 (close it and send nothing on it). Discard any frames held under C17b. `replacing := false`. The episode ends without a failure, as for C14b, and the client handles the takeover under amendments 27 and 54: no failure is reported, no further attempt is made, and the retired video peer connection closes. | That token, any pending mint result, any held C17b frames, and the rebuild's pending work. |
| C12 | episode runs | A rebuild starts, an answer is sent, DTLS is established, a socket is replaced, or a renegotiation. | — | `E` unchanged. | — |
| C12b | no episode runs | The episode's first trigger (§0). | — | At the episode's first trigger, set one absolute deadline `E`. The client documents `D`, an upper bound on time to C15 on the original peer and from C17 on a replacement without media (including C15's browser condition and any deferred attempts allowed by its policy). It documents `R`, the wall-clock budget from choosing a rebuild through receiving video, including mint, the attach handshake with its bounded retries (so C17 falls within `R` of choosing the rebuild, or C17d abandons that rebuild; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*), R1 registration (within the relay's token-consume bound, R1b) through the first frame received on the rebuild's socket (the relay can register `S` after `open`, §2.2), and negotiation. `R` covers one token-consume bound. A failed attach that needs a second one (C14b, C17c) can run past C17 + `R`, and C15 may then start one more rebuild inside `E`. A client whose handshake retry policy cannot fit inside `R` MUST lengthen `R` (and so `E`, within the bounds below) or shorten its retry policy so it fits. `D`, measured from C17, is at least `R`. Choose `E` so that the time from episode start is strictly greater than `2D + 10 s + 2R` (which also covers `D + 10 s + R`), and at most `120 s`. If that sum is **at least** `120 s`, the client MUST shorten `D` or `R`, keeping `D ≥ R`, until the strict inequality can be met. | — |
| C13 | episode runs | Media arrives on the current video `P` with `dtls(P)`. | — | If `W` is not set: the episode ends, and attempts reset. While `W` is set, media on the current video `P` stops the video ladder: no attempt falls due for `"video"`. | — |
| C14 | episode runs | `E` passes. | — | Pending work, `W` among it, is cancelled and the attempt in progress ends. If `replacing`: as C11b's cleanup: abandon the handshake in use (a socket that opens later is retired under §0: close it and send nothing on it), discard any token, pending mint result and frames held under C17b, `replacing := false`, close the retired and the rebuild's peer connections; C17 cannot fire. A retried attach's handshake is abandoned the same way. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* The episode has failed: the client reports it and makes no further attempt for it. | If `replacing`: any token, pending mint result and held C17b frames. |
| C14b | any | The session ended at the host: a mint gets `409 session_not_reconnectable`, or `bye` (including on a retired socket before R1; §2.2). A control plane from before 0.6.9 answers a mint for an ended session `409` with the code `conflict`, not `session_not_reconnectable`. A client treats any `409` from the signaling-token mint as this row, whatever its code. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* A close `4404` on the current socket (including the rebuild's own socket after C17), or on the socket of the handshake in use, goes to the mint first (§Signaling loss; only the mint's `409` makes it a normal end); on any retired or abandoned socket it is dropped (C11). If that mint succeeds: while `replacing` (on the rebuild's handshake socket in use), the rebuild continues with the new token (abandoning the failed handshake socket and discarding its held C17b frames); on the rebuild's own socket after C17 **before any frame arrived on it**, it is a failed attach of the rebuild, not an end — the rebuild retries its attach with the new token (PeerConnection loss). Its peer connections have negotiated nothing, so it may keep them; to the host it is the same new peer either way. This is not a further rebuild (I2). The retry sends the rebuild's first `restart_ice` for each `pc` with no offer yet (C3), and a socket the client opens for that retry counts as the rebuild's own socket for C14b and C17c until a frame arrives on it. It is not an in-place re-attach (C6), so §Signaling loss's close-code and `restart_ice` rules do not apply to it. Its socket is current from its `open`, as at C17 (R1 is unordered with `open`, §2.2). On any other current socket (any non-rebuild current socket, or after a frame arrived on the rebuild's socket), §Signaling loss governs unchanged (there is no widening to C6 re-attach). | — | On `409` or `bye`: a normal end of the session, not a failed recovery: no further attempt, and no retry of the attach. If `replacing`: as C11b's cleanup: abandon the handshake in use (its socket if it opens is retired under §0: close it and send nothing), discard any token, pending mint result and held C17b frames, `replacing := false`, close the retired and the rebuild's peer connections. | — |
| C14c | episode runs; not `replacing` | The client is taken over on its current socket: a `taken_over` error, or a close `4410` (amendments 27, 54; §Signaling loss). | — | The episode ends as C14b: no failure is reported, no further attempt is made, and any retired video peer connection closes. Any handshake in use (such as an in-progress signaling re-attach) is abandoned (its socket if it opens is retired under §0: close it and send nothing on it). | — |
| C14d | any; not `replacing` | A `taken_over` error on a socket of this client that is not current: any retired socket (§0 — one retired at C6 or C7, or one whose handshake this client abandoned, including during a retried attach after C17 under C14b/C17c), including after C17 before R1 (§2.2); or a dropped `taken_over` revived under §0 by `takeover_rate_limited` for `"video"` (the last video answer of every rebuild that counts for it refused — each refusal arriving on the socket that answer was written on, for the last video answer written on that socket before the refusal arrived, §0 — with none written since). | — | A stale `taken_over` (§0 — a rebuild whose C17 came after that socket was retired or abandoned, or that retried its attach under C14b/C17c on a socket opened after it was retired or abandoned, or whose attach retry after C17 abandoned it, already answered as a new peer, unless the host refused the last answer that rebuild's video peer connection wrote (`takeover_rate_limited` for `"video"`, amendment 42 — arriving on the socket that answer was written on, for the last video answer written on that socket before the refusal arrived, §0) before the `taken_over` arrived) is dropped (C11): that rebuild's answer is applied, or in flight to the host, and acting on the `taken_over` would leave nobody holding the session. The client keeps that fact until first media on a rebuild's video peer connection (applied) or a `takeover_rate_limited` for `"video"` revives it under §0 (the last video answer of every rebuild that counts for it refused on the socket that answer was written on, for the last video answer written there before the refusal arrived, with none written since — acting under C14d, or C11b while a later rebuild is `replacing`; §0). Otherwise (a not-stale or revived `taken_over`), the client was taken over (a `taken_over` is never its own displacement): if an episode runs, as C14c, and also close the current socket and the current peer connections (after C17, the rebuild's) without sending on them, and abandon any handshake in use (its socket if it opens is retired under §0: close it and send nothing on it); otherwise the base rule (amendment 54) applies and any handshake in use is abandoned. The client MUST NOT reconnect. | Pending work, any token and pending mint result (when acting on the takeover); a stale `taken_over` (when dropped under C11). |
| C15 | not `replacing` | Any of amendment 110's conditions on the current video `P`: on a browser, `iceConnectionState` `failed`, or `connectionState` `failed` while `iceConnectionState` is not `connected` or `completed` or while an ICE restart is pending (an unanswered `restart_ice` in `requested` — neither lapsed under C4l nor answered with an `error` under C5 — or an active or deferred media-recovery `restart_ice` ladder; a lapsed (C4l) or error-answered (C5) `restart_ice` is not pending, and neither C17's replacement ladder nor any `restart_ice` that C17's ladder sent on that replacement counts as pending for C15, so a DTLS failure with `iceConnectionState` `connected` or `completed` is never reclassified as path loss) — at once (otherwise C15b, and it is not this condition); on another stack whose `failed` follows a sustained outage, ICE `failed`; `failed` together with the silence bound; or silence with the attempts spent. | As C7. | As C7. | — |
| C15b | not `replacing` | On a browser, `connectionState` `failed` while `iceConnectionState` is `connected` or `completed` and no ICE restart is pending (as C15 defines pending). | — | A DTLS failure: the client reports it as its own failure (amendment 110), with no rebuild. Any running episode has failed, as C14 without `replacing` cleanup: pending work, `W` and C17's ladder are cancelled, and any retired video peer connection closes. | — |
| C16 | holding after `takeover_rate_limited` (amendment 42) | A report becomes actionable (C7, C9). | The rebuild, at once. A refusal of its answer stays under amendments 27, 42 and 54, inside `E`. | — | — |
| C17 | `replacing` | The rebuild's signaling socket is open and its new peer connections exist. | — | `replacing := false`. The new socket and peer connections are current (R1 is unordered with `open` and can come before `open` or after C17, so until R1 the previous socket stays current at the relay; §2.2). Deliver any frames held under C17b in arrival order as on the current socket (before any initial C3 `restart_ice` for a `pc` with a held `offer`). Start the replacement video peer's silence clock and bounded attempt ladder at C17. They run even if no offer, DTLS handshake, inbound RTP record or input reply has arrived. The ladder MUST NOT be spent, and C15 MUST NOT fire on the replacement, sooner than `R` after C17 (C12b); a C15 condition met earlier (such as C15's browser condition) is acted on at `C17 + R` if it still holds. This applies while the episode that C17 belongs to runs: a rebuild that delivers video within `R` is never rebuilt again by C15. If the ladder is spent without C13, apply C15. `E` is unchanged. | — |
| C17b | `replacing`; the rebuild's handshake socket `B` is open, before C17 (the rebuild's peer connections do not yet exist) | A non-terminal host frame arrives on `B` (any frame not handled by C11b or C14b: `offer`, `ice`, an `error` other than `taken_over`, or `transport_failed`). | — | Hold the frame in arrival order (do not drop an `offer`: R1/R3 already set `awaiting[pc]`, so dropping it would cause R8 to drop the C17 `restart_ice` and stall until C4l's 15 s lapse). At C17, deliver held frames in order as on the current socket (C1 for an `offer`, C10 for a pre-DTLS `transport_failed`, and normal handling for `ice` and other `error`s). If `B` closes or is abandoned, or the rebuild ends before C17 (C11b, C14, C14b, C17c, C17d; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*), discard all held frames. *(A client that creates the rebuild's peer connections before opening `B` has an empty window between `open` and C17, so C17b never fires for it.)* | Held frames if `B` closes/is abandoned or the rebuild ends before C17. |
| C17c | `replacing` (on the rebuild's handshake socket in use), or after C17 on the rebuild's own socket **before any frame arrived on it** | Close `4401` (token invalid, expired, or already consumed before R1; §2.2, R1b); or any other close of that socket, whatever its code (for example `4500` (R13), `4409` (not expected, §2.2), an application code the client does not know, or none), before or after its `open`; not `4410` (C11b while `replacing`, C14c after C17), nor `4404` (C14b). *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | Mint a fresh token: at once after the first `4401` since a frame last arrived (its back-off under C17d is zero), otherwise only once the back-off has passed. | Handled as a failed attach of the rebuild, consistent with C14b and §Signaling loss (not widened to any other current socket, where §Signaling loss governs unchanged; dropped by C11 on any retired or abandoned socket). If the mint gets `409 session_not_reconnectable`, C14b ends the session normally. If the mint fails with a network error, an empty or unreadable answer, a `5xx` or a `429`, the client waits its documented back-off and mints again, inside `E` and, while `replacing`, inside `R`. Any other failure that is not a `409` (for example `404`: the session is gone or is not the caller's) ends the recovery at once, with no retry; whether the client then shows the session as ended or as failed is its own choice; a `401` that the client's own credential refresh cures is not a failure of the mint. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* If the mint succeeds: while `replacing`, the rebuild continues with the new token (abandoning the failed handshake socket and discarding its held C17b frames); after C17 before any frame arrived on the rebuild's socket, the rebuild retries its attach with the new token (PeerConnection loss). Its peer connections have negotiated nothing, so it may keep them; to the host it is the same new peer either way. This is not a further rebuild (I2). The retry sends the rebuild's first `restart_ice` for each `pc` with no offer yet (C3), and a socket the client opens for that retry counts as the rebuild's own socket for C14b and C17c until a frame arrives on it. It is not an in-place re-attach (C6), so §Signaling loss's close-code and `restart_ice` rules do not apply to it. Its socket is current from its `open`, as at C17 (R1 is unordered with `open`, §2.2). A close other than `4401` is a failed attach handled the same way, after the client's documented back-off (informative: 1–16 s in the web client); C6 does not apply to it. After any close but that first `4401` the back-off is greater than zero, and consecutive failed attaches of one rebuild continue one back-off sequence; a socket's `open` does not restart it, a frame arriving on the socket does. Any close this row handles, `4401` included, and C14b's `4404` before its retry, ends the closed socket's exchanges: `restart := idle` for each `pc`, and a `restart_ice` written on that socket does not count as the rebuild's first. Every retry stays inside `E`, which it does not move (C14), and while `replacing` inside `R` (C17d). *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | Failed handshake socket and any held C17b frames (if `replacing`). |
| C17d | `replacing` | `R` has passed since this rebuild was chosen, without C17. | — | The client abandons this rebuild, which never attached. Its handshake in use is abandoned at once: its socket, open or not, is retired under §0 (close it and send nothing on it), and a late frame or close on it is handled as on any abandoned socket (C11, C11b, C14b, C14d). A pending mint is abandoned too: a token it still returns is discarded, and a `409 session_not_reconnectable` is still C14b. A `409 session_not_reconnectable` ends the session whichever mint it answers and in whatever order the answers arrive: the control plane gives it only for a session that is terminal or stopping, which never becomes reconnectable again, so a token another mint returned attaches to nothing. The client SHOULD choose another rebuild while `E` runs, after its documented back-off, which may be zero; while it waits, `replacing` stays `true` and no handshake is in use. A client that will choose no other ends the episode here, as C14. The client starts one mint or handshake at a time and waits its documented back-off after a failed mint, a failed handshake or an abandoned rebuild before the next mint; C17d adds at most ⌈E/R⌉ rebuilds to an episode. `replacing` stays `true` throughout, so C15 ("not `replacing`") is neither needed for that choice nor able to fire, and C10 still drops reports. The new rebuild has its own `R`, counted from its own choice, and MAY keep the abandoned one's peer connections, which negotiated nothing. The retired video peer connection stays open (C7). `E` is unchanged and absolute: it does not grow by an abandoned rebuild's `R`, it ends a rebuild whose `R` would run past it, and the failure is reported at `E` (C14). For C11b, the socket the first of these rebuilds retired stays the socket "this rebuild retired", and "the first" replacement handshake is the first one any of them started. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | Its token, any pending mint result and any held C17b frames. |

## 3. Rules

These restate §2 by actor.

### Host

- **Eligibility** (H1–H3, H8–H11). The host may send `transport_failed` for a transport only to
  the attachment whose answer it last applied to that transport, and only if that answer listed
  `transport_failed` in `accepts`. A binding is recorded only once the remote-description apply
  has completed successfully, on the transport that is current then and over a control-plane
  connection that is still up. A completion that comes later than that changes nothing. Nothing
  carries over:
  - Every applied answer replaces the binding. An answer without `accepts` clears it.
  - A retired transport (amendment 27, a restream or an adoption) takes its binding with it. Any
    late ICE or DTLS event from a retired transport changes nothing on its successor (H8).
  - An in-place takeover before DTLS starts on the transport (amendment 27, same certificate)
    applies the taker's own answer. The taker is bound only by what it declares.
  - A WebTransport client taking the media, an adoption, and the end of a control-plane
    connection drop bindings.
- **The report** (H4–H6, H12). The host sends one report per transport per attachment, when every
  condition holds:
  - the transport is current and one of the selected owner's;
  - the host observed its DTLS completion before it observed its ICE failure (`dtls_before_failed`
    recorded at H4, §0 "DTLS established");
  - its ICE has failed;
  - its binding names a connection that is still up;
  - no report for this transport has gone to that attachment.

  The host checks these when the binding is made (H1, reading `dtls_before_failed`, never `failed`
  ∧ `dtls`) and when the ICE fails (H4); observing DTLS completion when `failed` is already set
  does not revise `dtls_before_failed` and sends no report for that failure (H6; known limit (4)
  below). A report is
  triggered only by an ICE failure (H4), never by delivery-evidence loss (D1). An ICE restart that
  returns a failed transport's ICE to `connected` or `completed` leaves
  `failed` set and any running deadline running while the transport is not routed under its class
  (D3, H12). On a class **(a)** transport, `failed` and `dtls_before_failed` clear whether or not
  a deadline runs (and any running deadline clears) only when video-delivery receipt evidence
  returns (a receiver report for the sent video received after the failure), so a later ICE
  failure is H4 again (recording `dtls_before_failed` afresh from `dtls`) and a later ICE failure
  or evidence loss re-arms the deadline from detection (H12, D1). On a class **(b)** transport, once its ICE has failed it
  never leaves `failed` while it remains class **(b)**, so an ICE return to `connected` or
  `completed` alone never clears `failed` or a running deadline; only a successor transport, H9,
  H10, or promotion to class **(a)** on its first receiver report that advances on an earlier one (after which it may clear on
  evidence) clears the deadline (H12). It sends the report on
  the binding's connection, and never resends it or holds it for later. Until it is written, a
  report belongs to its transport, binding and connection. A retirement, a binding change or a
  disconnect discards it. This matters because the host's session events outlive a control-plane
  connection: a report still queued would otherwise reach a control plane that does not check it.
- **The selected owner** (H13, H14). Only the selected owner's transports report or start the
  deadline. Per video transport, the host selects the owner when it applies the first answer on
  that video transport that does not refuse the video m-line, so a takeover's or rebuild's
  successor transport re-selects it (A7, A10). A WebTransport takeover and an adoption clear the
  selection. Closing
  WebTransport selects nothing: a tail used before, or never used, stays unowned until a WebRTC
  answer selects it. A WebTransport client that never took the media (its `hello` refused under
  `transport-webtransport.md` §Takeover's bound, or a connect it abandoned) changes no selection
  when it closes.
- **No report in reply to `restart_ice`** (H7). A request gets an offer or nothing, under rows G.
- **The restart gate** (G0–G11) is the gate built for accreleus/quasar#1774, stated here as
  contract.
  - The host makes at most one restart offer per `pc` at a time.
  - A request that arrives while that offer is being produced joins it.
  - Once the offer leaves, the host caches its wire form. A request after that gets the cached
    offer again, byte for byte.
  - After 15 s the gate lets go, and the next request gets a new offer. If a request joined, the
    host makes one new offer at once, even if the joined offer left later.
  - When amendment 92's grace starts, the gate lets go at once, and a joined request is served
    then.
  - An adoption resets the gate. A request for an audio `pc` the session does not have is
    discarded.
  - The gate never holds back a request while an offer exists. A replacement socket can receive an
    offer already written to it (R1), a cached resend (G5), or the offer being produced, which is
    delivered to whichever socket is current when it leaves (G3).
- **`offer_seq`** (O1–O5). The runtime's counter per `pc` and the current transport's answerable
  offer are kept apart.
  - Each new offer takes the next number when it is created.
  - Retiring a transport makes nothing answerable until its successor's first offer is created.
  - An answer naming any number but the answerable one is dropped and records nothing.
  - A matching answer still passes the existing SDP and peer checks.
  - A resend keeps its number, and the gate's lapse alone changes nothing.
  - An answer without the field is handled as before.
- **The idle deadline** (D1–D8, H12). The deadline is the session's, not a transport's.
  - It starts at detection (`deadline := now + idle window`, 120 s by default), where `now` is the
    instant the host detects the loss on whichever branch detects first: the selected owner's
    current video transport reaching ICE `failed`, or — on a class **(a)** transport (below) — the
    detection window passing with no new receipt evidence while the host is sending video on that
    transport and its ICE reads `connected` or `completed` (D1; when the host is sending no video
    on that transport, no delivery evidence is expected, so none is lost). A later indication —
    another
    failure, continued loss of delivery evidence, an ICE state change that leaves the transport not
    routed under its class (H12, D3), attaches, offers, answers, retirements and rejoins —
    does not move a running deadline (D2).
    *(Informative: because the deadline starts at detection rather than at the last evidence
    instant, the host's default idle deadline does not end a session before a declaring client's
    `E` in the common case where the client's episode started no later than the host's detection.
    Two exceptions can shorten the host's margin so that the host ends the session before `E`: (1)
    the host detected the loss before the client's episode began — for example when only the
    client-to-host path fails, so receiver reports stop while host-to-client media keeps flowing
    until ICE fails; and (2) the report itself starts the episode, which adds one message trip
    after the ICE failure (so with `E` at 120 s the host can end first by that trip). In both
    cases, a host-first end is a normal end, C14b.)*
  - The detection window is `max(floor, 2 × max(last observed RR interval, the host's configured RTCP interval))`, where
    `floor` is documented by the host *(informative: 30 s from accreleus/quasar#1781)*.
  - It is cleared when the selected owner's current video transport has established ICE and DTLS
    and is **routed** under its transport class (D3), or when a WebTransport client takes the media
    (H9), or when the runtime is adopted (H10). Transport classes for a video transport (D3):
    - **(a)** A transport on which, since it became current, an RTCP receiver report for the sent
      video has advanced on an earlier one (so at least two have been seen and an interval has been
      observed) follows the evidence rule: it is routed only while receiver
      reports for the sent video advance within the detection window (ICE, DTLS or connection state
      alone is never evidence); after a loss is detected on it (an ICE failure, or the evidence
      branch of D1), it is routed again only once a receiver report for the sent video received
      after that detection advances (H12). Becoming routed under class **(a)** clears `failed` and
      `dtls_before_failed` whether or not a deadline runs (H12) and clears any running deadline, so
      a later ICE failure or a new evidence loss re-arms the deadline from detection (D1).
    - **(b)** Any other transport (since it became current, no receiver report for the sent video has
      advanced on an earlier one: none, a single report, or only reports that do not advance) is routed while ICE and DTLS are
      connected, video is kept, and the host is sending — **only while its ICE has never failed
      (H12)**. An ICE failure on it is handled as an ICE failure (D1), and once its ICE has failed
      it never leaves `failed` while it remains class **(b)**, so an ICE return to `connected` or
      `completed` alone leaves the deadline running; after that, only a
      successor transport, H9, H10, or promotion to class **(a)** clears the deadline. A peer that
      never sends receiver reports, has sent only one, or has sent only reports that do not advance is
      never reaped for lack of them.
    - The first receiver report for the sent video that advances on an earlier one (the second at
      the earliest) moves a transport from **(b)** to **(a)** permanently, including after an ICE failure (after which it may clear `failed`, `dtls_before_failed` and the
      deadline on receipt evidence under class **(a)**). Only the selected owner's current video
      transport clears a deadline, and the host cannot tell a rebuild's new transport from another
      viewer's takeover (both are new peers, amendment 27), so a class **(b)** transport that
      becomes the selected owner's current video transport (from its first applied answer, H13)
      clears a running deadline under **(b)**'s test whenever its own ICE has never failed. *(A
      successor transport is sent video from its first answer, so receipt evidence follows once the
      peer sends receiver reports.)*
    - A transport whose statistics the host cannot read is not routed, in either class, while they
      stay unreadable; that alone starts no deadline and clears none. The host reads no receipt
      evidence while they stay unreadable, so on a class **(a)** transport a detection window that
      passes that way is an evidence loss (D1) *(informative: a statistics read that fails, times
      out or is still in flight)*.
    - *(Informative — known limits: (1) A class **(b)** peer (no receiver report advancing on an earlier one, D3) whose ICE
      fails and then truly recovers in place is ended one idle window later unless its receiver
      reports promote it to class **(a)** (D3) or it rebuilds onto a successor transport; amendment 110 measured that a failed transport does
      not carry video again in place, so this rule fails safe, and clients rebuild onto a successor
      transport anyway. (2) A rebuilt class **(b)** transport that becomes the selected owner's
      current transport, reads connected, carries no video and stays class **(b)**
      clears a running
      deadline under **(b)**'s test and is handled as before this amendment. (3) A class **(a)** peer (one of
      its receiver reports has advanced on an earlier one) that then stops reporting while still receiving video is ended one
      detection window plus one idle window after its last report; a conformant RTP receiver does
      not do this. (4) When the host observes a transport's DTLS completion after its ICE failure (a
      late notification, or a handshake that finished over a path whose ICE the host had already
      seen fail), no report is sent for that failure, nor for a later ICE failure of that transport
      while `failed` stays set (H4, H6, H12), and the client is left to its own detection (C15; a
      report would not help a client whose own DTLS has not completed, C10). Conversely, a DTLS
      completion the host observes before an ICE failure it observes late counts as before it, and
      the report is sent: it still follows an observed ICE failure, and a client whose own DTLS has
      not completed drops it (C10). This is the fail-safe choice, because a missing report costs
      seconds while a wrong report rebuilds a working connection. (5) Because H12 leaves `told` set,
      after a report to attachment `A` was recorded but lost (for example discarded unwritten under
      H11, or dropped under R6 or C10) and the transport recovered to routed under class **(a)** and
      failed again, no second report goes to `A`; the client recovers by its own detection (C15).)*
  - When it passes, the session ends on the peer-loss idle path, unchanged.
    *(Erratum to amendment 117, accreleus/quasar#1795, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
    A session no client's media transport ever connected to ends `failed` there, not `stopped`,
    with the same `end_reason` (`control-api.md` §Session lifecycle fields, "`idle_timeout` on a
    session no client attached to", which also says what "connected" means: ICE `connected` or
    `completed` on the owner's video transport is enough, with or without a receiver report).
  - Every end of the current input association follows amendment 92, whether or not a deadline
    runs.
  - The host does not tear down or replace a failed transport by itself (amendment 110, "Why
    `restart_ice` cannot recover it").
- **Two failures start no deadline.** The session then runs under the limits it had before this
  amendment: amendment 92's grace once the host sees the input association end (D6), an explicit
  stop, the application exiting, or the host going offline.
  - *An audio-only failure (D7).* The session keeps its video and its input. A client that never
    rebuilds keeps the session without audio, as before this amendment. The 10 s audio wait
    bounds only a declaring client's deferral.
  - *Any failure while the idle window is disabled (D8, an idle window of 0).* Nothing in this
    amendment ends the session. A client that never rebuilds keeps a frozen session until one of
    those limits ends it. A declaring client stops recovering at `E` and reports the failure
    (C14).

### Control plane

- **One `attachment_id` per registered socket** (R1, R1b; none under R1c). No other socket of the session has had it.
  The control plane puts it on the envelope of every `answer` relayed from that socket (R7). It
  never reaches a client. R1 runs only after the control plane has completed the WebSocket
  handshake: it sends the `101`, then consumes the token, then registers `S`. R1 never precedes
  the start of the client's handshake, and is unordered with the client's `open` (it can come
  before `open`, after `open`, or after C17), so until R1 the previous socket stays current at the
  relay and can receive host frames, `bye`, `taken_over`, `4404` and `4410`, including after C17
  (§2.2). The relay MUST NOT read any client frame from `S` before R1 (R1b — today's behaviour,
  stated as a requirement): frames the client sends after `open` and before R1 wait on `S` and are
  handled after R1 under R7–R11, or are discarded if token consume fails and closes `S` `4401` or
  `4404` (C14b, C17c). R1 MUST complete within the relay's documented token-consume bound
  (informative: 15 s in the current control plane), or `S` is closed `4401` or `4404` (a running
  session never meets the relay's `4409`); `R` (C12b) covers one token-consume bound.
- **The last mint wins** (R1, R1c). *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*
  - *Why.* The control plane can finish an attach that its client gave up on after that client's
    next attach. By registration order the abandoned socket displaced the live one, and the client
    read that `4410` as a takeover. A client starts an attach only with a token already
    answered to it, and mints the next one after that, so its live attach always has the later token.
  - *A takeover still wins.* Another tab or device mints when it takes over, so its token is later
    than that of the socket it displaces.
  - *Only the current socket counts.* With none current, `S` registers whatever its token's age: an
    older token than one whose socket has closed is not refused. The relay needs no memory of
    closed sockets, and none across a restart, which closes every socket.
  - *`4410`, not `4401` or `4404`.* On a socket the client abandoned, all three are dropped (C11).
    On one it still waits for or uses, `S` lost to a client that minted later: that is a takeover,
    and the client ends as C11b, C14c or the base rule say. After `4401` or `4404` it would mint
    again and take the session back.
  - *Accepted cost.* A client that minted first and registers second is now refused where it used to
    displace. For example: a launch token held (up to its lifetime) while another device attaches; a
    second tab whose attach is slow while the first tab re-attaches by itself with a newer token; a
    rebuild whose attach is slow while another device mints and attaches; and any of these when the
    current socket is dead and the relay has not noticed yet. The relay compares no client identity,
    so it cannot tell these from an abandoned handshake. The window is one token's lifetime at most,
    normally the time of one attach, and opening the session again mints a newer token, which wins.
    Until then the refused client is terminal (it does not mint), so with a dead current socket the
    session has no live client, and the host's deadlines for a session without one keep running.
- **A `transport_failed` with no valid id** is dropped before any other row (R2). It is never
  forwarded or buffered as an ordinary frame.
- **Delivery of a frame that carries an `attachment_id`** (R5, R6).
  - The relay checks the session's current socket and its id at the moment it writes the frame,
    including after a handoff between writers.
  - A frame queued for a socket that is displaced before the write is dropped. It is never buffered
    and never moved to another socket.
  - Dropping such a frame never fails the session or the host's connection.
- **The relay's `restart_ice` drop** (R1, R3, R8, R9). Released control planes already do this; it
  is stated here as contract.
  - The relay drops a client's `restart_ice` for a `pc` once, when an offer for that `pc` was
    written to the same socket and no answer for that `pc` has been read from it since.
  - The drop rests only on a successful write. It promises neither delivery nor freshness.
  - A host would have answered the same request with that same cached offer (G5), unless 15 s had
    passed (G7). In that case a compliant client is still answering that offer and sends no request
    (C3).
  - An offer the client cannot apply or answer leaves it `idle` under C2b. The next eligible
    `restart_ice` may be dropped once by R8. After that write the client is `requested` until
    C4l's 15 s timer lapse, C5 or C6, or it rebuilds under C15.
  - The host's gate stays the only owner of the restart bound. Neither side may add a rule that
    needs to see every request.
  - One request is never dropped by both R8 and G2. R8 needs an offer already written to the
    socket; G2 needs the transport's first offer not yet sent. Either way that first offer serves
    the request (A1, A2).
- **A socket that closes** has its registration and negotiation state cleared (R12). When the
  host's connection ends, `4500` goes only to a client that sends a frame needing forwarding while
  the host is still away (R13).
- Everything else is relayed as today. The control plane MAY count reports it drops. Surfacing
  `transport_failed` in the API or the admin views is left to a later amendment.

### Client

- **Declaring** (C2). A client that handles `transport_failed` lists it in `accepts` on every
  answer, and follows §2.3. An answer without the list unbinds it (H2). A client lists only the
  types it handles.
- **Current identity.**
  - Before every write, the client checks that the peer connection, the socket and, for an
    answer, the offer it captured are all still current.
  - It enters `requested` only after a write succeeded.
  - Only an offer or error for the current peer connection on the current socket (C5), C4l's 15 s
    timer lapse in `requested` since the write with no C5, or a new socket when not `replacing`
    (C6, or a rebuild's retried attach, C14b, C17c) ends that exchange. Under C6, the new socket is current from its `open` (R1 is unordered
    with `open`; §2.2), before any request that socket may carry.
  - An offer the client cannot apply or answer ends `answering` with no write (C2b).
- **Acting on a report** (C7–C10).
  - A report counts only if it arrives on the current socket, DTLS has been established on the
    current peer connection for that `pc`, and no rebuild is under way. Having answered is not
    enough.
  - A `"video"` report means the host's ICE has failed, which is amendment 110's condition. The
    client rebuilds at once: no further `restart_ice` on those peer connections, every `pc`
    rebuilt, one attach at a time.
  - Choosing a rebuild retires every old peer connection and its socket, cancels their pending
    work and clears the audio wait. A signaling re-attach under way, and an earlier rebuild's
    retried attach still in its back-off, mint or handshake (C14b, C17c), is abandoned. If its socket
    opens, it is a retired socket (C11): a `4410`, `4404`, `4401` or any other close on it is dropped (C11); a
    `taken_over` on it is handled by C11b or C14d unless stale (§0; a stale one is dropped under
    C11).
  - A report that does not count is dropped. Amendment 110's own detection keeps running in every
    branch, with the client's documented timing and retry accounting (C15: on a browser, the trigger
    is `iceConnectionState` `failed`, or `connectionState` `failed` while `iceConnectionState` is
    not `connected`/`completed` or while an ICE restart is pending — where a lapsed (C4l) or
    error-answered (C5) `restart_ice` is not pending, and neither C17's replacement ladder nor any
    `restart_ice` it sent on that replacement counts as pending for C15; `connectionState` `failed`
    with ICE `connected`/`completed` and no restart pending is a DTLS failure reported with no
    rebuild — ending any running episode, cancelling pending work, `W` and C17's ladder, and
    closing any retired video peer connection, as C14 without `replacing` cleanup — as amendment
    110 says, C15b).
- **The audio wait** (C8, C9).
  - An `"audio"` report means `restart_ice` cannot bring audio back. The client sends no further
    `restart_ice` for audio.
  - The first actionable audio report sets `W` to 10 s from receipt. A repeat or a socket
    replacement does not move it.
  - The client rebuilds when it has sent no input on the video peer connection for a threshold it
    documents (at most 10 s), or when `W` passes, whichever comes first, unless a rebuild is
    already under way.
  - While `W` is set, media on the current video peer connection does not end the episode, and
    stops the video ladder: no attempt falls due for `"video"` (C13).
  - Such a rebuild replaces a video peer connection that still works (C7). Keep the retired video
    peer connection open until replacement video is received on the current peer connection, or
    the recovery episode terminates (C13, C14, C14b, C14c, C14d, or C15b), or
    the rebuild ends under C11b.
    Keep it open across a retry within the same episode. C11 still applies to its signaling, timers
    and media. Sending an answer alone does not permit closing it. Closing it earlier risks ending
    the host's input association before the host has replaced the transport (amendment 27), in
    which case amendment 92's grace (about 11 s) would bound the rebuild whatever `E` says.
- **A rebuild in progress** (C11, C11b, C14d, C17, C17b, C17c, C17d;
  *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*).
  - Once the client chooses a rebuild, it sends no signaling for the retired peer connections on
    any socket, and ignores everything that arrives for them or on a retired socket — including a
    `4410`, a `4404`, `4401` or any other close, or a stale `taken_over` (§0) — except C11b, C14b's `bye`, C14d
    for a `taken_over` that is not stale, and a `takeover_rate_limited` for `"video"` that counts
    under §0 for a rebuild's last video answer (kept for §0's stale exception and revive, and acted
    on only through them). Every abandoned
    WebSocket handshake socket (at C7, at
    C11b, at C14, C14b, C14c, C14d, C17c or C17d, or for a later attempt of the same rebuild or
    re-attach) is a retired socket (§0).
    *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
  - While `replacing`, C11b handles takeovers. On the socket this rebuild retired, a `4410`
    received before the client starts **the first** replacement WebSocket handshake of this rebuild
    (a later attempt after an abandoned one does not reopen this interval) ends the rebuild,
    including when a token was already minted (a `4410` on any older retired socket or on an
    abandoned socket keeps its narrower rule and is dropped under C11, because it can be this
    client's own displacement). Discard that token and any pending mint result. A `taken_over` error
    received before C17 on **any** retired socket (§0 — the socket this rebuild retired, any older
    retired socket from a prior rebuild or C6 re-attach, or any socket whose handshake this client
    abandoned) that is not stale (§0; a stale one is dropped under C11), a dropped `taken_over`
    revived under §0 while `replacing` by `takeover_rate_limited` for `"video"` (the last video
    answer of every rebuild that counts for it refused — each refusal arriving on the socket that
    answer was written on, for the last video answer written on that socket before the refusal
    arrived, §0 — with none written since), or a `taken_over`
    error or close `4410` received before C17 on the socket of this rebuild's handshake in use,
    also ends the
    rebuild. In either case the client MUST NOT reconnect. A replacement handshake already started
    is abandoned; if its socket opens, it is retired under §0 (close it and send nothing on it). Any
    frames held under C17b are discarded. The episode ends without a failure, as for C14b, and the
    client handles the takeover under amendments 27 and 54: no failure is reported, no further
    attempt is made, and the retired video peer connection closes. A `taken_over` error is never the
    rebuild's own displacement: the control plane displaces a socket with `4410` alone (R1). Once
    not `replacing` (including after C17 before R1 registers the new socket, §2.2), a `taken_over`
    error on a retired socket (or one revived under §0) is handled by C14d (dropped under C11 if
    stale, §0).
  - **The gap.** Once the first replacement WebSocket handshake has started (and even after C17,
    because R1 can follow C17; §2.2), a `4410` on the retired socket can come from that attach or
    from another client's attach. This interval has ambiguous attribution, and a `4410` on the
    retired socket in this interval is dropped (C11). If it came from another client's attach, the
    rebuild's attach is a new peer and takes the session back under amendments 27 and 42, as a
    client without this amendment would, unless that other client minted later than the rebuild:
    then the rebuild's own socket is refused with `4410` (R1c), and C11b or C14c ends it.
    *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*
    Separately, a known pre-existing case exists
    with a control plane from before amendment 133 while a
    handshake this client abandoned (a re-attach abandoned at C7, an earlier attempt of this
    rebuild or re-attach, or a rebuild's retried attach abandoned when C15 starts one more rebuild
    (C12b); a token-consume stall makes this likely, because the abandoned attach's consume can
    complete after the new rebuild's R1) can still be accepted by the control plane: a late-accepted
    abandoned handshake can displace the live socket with a `4410` the client reads as a takeover,
    or receive a genuine `taken_over` (its R1 having followed R1 of a socket opened after it) that
    the client drops as stale (§0, in which case the rebuild keeps or retakes the session under
    amendments 27 and 42); that `4410` stays terminal as for a client without this amendment. Amendment
    133 ends both while the later socket is current: the abandoned handshake is refused (R1c). If the
    later socket has already closed, the abandoned one still registers and can receive a
    `taken_over`, until the client's next attach displaces it. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)*
    A client aborts an
    abandoned handshake at once to keep
    that time short.
  - If the rebuild's handshake socket opens before its new peer connections exist, any non-terminal
    host frame (`offer`, `ice`, an `error` other than `taken_over`, or `transport_failed`) arriving
    between `open` and C17 is held in arrival order and delivered at C17 as on the current socket
    (C17b; discarded if that socket closes/is abandoned or the rebuild ends before C17).
  - `replacing` ends once the rebuild's socket is open and its new peer connections exist (C17).
    R1 is unordered with `open` and can come before `open` or after C17, so until R1 the previous
    socket stays current at the relay and can still receive host frames, `bye`, `taken_over`,
    `4404` and `4410` (§2.2). Deliver any frames held under C17b in arrival order before any
    initial C3 `restart_ice` for a `pc` with a held `offer`. Start the replacement video peer's
    silence clock and bounded attempt ladder at C17. They run even if no offer, DTLS handshake,
    inbound RTP record or input reply has arrived. The ladder MUST NOT be spent, and C15 MUST NOT
    fire on the replacement, sooner than `R` after C17 (C12b); a C15 condition met earlier (such as
    C15's browser condition) is acted on at `C17 + R` if it still holds. This applies while the
    episode that C17 belongs to runs: a rebuild that delivers video within `R` is never rebuilt
    again by C15. If the ladder is spent without C13, apply C15. `E` is unchanged. What C11 dropped
    stays dropped.
  - If `R` passes with `replacing` still true, the client abandons that rebuild, which never
    attached, and SHOULD choose another while `E` runs (C17d). To abandon it is to abort its handshake,
    close its socket without sending on it (retired, §0), and discard its token, its pending mint
    result and its held frames. Each newly chosen rebuild has its own `R`; `E` does not move, and a
    client still without media at `E` reports the failure then (C14).
    - The host sees nothing, and the control plane only more mints and attaches. Before C17 the
      rebuild's socket and peer connections are not current, so the client has written no `answer`,
      `restart_ice` or `ice` (C2, C3): R7 stamped nothing, H1 bound nothing, and no transport was
      replaced. That holds also where the relay had registered the socket (R1) before the client
      abandoned it. The `attachment_id` minted there is never bound, and R12 clears it. An `offer`
      the relay flushed to that socket is lost as in L4(b), and the next rebuild's `restart_ice`
      asks for another.
    - *(Cost: another client that attached during this recovery can be displaced by this client's
      next rebuild at any time before `E`, not only within `R`; a client from before this amendment
      did the same for about 120 s.)*
    - *("The gap" above, and the late-accepted abandoned handshake it describes
      (accreleus/quasar-protocol#100), can last as long. Neither gets a new outcome.)*
      *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation: R1c now gives both one.)*
    - *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
  - Ending `replacing` earlier would give a second rebuild. At DTLS or at a socket change, C15
    would fire on silence still measured from the old peer connection.
- **The `restart_ice` ladder** (C3–C6, C4l).
  - At most one request per `pc` is outstanding on a socket, from a successful write until C4l's
    15 s timer lapse, C5, C6 or a rebuild's retried attach (C14b, C17c). The client does not request while it is producing an answer for that
    `pc`.
  - No other spacing applies.
  - An attempt that falls due while a request is outstanding counts as spent (C4).
  - Independently of any attempt falling due, 15 s after the write in `requested` with no offer and
    no error (C5), a timer lapses the request (`restart := idle`, matching the host gate's 15 s
    lapse in G7): it is no longer outstanding for amendment 110's "at most one unanswered" and no
    longer pending for C15 (C4l).
  - While signaling is down, the client keeps its own accounting under §Signaling loss (C4b).
- **The episode and its deadline** (C12–C14d, C17c).
  - An episode is scoped to the video peer connection: only media on the current video peer
    connection with DTLS established ends it. Once a rebuild is chosen, or an audio report has
    set the wait, only the rebuild's connection ends it. Audio media neither starts nor ends one.
  - At the episode's first trigger, set one absolute deadline `E`. The client documents `D`, an upper
    bound on time to C15 on the original peer and from C17 on a replacement without media
    (including C15's browser condition and any deferred attempts allowed by its policy). It
    documents `R`, the wall-clock budget from choosing a rebuild through receiving video, including
    mint, the attach handshake with its bounded retries (so C17 falls within `R` of choosing the
    rebuild, or C17d abandons that rebuild;
    *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*), R1
    registration (within the relay's token-consume bound, R1b) through the first frame received on
    the rebuild's socket (§2.2), and negotiation. `R` covers one token-consume bound. A
    failed attach that needs a second one (C14b, C17c) can run past C17 + `R`, and C15 may then
    start one more rebuild inside `E`. A client whose handshake retry policy
    cannot fit inside `R` MUST lengthen `R` (and so `E`, within the bounds below) or shorten its
    retry policy so it fits. `D`, measured from C17, is at least `R`. Choose `E` so that the time
    from episode start is strictly greater than `2D + 10 s + 2R` (which also covers `D + 10 s + R`),
    and at most `120 s`. If that sum is **at least** `120 s`, the client MUST shorten `D` or `R`,
    keeping `D ≥ R`, until the strict inequality can be met.
    *(Informative note — lab measurement, 2026-12-14, AMD WebRTC, Chrome; bench suite
    `lab-amend110`: a browser with a `restart_ice` pending never reports `iceConnectionState`
    `failed` (0 of 8 runs); Chrome's `iceConnectionState` stays `disconnected` and the actual
    trigger is `connectionState` `failed`, about 10 s after `disconnected`, giving a measured
    detection time `D` **on the original peer** of 15–17.5 s, median 17.3 s on a clean media cut,
    n = 5. `D` from C17 on a replacement peer that never connects is set by the client's C17 ladder
    and was not measured in the lab; a client must not size `E` from the original-peer figure for a
    replacement peer, and documents the larger of the two.)*
  - Starting a rebuild, sending an answer, reaching DTLS, replacing a socket and renegotiating do
    not reset or extend it.
  - When `E` passes, the client cancels pending work, stops recovering and reports the failure; if
    `replacing`, it first performs C11b's cleanup — abandoning the handshake in use (a socket that
    opens later is retired under §0: close it and send nothing), discarding any token, pending mint
    result and held C17b frames, clearing `replacing`, and closing the retired and the rebuild's
    peer connections so C17 cannot fire (C14).
  - `E` and the host's idle window are separate clocks. The host's window can be shorter than `E`,
    or disabled. If the host ends the session first (a mint gets `409 session_not_reconnectable`,
    or `bye`, including on a retired socket before R1, §2.2; a close `4404` on the current socket —
    including the rebuild's own socket after C17 — or on the socket of the handshake in use goes to
    the mint first under §Signaling loss, and only the mint's `409` makes it a normal end, while a
    `4404`, `4401` or any other close on any retired or abandoned socket is dropped under C11), the client treats
    that as a normal end of the session, not as a failed recovery: it makes no further attempt and
    does not retry the attach. If that `4404` mint succeeds: while `replacing` (on the rebuild's
    handshake socket in use), the rebuild continues with the new token (abandoning the failed
    handshake socket and discarding its held C17b frames); on the rebuild's own socket after C17
    **before any frame arrived on it**, it is a failed attach of the rebuild, not an end — the
    rebuild retries its attach with the new token (PeerConnection loss). Its peer connections have
    negotiated nothing, so it may keep them; to the host it is the same new peer either way. This
    is not a further rebuild (I2). The retry sends the rebuild's first `restart_ice` for each `pc`
    with no offer yet (C3), and a socket the client opens for that retry counts as the rebuild's
    own socket for C14b and C17c until a frame arrives on it. It is not an in-place re-attach (C6),
    so §Signaling loss's close-code and `restart_ice` rules do not apply to it. Its socket is
    current from its `open`, as at C17 (R1 is unordered with `open`, §2.2). On any other
    current socket (any non-rebuild current socket, or after a frame arrived on the rebuild's
    socket), §Signaling loss governs unchanged (there is no widening to C6 re-attach). A close
    `4401` on the rebuild's handshake socket in use (while `replacing`) or on the rebuild's own
    socket after C17 before any frame arrived on it is a failed attach handled the same way: mint
    again, when C17c says (`409` ends normally under C14b; otherwise continue the rebuild while `replacing`, or
    after C17 retry the rebuild's attach with the new token under PeerConnection loss as above —
    keeping its peer connections, not a further rebuild under I2, sending the rebuild's first
    `restart_ice` under C3 for each `pc` with no offer yet, with the opened socket counting as the
    rebuild's own socket for C14b and C17c until a frame arrives on it, not an in-place re-attach
    under C6, and current from its `open` as at C17 with R1 unordered with `open` under §2.2; C17c). Any
    other close of such a socket, whatever its code (for example `4500` (R13), `4409` (not expected, §2.2), an application code the client does not know, or none),
    but not `4410` (C11b, C14c) nor `4404` (C14b), is a failed attach handled the same way, after the
    client's documented back-off and inside `E`; C6 does not apply to it.
    If the mint fails with a network error, an empty or unreadable answer, a `5xx` or a `429`, the
    client waits its documented back-off and mints again, inside `E` and, while `replacing`, inside
    `R`. Any other failure that is not a `409` (for example `404`: the session is gone or is not the
    caller's) ends the recovery at once, with no retry; whether the client then shows the session as
    ended or as failed is its own choice; a `401` that the client's own credential refresh cures is not a failure of the mint
    (C17c; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*; the two mint-failure sentences as corrected: *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*).
    On any other current socket, `4401` or such a close follows §Signaling loss unchanged. On `409`
    or `bye`, if `replacing`, the client performs C11b's cleanup: abandon the handshake in use (its
    socket if it opens is retired under §0: close it and send nothing), discard any token, pending
    mint result and held C17b frames, set `replacing := false`, and close the retired and the
    rebuild's peer connections (C14b).
  - If the client is taken over on its current socket while an episode runs and not `replacing` (a
    `taken_over` error, or a close `4410`), the episode ends as C14b: no failure is reported, no
    further attempt is made, any retired video peer connection closes, and any handshake in use
    (such as an in-progress signaling re-attach) is abandoned (its socket if it opens is retired
    under §0: close it and send nothing) (C14c).
  - If a `taken_over` error arrives while not `replacing` on a socket of this client that is not
    current — any retired socket (§0: retired at C6 or C7, or an abandoned handshake, including
    during a retried attach after C17 under C14b/C17c), including after C17 before R1 (§2.2) —
    then if it is a stale `taken_over` (§0 — a rebuild whose C17 came after that socket was
    retired or abandoned, or that retried its attach under C14b/C17c on a socket opened after it
    was retired or abandoned, or whose attach retry after C17 abandoned it, already answered as a
    new peer, unless the host refused the last answer that rebuild's video peer connection wrote
    (`takeover_rate_limited` for `"video"`, amendment 42 — arriving on the socket that answer was
    written on, for the last video answer written on that socket before the refusal arrived, §0)
    before the `taken_over` arrived), it is dropped (C11): that rebuild's answer is applied, or in
    flight to the host, and acting on it would leave nobody holding the session. The client keeps
    that fact until first media on a rebuild's video peer connection (applied) or a
    `takeover_rate_limited` for `"video"` revives it under §0 (the last video answer of every
    rebuild that counts for it refused on the socket that answer was written on, for the last video
    answer written there before the refusal arrived, with none written since — acting under C14d,
    or C11b while a later rebuild is `replacing`; §0).
    Otherwise (a not-stale or revived `taken_over`), the client was taken
    over (a `taken_over` is never its own displacement): if an episode runs, it ends as C14c and
    also closes the current socket and the current peer connections (after C17, the rebuild's)
    without sending on them, and abandons any handshake in use; otherwise the base rule (amendment
    54) applies and any handshake in use is abandoned. Pending work, any token and any pending mint
    result are dropped, and the client MUST NOT reconnect (C14d).
- **A takeover hold** (C16). An actionable report does not wait out a `takeover_rate_limited`
  hold. If the rebuild's answer is refused, amendments 27, 42 and 54 apply, inside `E`.
- **A replacement socket that does not renegotiate** (C6, C15, row A5). Such a socket is not
  bound, because no answer was applied on it. Amendment 110's own detection is the normative way
  for that client to learn of a failure. A client that had a media recovery in flight sends one
  `restart_ice` (§Signaling loss). If its answer is applied, the new socket is bound.

### Every actor

- **New host → client types** follow `signaling.md` §Messages: a host sends such a type only to
  the current attachment whose applied answer declared it, under rows H1–H5 and R2–R6.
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

## 5. Appendix A: traces for actor × scenario

New control plane and new host. Steps run in order: **h** is the host, **r** the relay, **c** the
client. `C` is the host's control-plane connection. Every legacy client sends no `accepts`. A
legacy native client ends its session on an unknown type; a legacy web client ignores one.

| # | Scenario | Client | Trace | Inv. |
|---|---|---|---|---|
| A1 | First attach. The first offer is written before the client's first request is read. | declaring | h G0, O1 (first offer, unasked) · r R4 (buffered) · c opens `S` · r R1 (mint `A`, flush, `awaiting`) · c C3, if it requests on open · r R8 drops it · c C5, C1, C2 · r R7 (`A`) · h O4, H1 (`bind (A, C)`), H13, H6. Later: h H4, D1, H5 · r R5 · c C7. | I1, I2 |
| A2 | First attach. The client's request reaches the host before the first offer leaves. | declaring | c opens `S` · r R1 (nothing buffered) · c C3 · r R9 · h G2 (absorbed) · h G0, O1 · r R3 · c C5, C1, C2 · r R7 · h H1, H13, H6. | I1, I2 |
| A3 | First attach, either ordering. | legacy web, legacy native | As A1 or A2 up to the answer, then h H2. Later h H4: H5 fails, nothing is sent. c: its own detection. | I1 |
| A4 | Same-peer re-attach with renegotiation (a media recovery in flight). | declaring | c: old socket `A` closes · c C6 (`restart := idle`; `S := B`) · r R1 (mint `B`, `A` displaced) · c C3 · r R8 or R9. If R8 suppresses the request, the offer already written to the socket serves it. Continue at C1 and C2 without a host G row for that request. If R9 forwards the request, follow the applicable G row. (Here: h G1, G3 or G5 · r R3 · c C5, C1, C2.) Then r R7 (`B`) · h O4, H1 (`bind (B, C)` on `T`: same peer, applied). If the host recorded `dtls_before_failed` at `T`'s failure (H4): H5 at once · r R5 · c C7, the one rebuild. A report to `A` written earlier was dropped by R6, or lost on the dying socket before the client acted on it; one it did act on retired `P` (C7), so `P` never answers on `B`. | I2, I3 |
| A5 | Same-peer re-attach without renegotiation. | declaring | c C6, no request · r R1 (`B`) · no answer on `B`, so no R7 · h: `bind` stays `(A, C)` · h H4, H5 to `A` · r R6 (`A` is not current) · c C15 decides. | I1, I3, I4 |
| A6 | Same-peer re-attach, either kind. | legacy web, legacy native | h H2 earlier: never bound. Nothing new. | I1 |
| A7 | Takeover by another peer after DTLS (amendment 27). | taker `X` declaring; displaced `W` declaring | `X` opens `B` · r R1 (`A` displaced: `4410` to `W`, which ends) · `X` C3 · r R8 or R9. If R8 suppresses the request, the offer already written to the socket serves it. Continue at C1 and C2 without a host G row for that request. If R9 forwards the request, follow the applicable G row. (Here: h G1, G3 or G5 · r R3 · `X` C5, C1, C2.) Then r R7 (`B`) · h O4: a new peer (DTLS started on `T`, another ufrag) · H3, H8 (`T` retired with `bind (A, C)` and any unwritten report), O2 · h G0, O1 for `T'` (amendment 27's further offer) · r R3 · `X` C1, C2 · r R7 (`B`) · h O4, H1 (`bind (B, C)` on `T'`), H13 (per transport: `T'` re-selects `X`), H6. | I1, I2, I4 |
| A8 | Takeover by another peer after DTLS. | legacy taker | As A7 to `T'`, then h H2. | I1 |
| A9 | Takeover in place before DTLS starts on `T` (amendment 27, same certificate). | taker declaring or legacy | `X` opens `B` · r R1 (`A` displaced) · `X` C3 · r R9 · h G1 or G5 · `X` answers `T`'s offer · h O4: same fingerprint, no DTLS on `T`, another ufrag, so amendment 27's late answer · H3, G8, O1 (`T` offers again) · `X` C1, C2 · h H1 (`B`) for a declaring `X`, H2 for a legacy one. Until then `bind` stays `(A, C)`, and any report to it is dropped by R6 (`A` displaced). | I1, I4 |
| A10 | Rebuild after failure. | declaring, bound `(A, C)` on `T` | h H4, D1, H5 · r R5 · c C7, C12b (`P1`, `A` retired; `W` cleared; any signaling re-attach under way, and any earlier rebuild's retried attach still in its back-off, mint or handshake under C14b/C17c, abandoned — its socket if it opens is retired under §0/C11, its `4410`, `4404`, `4401` and any other close dropped by C11, its `taken_over` handled by C11b or C14d unless stale under §0; episode starts with `E`; `P1` kept open under C7, C11 applies to `P1`) · c mints (a `4410` on `A` before the first replacement WebSocket handshake of this rebuild starts ends the rebuild under C11b, discards the token, ends the episode without failure as for C14b and closes `P1`), starts the first replacement WebSocket handshake for `B` (if `R` passes before C17, C17d abandons this rebuild: `B` is retired under §0, its token, pending mint result and held C17b frames are discarded, and another rebuild may be chosen while `E` runs; `A` stays the socket this rebuild retired for C11b; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*) (once that first handshake has started, `A`'s `4410` is dropped by C11; a `taken_over` error on **any** retired socket (§0) before C17 that is not stale, a dropped `taken_over` revived under §0 while `replacing`, or a `taken_over` error or close `4410` on `B` before C17, ends the rebuild under C11b, abandoning any replacement handshake, discarding held C17b frames, ending the episode without failure as for C14b and closing `P1`, while a stale `taken_over` is dropped by C11; a `4404`, `4401` or any other close on `A` or on an abandoned socket is dropped by C11, while a `4404` or `4401` on `B`, or another close C17c names (after the back-off; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*), goes to the mint first under C14b/C17c — `409` ends normally with `replacing` cleanup, while a successful mint before C17 retries the rebuild handshake; if `E` passes while `replacing`, C14 performs C11b's cleanup so C17 cannot fire) · r R1 (`B`) is unordered with `B`'s `open` and C17 (§2.2 — R1 may run before `B`'s `open`, between `open` and C17, or after C17; the relay reads no client frame from `B` before R1, R1b; until R1, `A` stays current at the relay: `4410`, `4404`, `4401` or any other close on `A` after C17 is dropped by C11, `bye` on `A` ends normally under C14b, and a `taken_over` on `A` or any older retired socket after C17 fires C14d if not stale or if revived under §0, or is dropped by C11 if stale under §0, see A13b–A13h; once R1 runs, `A` is displaced and its `4410` is dropped by C11; any non-terminal host frame arriving on `B` between `open` and C17 is held under C17b) · `B` opens and `P2` exists → c C17 (`replacing := false`; `B` and `P2` current; held C17b frames delivered in order; `P2`'s silence clock and attempt ladder start now, even without an offer or media, and MUST NOT be spent or fire C15 sooner than `R` after C17 — a C15 condition met earlier, such as C15's browser condition, is acted on at `C17 + R` if it still holds; `E` unchanged; a `4404` or `4401`, or another close C17c names, on `B` after C17 before any frame arrived on `B` goes to the mint first under C14b/C17c, and if the mint succeeds, the rebuild retries its attach with the new token under PeerConnection loss, keeping its peer connections — not a further rebuild under I2, not an in-place C6 re-attach, sending its first `restart_ice` under C3 for each `pc` with no offer yet, and its socket counts as the rebuild's own socket for C14b and C17c until a frame arrives on it and is current from its `open` as at C17) · c C3 for each `pc` without a held offer (waiting unread on `B` until R1 if R1 has not yet run, R1b) · r R8 or R9. If R8 suppresses the request, the offer already written to the socket serves it. Continue at C1 and C2 without a host G row for that request. If R9 forwards the request, follow the applicable G row. (Here: h G1, G3 or G5 with H7: no report · r R3 · c C5, C1, C2.) Sending `P2`'s answer at C2 does not permit closing `P1` (C7) · r R7 (`B`) · h O4: a new peer (DTLS was established on `T`) · H3, H8, O2 · h G0, O1 for `T'` · r R3 · c C1, C2 · r R7 (`B`) · h O4, H1 (`B` on `T'`), H13 (per transport: `T'` re-selects the owner on its first applied answer not refusing video), H6, D3 when `T'` is routed (under its transport class, D3) · c C13 when replacement video arrives on `P2` with `dtls(P2)` (`P1` may now close, C7). A report reaching `B` before `dtls(P2)`: C10. A takeover on `B` after C17 while the episode runs ends the episode under C14c and closes `P1` (C7). If the ladder started at C17 is spent without C13 (not sooner than `R` after C17), C15 retries within `E` while `P1` stays open (C7). Bounded on the client by `E` (C14) and on the host by whichever ends first: D4, or amendment 92's grace (D6) if the host saw `P1`'s association end. | I2, I3, I4 |
| A11 | Rebuild after failure. | legacy web, legacy native | h H4 (H5 fails: no binding), D1 · c: its own amendment 110 detection, then a rebuild as A10 without reports · h D3 when routed. If it never rebuilds, D4, or amendment 92 if the host sees the association end. | I1, I3 |
| A12 | WebTransport with an idle tail. | any | WebTransport is the media owner, with no WebRTC selection · h G0 (tail offer) · r R4 (buffered; no socket) · the tail's ICE fails · h D5; H5 fails (not the selected owner, no binding). | I1, I4 |
| A13 | WebTransport takes the media from a bound WebRTC client. | declaring on `A` | h H9 (selection cleared, bindings and unwritten reports gone), D3 · h `error taken_over` · r R3 to `A`, then closes `A` `4410` · c: taken over — if `A` is current: C14c if an episode runs (episode ends as C14b, any retired video peer connection closes, and any handshake in use is abandoned), otherwise base rule (amendment 54); if `replacing` before C17 (`A` is any retired socket, §0): C11b if not stale or if revived under §0 (abandons handshake, discards held C17b frames, ends episode as C14b, closes retired video peer connection; A13g), or C11 if stale (§0; A13e); if not `replacing` and `A` is not current (any retired socket, §0 — whether R1 for the newer socket ran before `open` or after C17, §2.2): `A`'s `4410` is dropped by C11, and `A`'s `taken_over` fires C14d if not stale or if revived under §0 (if an episode runs: as C14c, also closing the current socket and current peer connections without sending and abandoning any handshake in use; otherwise base rule and abandon any handshake in use; MUST NOT reconnect; A13c, A13g), or is dropped by C11 if stale (§0; A13b, A13d, A13f). Later tail failures: D5. | I1, I2 |
| A13b | Stale `taken_over` on a retired socket after the rebuild answered and retook the media. | declaring, rebuilding from `A` to `B` | Old socket `A` is current at the relay (rebuild chose `B`: C7 retired `A` and `P1`, `B` opened and `P2` became current at C17, R1(`B`) has not yet run; §2.2) · WebTransport client `Y` takes the media: h H9 (selection cleared, bindings gone), D3 · h `error taken_over` · r R3 writes `taken_over` to `A` (still registered at the relay), then closes `A` `4410` (amendment 54; R12); `A`'s TCP is slow so `taken_over` is delayed in flight · host frames meanwhile R4 · r R1(`B`) registers `B` and flushes · c C3 on `B` (if sent before R1, held unread on `B` by R1b until R1) · r R8 or R9 → offer on `B` · c C1, C2 writes `P2`'s answer on `B` · r R7(`B`) · h O4, H3, H8, O2, G0, O1 (`T'` replaces `T`) · r R3 · c C1, C2 writes answer to `T'` on `B` · r R7(`B`) · h O4, H1(`B` on `T'`), H13 (first applied answer on `T'` selects `P2` and displaces `Y` under `transport-webtransport.md` §Takeover: `Y` gets `bye taken_over` + `4410` and MUST NOT reconnect) · delayed `taken_over` now arrives on retired socket `A`: because the relay wrote it before rebuild `P2`, as a new peer, had its answer applied on `T'` and took the media back, it is a stale `taken_over` (§0); C14d drops it under C11 so nobody is left holding an orphaned session · h H6, D3 when `T'` is routed · c C13 ends the episode and closes `P1`. *(Had it arrived before any peer connection of the rebuild wrote an answer (while `replacing` before C17, or after C17 before `P2`'s first answer), it would not be stale, and C11b or C14d would have ended the rebuild or session so `Y` kept the media. Once `P2` has written an answer, it is stale even while that answer is in flight (§0).)* | I1, I2 |
| A13c | Same-peer re-attach, then a real takeover on an abandoned re-attach socket: NOT stale, must not be dropped. | declaring on `A`/`P1`/`T` | `A` closes · c starts C6 re-attach `B1`, abandons `B1` (§0: `B1` is retired) and starts C6 re-attach `B2` · relay accepts `B1` late: R1(`B1`) · WebTransport client `Y` takes the media: h H9, D3 · r writes `taken_over` to `B1`, then closes `B1` `4410` (amendment 54; R12); `B1`'s `taken_over` is delayed · r R1(`B2`); `B2` opens and is current (C6, same peer `P1`) · video stops (`Y` has the media), so an episode starts: C3 on `B2` → offer for `T` → c C1, C2 answers on `B2` · r R7(`B2`) · h O4, H1 (same-peer answer on `T`; H13 does NOT fire because it is not `T`'s first answer, and `transport-webtransport.md` §Takeover lets only a new peer displace WebTransport: `Y` keeps the media) · `B1`'s late `taken_over` arrives: because `B2`'s answer was a same-peer answer (C6), not a rebuild as a new peer, it NEVER makes `taken_over` stale (§0); C14d acts — closes `B2` and `P1`, abandons any handshake in use, MUST NOT reconnect, so `Y` keeps the media (dropping it would have left `P1` without video until C15 rebuilt and displaced `Y`). | I1, I2 |
| A13d | Rebuild retakes the media, its socket later re-attaches (C6 with no answer), then a late `taken_over` arrives from the old socket: stale and dropped. | declaring, rebuilding from `A` to `B`, then C6 to `B'` | During an outage, `Y` takes the media (h H9, D3) while `A` is still registered at the relay: `taken_over` and `4410` sit in `A`'s stalled TCP send queue · rebuild: c C15 (as C7) retires `A` and `P1`: no report reaches the client, because H9 cleared the binding (H5) · opens `B` with `P2` (C17), r R1(`B`) · `P2` answers `T`'s offer (H3, H8 → `T'`), then answers `T'`'s offer (h H1, H13 displaces `Y`, which gets `bye taken_over` + `4410` and MUST NOT reconnect) · h H6, D3 · c C13 (`P1` closes) · `B` drops, so c runs C6 to `B'` with no answer (A5: media intact) · `A`'s TCP retransmit now delivers `taken_over`: because the relay wrote it before rebuild `P2`, as a new peer, had its answer applied and took the media back, it is a stale `taken_over` (§0) even though no answer was sent on `B'`; C14d drops it under C11 so c keeps the session and nobody is left holding an orphaned session. | I1, I2 |
| A13e | Second rebuild receives a late `taken_over` from the first rebuild's old socket after rebuild #1 retook the media: stale and dropped. | declaring, rebuild #1 (`A`→`B`/`P2`), then rebuild #2 (`B`→`B2`/`P3`) | Steps 1–2 as A13d: `Y` took the media while `A` was registered (`taken_over` delayed on `A`), and rebuild #1 (`B`/`P2`), as a new peer, had its answer applied on `T'` and took the media back (H13 displaced `Y`, MUST NOT reconnect; `dtls(P2)` established) · `T'` fails: h H4, H5 to `B` → c C7 starts rebuild #2 (`replacing := true`, `B` and `P2` retired; or C15 starts rebuild #2 after `P2`'s answer on `T'` was applied) · before rebuild #2's C17, `A`'s delayed `taken_over` arrives: because the relay wrote it before rebuild #1 (`P2`), as a new peer, had its answer applied and took the media back, it is a stale `taken_over` (§0) and is dropped in any state (C11, not C11b), so rebuild #2 continues and nobody is left holding an orphaned session. *(Contrast: if rebuild #1's peer connections never wrote an answer — neither after C17 nor after a retried attach (C14b, C17c) on a socket opened after `A` was retired or abandoned — or if the host refused the last answer rebuild #1's video peer connection wrote (`takeover_rate_limited` for `"video"`, amendment 42 — arriving on the socket that answer was written on, for the last video answer written on that socket before the refusal arrived, §0; kept under C11 if it arrives on retired `B`) before `A`'s `taken_over` arrived, then `A`'s `taken_over` is not stale and C11b ends rebuild #2 so `Y` keeps the media; if that refusal arrives on the socket that answer was written on after `A`'s `taken_over` was dropped as stale and rebuild #2 has written no answer (so every rebuild that counts for it had its last video answer refused, with none written since), §0 revives the dropped `taken_over` and C11b ends rebuild #2, A13g.)* | I1, I2 |
| A13f | Rebuild retries its attach after C17, abandons a stalled retry socket `B1`, opens `B2`, and receives a late `taken_over` on `B1`: stale and dropped. | declaring, rebuilding `A`→`B`→retried attach (`B1` abandoned, `B2` current) | Either order of R1 and `open`. X streams on `A`/`P1`/`T`; `T` fails (h H4, H5 · r R5 · c C7 retires `A` and `P1`) · `B` opens and `P2` exists (C17); `B`'s token consume stalls and `B` closes `4404` before any frame · C14b mints and the rebuild retries its attach · retry handshake `B1` stalls; c abandons `B1` (§0: `B1` is retired) and starts `B2` (bounded retry, C12b) · relay accepts `B1` late: R1(`B1`) displaces `A` (`A`'s `4410` dropped by C11) · WebTransport client `Y` takes the media (h H9, D3); relay writes `taken_over` to `B1`, then `4410` (delivery on `B1` delayed, as A13c) · R1(`B2`); `B2` opens and is current (C14b) · `P2` answers `T` (h O4, H3, H8, O2, G0, O1 for `T'`), then writes its answer to `T'` on `B2` (C2) · `B1`'s `taken_over` arrives: rebuild #1's C17 preceded `B1`'s abandonment, but rebuild #1 retried its attach (C14b) on `B2`, opened after `B1` was abandoned (and its attach retry abandoned `B1`), and `P2` wrote an answer with no refusal of its last video answer, so by §0 the `taken_over` is stale; C14d drops it under C11 (keeping the fact until first media or a revive under §0) · host applies `P2`'s `T'` answer: H1, H13 displaces `Y` (`bye taken_over` + `4410`, MUST NOT reconnect), H6, D3 · c C13 clears the kept fact and closes `P1`: X holds the session (neither peer is stranded). | I1, I2 |
| A13g | Dropped stale `taken_over` revived when the host refuses the rebuild's last video answer after the `taken_over` arrived. | declaring, rebuilding from `A` to `B`/`P2` | Either order of R1(`B`) and `open`. The video `pc` is past amendment 27's bound (6 replacements in 60 s) · X's rebuild runs: C7 retires `A` and `P1`; WebTransport client `Y` takes the media (h H9, D3) while `A` is still registered, so the relay writes `taken_over` to `A` (`A`'s TCP delays it) · `B` opens and `P2` exists (C17), r R1(`B`) · `P2`'s video peer connection writes its new-peer answer to `T`'s offer on `B` (C2) · host refuses it with `takeover_rate_limited` for `"video"` (H3, amendment 42): nothing is replaced and `Y` keeps the media · before the refusal reaches X, `A`'s delayed `taken_over` arrives: because `P2` wrote an answer and no refusal arrived before it, §0 treats it as stale; C14d drops it under C11 and X keeps the fact that it dropped a `taken_over` as stale · the `takeover_rate_limited` refusal for `"video"` arrives on `B` (amendment 42's `error`, read on the current socket; §0, C14d): `P2`'s video peer connection has written no later answer (and no media arrived on `P2`), so §0 revives the dropped `taken_over` and C14d acts on it as not stale — closes `B` and `P2` without sending, abandons any handshake in use, ends the episode without failure (closing `P1`), and X MUST NOT reconnect · `Y` keeps the media (X's C17 ladder cannot keep retrying until the 60 s window clears and displace `Y`). *(Variant: if C15 already started rebuild #2 before the refusal arrived on retired socket `B` and rebuild #2 has written no answer yet, C11 exempts the refusal on `B` (§0), §0 revives the dropped `taken_over` because rebuild #1 is the only rebuild that counts for it and wrote an answer, and C11b ends rebuild #2 while `replacing` — or C14d after rebuild #2's C17 before `P3` writes — so `Y` keeps the media; on rebuild #2's socket (R3) the refusal counts for no answer, and the `taken_over` stays dropped, §0.)* | I1, I2 |
| A13h | Earlier rebuild applied without media (displacing `Y`), then a later rebuild's answer is refused: no revive, and X holds. | declaring, rebuild #1 (`A`→`B`/`P2`), then rebuild #2 (`B`→`B'`/`P3`) | Either order of R1 and `open`. The video `pc` is near amendment 27's bound · X streams on `A`/`P1`/`T`; `T` fails (h H4, H5 · r R5 · c C7 retires `A` and `P1`) · WebTransport client `Y` takes the media (h H9, D3) while `A` is still registered, so the relay writes `taken_over` to `A` (`A`'s TCP delays it) · rebuild #1: `B` opens and `P2` exists (C17), r R1(`B`), `P2` answers `T` (h O4, H3, H8, O2, G0, O1 for `T'`), then writes its answer to `T'` on `B` (C2) · `A`'s delayed `taken_over` arrives: because `P2` wrote an answer and nothing refused it, §0 treats it as stale; C14d drops it under C11 and X keeps that fact · host applies `P2`'s `T'` answer: H1, H13 displaces `Y` (`bye taken_over` + `4410`, MUST NOT reconnect) · `T'`'s own transport fails before any media reaches `P2` (the kept fact is never cleared) · after `R`, C15 starts rebuild #2 (I2's one more), retiring `B` and `P2` · `B'` opens and `P3` exists (C17), r R1(`B'`), `P3` writes its new-peer answer (a new peer: its DTLS fingerprint differs from `P2`'s, amendment 27) to `T'`'s offer on `B'` (C2) · host refuses `P3`'s answer with `takeover_rate_limited` for `"video"` (H3, amendment 42; past the bound) · the refusal arrives on `B'`: under §0 it counts only for `P3`'s answer (the last video answer written on `B'` before it arrived), not for `P2`'s answer written on `B`; rebuild #1 also counted for `A`'s `taken_over` and wrote an answer that was never refused, so §0 does **not** revive the dropped `taken_over` (requiring every such rebuild's last video answer to be refused; and if `A`'s `taken_over` arrives after this refusal, it is still stale for the same reason) · X stays in rebuild #2 (C16), retries after the bound window clears within `E`, and `P3` takes over `T'` and X keeps the session (reviving would have ended X after `Y` was already displaced at H13, leaving nobody holding the session). | I1, I2 |
| A14 | The WebTransport client that is the media owner closes; the tail is unowned. | any | h H14 (nothing selected) · a tail failure before any WebRTC answer is applied: D5. No report, no deadline. | I1 |
| A14b | A WebTransport client that never took the media closes while a WebRTC peer owns it. | any | h H13 earlier (WebRTC peer selected) · a WebTransport `hello` refused under `transport-webtransport.md` §Takeover's bound, or a connect abandoned · no H9 and no `taken_over` is sent (so neither C11b, C14c nor C14d fires, even if the WebRTC client is in a rebuild with `A` still registered before R1, §2.2) · it closes: H14 does not apply, the selection stands · a later ICE failure of the owner's video transport: H4, D1, H5 as A10. | I1 |
| A15 | WebTransport after fallback, onto a fresh tail (never negotiated). | declaring | c closes WebTransport (`transport-webtransport.md` §Falling back) · h H14 if WebTransport was the media owner; a fresh tail has no WebRTC selection either way · c opens `F` · r R1 (flushes the buffered tail offer if buffered: `awaiting`) · c C3 · r R8 or R9. If R8 suppresses the request, the offer already written to the socket serves it. Continue at C1 and C2 without a host G row for that request. If R9 forwards the request, follow the applicable G row. (Here: h G2 then G0, O1, or h G1, G3 or G5 · r R3 · c C5, C1, C2.) Then r R7 (`F`) · h O4, H1 on the tail (its first answer, applied), H13 · then as A1. | I1, I2 |
| A16 | WebTransport after fallback, onto a tail that had a WebRTC peer before WebTransport took over. | declaring | As A15 up to the answer · h O4: a new peer · H3, H8, O2 · h G0, O1 for `T'` · c C1, C2 · h H1 on `T'`, H13. | I1, I2 |
| A17 | WebTransport after fallback. | legacy web, legacy native | As A15 or A16, then h H2. Never bound. | I1 |
| A18 | Audio-only failure. | declaring | h H4 on the audio transport, D7 (no deadline), H5 · r R5 · c C8, C12b (`W` = 10 s; episode starts with `E`; no more audio `restart_ice`) · video media keeps arriving on `P1`, so C13 waits while `W` is set and stops the video ladder · c C9 at the documented input-idle threshold or at `W` · as C7: `P1` and `S` retired, `W` cleared; `P1` stays open until replacement video is received on the current peer connection, or the recovery episode terminates (C13, C14, C14b, C14c, C14d, or C15b), or the rebuild ends under C11b (C11 applies to `P1`) · c mints, starts replacement handshake for `B`; r R1 (`B`) is unordered with `B`'s `open` and C17 (§2.2, R1b — `taken_over` on retired `S` fires C11b before C17 if not stale, C14d after C17 if not stale, or C11 in any state if stale under §0; any non-terminal host frame on `B` between `open` and C17 is held under C17b) · `B` opens and `P2` exists → c C17 (`P2` current; held C17b frames delivered; `P2`'s silence clock and attempt ladder start at C17 and MUST NOT fire C15 sooner than `R` after C17; `E` unchanged) · c C3 · r R8 or R9 (if R8, the written offer serves it via C1, C2 without a host G row; if R9, h G1, G3 or G5 · r R3 · c C5, C1, C2) · r R7 (`B`) · h O4, H3, H8, O2, G0, O1 (`T'` replaces `T` under amendment 27) · r R3 · c C1, C2 · r R7 (`B`) · h O4, H1, H13, H6 · c C13 on `P2` (replacement video arrives with `dtls(P2)`: episode ends, `P1` may close). *Variant:* Also drop the first replacement video answer after R7. The old video peer remains open, and the client retries under C17 and C15 (not sooner than `R` after C17) within `E` without starting amendment 92's grace by closing it. A `"video"` report or C15 during the wait → C7, which clears `W`: one rebuild. | I2 |
| A19 | Audio-only failure. | legacy web, legacy native | h H4: H5 fails; D7. The session runs without audio, as before this amendment. | I1 |
| A20 | An audio report arrives late in a running video episode: the path C12b's floor on `E` is built for. `D` and `R` are as defined in C12b (`D` measured from C17 ≥ `R`, and `R` includes choosing the rebuild through C17 with its bounded attach-handshake retries); times count from the episode's start. *(Informative: for the web client, the lab measured `D` **on the original peer** — clean media cut, `restart_ice` pending, until `connectionState` `failed` — at 15–17.5 s, median 17.3 s. `D` from C17 on a replacement peer that never connects was not measured; a client must not size `E` from the original-peer measurement for a replacement peer, and documents the larger of the two.)* | declaring | The audio path drops first: no episode, since audio neither starts nor ends one · the video path drops: c episode starts at 0, setting `E` under C12b · h audio transport's ICE fails: H4, D7, H5 · r R5 · c C8 before `D` (C15 has not fired): `W` set, no more audio `restart_ice` · video returns on `P1` before `D`: C13 cannot end the episode while `W` is set, and stops the video ladder · c C9 at `W` at the latest, so before `D` + 10 s: as C7, `P1` and `S` retired, `W` cleared, `P1` kept open (C11 applies to `P1`) · c mints, starts replacement handshake for `B`; r R1 (`B`) is unordered with `B`'s `open` and C17 (§2.2; any non-terminal host frame on `B` between `open` and C17 is held under C17b) · `B` opens and `P2` exists → c C17 within `R` of C9 (this trace takes an attach that succeeds within `R`; otherwise C17d abandons that rebuild, another may be chosen, and `E` ends the episode however many are abandoned; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*; `P2` current; `P2`'s silence clock and attempt ladder start at C17 and MUST NOT fire C15 sooner than `R` after C17; `E` unchanged) · c C3 · r R8 or R9 (if R8, C1, C2 without a host G row; if R9, h G1, G3 or G5 · r R3 · c C5, C1, C2) · r R7 · h O4, H3, H8, O2, G0, O1 (`T'` replaces `T`) · r R3 · c C1, C2 · r R7 · h O4, H1, H13, H6 · c C13 on `P2` before `D` + 10 s + `R`, strictly inside `E` (C12b; `P1` may now close, C7). *Variant:* Also drop the first replacement video answer after R7. The old video peer remains open, and the client retries under C17 and C15 within `E` without starting amendment 92's grace by closing it. With that loss (or another single message lost inside the rebuild, §6 L1b, L3a–L3c, L4): C17's silence clock and ladder reach C15 on `P2` no sooner than `R` and within `D` of C17 (with `D` ≥ `R`, C12b, and, in this trace, C17 within `R` of C9; *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*), one more rebuild follows (I2; `P1` still open under C7), and C13 arrives on `P3` before 2`D` + 10 s + 2`R`, strictly inside `E` (C12b). | I2, I3 |
| A21 | An abandoned handshake the relay accepts late. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* | any, on `B1` then `B2` | c mints `t1`, starts `B1` · its consume stalls · c abandons `B1` (retired, §0), mints `t2` (requested after `t1` was answered, so later), starts `B2` · r R1(`B2`): current, and it gets any buffered frames · r accepts `B1`: `B2`'s token is later, so R1c: `B1` is closed `4410`, `B2` is untouched · c drops that `4410` (C11). In the other order, r R1(`B1`), then R1(`B2`) displaces `B1`: the same end. If instead another client `X` minted `t3` after `t2` and registered first, r R1c refuses `B2`, which c still uses: taken over (C11b, C14c or the base rule). | I2, I4 |

## 6. Appendix B: version mixes and lost messages

| # | Control plane | Host | Client | Trace | Inv. |
|---|---|---|---|---|---|
| B1 | old | old | any | Nothing of this amendment exists. Amendment 110 alone. | I1, I3 |
| B2 | old | new | declaring | No envelope is stamped, so every applied answer → H2 and no report is ever sent. `offer_seq` is relayed verbatim and echoed (O1, O4). | I1, I3 |
| B3 | old | new | legacy | As B2. The legacy client ignores `offer_seq`. | I1 |
| B4 | new | old | declaring | R7 stamps. The old host ignores `attachment_id` and `accepts`, and sends no report and no `offer_seq`. The client relies on C15. R8 is unchanged from today. | I1, I3 |
| B5 | new | old | legacy | Nothing new reaches anyone. | I1 |
| B6 | new | new | declaring | §5 declaring rows. | I1–I4 |
| B7 | new | new | legacy | §5 legacy rows: H2, never bound. | I1 |
| B8 | live downgrade, new → old | new | any | The host's connection ends: H11 drops every binding and every report not yet written, including one queued at the moment of disconnect. An answer whose apply completes after that is not applied (§0). Then as B2. | I1 |
| B9 | live upgrade, old → new | new | declaring | H11 (nothing bound). New sockets get ids. A client that re-attached without renegotiating stays unbound (A5). | I1, I3 |
| B10 | same version; the host's connection blips | new | declaring | H11 drops every binding and every unwritten report. The client's socket stays open and current with the same id (R13 closes it only if it sends while the host is away). A failure after the reconnect sends no report until that connection carries a fresh stamped answer that the host applies (H1). Without one, the client relies on C15. | I1, I3 |
| B11 | new | live downgrade, new → old (a process restart) | any | The agent process restarts, and that ends its sessions: nothing carries over. Then B4 or B5. | I1 |
| B12 | new | new | live downgrade (a reload into an older client) | A new peer on a new socket. After DTLS on `T`: H3, H8, then H2 on `T'`. Before DTLS: the in-place path (A9), then H2. After the session ended: `4404`, or `409` on the mint. Never bound. | I1 |
| B13 | any | any | declaring, from before the C17d erratum | It chooses no other rebuild after `R`, so it stops recovering earlier, never later than `E`. No message, field or close code differs, and no host or control-plane change goes with the erratum. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | I1–I3 |
| B14 | old | any | declaring | A mint for an ended session answers `409` with the code `conflict`, not `session_not_reconnectable`. The client treats any `409` from the signaling-token mint as C14b, whatever its code. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | I3 |
| B15 | any | any | declaring, from before the C17c erratum on other closes | After a close other than `4401`, `4404` or `4410` of its rebuild's own socket after C17 before any frame arrived on it, it re-attaches in place (C6), where §Signaling loss does not always let it ask for the offer it never had; it recovers only as far as C17's ladder and C15 take it inside `E`. No message, field or close code differs, and no host or control-plane change goes with the erratum. *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)* | I1–I3 |
| B16 | from before amendment 133 | any | any | R1c does not exist: every accepted socket registers, and the last to register wins. A late-accepted abandoned handshake can still end the live client (§3 "The gap"). *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* | I1–I4 |
| B17 | new | any | from before amendment 133 | It handles `4410` as before: dropped on a socket it abandoned, a takeover on one it uses. A client that ends its session on a `4410` for a socket it abandoned did so before too, whenever its own later attach displaced that socket. *(Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100)* | I1–I4 |

| # | Lost message | Where it was lost | States after | Fallback, compared with amendment 110 | Inv. |
|---|---|---|---|---|---|
| L1a | The declaring `answer` | Client → relay (the socket dies) | r: `awaiting` stays set until R12. h: if to a restart offer, the gate stays `asked` until G7. c: `idle` (C2 wrote it); if inside a rebuild after C17, the retired video peer stays open (C7). | After the socket dies, C6 installs a new socket before C3 sends again. R12 cleared the dead socket's `awaiting`; on the new socket, R8 (if R1 flushed an offer) or R9 and the applicable G row leads to C1, C2, R7 and H1; otherwise C17's silence clock and ladder (in a rebuild) or amendment 110's detection reach C15 within `E` (I3). | I3 |
| L1b | The declaring `answer` | Relay → host (the connection ends) | r: `awaiting` false (R7). h: not applied; H11. c: `idle` (C2); if inside a rebuild after C17, the retired video peer stays open (C7). | On a shared path: the next C3 · R9 (or R13 `4500` → C6 if the host is still away) · h G1 or G5 · r R3 · c C5, C1, C2 · r R7 · h O4, H1 binds again, or C15 fires within `E` (same fallback as amendment 110 within `E`, I3). *Variant:* Also drop the first replacement video answer after R7. The old video peer remains open, and the client retries under C17 and C15 (not sooner than `R` after C17) within `E` without starting amendment 92's grace by closing it. | I3 |
| L2 | `transport_failed` | At the host (H1, H2, H8–H11 discard it), at the relay (R2, R6), on a dying socket, or at the client (C10). | c: not `replacing`. | C15, every branch and retry accounting preserved within `E`: a browser whose C15 browser condition holds rebuilds at once; otherwise the silence bound or spent attempts. Reference: the video-only 4-tuple drop triggers the rebuild no later than amendment 110 (I3). | I3 |
| L3a | `restart_ice` | Client → relay (the socket dies first) | r: nothing (R12 clears the socket). h: nothing. c: `requested` on the dying socket; if in a rebuild after C17, C17's silence clock and ladder run and the retired video peer stays open (C7). | C6 (or C17c) sets `restart := idle` and installs the new socket from its `open` before C3 sends again; while `S` is down, C4b governs attempts. Same fallback as amendment 110 within `E`; in a report-triggered rebuild, loss reaches C17 and C15 within `E` while C7 keeps the retired video peer open (I3). | I3 |
| L3b | `restart_ice` | Relay → host (the host's connection ends after R9) | r: forwarded (R9); later client frames while the host is away get `4500` (R13). h: never saw it (H11). c: `requested`; if in a rebuild after C17, C17's silence clock and ladder run and the retired video peer stays open (C7). | C4 spends attempts while `requested`, and C4l's independent 15 s timer lapses the request (`restart := idle`, no longer pending for C15) without waiting for an attempt to fall due, until C5, C6 (or C17c; e.g. after R13 `4500`) or C15, within `E`. Same fallback as amendment 110 within `E`; in a report-triggered rebuild, C17's ladder reaches C15 within `E` even without media while C7 keeps the retired video peer open (I3). | I3 |
| L3c | `restart_ice` | Dropped by design at R8 | r: `awaiting` false (R8). h: nothing (no G row). c: `requested` until the written offer arrives (C5); if in a rebuild after C17, C17's silence clock and ladder run and the retired video peer stays open (C7). | The written offer serves it: C5, C1, C2, R7, H1 (no host G row for the dropped request). If the client cannot apply or answer it, C2b leaves `idle` and (since R8 already cleared `awaiting`) the next C3 goes through R9; if another offer re-sets `awaiting`, L4(c) applies. Otherwise C4 spends attempts while `requested`, and C4l's independent 15 s timer lapses the request (`restart := idle`, no longer pending for C15) until C5, C6 (or C17c) or C15 within `E` (from C17 in a rebuild, with C7 keeping the retired video peer open). Same fallback as amendment 110 within `E` (I3). | I3 |
| L4 | An `offer` | (a) host → relay (the connection ends); (b) the relay wrote it (R1, R3) but the client never read it (the socket died); (c) the client read it (C1) but cannot apply or answer it (C2b) | (a) h: H11, and if a restart offer, `asked` until G7 or G9; c: `requested` (if C3 sent) or `idle`. (b) r: `awaiting` set until R12; c: `requested` or `idle` until C6 (or C17c). (c) c: `idle` (C2b), with r `awaiting` still set. In a rebuild after C17, C17's silence clock and ladder run and the retired video peer stays open (C7) in all three cases. | (a) G7 after 15 s (or G9); C4 (or C3 if `idle`, via R9/R13 → C6 or C17c) and C4l's independent 15 s timer lapse, then C15 within `E`. (b) C6 (or C17c) sets `idle` and installs a new socket from its `open` before C3 sends again, then R8/R9, or C15 within `E`. (c) The next eligible C3 may be dropped once by R8; after that write c stays `requested` (C4) until C4l's independent 15 s timer lapse (`restart := idle`, no longer pending for C15), C5 or C6, or rebuilds under C15 within `E`. Same fallback as amendment 110 within `E` on shared paths; in a report-triggered rebuild, loss reaches C17 and C15 within `E` while C7 keeps the retired video peer open (I3). | I3 |
| L5a | The stamp on an answer (a relay that strips it) | Relay | h H2: unbound. | C15 within `E`. | I1, I3 |
| L5b | The stamp on a report | Relay | r R2 drops a `transport_failed` without an id. | C15 within `E`. | I1, I3 |
| L6 | Nothing lost: a report, a timer or an answer already queued when retirement begins | — | h: H1, H2 and H8–H11 discard unwritten reports. r: R6's write-time check drops a report queued for a socket displaced before the write. c: C11 drops reports, answers being produced, attempts and timers for retired peer connections; C7 clears `W`. | — | I2 |

## Appendix C: Coverage matrix

*Informative, not normative.* Tables C.1–C.4 map every client state from §2.3 against every socket
kind and every terminal signal (`close 4410`, `taken_over` error, `close 4404`, `bye`, and HTTP
`409 session_not_reconnectable` from `POST /v1/sessions/{id}/signaling-token`), derived from the
ordering in §2.2 (R1 never precedes the start of the client's handshake, and is unordered with the
client's `open` — it can come before `open`, after `open`, or after C17; the relay reads no client
frame from `S` before R1, R1b; every cell below holds under both orders; until R1, the previous
socket stays current at the relay and can still receive host frames, `bye`, `taken_over`, `4404`
and `4410`, including after C17) and RFC 6455 §4 (no WebSocket frame or close code precedes
`open`). Non-terminal host frames arriving on the rebuild's handshake socket between `open` and C17
are covered by C17b; close `4401` or any other close but `4410` and `4404`
*(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
on the rebuild's handshake socket in use (while `replacing`) or on
the rebuild's own socket after C17 before any frame arrived on it is handled as a failed attach of
the rebuild under C17c (dropped by C11 on any retired or abandoned socket, and left to §Signaling
loss unchanged on any other current socket); when the local deadline `E` passes while `replacing`,
C14 clears `replacing` and abandons the handshake so C17 cannot fire. Because the full Cartesian
product has four socket kinds × five signals, it is presented as four tables sharing the same rows.
Every cell of C.1–C.4 names the §2.3 row (or base rule) that handles it, or states why it is unreachable.

Base rules cited below come from `signaling.md` unless noted:
- `4410`: §WebSocket close codes (2026-08-25), amendment 27, §Signaling loss (2026-09-08), amendment 54.
- `taken_over` error: amendment 54 (`signaling.md` §WebTransport sessions; `transport-webtransport.md` §Takeover).
- `4404`: P1-D §WebSocket close codes, amendment 23 (`stopping`), §Signaling loss (2026-09-08).
- `bye`: Phase 0 `signaling.md` §Messages / §WebSocket close codes (unchanged in P1-D).
- `409`: P1-B/P1-D `control-api.md` / `signaling.md` §Mid-session reconnection (`409 session_not_reconnectable`), amendment 27, amendment 92.

### C.1 Retired socket (C6, C7)

Sockets the client retired because it chose a rebuild (C7) or replaced by a signaling re-attach
(C6). Under §0, abandoned handshake sockets are also retired sockets; they are tabulated separately
in C.4 because C11b's `4410` rule distinguishes the socket this rebuild retired from older retired
and abandoned sockets.

| Client state | close `4410` | `taken_over` error | close `4404` | `bye` | `409` (mint) |
|---|---|---|---|---|---|
| `idle` (no episode; not `replacing`, `S` open) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `requested` (no episode; not `replacing`, `S` open) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `answering` (no episode; not `replacing`, `S` open) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `episode runs`, pre-rebuild (not `replacing`, `S` open, `W` not set; `restart` in `idle`/`requested`/`answering`) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `W` set (`episode runs`, not `replacing`, `S` open; C8/C9) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `S` not open / signaling lost (not `replacing`, no episode; C4b/C6) | C11 | C14d if not stale (abandons any re-attach handshake in use; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `S` not open / signaling lost (not `replacing`, `episode runs` — pre-rebuild, `W` set, or after C17; C4b/C6) | C11 | C14d if not stale (abandons any re-attach handshake in use; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13d) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `holding after takeover_rate_limited` (C16; not `replacing`, `S` open) | C11 | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0) | C11: dropped. The end reaches the current socket or the mint (C14b); no state of this row survives the session's end | C14b (exempted by C11; §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `replacing` before the first handshake (`episode runs`) | C11b on the socket this rebuild retired; C11 on any older retired socket (can be this client's own displacement) | C11b if not stale (any retired socket, §0 — including an older retired socket from a prior rebuild or C6 re-attach; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13e) | C11: dropped. The end reaches the rebuild's mint or handshake socket (C14b) | C14b (exempted by C11; performs `replacing` cleanup); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `replacing` after the first handshake started, before C17 (`episode runs`) | C11 (for the socket this rebuild retired, §3 "The gap"; for any older retired socket, can be this client's own displacement) | C11b if not stale (any retired socket, §0, before C17 — including an older retired socket from a prior rebuild or C6 re-attach; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13e) | C11: dropped. The end reaches the handshake socket in use or the mint (C14b) | C14b (exempted by C11; performs `replacing` cleanup); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |
| `after C17` with the episode running (not `replacing`, `S` open, retired video `P1` still open; `restart` in `idle`/`requested`/`answering`) | C11 (§3 The gap: R1 is unordered with `open` and can follow C17, §2.2) | C14d if not stale (or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13b, A13d) | C11: dropped. The end reaches the current socket or the mint (C14b) | C14b (exempted by C11; R1 can follow C17, §2.2); base rule (Phase 0) | unreachable, because `409` is an HTTP mint response, not a WebSocket event on a socket |

*Note (second-rebuild case — two retired sockets, one still registered or with a late frame in
flight).* Suppose rebuild #1 retired socket `A` and opened `B` (C17), and later rebuild #2 starts
(C7 or C15 retires `B`, so both `A` and `B` are retired sockets). While rebuild #2 is `replacing`
(rows 9–10): a `taken_over` on older retired socket `A` fires **C11b** and ends rebuild #2 **only
if it is not stale** (§0 — e.g., rebuild #1's peer connections `P2` never wrote an answer before it
arrived, neither after C17 nor after a retried attach under C14b/C17c on a socket opened after `A`
was retired or abandoned, or the host refused the last answer rebuild #1's video peer connection
wrote (`takeover_rate_limited` for `"video"`, amendment 42 — arriving on the socket that answer
was written on, for the last video answer written on that socket before the refusal arrived, §0;
kept under C11 if it arrives on retired `B`) before the
`taken_over` arrived). Once rebuild #1's peer connections (`P2`), as a new peer, **have** written
an answer — after C17 or after a retried attach (C14b, C17c) on a socket opened after `A` was
retired or abandoned — unless the host refused the last answer rebuild #1's video peer connection
wrote (`takeover_rate_limited` for `"video"`, amendment 42 — arriving on the socket that answer
was written on, for the last video answer written on that socket before the refusal arrived, §0) before the
`taken_over` arrived (§0) — which a report-triggered rebuild #2 implies (C7 requires `dtls(P2)`,
so the host applied `P2`'s answer on `T'` and H13 displaced any WebTransport owner) — a delayed
`taken_over` on `A` is a **stale `taken_over`** (§0) and is dropped by **C11** in every state
(rows 9–10 and row 11; A13e), because ending rebuild #2 would leave nobody holding the session
(if the host subsequently refuses that last video answer with `takeover_rate_limited` for
`"video"` arriving on the socket that answer was written on, for the last video answer written on
that socket before the refusal arrived (§0), and rebuild #2 has written no answer — so every rebuild
that counts for it had its last video answer refused, with none written since — §0 revives the
dropped `taken_over` and C11b ends rebuild #2, A13g; if `P2`'s answer was never refused and rebuild
#2 later writes and is refused, no revive fires, A13h). A `4410` on `A` is dropped by
**C11** even before rebuild #2's first handshake starts, because `A`'s `4410` can be rebuild #1's
own displacement (`B`'s R1). Only a `4410` on `B` (the socket rebuild #2 retired) before rebuild
#2's first handshake starts fires C11b. Once rebuild #2 reaches its C17 (row 11), both `A` and `B`
are older retired sockets: `4410` on either is dropped (C11), and a `taken_over` on either fires
**C14d** if not stale (or if revived under §0) or is dropped under **C11** if stale (§0).

### C.2 Current socket

*(A close `4401`, or any other close but `4410` and `4404`, on the rebuild's own socket after C17
before any frame arrived on it is C17c, not C6; Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation.)*

| Client state | close `4410` | `taken_over` error | close `4404` | `bye` | `409` (mint) |
|---|---|---|---|---|---|
| `idle` (no episode; not `replacing`, `S` open) | base rule (amendments 27, 54; §Signaling loss) | base rule (amendment 54) | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged — no C6 re-attach widening); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |
| `requested` (no episode; not `replacing`, `S` open) | base rule (amendments 27, 54; §Signaling loss) | base rule (amendment 54); C5 (absent `pc` defaults to `"video"`) | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged — no C6 re-attach widening); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |
| `answering` (no episode; not `replacing`, `S` open) | base rule (amendments 27, 54; §Signaling loss); C2/C2b drops in-flight answer | base rule (amendment 54); C2/C2b drops in-flight answer | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged); base rule (§Signaling loss, amendment 23); C2/C2b | C14b; base rule (Phase 0); C2/C2b | unreachable, because no mint runs for `S` while `S` is open and current |
| `episode runs`, pre-rebuild (not `replacing`, `S` open, `W` not set) | C14c; base rule (amendments 27, 54; §Signaling loss) | C14c; base rule (amendment 54) | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |
| `W` set (`episode runs`, not `replacing`, `S` open; C8/C9) | C14c; base rule (amendments 27, 54; §Signaling loss) | C14c; base rule (amendment 54) | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |
| `S` not open / signaling lost (not `replacing`, no episode; C4b/C6) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket before `open`, unreachable, because nothing precedes the `open` (RFC 6455 §4), and C6 makes the socket current from its `open` → base rule (amendments 27, 54; §Signaling loss) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket before `open`, unreachable, because nothing precedes the `open` (RFC 6455 §4), and C6 makes the socket current from its `open` → base rule (amendment 54) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (the handshake in use, or current from `open` under C6) → C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged — ends the in-place re-attach, no C6 widening); base rule (§Signaling loss, amendment 23) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (current from `open` under C6) → C14b; base rule (Phase 0) | C14b (in-place re-attach mint replacing `S`); base rule (amendments 27, 92) |
| `S` not open / signaling lost (not `replacing`, `episode runs` — pre-rebuild, `W` set, or after C17; C4b/C6) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (or a rebuild's retried-attach socket after C17, C14b/C17c) before `open`, unreachable, because nothing precedes the `open` (RFC 6455 §4), and C6 (or C14b/C17c) makes the socket current from its `open` → C14c (abandons any handshake in use); base rule (amendments 27, 54; §Signaling loss) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (or a rebuild's retried-attach socket after C17, C14b/C17c) before `open`, unreachable, because nothing precedes the `open` (RFC 6455 §4), and C6 (or C14b/C17c) makes the socket current from its `open` → C14c (abandons any handshake in use); base rule (amendment 54) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (the handshake in use, or current from `open` under C6) → C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged — ends the in-place re-attach, no C6 widening); on a rebuild's retried-attach socket after C17 (current from `open`, C14b/C17c) before any frame arrived on it → C14b/C17c retry as row 11; base rule (§Signaling loss, amendment 23) | unreachable on closed `S`, because `S` is already closed; on an in-place re-attach socket (current from `open` under C6) or a rebuild's retried-attach socket after C17 (current from `open`, C14b/C17c) → C14b; base rule (Phase 0) | C14b (in-place re-attach mint, or the rebuild's retried-attach mint after C17, C14b/C17c, replacing `S`); base rule (amendments 27, 92) |
| `holding after takeover_rate_limited` (C16; not `replacing`, `S` open) | no episode: base rule (amendments 27, 54; §Signaling loss); episode runs: C14c | no episode: base rule (amendment 54); episode runs: C14c | C14b (mint first; `409` → normal end; if mint succeeds, §Signaling loss governs unchanged); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |
| `replacing` before the first handshake (`episode runs`) | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because there is no current socket (the rebuild's mint is in C.3) |
| `replacing` after the first handshake started, before C17 (`episode runs`) | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because C7 retired `S` and C17 has not installed a new current socket | unreachable, because there is no current socket (the rebuild's mint is in C.3) |
| `after C17` with the episode running (not `replacing`, `S` open, retired video `P1` still open) | C14c; base rule (amendments 27, 54; §Signaling loss) | C14c; base rule (amendment 54) | C14b (rebuild's own socket after C17 goes to the mint first; mint `409` → normal end; if mint succeeds before any frame arrived on `S`, failed attach of the rebuild → the rebuild retries its attach with the new token under PeerConnection loss, keeping its peer connections — not a further rebuild under I2, not an in-place C6 re-attach, sending its first `restart_ice` under C3 for each `pc` with no offer yet, and a socket opened for that retry counts as the rebuild's own socket for C14b and C17c until a frame arrives on it and is current from its `open` as at C17, with R1 unordered with `open`, §2.2; once a frame has arrived on `S`, §Signaling loss governs unchanged); base rule (§Signaling loss, amendment 23) | C14b; base rule (Phase 0) | unreachable, because no mint runs for `S` while `S` is open and current |

### C.3 The rebuild's handshake socket (in use)

*(Non-terminal host frames arriving on this socket after `open` and before C17 are held in arrival
order and delivered at C17 under C17b; close `4401`, or any other close but `4410`
and `4404`, on this socket is handled as a failed attach of
the rebuild under C17c; Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation.)*

| Client state | close `4410` | `taken_over` error | close `4404` | `bye` | `409` (mint) |
|---|---|---|---|---|---|
| `idle` (no episode; not `replacing`, `S` open) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `requested` (no episode; not `replacing`, `S` open) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `answering` (no episode; not `replacing`, `S` open) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `episode runs`, pre-rebuild (not `replacing`, `S` open, `W` not set) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `W` set (`episode runs`, not `replacing`, `S` open; C8/C9) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `S` not open / signaling lost (not `replacing`, no episode; C4b/C6) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `S` not open / signaling lost (not `replacing`, `episode runs`; C4b/C6) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `holding after takeover_rate_limited` (C16; not `replacing`, `S` open) | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` | unreachable, because the client is not `replacing` |
| `replacing` before the first handshake (`episode runs`) | unreachable, because the first replacement WebSocket handshake has not started | unreachable, because the first replacement WebSocket handshake has not started | unreachable, because the first replacement WebSocket handshake has not started | unreachable, because the first replacement WebSocket handshake has not started | C14b (rebuild's mint; performs `replacing` cleanup); base rule (amendments 27, 92) |
| `replacing` after the first handshake started, before C17 (`episode runs`) | C11b (after `open` and before C17; unreachable before `open`, because nothing precedes `open` under RFC 6455 §4) | C11b (after `open` and before C17; unreachable before `open`, because nothing precedes `open` under RFC 6455 §4) | C14b (socket of the handshake in use goes to the mint first; mint `409` → normal end with `replacing` cleanup; if mint succeeds while `replacing`, rebuild continues with the new token, abandoning the failed socket and discarding held C17b frames); base rule (§Signaling loss, amendment 23) | C14b (performs `replacing` cleanup and discards held C17b frames); base rule (Phase 0) | unreachable while the handshake in use holds its minted token, because no mint runs for that attempt; a retry mint after an abandoned attempt while still `replacing` → C14b (performs `replacing` cleanup) |
| `after C17` with the episode running (not `replacing`, `S` open, retired video `P1` still open) | unreachable, because at C17 the rebuild's socket became the current socket (C.2); a retried-attach socket after C17 (C14b, C17c) is current from its `open` (C.2), and nothing precedes `open` (RFC 6455 §4) | unreachable, because at C17 the rebuild's socket became the current socket (C.2); a retried-attach socket after C17 (C14b, C17c) is current from its `open` (C.2), and nothing precedes `open` (RFC 6455 §4) | unreachable, because at C17 the rebuild's socket became the current socket (C.2); a retried-attach socket after C17 (C14b, C17c) is current from its `open` (C.2), and nothing precedes `open` (RFC 6455 §4) | unreachable, because at C17 the rebuild's socket became the current socket (C.2); a retried-attach socket after C17 (C14b, C17c) is current from its `open` (C.2), and nothing precedes `open` (RFC 6455 §4) | unreachable, because at C17 the rebuild's socket became the current socket (C.2); a retried-attach socket after C17 (C14b, C17c) is current from its `open` (C.2), and its mint is in C.2 row 7 |

### C.4 An abandoned handshake socket

Covers every WebSocket handshake this client abandoned: (a) a signaling re-attach or an earlier
rebuild's retried attach (C14b, C17c) abandoned at C7 (or C15, as C7); (b) an earlier replacement
handshake attempt of a rebuild abandoned before a retry (including an abandoned attempt of a
retried attach after C17, C14b/C17c), or the handshake of a rebuild abandoned under C17d
*(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*; (c) an earlier
signaling re-attach attempt abandoned for another re-attach attempt while not `replacing`. Under §0, every such socket is a retired socket.
(A replacement handshake abandoned at C11b, C14 or C14b, or a re-attach handshake abandoned at C14c
or C14d, occurs after the client is already terminal: those rows close its socket if it opens and
send nothing.)

| Client state | close `4410` | `taken_over` error | close `4404` | `bye` | `409` (mint) |
|---|---|---|---|---|---|
| `idle` (no episode; not `replacing`, `S` open) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b (or discarded by C11b/C14d if abandoned on takeover) |
| `requested` (no episode; not `replacing`, `S` open) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b (or discarded by C11b/C14d if abandoned on takeover) |
| `answering` (no episode; not `replacing`, `S` open) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b (or discarded by C11b/C14d if abandoned on takeover) |
| `episode runs`, pre-rebuild (not `replacing`, `S` open, `W` not set) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |
| `W` set (`episode runs`, not `replacing`, `S` open; C8/C9) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |
| `S` not open / signaling lost (not `replacing`, no episode; C4b/C6) | C11 (retired under §0) | C14d if not stale (retired under §0; abandons any handshake in use; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |
| `S` not open / signaling lost (not `replacing`, `episode runs`; C4b/C6) | C11 (retired under §0) | C14d if not stale (retired under §0; abandons any handshake in use; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |
| `holding after takeover_rate_limited` (C16; not `replacing`, `S` open) | C11 (retired under §0) | C14d if not stale (retired under §0; a same-peer C6 answer never makes it stale, A13c; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |
| `replacing` before the first handshake (`episode runs`) | C11 on a C7-abandoned re-attach or prior abandoned handshake (retired under §0); unreachable for this rebuild's own attempt, because its first handshake has not started | C11b if not stale on a C7-abandoned re-attach or prior abandoned handshake (any retired socket, §0, before C17; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f); unreachable for this rebuild's own attempt, because its first handshake has not started | C11 on a C7-abandoned re-attach or prior abandoned handshake (dropped under C14b/C11); unreachable for this rebuild's own attempt, because its first handshake has not started | C14b on a C7-abandoned re-attach or prior abandoned handshake (exempted by C11; performs `replacing` cleanup; base rule Phase 0); unreachable for this rebuild's own attempt, because its first handshake has not started | unreachable once the token was minted, because `409` is an HTTP mint response; an in-flight mint of a C7-abandoned re-attach or prior abandoned attempt → C14b (performs `replacing` cleanup) |
| `replacing` after the first handshake started, before C17 (`episode runs`) | C11 (retired under §0: C7-abandoned re-attach, earlier attempt of this rebuild, or prior abandoned attempt) | C11b if not stale (any retired socket, §0, before C17; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (§0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11; performs `replacing` cleanup); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an in-flight mint of an abandoned attempt → C14b (performs `replacing` cleanup) |
| `after C17` with the episode running (not `replacing`, `S` open, retired video `P1` still open) | C11 (retired under §0) | C14d if not stale (retired under §0; or if revived by `takeover_rate_limited` for `"video"`, §0, A13g); C11 if stale (a rebuild's attach retried after C17 counts, §0; A13f) | C11 (dropped under C14b/C11: not current and not the handshake in use) | C14b (exempted by C11); base rule (Phase 0) | unreachable once the token was minted, because `409` is an HTTP mint response; an abandoned mint still in flight → C14b |

### C.5 Host DTLS and ICE failure observation order (H1, H4–H6, H12)

*Informative, not normative.* Maps the host's observed orderings on a current, bound, selected-owner
transport `T` (declaring attachment `A`, connection `C` up, `A` not in `told`) to the §2.1 rows
and whether H5 sends `transport_failed`.

| Observed sequence on `T` | State after (`failed`, `dtls`, `dtls_before_failed`) | Report (`transport_failed`) | Rows | Invariant test |
|---|---|---|---|---|
| DTLS completes, then ICE reaches `failed` | `true`, `true`, `true` | Sent once to `(A, C)` (`told := told ∪ {A}`) | H6, H4, H5 | I2; I3 (reference row, first way) |
| ICE reaches `failed`, then DTLS completes | `true`, `true`, `false` | None (client is left to C15; §3 known limit (4)) | H4, H6 | I2, I3 |
| ICE reaches `failed`, `T` recovers, DTLS completes, `T` becomes routed under class (a), then ICE reaches `failed` again | `true`, `true`, `true` | Sent once to `(A, C)` on the second failure (`told := told ∪ {A}`) | H4, H6, H12/D3, H4, H5 | I2 (bounds the rebuild only; no invariant test checks that this report is sent) |
| ICE reaches `failed`, then DTLS completes, then a later declaring answer is applied on `T` (e.g. A4) | `true`, `true`, `false` | None (H1's re-check of H5 reads `dtls_before_failed`, never `failed` ∧ `dtls`) | H4, H6, H1, H5 | I2, I3 (as row 2; no invariant test checks that no report is sent) |
| ICE reaches `failed`, `T` recovers, DTLS completes, then ICE reaches `failed` again before `T` is routed under class (a) (or `T` is class (b)) | `true`, `true`, `false` | None (H4 does not re-enter while `failed` stays set; client is left to C15; §3 known limit (4)) | H4, H6, H12 | I2, I3 (as row 2; no invariant test checks that no report is sent) |

## 7. History: what this replaces

- **Amendment 111 as signed by the owner on 2026-12-13**, in `signaling.md` §Mid-session
  reconnection: every bullet from "Why" to "Unchanged". Its idle-window rule is kept as rows D,
  refined as in the unmerged correcting draft (`amend/111-cut`, r2): D1 starts the deadline at
  detection (`now + idle window`, on whichever branch detects first — ICE failure, or the
  detection window passing with no new receipt evidence; a later indication does not move a running
  deadline, D2), D3 splits video transports into class **(a)** (an RTCP receiver report
  for the sent video that, since it became current, has advanced on an earlier one, so at least two have been seen: routed only while receiver reports advance within
  the detection window `max(floor, 2 × max(last observed RR interval, the host's configured RTCP interval))`, with
  host-documented `floor`, informative 30 s from accreleus/quasar#1781, and never ICE, DTLS or connection
  state alone; becoming routed under class (a) clears any running deadline along with `failed` and
  `dtls_before_failed`, H12,
  so a later ICE failure or evidence loss re-arms D1 from detection) and class **(b)** (any other: since it became current, no receiver
  report for the sent video has advanced on an earlier one: routed while ICE and DTLS are connected, video is kept, and the host is
  sending — only while its ICE has never failed, H12; once its ICE has failed it never leaves
  `failed` while class (b), so after an ICE failure only a successor transport, H9, H10, or
  promotion to class (a) on its first receiver report that advances on an earlier one — which may then clear on evidence — clears
  the deadline; never reaped for lack of receiver reports; and because only the selected owner's
  current video transport clears a deadline and the host cannot tell a rebuild's new transport from
  another viewer's takeover, a class (b) transport that becomes the selected owner's current
  transport from its first applied answer under H13 clears the deadline under (b)'s test while its
  own ICE has never failed), D1/D8 exclude a host sending no video on that transport
  (no evidence expected, so none lost), and H12 leaves `failed` set and the deadline running while
  the transport is not routed under its class (D3). *Known limits:* (1) a class (b) peer whose ICE
  fails and truly recovers in place is ended one idle window later unless its receiver reports
  promote it to class (a) or it rebuilds onto a successor transport (amendment 110 measured that a failed
  transport does not carry video again in place, so this fails safe and clients rebuild onto a
  successor transport anyway); (2) a rebuilt class (b) transport that becomes the selected
  owner's current transport, reads connected, carries no video and stays class (b)
  clears a running
  deadline under (b)'s test and is handled as before this amendment; (3) a class (a) peer (one of its
  receiver reports has advanced on an earlier one) that then stops reporting while still receiving video is ended one detection
  window plus one idle window after its last report; a conformant RTP receiver does not do this;
  (4) when the host observes a transport's DTLS completion after its ICE failure (a late
  notification, or a handshake that finished over a path whose ICE the host had already seen fail),
  no report is sent for that failure, nor for a later ICE failure of that transport while `failed`
  stays set (H4, H6, H12), and the client is left to its own detection (C15; a report would not help
  a client whose own DTLS has not completed, C10) — conversely, a DTLS completion the host observes
  before an ICE failure it observes late counts as before it and the report is sent (it still
  follows an observed ICE failure, and a client whose own DTLS has not completed drops it, C10) —
  the fail-safe choice, since a missing report costs seconds while a wrong report rebuilds a working
  connection; (5) because H12 leaves `told` set, after a report to attachment `A` was recorded but
  lost (for example discarded unwritten under H11, or dropped under R6 or C10) and the transport
  recovered to routed under class (a) and failed again, no second report goes to `A`, and the client
  recovers by its own detection (C15).
  Revision 15 promotes a transport from class (b) to class (a) on its second receiver report for
  the sent video (the first that advances on an earlier one), not its first, because one report
  gives no observed interval and the window would fall to the floor; a transport with zero or one
  report stays class (b), and known limit (3) is added. Revision 17 states that boundary everywhere as
  D3's test (the first report that advances on an earlier one), so a repeated report never promotes.
  Revision 19 adds that a transport whose statistics the host cannot read is not routed in either
  class, and that this alone starts no deadline and clears none; on a class (a) transport a
  detection window that passes with them unreadable is still an evidence loss (D3, D1).
  Revision 20 tried inferring DTLS-before-failure order from ICE state at the DTLS notification
  (withdrawn in revision 21) and stated in O1 that `seq` never resets for the runtime's life,
  neither on transport retirement (O2 clears only `ans`) nor across an adoption.
  Revision 21 withdraws revision 20's ICE-state inference (which can misclassify a DTLS handshake
  finishing after ICE failure or before an ICE-state update is observed) and replaces it with
  observation order recorded in a per-transport `dtls_before_failed` flag (§0 "DTLS established",
  §2.1, H4–H6, H12, §3, Appendix C.5): H4 captures `dtls_before_failed := dtls`, H5 checks
  `dtls_before_failed` (including on H1 re-checks, never `failed` ∧ `dtls`), H6 never sends a
  report, and H12 clears `dtls_before_failed` whenever it clears `failed`; it also adds known limit
  (4) for late DTLS notifications (fail-safe via C15) and describes `seq` as the runtime's counter
  (§2.1, §3).
  Revision 22 (wording only; no rule change) adds known limit (5) for `told` kept across class (a)
  recovery (H12), expands known limit (4) to note both notify-race directions and repeated ICE
  failures while `failed` stays set (plus a matching C.5 row 5), and words out what revision 21
  already implied: §0 (the recorded bit is not revised for that failure; H12 clears it), H6 (the
  bit is unchanged), H8 and §3 (a retired transport's late events change nothing on its
  successor), H12 (a further ICE failure while `failed` is set changes nothing), D3 and §3 (the
  bit is cleared with `failed`), A4 (the H5 condition is the recorded bit), Appendix C's intro
  (C.1–C.4) and C.5's invariant column. The `signaling.md` summary states observation order and
  "once per attachment".
  The signed amendment's report rule changes:
  - The host no longer sends a report in reply to `restart_ice` (H7).
  - The host no longer sends a report once per transport to whatever socket is attached (H1–H6).
  - The 1 s burst that answered a request with nothing is withdrawn (G5).
  - The client's 15 s spacing between requests is withdrawn (C3, C4).
  - The 15 s lapse is measured from when the offer was asked (G7), as the accreleus/quasar#1774
    gate measures it. That gate's existing resets, at amendment 92's grace and at an adoption, are
    stated too (G9, G10).
- **Its erratum** (WebTransport scope, signed 2026-12-13): replaced by H9, H13, H14, D3, D5 and
  A12–A17.
- **Its second erratum** (`accepts`, signed 2026-12-13): `accepts` is kept. Two of its rules are
  withdrawn, and the binding is now per transport and attachment (H1, H2):
  - "a replacement socket for the same peer keeps it";
  - "an applied answer from the same peer without `accepts` leaves the record as it is".

  Its general rule for new host → client types moves to `signaling.md` §Messages.
- **Its third erratum** (`attachment_id`, drafted on `amend/111-erratum-3`, never merged): the
  envelope field is kept (R1, R7, R2, R5, R6), and so is its "ignore before DTLS" client rule
  (C10). Its delivery rule now also checks at write time and forbids buffering. H11 adds the rule
  for reports queued at a disconnect.
- **Refinements to amendment 110** (`signaling.md` §Mid-session reconnection):
  - *Browser trigger (C15, C15b).* Amendment 110's first case named `iceConnectionState` `failed` for a
    browser. It is refined to `iceConnectionState` `failed`, or `connectionState` `failed` while
    `iceConnectionState` is not `connected`/`completed` or while an ICE restart is pending (where a
    lapsed (C4l) or error-answered (C5) `restart_ice` is not pending, and neither C17's replacement
    ladder nor any `restart_ice` it sent on that replacement counts as pending for C15).
    *(Informative: in the 2026-12-14 lab runs, `lab-amend110`, a browser with a `restart_ice`
    pending never reported `iceConnectionState` `failed`.)* A `connectionState` `failed` with
    `iceConnectionState` `connected`/`completed` and no ICE restart pending remains a DTLS failure
    (C15b): the client reports it as its own failure with no rebuild (ending any running episode,
    cancelling pending work, `W` and C17's ladder, and closing any retired video peer connection,
    as C14 without `replacing` cleanup), as amendment 110 says. Amendment 110's own text in
    `signaling.md` points here.
  - *Unanswered `restart_ice` lapse (C4l).* Amendment 110's "At most one `restart_ice` per `pc` is
    unanswered on a signaling socket" is refined so that an independent 15 s timer after the write
    with no offer and no error lapses the request (`restart := idle`, matching the host gate's 15 s
    lapse in G7), so the next request is not a second unanswered one and the lapsed request is no
    longer pending for C15.
- **Stale `taken_over` scope (§0).** Revision 9 (r9) added "on a retired socket `X`" to the
  signed §0 sentence defining stale `taken_over`, as an accepted deviation: scoping staleness to retired sockets is what makes the term decidable by the client (a
  `taken_over` on the current socket keeps amendment 54's existing rule under C14c and the base
  rule). Revision 10 adds the client's observable decision rule under §0; revision 11 extends it to
  retried attaches after C17 (C14b, C17c) and abandoned retry attempts (A13f) and adds the refusal
  exception and revive rule (A13g). Revision 12 narrows both to `takeover_rate_limited` for
  `"video"` alone (removing `takeover_abandoned`, because the agent displaces the other client
  before the apply finishes so `takeover_abandoned` does not mean the answer replaced nothing; as
  two accepted r12 deviations, §0 also states a second reason — amendment 42 sends
  `takeover_abandoned` for any answer on a replacement transport — and rewords the cost as
  continuing under amendments 27 and 42 and ending at `E` with a failure report under C14 only if
  the host keeps abandoning its answers, since a single abandon such as an SRD failure does not end
  the client and a retry can succeed), and requires every counting rebuild that wrote an answer to
  have had its last video answer refused before reviving (A13h). Revision 13 narrows refusal
  attribution to the socket the answer was written on, and only the last video answer written on
  that socket before the refusal arrived (updating C11's exemption so a counting refusal on a
  retired socket is kept for §0's stale exception and revive even when it does not revive at once;
  cost: a refusal the relay delivered to a later socket (R3) is not counted, so the dropped
  `taken_over` is not revived and this client keeps or retakes the session, as before this
  amendment; someone always holds it; informative residual: an amendment-42 refusal names no
  answer and is credited to the right one only because the host sends it before any later offer
  for that `pc` and the relay keeps a session's host-frame order; a reordering host or relay could
  credit it to a later answer and, if that answer was applied, end this client after it displaced
  the other one, leaving nobody holding, accreleus/quasar-protocol#103).
- **The pointers** to amendment 111 in `signaling.md` §Messages and §Mid-session reconnection now
  point here.
- **The correcting draft** `amend/111-cut` stays unmerged as the fallback of record.
- **Erratum: a rebuild that has not attached within `R`** (C17d; accreleus/quasar#1837). The
  signed text said that C17 falls within `R` of choosing the rebuild, and not what a client does
  when it does not. C17d says it; §0, I2, C12b, C14b, C17b, §3, A10, A20, B13, B14 and C.4 follow.
  C14b also says that any `409` from the signaling-token mint is that row, whatever its code.
  *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
- **Erratum: a rebuild's socket closed before any frame** (C17c; accreleus/quasar#1837). C17c named
  only close `4401`, so any other close of that socket after C17 (but `4404`, `4410`) fell to C6,
  and §Signaling loss then may forbid the `restart_ice` that a peer connection with no offer needs. It is now a failed attach, as
  `4401` is, after the client's back-off. While `replacing` this only states what C12b, C17b and C17d
  imply. `restart := idle` also covers the retries after `4401` and `4404`. §0 says a launch's retried
  attach is not a rebuild. §0, I2, C4b, C5, C6, C7, C11, C14, §3, A10, B15, L3a–L3c, L4 and Appendix C
  follow. Left as it is: a retry's socket that receives only `ice` and then closes `4500` is C6, with
  no offer yet.
  *(Erratum to amendment 111, accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation)*
- **Two pointers from other errata**, neither of which changes a row. *(Erratum to amendment
  117, accreleus/quasar#1839, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* Under the restart gate: an offer sent under
  G1, G5, G7, G8, G9 or G10 is followed by the transport's candidates again. *(Erratum,
  accreleus/quasar#1879, signed 2026-12-25 by the 0.6.9 lead (Claude Opus 5.6) under the owner's delegation)* At C6: a client SHOULD NOT re-attach after a close
  with `1003`. Both rules are in `signaling.md` §Mid-session reconnection.
- **Host and relay errata** (accreleus/quasar#1837, signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation): one sentence each at §0
  "DTLS established", §0 "Stale `taken_over`", H10, H12, H13, H14, O1, O2 and R5, each marked
  where it stands. Mixed versions: none of them changes a wire shape, and an older client,
  control plane or host needs no change.
- **Client-rule correction, the 0.6.9 lead's ruling** (C17c and its §3 twin; accreleus/quasar#1837,
  signed 2026-12-25 by the 0.6.9 lead (Claude Fable 5.2) under the owner's delegation): the second erratum said a mint that fails other than with a `409` is retried
  after the back-off. Only a network error, an empty or unreadable answer, a `5xx` or a `429` is
  retried; any other failure that is not a `409` (for example `404`: the session is gone or is not
  the caller's) ends the recovery at once, with no retry, and whether the client then shows the
  session as ended or as failed is its own choice; a `401` that the client's own credential refresh
  cures is not a failure of the mint. Nothing else in C17c changes. Also §0 Episode, *Starts*:
  between the first `offer` and the first media no episode runs unless a trigger occurs, and the
  client's own launch or first-frame deadline bounds that wait, not `E`.
- (Amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation, accreleus/quasar-protocol#100) The relay registered every
  accepted socket, and the last one registered won. R1 now needs that no current socket has a later
  token, and R1c refuses `S` otherwise. §0 "Mint order", §2.2, §3, A21, B16 and B17 follow.
  *(Erratum to amendment 133, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)* R1c said the refused socket's waiting frames stay
  unread; the relay discards them and keeps `S` open for the client's close answer, within a bound.
- **Erratum: a displaced socket's close** (R11; accreleus/quasar#1909). R11 did not say how long a
  displaced socket stays open. It now has R1c's rule, because a proxy that ends the connection when
  the relay's side ends can cost the client its `4410`. No wire shape changes.
  *(Erratum to amendment 111, accreleus/quasar#1909, signed 2026-12-25 by the 0.6.10 planning seat (Claude Fable 5.2) under the owner's delegation)*

**Unchanged:** every existing message shape, the close codes, the token lifecycle, amendment 27's
transport replacement and bounds, amendment 42, amendment 92's grace, and amendment 110's client
rule except the two refinements above (C15/C15b's browser trigger and C4l's 15 s unanswered-request
timer lapse). This amendment adds an earlier, stated trigger for amendment 110's rule.
