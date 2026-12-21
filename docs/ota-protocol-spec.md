# HF DTN over-the-air protocol: top-level specification

Draft, 2026-12-20. Derived from `ota-protocol-outline.md` and the design decisions recorded in review. Formats, field encodings and numeric parameters are left to a detailed specification.

## 1. Scope

How HF DTN stations find each other, exchange bundles, take custody, route, deliver, and report delivery over HF amateur radio, using the Rhizomatica Mercury modem. U.S. rules (47 CFR Part 97) are the reference regulatory profile.

## 2. Terms

- **Bundle**: a BPv7 bundle (RFC 9171), the unit stored and forwarded.
- **Custodian**: the one station responsible for forwarding a given bundle. There is at most one custodian per bundle.
- **Attended / unattended**: under local or remote control / under automatic control.
- **QST**: a one-way announcement to all stations.
- **Connectivity claim**: a station's statement of what it can reach.

## 3. Station roles

| Role | Behavior |
|---|---|
| Hub | Unattended; scans on a published schedule around the clock; large storage. |
| Gateway | A hub with an internet or 44net link; reports the link in its claims only while it is up. |
| Peer | Intermittent; attended or unattended; calls hubs or other peers. |

Roles differ only in schedule and storage. The session protocol is the same for all.

## 4. Regulatory constraints (U.S., HF)

| Station | Where it may transmit data | Max bandwidth |
|---|---|---|
| Unattended | §97.221(b) segments: 3.585–3.600, 7.100–7.105, 10.140–10.150, 14.0950–14.0995, 14.1005–14.112, 18.105–18.110, 21.090–21.100, 24.925–24.930, 28.120–28.189 MHz | 2.8 kHz |
| Attended | Any authorized HF data frequency | 2.8 kHz (60 m: channels only) |

- Unattended stations transmit only inside the §97.221(b) segments, including when answering an attended station. §97.221(c) would allow off-segment answers at 500 Hz, but Mercury has no mode ladder that stays within 500 Hz.
- Two unattended stations link only inside the §97.221(b) segments.
- Split operation is permitted; each station's limits apply to its own transmit frequency.
- Unattended QSTs: §97.221(b) segments only.
- Only §97.309(a) specified codes on HF data frequencies: bundles are sent base64-encoded (RFC 4648). Mercury's PPMd compression is on; it is treated as a publicly documented technique under §97.309(a)(4).
- No encryption or encoding intended to obscure meaning.
- Station identification (§97.119), at the end of each communication and at least every 10 minutes:
  - ARQ: Mercury `[arq] station_id = always_on` sends a plain-ASCII callsign frame before each call and after each session. Sessions are capped at 10 minutes (§8).
  - Broadcast: the station sends a plain-ASCII callsign frame on the broadcast channel before and after each broadcast. A broadcast longer than 10 minutes is split, with an ID frame between the parts.

## 5. Bundles

- **Format**: BPv7. Duplicates are identified by bundle ID (source node and creation timestamp).
- **Lifetime**: the originator sets the BPv7 lifetime; every station discards a bundle when it expires.
- **Addressing**: one callsign or one grid-square region per bundle. For several addressees, the originator creates one bundle per addressee.
- **Precedence**: not in this version.
- **Signing**: optional (BPSec integrity). A delivery receipt for a signed bundle must itself be signed. A receipt for an unsigned bundle may be unsigned; the risk that a forged receipt purges its copies is accepted. An originator that needs protection signs the bundle.
- **Keys**: each key is published as a self-signed key bundle (callsign, key, date). Key bundles are control information: they travel without custody, and every station that receives one caches it and offers it in its traffic list until it is superseded or expires. A newer key bundle for the same callsign, signed by the old key, supersedes it.
- **Key recovery**: when the operator first publishes a key, they also generate a recovery key and keep it offline. The key bundle carries the recovery key's fingerprint. A replacement key bundle signed by the recovery key also supersedes the old key. An operator who loses both keys cannot recover the callsign's signed identity.

