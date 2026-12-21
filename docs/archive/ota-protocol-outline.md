# HF DTN over-the-air protocol: outline

Extracted from `operator-view-and-winlink-comparison.md` (Station function section, with protocol statements from other sections). Section references in brackets point to the source text. Gaps and ambiguities follow the outline.

## 1. Station roles

- **Hub**: unattended, around the clock, on a regular frequency scan schedule; large storage; multiple connection paths. [Station function]
- **Gateway**: a hub with an internet or 44net link; advertises the link only while it is available. [Station function]
- **Peer**: intermittent; initiates contacts. [Station function]

## 2. State each station holds

- **Traffic list**: messages held for forwarding or delivery. [What it is; Station function]
- **Connectivity claims**: the station's connectivity to, or toward, destinations. A gateway's claims include its internet link while available. [Sending; Station function]
- **Channel scan schedule** (hubs: availability schedule). [Station function]
- **Signing key** tied to the operator's callsign. [Setting up]
- **Time** from GPS or NTP. [Setting up]

## 3. Rendezvous

1. Hubs scan agreed calling frequencies on their schedule. [Setting up; Station function]
2. A peer tunes by received hub schedules or by local configuration. [Station function]
3. A peer calls a hub, or calls another peer when heard. [Station function]

## 4. Session

1. **Peer requests** the remote station's traffic list, connectivity claims and channel scan schedule. [Station function]
2. **Peer sends** its own traffic list and connectivity claims. [Station function]
3. **Hub announces** its availability schedule to any station it hears from. [Station function]
4. **Remote sends** messages to the peer. [Station function]
5. **Peer sends** pending messages, choosing by best available connectivity route. [Station function]
6. **Custody**: a station that receives a message takes custody of it going forward. [What it is]

## 5. After the session

- A received message is displayed, delivered, or added to the local traffic list. [Station function]
- An optional delivery receipt goes back to the originator. [What it is; Receiving]
- A signed receipt purges traffic; a forged one cannot. [Benefits 4]

## 6. Addressing and routing

- Addresses: one or more callsigns, or a grid-square region. Any station in the region can accept and deliver. [Sending]
- Next hop: a station that is geographically closer to the destination, or has stronger connectivity to or toward it. [Sending]

## 7. Transport

- RaptorQ carousel broadcast (erasure-coded), received by every station that hears it. [Benefits 3]
- ARQ for point-to-point links. [Benefits 3]

## 8. Content

- Not encrypted. May be signed for authentication and integrity. [Setting up]

## 9. U.S. regulatory constraints (47 CFR Part 97, HF)

"Attended" = local or remote control; "unattended" = automatic control.

| Station | Where it may transmit data | Max bandwidth |
|---|---|---|
| Unattended | §97.221(b) segments: 3.585–3.600, 7.100–7.105, 10.140–10.150, 14.0950–14.0995, 14.1005–14.112, 18.105–18.110, 21.090–21.100, 24.925–24.930, 28.120–28.189 MHz | 2.8 kHz |
| Unattended | Other HF data frequencies, only when responding to an attended station; not the 60 m channels | 500 Hz |
| Attended | Any authorized HF data frequency | 2.8 kHz (60 m: channels only) |

- Two unattended stations may link only inside the §97.221(b) segments. [§97.221(c)(1)]
- Split operation is permitted; the limits apply to each station's own transmit frequency. [no receive-frequency rule found]
- An unprompted QST from an unattended station: §97.221(b) segments only. [§97.111(b)(2), (6); §97.221]
- Codes: only §97.309(a) specified codes (Baudot, AMTOR, ASCII), on any publicly documented technique; binary payloads must be ASCII-encoded. [§§97.307(f)(3), 97.309(a)]
- No encryption or codes intended to obscure meaning. [§97.113(a)(4)]

---

## Gaps and ambiguities

### Rendezvous and calling

