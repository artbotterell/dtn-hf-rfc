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
| Unattended | Other HF data frequencies, only when responding to an attended station; not the 60 m channels | 500 Hz |
| Attended | Any authorized HF data frequency | 2.8 kHz (60 m: channels only) |

- Two unattended stations link only inside the §97.221(b) segments.
- Split operation is permitted; each station's limits apply to its own transmit frequency.
- Unattended QSTs: §97.221(b) segments only.
- Only §97.309(a) specified codes on HF data frequencies: binary bundles are sent ASCII-encoded.
- No encryption or encoding intended to obscure meaning.

## 5. Bundles

- **Format**: BPv7. Duplicates are identified by bundle ID (source node and creation timestamp).
- **Lifetime**: the originator sets the BPv7 lifetime; every station discards a bundle when it expires.
- **Addressing**:
  - one or more callsigns, or
  - a grid-square region.
- **Precedence**: not in this version.
- **Signing**: optional (BPSec integrity). A delivery receipt for a signed bundle must itself be signed.
- **Keys**: each key is published as a self-signed key bundle (callsign, key, date), forwarded and cached like other traffic. A newer key bundle for the same callsign, signed by the old key, supersedes it.

## 6. Station state

- **Traffic list**: bundles held, with custody or without.
- **Connectivity claims**: recent contacts (callsign, grid, time), usable bands and listening schedule, backhaul status.
- **Control cache**: the latest QST and claims heard from each other station, replaced when a newer one arrives. Copies held without custody are limited to this control information, except as in §9.2.
- **Seen IDs**: bundle IDs held or delivered, kept until each bundle's lifetime ends.
- **Keys**: cached key bundles.
- **Time**: UTC from GPS or NTP.

## 7. Discovery

1. A station announces itself by QST carrying:
   - callsign and grid
   - scan schedule (when and on what frequencies it listens)
   - broadcast mode and broadcast times
2. A new station finds the network by scanning the §97.221(b) segments until it hears a QST. There is no fixed calling plan.
3. A station calls another at a time and frequency from that station's QST schedule.

## 8. Session

1. **Connect**: Mercury ARQ CALL / ACCEPT. Mercury negotiates bandwidth and adapts the rate.
2. **Exchange** (caller first, then the called station): traffic list summary, connectivity claims, current QST content.
3. **Request**: each station requests the bundles it wants:
   - bundles addressed to it or its region, and
   - bundles for which it is a better next hop (§10).
   It never requests a bundle whose ID it has already seen, or one it cannot store or carry. There is no custody refusal.
4. **Transfer**: each requested bundle is sent whole or as fragments (§11).
5. **Custody receipt**: on receiving a complete bundle, the receiving station sends a custody receipt and becomes custodian.
6. **End**: when neither station wants more, or at the session time cap. The caller sends Mercury DISCONNECT.

## 9. Custody and delivery receipts

### 9.1 Handoff

On the custody receipt, the sender deletes its copy, unless the bundle requests a delivery receipt.

### 9.2 Bundles requesting a delivery receipt

- The sender keeps a copy without custody until the delivery receipt arrives.
- If no receipt arrives within a timeout, it takes custody back and forwards the bundle again.

### 9.3 Delivery receipt

- An ordinary bundle addressed to the originator, signed by the delivering station (required if the original bundle was signed).
- Any station that sees a valid receipt, in a traffic list or while relaying it, purges its copy of the bundle. Copies not purged this way expire with the bundle's lifetime.

## 10. Routing

- The requesting station judges whether it is a better next hop than the station offering the bundle.
- **Connectivity first**: a recent contact with the destination, or an active backhaul link, wins.
- **Geography second**: progress toward the destination grid breaks ties.
- **Multiple addressees**: one bundle travels while the addressees share a next hop. The station where their paths diverge splits it into separate bundles.

## 11. Fragmentation

- A bundle below a size threshold is sent whole.
- A larger bundle is sent as BPv7 fragments, each sized to the current link rate (Mercury `BITRATE`).
- The sender writes one fragment at a time. A fragment counts as received only when Mercury reports `BUFFER 0`. Only then does the sender write the next fragment.
- A fragment cut off mid-transfer is resent whole. The receiver keeps completed fragments and requests the remainder in a later session.

## 12. Region delivery and broadcast

1. A region bundle travels toward its grid by ARQ, under custody, like any other bundle.
2. The first station inside the grid to receive it takes custody, delivers it locally, and sends any delivery receipt.
3. That station then broadcasts the bundle once, on Mercury's broadcast channel (RaptorQ), in the mode and at the time given in its QST.
4. Stations that hear the broadcast deliver it locally without custody and do not forward it.
5. Only region bundles use the broadcast channel.

## 13. Storage

- A station short of storage discards copies it holds without custody first.
- Bundles held in custody are kept until delivered, handed off, or expired.

## 14. Delivery to applications

The protocol delivers a bundle to local applications. What they do with it (display, CAP alert handling, Radiogram printing) is outside this specification.

## 15. Open issues

1. **Dual custody on retry** (§9.2): a sender that takes custody back after a receipt timeout can coexist with the downstream custodian. That conflicts with the single-custodian rule in §2.
2. **Unsigned receipts** (§5, §9.3): any station can forge a receipt for an unsigned bundle and purge its copies.
3. **500 Hz rule and Mercury BW500**: Mercury's BW500 ladder includes modes occupying 562 Hz (DATAC3, DATAN1, QAM16N1, QAM16N2, per Mercury `docs/MODES.md`). That exceeds the §97.221(c) limit for an unattended station answering off-segment.
4. **Broadcast mode agreement**: each station announces its own broadcast mode. A receiver must be set to that mode and time to hear the broadcast.
5. **Formats and parameters still to define**:
   - QST, claim, traffic-list and receipt formats
   - the ASCII encoding of bundles
   - the size threshold and target fragment airtime
   - the receipt timeout and session time cap
   - how recent a contact must be to count