## 6. Station state

- **Traffic list**: bundles held, with custody or without. The list a station advertises (§8.2) contains only bundles in its custody, key bundles, and region bundles it holds for its own grid (§12.5). Originator copies (§9.2) and partly received bundles (§11) are not advertised.
- **Connectivity claims**: recent contacts (callsign, grid, time), usable bands and listening schedule, backhaul status.
- **Control cache**: the latest QST, claims and key bundle from each other station, replaced when a newer one arrives. Copies held without custody are limited to this control information, except as in §9.2, §11 and §12.
- **Seen IDs**: IDs of complete bundles held or delivered, kept until each bundle's lifetime ends. Partly received bundles are not "seen".
- **Keys**: the store of validated keys, built from key bundles in the control cache.
- **Time**: UTC, within ±2 s. Sources in order of preference: GPS or NTP; QSTs from stations whose time comes from GPS or NTP; a clock set by hand. A station synced from a QST reports its own time source as QST, so other stations do not sync from it. A station ignores a QST time that differs from its own clock by more than a sanity threshold, unless its clock is marked uninitialized.

## 7. Discovery

1. A station announces itself by QST carrying:
   - callsign and grid
   - scan schedule (when and on what frequencies it listens)
   - broadcast times
   - the sender's UTC and its time source
2. The network designates one or two default discovery frequencies inside the §97.221(b) segments (e.g. one on 40 m, one on 20 m). Every station sends QSTs there. QSTs are also permitted on any other §97.221(b) frequency.
3. A new station listens on the default discovery frequencies first.
4. A station calls another at a time and frequency from that station's QST schedule.

## 8. Session

1. **Connect**: Mercury ARQ CALL / ACCEPT. Mercury negotiates bandwidth and adapts the rate.
2. **Exchange** (caller first, then the called station): traffic list summary, connectivity claims, current QST content.
3. **Request**: each station requests the bundles it wants:
   - bundles addressed to it or its region, and
   - bundles for which it is a better next hop (§10).
   It never requests a bundle whose ID it has already seen, or one it cannot store or carry. There is no custody refusal.
4. **Transfer**: each requested bundle is sent whole or as fragments (§11).
5. **Custody receipt**: on receiving a complete bundle, the receiving station sends a custody receipt and becomes custodian.
6. **Turns**: steps 2–5 are packed into five turns, to minimize handovers:
   1. Caller: its traffic list summary, claims and QST content.
   2. Callee: the same, plus its requests.
   3. Caller: its requests, plus the bundles the callee requested.
   4. Callee: the bundles the caller requested, plus custody receipts.
   5. Caller: custody receipts for turn 4's bundles, plus any new requests.
   Turns keep alternating while either station has requests or bundles left and time remains under the cap (§11). Custody receipts travel in the next turn.
7. **End**: when neither station wants more, or at the session time cap (at most 10 minutes, for station ID). The caller sends Mercury DISCONNECT. A longer exchange continues in a new session.

## 9. Custody and delivery receipts

### 9.1 Handoff

On the custody receipt, the sender deletes its copy. Custody is never taken back: the custodian holds the bundle until it is delivered, handed off, or expired.

### 9.2 Bundles requesting a delivery receipt

- The originator keeps a copy until the delivery receipt arrives or the bundle expires.
- If no receipt arrives within a timeout, the originating application may send the content again as a new bundle, with a new creation timestamp.

### 9.3 Delivery receipt

- An ordinary bundle addressed to the originator, signed by the delivering station (required if the original bundle was signed).
- Any station that holds a valid receipt, received while relaying it or requested after seeing it in a traffic list, purges its copy of the bundle. A traffic-list entry alone is not enough: a station holding the bundle requests the receipt and purges once it has it, checking its signature if the bundle was signed. Copies not purged this way expire with the bundle's lifetime.

## 10. Routing