1. **Bootstrap.** "Agreed calling frequencies" — agreed by whom, and how does a new peer with no received hub schedule learn them?
2. **Schedule format.** Neither the hub availability schedule nor the channel scan schedule has a defined content (UTC slots, frequencies, modes, bandwidth) or validity period.
3. **How a hub "announces."** Its schedule goes out "through messages it sends to any station it hears from." Is that within an ARQ session only, or also broadcast? Is it a message in the traffic list, or a separate frame?
4. **Peer discovery.** A peer calls another peer "when heard," but the document defines no beacon or other transmission by which peers are heard.
5. **Call procedure.** The call frame, station identification, accept/reject by the called station, and handling of simultaneous callers are all undefined.
6. **Unattended-to-unattended links.** In the US, an automatically controlled station outside the automatic-control subbands may answer only a station under local control. The document doesn't say whether hub-to-hub or hub-to-unattended-peer contacts are allowed, or how a station signals whether it is under local or automatic control.

### Session

7. **Order and symmetry.** The peer requests the remote's lists and then sends its own. Does the hub request nothing? If a peer calls a peer, which station acts as the "remote"?
8. **Traffic list contents.** Message IDs, destinations, sizes, expiry? Precedence no longer appears anywhere in the document. Is it dropped, or still intended?
9. **Which messages the remote sends.** "Receives messages sent by remote station" gives no selection rule: only messages addressed to the peer, or also messages the peer's claims make it a better next hop for? Which station decides?
10. **Duplicate suppression.** Nothing says how a station avoids receiving messages it already holds or has already delivered.
11. **Interrupted transfers.** Resumption after a fade, and partial-message handling, are undefined.
12. **Session end.** There is no defined end, and no rule for how long either station stays on frequency.

### Custody

13. **Acceptance signal.** What frame marks custody transfer, and does the sender delete its copy then? Is the hop acknowledgment distinct from the delivery receipt?
14. **Refusal.** Can a station decline custody, for example when storage is full or it has no better route?
15. **Custody vs. extra copies.** Custody implies a single copy. Region addressing (any station in the grid) and multiple callsign addressees imply several. Which copy rule applies to which?

### Connectivity claims and routing

16. **Claim format and metric.** "Stronger connectivity" is undefined: by what measure (bands, recent contacts, propagation forecast, backhaul)?
17. **Freshness.** How long is a claim valid, and how does a stale claim age out?
18. **Trust.** Claims aren't stated to be signed. A false or stale claim could attract traffic that is never forwarded.
19. **Tie-breaking.** Geographic progress and connectivity can point to different stations. The rule for choosing between them is undefined.
20. **Gateway claims.** The Station function section calls these "routing capacity claims" for gateways and "connectivity claims" for peers. Same thing or different?

### Addressing and delivery

21. **Region completion.** When is a region message considered delivered? Does every station in the grid deliver it, and when does forwarding stop?
22. **"Act on it if appropriate"** (Benefits 2) is undefined as protocol behavior.
23. **Multiple callsign addressees.** Is one copy sent per addressee, or one copy split later?
24. **Lifetime.** Messages have no expiry, so storage limits and discard rules are undefined.

### Transport

25. **Broadcast vs. ARQ selection.** The document doesn't say when a message goes by RaptorQ carousel and when by ARQ, who runs a carousel, or how receivers learn a carousel is on the air.
26. **Modem dependence.** The RaptorQ carousel is a Mercury feature. Benefits 5 lists ARDOP and FreeDV as well. Must every station run Mercury, or is there a common mode for mixed stations?
27. **Mode and bandwidth agreement.** The document doesn't say how two stations agree on modem, mode and bandwidth before or during a session.

### Signing and receipts

28. **Optional or mandatory.** Setting up says messages "can" be signed. Benefits 4 says messages and receipts "carry" signatures. If signing is optional, unsigned receipts could purge traffic unless they are ignored.
29. **Key registry.** Location, format, how stations obtain keys while off the internet, and revocation are all undefined.
30. **Receipt routing.** A delivery receipt's path back to the originator, and who signs it (the delivering station or the addressee), are undefined.
31. **Purge propagation.** How a receipt reaches and purges copies held by other stations is undefined.