- The requesting station judges whether it is a better next hop than the station offering the bundle.
- **Connectivity first**: a recent contact with the destination, or an active backhaul link, wins.
- **Geography second**: progress toward the destination grid breaks ties.
- **Loop prevention**: a station never requests a bundle whose ID it has already seen (§6, §8.3), so a bundle cannot return to a station that has held it.

## 11. Fragmentation

- A bundle below a size threshold is sent whole.
- A larger bundle is sent as BPv7 fragments, each sized from the current link rate (Mercury `BITRATE`) to take about 2 minutes on the air. Sizes and the threshold apply to the base64-encoded length.
- Before writing a fragment or a whole bundle, the sender estimates its airtime from `BITRATE`. If it would not finish before the session cap (§8), less a margin, the sender does not start it and ends the session.
- Each fragment is a complete BPv7 bundle with the standard fragment offset and total length fields; it is base64-encoded after fragmentation, not cut from a base64 string.
- The sender writes one fragment at a time. A fragment counts as received only when Mercury reports `BUFFER 0`. Only then does the sender write the next fragment.
- A fragment cut off mid-transfer is resent whole.
- The sender keeps custody of the whole bundle while it is partly received. The receiver holds the completed fragments without custody.
- The receiver may request the remaining fragments from any station holding the same bundle ID. When it has the whole bundle, it takes custody and sends a custody receipt:
  - in-session, if the station that supplied the last fragment is the custodian;
  - otherwise as a small bundle addressed to the station that held custody when the first fragment was received, routed like a delivery receipt (§9.3). If the original bundle was signed, the routed custody receipt must be signed by the new custodian; an unsigned custody receipt for a signed bundle is ignored.
- Any station that sees that receipt and holds the bundle purges its copy and gives up custody. Until the receipt is seen, two stations may hold custody of the same bundle.

## 12. Region delivery and broadcast

1. A region bundle travels toward its grid by ARQ, under custody, like any other bundle.
2. The first station inside the grid to receive it takes custody, delivers it locally, and sends any delivery receipt.
3. That station then broadcasts the bundle once, on Mercury's broadcast channel (RaptorQ), in the network broadcast mode, at a time given in its QST. One broadcast mode applies to the whole network.
4. Stations that hear the broadcast deliver it locally without custody and do not forward it outside the grid.
5. The first station, and any station in the grid that holds the bundle, keeps it until its lifetime ends and serves it by ARQ to stations in the grid that request it (§8.3).
6. Only region bundles and QSTs use the broadcast channel. QST and other formats are defined in `ota-wire-spec.md`.

## 13. Storage

- A station short of storage discards copies it holds without custody first, including region bundles held for its own grid (§12.5).
- Bundles held in custody are kept until delivered, handed off, or expired.

## 14. Delivery to applications

The protocol delivers a bundle to local applications. What they do with it (display, CAP alert handling, Radiogram printing) is outside this specification.

## 15. Open issues

1. **Dual custody after reassembly** (§11): between reassembly and the routed custody receipt reaching the former custodian, two stations hold custody, which departs from §2. Both may forward; duplicates are caught by bundle ID.
2. **500 Hz rule and Mercury BW500**: Mercury's BW500 ladder includes modes occupying 562 Hz (DATAC3, DATAN1, QAM16N1, QAM16N2, per Mercury `docs/MODES.md`). That exceeds the §97.221(c) limit for an unattended station answering off-segment. Until Mercury offers a ladder that stays within 500 Hz, unattended stations stay inside the §97.221(b) segments (§4). Raised upstream as Rhizomatica/mercury#837.
3. **Station ID inside Mercury**: Mercury sends no ID inside an ARQ session (its in-session ID is planned) or for broadcasts. When Mercury identifies in both, the 10-minute session cap and the separate broadcast ID frames can be dropped.
4. **Formats and parameters still to define**:
   - QST, claim, traffic-list and receipt formats
   - the default discovery frequencies and the network broadcast mode
   - the whole-bundle size threshold and the cap margin
   - the receipt timeout and the clock sanity threshold
   - how recent a contact must be to count
