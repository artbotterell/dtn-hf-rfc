# Hybrid IP + HF Geographic DTN Routing Protocol (HGD-DTN)

**Version:** 0.5 (draft)
**Date:** 2026-12-27
**Changes:** see § 12. The [GeoNet proposal](../GeoNet-Proposal.md) explains the design and has the same version number.

## Table of Contents

1. Overview & Architecture
2. Agent Requirements, Component Split & Integrity Scoping
   
   - 2.1 Endpoint Identifiers (EIDs)
   
   - 2.2 Required BPv7 Agent Capabilities & Component Boundary
   
   - 2.3 Fragmentation Rule & Clock-Drift-Safe Bundle Lifetime
   
   - 2.4 Split Integrity Architecture (Asymmetric Ed25519 Without Custom BPSec)
   
   - 2.5 Offline Public Key Resolution (Zero-PKI)
   
   - 2.6 What the Modem Must Provide
3. Wire Formats (CBOR & RFC 9171 Block Rules)
   
   - 3.1 Link-Establishment Routing Advertisement (`ROUTE_ADV`)
   
   - 3.2 Back-Net Health Liveness & State-Transition `ROUTE_ADV`
   
   - 3.3 BPv7 Geographic Routing Extension Block (`Block Type 192`)
   
   - 3.4 BPv7 End-to-End Originator Auth Extension Block (`Block Type 193`)
   
   - 3.5 Area Transmission Frame
   
   - 3.6 RF Framing
4. Back-Net Control Plane (IP Only)
   
   - 4.1 `GLOBAL` Distribution
   - 4.2 Lists and Requests
   - 4.3 Group Definitions
5. Neighbor State, Per-Band Tracking & Queue Inference
6. Next-Hop Selection Algorithm
   
   - Step 0: Local Delivery & Direct Last-Mile RF
   
   - Step 1: Tier 1 — Direct Back-Net IP
   
   - Step 2: Tier 2 — Load-Balanced RF Drain to Any Back-Net-Connected Node
   
   - Step 3: Tier 3 — RF Geographic Routing
7. Hop-by-Hop CLA Persistence ACKs & End-to-End Receipts
   
   - 7.1 Idempotent CLA Persistence Handshake (`CLA_PERSIST_ACK`)
   
   - 7.2 Link Hygiene & End-to-End Status Reports
   
   - 7.3 Fragments by RF
   - 7.4 Fragments for an Area
8. Operation Under National Rules
9. Conformance
10. Default Values
11. Terms
12. Changes

---

## 1. Overview & Architecture

**HGD-DTN** is a decentralized, store-carry-forward Delay-Tolerant Networking (DTN) routing protocol built on **Bundle Protocol Version 7 ([RFC 9171](https://www.rfc-editor.org/info/rfc9171/))**. It routes cryptographically authenticated bundles across two planes without requiring central servers, custom BPSec contexts, or internet DNS/PKI:

1. **Back-Net Plane (IP):** Any IP path between two nodes, IPv4 or IPv6, over which the TCP convergence layer (`TCPCL`, [RFC 9174](https://www.rfc-editor.org/info/rfc9174/)) runs. What carries it does not matter: the internet, a private or club network, or a radio mesh such as AREDN. The back-net may consist of several networks that are not joined to each other.
2. **RF Plane (Amateur Radio):** HF links and VHF/UHF/microwave links that do not carry `TCPCL`, under automatic control where national rules allow it, otherwise under local or remote control (§ 8).

**Requirement Words:** The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT** and **MAY** in this document are to be interpreted as described in BCP 14 ([RFC 2119](https://www.rfc-editor.org/info/rfc2119/), [RFC 8174](https://www.rfc-editor.org/info/rfc8174/)) when, and only when, they appear in all capitals, as shown here. A plain statement of what a node, station or adapter does also describes required behavior, unless it is marked as a default, an example or optional. Values listed in § 10 are defaults that an operator can change; other values are fixed. Terms are defined in § 11.

---

## 2. Agent Requirements, Component Split & Integrity Scoping

### 2.1 Endpoint Identifiers (EIDs)

- **Node EID:** `dtn://<callsign>/` (e.g., `dtn://w6xyz-1/`), where `<callsign>` is the station's call sign and optional SSID, in lowercase.
- **User EID:** `dtn://<callsign>/<mailbox>`
- **Location Is a Routing Hint, Not an Address:** EIDs carry no grid square, so a mobile or relocated station keeps its EID. A station's current grid travels only in its `ROUTE_ADV` frames (§ 3.1), its gossip record (§ 4), and Block `192`'s `target_grid` (§ 3.3).
- **Area and Group EID:** `dtn://area.<area>/~<group>[/<mark>]`, all in lowercase:
  - `<area>` is a 4- or 6-character Maidenhead grid square, or `global`. A station is inside a grid area if its own grid square begins with `<area>`; every station is inside `global`. The `area.` prefix keeps grids apart from callsigns, some of which (e.g., `GB50RS`) are also valid grid squares.
  - `<group>` is `all` for every station in the area, or `<proponent callsign>/<name>` (e.g., `w6xyz/skywarn`) for the stations there that have joined that group. The proponent is a licensee, so the callsign is without an SSID. `hgd-group` is reserved for group definitions (§ 4.3). `<name>` uses the letters `a`–`z`, digits, `-` and `_`.
  - `<mark>` is `emergency`, `bulletin` or `telemetry`: the originator's declaration of what the message is. Any other word is not a mark.
  - Unlike `target_grid`, the area is part of the destination address, so relays cannot change it without breaking the originator's signature (§ 2.4).

### 2.2 Required BPv7 Agent Capabilities & Component Boundary

Because stock fire-and-forget BPv7 convergence layers report transfers as succeeded upon socket handoff without confirming remote disk persistence, **an HGD-DTN node requires a BPv7 agent and adapter stack providing three explicit primitives**:

1. **Deferred Outbound Transfer Result (`ForwardDataResult`):** The bundle agent (`dtnd`) **MUST** retain an outbound bundle in durable storage until the Convergence Layer Adapter (CLA) explicitly reports `Succeeded` (after receiving `CLA_PERSIST_ACK`) or `Failed` (triggering exponential backoff).
2. **Durable Inbound Persistence Signal:** On receipt, the agent (or a CLA-managed write-ahead bundle store) **MUST** commit the bundle to non-volatile storage (`fsync` / database commit) *before* authorizing the adapter to transmit `CLA_PERSIST_ACK`.
3. **Opaque Extension Block Preservation:** The agent **MUST** store and forward unrecognized extension blocks (`192` and `193`) intact without stripping them.

**Execution Split Across Node Components:**

- **Bundle Agent (`dtnd`):** Owns durable bundle storage, primary/payload block lifecycle, deduplication state, and RFC 9171 § 6.1.1 status report generation.
- **HGD External Router:** Executes the `Step 0 → Step 3` decision tree (§ 6), maintains the gossip table (§ 4), `Heard_Neighbors` table, and node-local `ip_ejected_until` cache, enforces the hop limit, and dispatches next-hop forwarding directives.
- **HGD Convergence Layer Adapter (ECLA / CLA):** Manages `ROUTE_ADV` framing, sends long bundles by RF in fragments and rejoins those it receives (§ 7.3; not those of § 7.4), verifies Block `193` on ingress, rewrites Block `192` in place (recomputing its block CRC), signs/verifies outbound CLA frames, and executes the `CLA_PERSIST_ACK` handshake (§ 7.1).

### 2.3 Fragmentation Rule & Clock-Drift-Safe Bundle Lifetime

1. **Two Kinds of Fragments:** Whether a fragment also has the **`Must Not Be Fragmented` (`0x000004`)** Bundle Processing Control Flag in the Primary Block (`Block 0`) tells which kind it is:
   - **For one RF hop (flag clear):** A node **MAY** cut a bundle into fragments to send it to one next hop by RF, and that next hop rejoins them (§ 7.3). No node passes such a fragment on. One that arrives over the back-net or in an area transmission **MUST** be refused.
   - **For an area (flag set):** The originating node cuts a message for a grid area so that each fragment fits into one area transmission (§ 7.4). Each is a bundle in its own right, and nodes on the way do not rejoin them.
2. **Bundles That Stay Whole:** The originating node **MUST** set `Must Not Be Fragmented` in status reports, key records and bundles addressed to an area, among them the fragments of § 7.4. On other bundles it **SHOULD NOT** set it, since a long bundle may then never get through a slow link. No node cuts a bundle that has this flag.
3. **RTC-Drift-Safe Lifetime ([RFC 9171 § 4.4.2](https://www.rfc-editor.org/info/rfc9171/)):** Off-grid originators without synchronized GPS/NTP clocks **MUST** set Primary Block `Creation Timestamp = 0` and include standard **Bundle Age Extension Block (`Block Type 7`)**, incrementing elapsed dwell time via monotonic uptime ticks at each hop so dead-CMOS RTC jumps never prematurely expire valid bundles.

### 2.4 Split Integrity Architecture (Asymmetric Ed25519 Without Custom BPSec)

Because [RFC 9173](https://www.rfc-editor.org/info/rfc9173/) defines only symmetric `BIB-HMAC-SHA2` contexts and lacks an Ed25519 context, **HGD-DTN** performs asymmetric authentication outside BPSec using private-range BPv7 extension blocks (`192`, `193` and `194`) and CLA frame signatures (no payload encryption is used over amateur RF, § 8 item 2):

1. **End-to-End Originator Integrity (Extension Block `193`, Immutable):**
   
   - The originating node attaches **Block `193`** (`E2E_AUTH`), containing its `signer_callsign` and a 64-byte Ed25519 signature computed over:  
    `SHA-256(canonical_cbor(Primary_Block_0) || payload_bytes(Block_1))`
   
   - Relay nodes **MUST NOT** modify Blocks `0`, `1`, or `193`, preserving end-to-end non-repudiation across any number of hops.
   - **Permanent record:** The originating node keeps a copy of every bundle it originates, with its Block `193`, permanently. The copy **MUST** be in non-volatile storage before the first transfer; a node that cannot store it holds the bundle. Routine frames to `hgd-gossip` and `hgd-list` (§ 4) are exempt.
2. **Hop-by-Hop Integrity (CLA Frame Signature by RF, Block `194` over the Back-Net):**
   
   - Before transmitting a bundle over RF, forwarding node `S` updates mutable **Block `192`** (`rf_hop_count`, `visited_bloom`, `failed_ip_labels`, `skywave_ring_attempts`), recomputes Block `192`'s CRC, and signs the outbound **CLA transfer frame**, using `S`'s Ed25519 node private key, over  
    `SHA-256(cbor(["hgd-hop", receiver_callsign, content]))`, where `content` is  
    `SHA-256(cbor([Primary_Block_0, SHA-256(payload), data(Block_192), data(Block_193)]))`,  
    each part a byte string, empty if the block is absent. The frame carries only the signature. For an area transmission (§ 3.5) `receiver_callsign` is empty.
   - So nobody on the path can change the bundle, or pass the copy on to another station (an area transmission names none, and can be repeated).
   
   - **What this protects:** The originator's signature protects a bundle's content, author and addressee from every relay. It does not cover Block `192`, which relays change. The next node can verify which station handed it a `target_grid`, `visited_bloom` or `rf_hop_count`, but not that the values are right. A faulty or dishonest relay can therefore lose, delay or misdirect a bundle. That risk is accepted, because it can be traced:
   - **Transfer records:** For every bundle that a node accepts from another station, by RF or over the back-net, it keeps what is needed to check that station's signature again: the station's callsign, the time, `Primary_Block_0`, the hash of the payload, the data of Blocks `192` and `193` as received, and the signature. For a bundle received in fragments, those of the first fragment suffice, since only it has the blocks. The node keeps the record in non-volatile storage for `30 days`. Frames to `hgd-gossip` and `hgd-list` are exempt.
   
   - Receiving node `N` verifies the CLA frame signature against `S`'s Ed25519 public key before accepting the bundle or Block `192` state transitions.
   - Over the back-net, `S` updates Block `192` in the same way and signs the copy in extension **Block `194`**, encoded like Block `193`: `S`'s callsign and the same signature as by RF. The next forwarding node replaces the block; for a hop by RF it empties one that is there, and adds none.

### 2.5 Offline Public Key Resolution (Zero-PKI)

Nodes resolve peer `callsign -> ed25519_pubkey` mappings locally without central certificate servers using three offline mechanisms in priority order:

1. **Pre-Loaded Keyring (optional):** A file of keys that the operator chooses to load, obtained in any way (e.g., USB/QR). Each key in it is pinned if none is pinned for that callsign. It never replaces a pinned key, and being in a keyring does not make a key verified.
2. **Gossip Sync:** Nodes on the back-net propagate peer 32-byte Ed25519 public keys inside gossip records (§ 4), caching them persistently for off-grid use.
3. **Always-Present `ROUTE_ADV` Key + TOFU:** Every `ROUTE_ADV` frame includes the sender's 32-byte Ed25519 public key (`key 8`) self-signed by `key 9`. Receivers pin previously unknown callsigns via **Trust On First Use (TOFU)**, and reject a different key for a pinned callsign, however long the callsign has been silent, unless one of these vouches for it:
   - a key change signed by the pinned key;
   - a recovery record signed by the station's recovery key;
   - endorsements of the new key by other stations, after a waiting period;
   - the local operator.

**No Registry:** HGD-DTN requires no external registry of keys or identities, and none is planned. Each operator decides whose keys to trust, so two stations may differ on whether a key is verified.

A pinned key is **verified** at a node once either of these holds:

- **Confirmed:** the node's operator has confirmed it with its holder, e.g., in person, by QR code, or by reading a fingerprint over the air;
- **Endorsed:** enough endorsers (below) have endorsed it.

The operator's own decision overrides every record. It can pin another key, and it then also clears the recovery key on record for that station.

**Where Block `193` is checked.** Every bundle carries Block `193`; any node refuses one without it. The signature is checked as follows, so that a failed check causes no traffic beyond the first hop:

| Node | Check |
|---|---|
| **First relay:** the bundle's source is the sending station `S` itself | Refuses the bundle unless Block `193` verifies under the key pinned for `S`. The refusal says which error applies: **wrong key**, or **key needed** if no key is pinned. |
| **Later relays** | Do not refuse a bundle because of its signature, since they may not yet have heard of a key change. The exception is a station whose operator requires verified keys and that would be the first to send the bundle by RF (§ 8 item 6). |
| **Recipient** | Delivers the bundle in any case, flagged as *verified*, *unverified* (the key is not pinned, or is pinned but not verified) or *wrong key*. |

- On **key needed**, `S` sends its key (a `ROUTE_ADV` by radio, its gossip record over the back-net) and then the bundle again. If the key still has not arrived after three tries, `S` leaves that node alone for `45 min`. On **wrong key**, `S` tells its operator and sends the bundle to no one for `6 h`, since it does not hear when its key change is accepted. The exception is a station that holds a record of its own key change (next item). Neither error counts as a link failure.
- The errors travel in the acknowledgment by radio (§ 7.1, status `4` and `5`). Over `TCPCL` they are refusal reasons: `Not Acceptable` for a wrong key, `Unknown` for key needed. (A third reason, `0xF0`, is not a key error: § 8 item 6.) If `S` has changed its key, it answers a wrong key by sending its key change, and then the bundle again: over the back-net in a `KEYS` frame, by radio as set out under **Key Records**. If that is refused as a wrong key too, the `6 h` apply.
- **Any station that hands over a bundle** **MUST** have its key pinned, or gets **key needed**; otherwise an unknown station could claim to relay what it wrote itself. Its signature (§ 2.4 item 2) **MUST** verify under that key, or it gets **wrong key**. Over the back-net, a bundle without Block `194`, or with one by another station than the previous node, is refused for good.
- For a bundle that `S` only relays, a refusal does not hold up its other bundles, except while its key is on the way. After **key needed** it sends its key; after **wrong key** its key change, if it has one, once for that bundle. If that does not help, it sends the bundle to another station.
- A bundle to the receiving node's own `hgd-gossip` is exempt from both errors and needs no Block `194`: the records in it are checked by themselves.
- A `final` copy (§ 3.3) for an area, from an originator with no key pinned, is delivered and flagged rather than refused. It goes no further, and a sender of an area transmission waits for no answer.
- The recipient keeps the signature until `1 h` after the bundle expires, and works the flag out when asked, so that a key learned or verified later counts. A node also keeps, for as long, who refused the bundles it originated, and why.
- A signature that verifies under a pinned key is still required for an area transmission (§ 3.5), to answer a query (§ 4.2), and to accept a group definition or key change.

**Key Records.** One signed record serves as a key change and as an endorsement, depending on who signs it (about `165 bytes`):

```cbor
{
  1: "hgd-key",       ; fixed text, so that the signature cannot be reused for another record
  2: "W6XYZ-1",       ; callsign (tstr): station the key belongs to
  3: h'...',          ; its ed25519_pubkey (bstr .size 32)
  4: h'...',          ; the key it replaces (bstr .size 32), or null if none
  5: "K6ABC-2",       ; signer_callsign (tstr)
  6: h'...'           ; ed25519_sig (bstr .size 64): the signer's signature over keys 1..5
}
```

A **recovery record** names the station's recovery key, a second Ed25519 key that its operator creates at setup and keeps offline (about `230 bytes`):

```cbor
{
  1: "hgd-recover",   ; fixed text
  2: "W6XYZ-1",       ; callsign (tstr)
  3: h'...',          ; the station's ed25519_pubkey (bstr .size 32) from now on
  4: h'...',          ; its recovery public key (bstr .size 32)
  5: 0,               ; number (uint): 0 in the first record, higher in each later one
  6: h'...',          ; ed25519_sig (bstr .size 64): the recovery key's signature over keys 1..5
  7: h'...'           ; ed25519_sig (bstr .size 64): signature over keys 1..5 with the key in key 3
}
```

| Use | Record and signer | Effect |
|---|---|---|
| Key change | Key record signed with the station's old key | Replaces the pinned key at once. The new key is verified if the old one was. |
| Lost or stolen key, main route | Recovery record | Replaces the pinned key at once. The new key is verified if the old one was. |
| Lost or stolen key, fallback | Key records from enough endorsers, naming the old key in key 4 | Replaces the pinned key after the waiting period. The new key is verified. |
| Vouching for a key | Key records from enough endorsers, with `null` in key 4 | Marks the pinned key verified at once. |

- **Matching:** A key record that replaces a key counts only if its key 4 equals the key now pinned for the station. No key record brings back a key that has been replaced. A vouching record counts only if key 3 equals the pinned key.
- **Recovery Key:** A node with no recovery key on record for a station stores the one in a recovery record whose key 3 equals the pinned key, with its number. From then on it accepts a recovery record for that station only if it names the same recovery key and has a higher number, whichever key is pinned. Both signatures must verify.
  - A station makes its first recovery record at setup, before it goes on the air, and a new one with each key change. A thief who got there first could name a recovery key of their own.
  - The operator keeps each recovery record offline together with the recovery key. It needs the station key's signature too, so it cannot be made again once that key is lost.
  - The recovery key cannot be changed in this version. A station that has lost it as well needs the fallback, or each operator's own decision. After the fallback it has no usable recovery key at nodes that hold the lost one.
- **Endorsers:** A station counts as an endorser at a node only if that node's operator has **confirmed** its key and has not excluded it. A key that is merely endorsed does not make its holder an endorser, so invented stations cannot vouch for more of them. An endorser keeps its standing through its own key change or recovery record, but not if endorsers replaced its key; the operator must then confirm the new key. Callsigns do not show whether two stations have the same licensee: the operator judges that. As a minimum, the callsigns without the `-<n>` suffix **MUST** differ from each other and from the station's.
- **Number of Endorsers:** Set by the operator, at least `2`, which is also the default.
- **Waiting Period:** `7 days` by default, set by the operator and measured by the node's own running time. It begins when enough endorsements are held, and begins again whenever the node receives anything new from the station that verifies under the pinned key: a `ROUTE_ADV` (also one inside a `heard_rf`) or gossip record with a higher `adv_seq`, a bundle it has not seen before, a transfer signature or an acknowledgment. A station that still uses its key and is heard is therefore never replaced this way. Meanwhile the pinned key stays in force, and the node tells its operator, who can confirm or reject the new key at once.
  - A thief who goes on using a stolen key prevents this route too. The recovery key or the operator's decision settles it.
  - A station that is not heard for the whole period can be replaced wrongly. Its recovery record undoes that at once, but only at nodes that already had its recovery key on record. Elsewhere the wrong key's holder could name a recovery key first, and only the node's operator can put that right.
  - An operator who has lost both keys can start at once as a new station, with an unused SSID.
- **Withdrawing Trust:** A node keeps every record it acted on. If its operator excludes an endorser, every endorsement by that station stops counting there. Keys that no longer have enough endorsers are unverified, and replacements that no longer have enough are undone: the earlier key is pinned again, and key changes signed with the undone key go with it. So does a recovery key that was first stored under the undone key. Other recovery records and the operator's own decisions stand.
- **Reissued Callsigns:** Pins do not expire, since that would let an impostor simply wait. The new holder of a callsign uses the fallback. If the former holder objects, by using the key or a recovery record, the operator decides.
- **Over the back-net,** records travel in the `KEYS` frame of § 4, sent just before any gossip record that depends on them. Both kinds of record go in it. Stations keep the records they accept, so that one that missed several changes can follow them in order. For a day after accepting a record, a station also sends it with its own record to every gossip peer. Without that, two endorsements that enter the network at different stations might never meet.
  - A node also keeps and passes on a valid endorsement by a station that is not an endorser there, but does not count it unless its operator confirms that station's key. It holds at most `20` of these from one licensee, i.e., from all stations with the same callsign without the `-<n>` suffix. Endorsements about a key that has since been replaced do not count towards that limit.
- **By radio,** an array of records is the payload of an ordinary bundle to `dtn://<callsign>/hgd-key`. For a key change the station sends it, and signs both the bundle and its transfer frame with its old key, which it therefore keeps. It signs nothing else with that key, and sends the change to a neighbor only when that neighbor has refused a bundle over the key, at most twice before it leaves the neighbor alone for `45 min`. Only the last old key is kept, so a neighbor that missed two changes needs the back-net or a recovery record. An endorsement is sent by the endorser. The first relay thus always sees a key it has pinned, except in the next case.
- **Recovery by Radio:** A station sends its recovery record to a neighbor's own `hgd-key` when it first hands that neighbor a bundle, and again after a recovery. A node applies a valid recovery record in such a bundle before it checks the bundle's signatures (§ 2.4), so that a station with a new key is not refused.

### 2.6 What the Modem Must Provide

HGD-DTN does not require any particular modem, waveform or data rate. It needs the functions below on each RF link. The modem may provide them, or a link layer or the adapter may add them (e.g., AX.25 on a packet radio link).

| Function | Needed for | Without it |
|---|---|---|
| **Sessions with error correction (ARQ):** a connection between two stations that delivers bytes complete and in order, in both directions, and reports when it ends or a call fails | Bundle transfers and `CLA_PERSIST_ACK` (§ 7.1) | Not usable |
| **The other station's callsign** for each session | Transfer signatures (§ 2.4), routing | Not usable |
| **Broadcast frames:** short frames sent once to all who can hear, unacknowledged | `ROUTE_ADV` (§ 3.1), area transmissions (§ 3.5) | Not usable |
| **Channel-busy detection** before transmitting | All transmissions under automatic control | Links under local or remote control only |
| **Link margin in dB** for the frames it decodes: how far the signal is above the weakest one with which the modem can hold a session, both measured in the same bandwidth. The adapter can work it out from a signal-to-noise ratio | Choosing the next hop (§ 5, § 6) | Not usable for routing by RF |
| **Decoding other stations' sessions** | Traffic-only discovery (§ 3.1), estimating other stations' queues (§ 5) | Works, but the station advertises periodically and counts only its own transfers |

- **ARQ does not replace `CLA_PERSIST_ACK`.** ARQ shows that the bytes arrived, not that the bundle is in durable storage.
- **No encryption:** The modem **MUST NOT** encrypt (§ 8 item 2).
- **Same modem at both ends:** Two stations can use an RF link only if their modems work with each other, which may depend on the version. This specification does not ensure that. Stations that share a channel agree on a modem.
- In this document, "ARQ" means the first function in the table, however it is provided.

---

## 3. Wire Formats (CBOR & RFC 9171 Block Rules)

### 3.1 Link-Establishment Routing Advertisement (`ROUTE_ADV`)

Transmitted under automatic control, on channels where that is allowed (§ 8 item 1), at the interval set out below, after passing busy-channel detection. It is about `130 bytes` long without a reachability label and `142 bytes` with one of 9 characters. It is strictly a **two-way link-establishment and routing-state frame**, not a propagation beacon:

```cbor
{
  1: "W6XYZ-1",       ; callsign (tstr) - also identifies the station
  2: "CM98jp",        ; 6-char Maidenhead grid square (tstr)
  3: 2,               ; backnet_state (uint): 0=None, 1=Local, 2=Wide (§ 3.2)
  4: "w6xyz/bay",     ; ip_label (tstr or null): reachability label of the node's main back-net endpoint (§ 3.2)
  5: 4,               ; queue_depth (uint, 0-255): active outbound RF bundle queue count
  6: 0x001C,          ; rx_band_mask (uint): bitmask of monitored HF/VHF channels
  7: 1042,            ; adv_seq (uint32): monotonic sequence counter (GPS/NTP-independent)
  8: h'...',          ; ed25519_pubkey (bstr .size 32): node Ed25519 public key
  9: h'...'           ; ed25519_sig (bstr .size 64): full 64-byte Ed25519 signature over keys 1..8
}
```

- **Interval:** On each channel, a node sends one `ROUTE_ADV` every `T` seconds, where  
  `T = max(adv_interval, N * A / adv_share)`  
  - `adv_interval` is `750 s`.
  - `N` is the number of stations heard on the channel within `neighbor_age` (§ 5), the node itself included.
  - `A` is the time in seconds that the node's modem takes to send one `ROUTE_ADV`.
  - `adv_share` is `0.05`: the share of the channel's airtime that the advertisements of all these stations together may use.
  - Each interval is varied at random by up to 16% either way (`±120 s` at `750 s`). A `ROUTE_ADV` sent for another reason (§ 2.5, § 3.2) starts a new interval.
- **Optional Traffic-Only Discovery Mode:** On narrow or heavily congested segments, a node **MAY** suppress periodic `ROUTE_ADV` transmissions (`adv_interval = 0`) and populate `Heard_Neighbors` passively by overhearing active ARQ bundles and `CLA_PERSIST_ACK` exchanges, if its modem can decode them (§ 2.6), restricting periodic `ROUTE_ADV` frames to less crowded bands.
- **Clock-Drift Independence:** Replay protection uses monotonic sequence comparison (`new.adv_seq > last_seen.adv_seq`, with 32-bit wrap-around tolerance) rather than wall-clock timestamps.

### 3.2 Back-Net Health Liveness & State-Transition `ROUTE_ADV`

State depends only on which other HGD-DTN stations a node can reach, not on which network carries the link. Every `60 s`, a node with any IP connectivity, whatever its state, probes up to `4` stations from its gossip table (§ 4) and its configured bootstrap peers, preferring stations in other Maidenhead fields (the first two letters of the grid). A probe succeeds if a `TCPCL` session with the expected station (below) is open or can be opened.

- `backnet_state = 2` (**Wide**): Probes to stations in `>= 2` different fields, neither of them the node's own, have succeeded within the last `180 s`.
- `backnet_state = 1` (**Local**): At least one probe has succeeded within the last `180 s`, but the condition for state 2 is not met.
- `backnet_state = 0` (**None**): No other station can be reached by IP (triggers immediately after `3` consecutive probe rounds without a success).
- **Immediate Back-Net Loss `ROUTE_ADV`:** Whenever `backnet_state` transitions downward (`2 -> 1`, `2 -> 0`, or `1 -> 0`), the node schedules a single **priority `ROUTE_ADV` frame** (within `5–15 s` random jitter after passing busy-channel detection) with incremented `adv_seq` and `ip_label = null`.

**Reachability Labels.** Private networks reuse the same addresses, so an address means something only within a network. Each back-net endpoint therefore carries a label (at most `16` bytes) that names a set of stations which can normally reach each other and are likely to be cut off together:

- **`internet`** is reserved for endpoints reachable from the public internet.
- **Any other label** is `<callsign>/<name>`, in lowercase and with the characters of a group name (§ 2.1). Whoever runs the network picks it under their own callsign, so no registry is needed. A large network can use one label for each part that may be cut off as a whole.
- **Usable endpoints:** A node's operator lists the labels it can connect to. An entry may be a callsign alone, for all of its labels. A node **MUST NOT** connect to an endpoint whose label is not listed.
- **Expected station:** After connecting, a node compares the node ID in the peer's `TCPCL` session initialization with the station it meant to reach. If they differ, it closes the session, sends nothing, and treats the attempt as failed.

### 3.3 BPv7 Geographic Routing Extension Block (`Block Type 192`)

- **Mutable Per-Hop Block:** Updated by each relay CLA prior to forwarding.
- **Block Processing Control Flags (RFC 9171 § 4.2.4):** **MUST** be set to **`0x00`** (preventing intermediate non-HGD nodes from deleting the bundle under flag `0x04` or discarding the block under flag `0x10`).
- **CRC Requirement (RFC 9171 § 5.6 Step 3):** Whenever a node modifies any field in Block `192`, it **MUST recompute and update Block `192`'s block CRC** (matching the block's CRC type field) before passing the bundle to `dtnd` or transmitting it onward.

```cbor
{
  1: "FN31pr",        ; target_grid (tstr): 4- or 6-char destination grid
  2: 0,               ; rf_hop_count (uint): incremented ONLY on RF persistence transfers (limit 8, § 6)
  3: h'0000...00',    ; visited_bloom (bstr .size 16): 128-bit Bloom filter, k=4 odd-step hashes
  4: ["k6abc/north"], ; failed_ip_labels (array of tstr, max 3): labels found unreachable (§ 6, Step 1c)
  5: 0,               ; skywave_ring_attempts (uint): outer-ring back-net skywave hops tried (max = 2)
  6: 1042,            ; target_grid_seq (uint32): adv_seq of the location report target_grid came from (0 = supplied by originator's user)
  7: true             ; final (bool): present only when true
}
```

- **Location Hint Update (Mobile Destinations):** The originator sets `target_grid` from the newest location report it holds for the destination station (a verified `ROUTE_ADV` or gossip record) and sets `target_grid_seq` to that report's `adv_seq`, or to `0` if the grid was supplied by the user. A relay holding a verified report from the destination station with `adv_seq > target_grid_seq` (with the § 3.1 wrap-around tolerance) replaces `target_grid` and `target_grid_seq` from that report before routing, recomputing the Block `192` CRC. Later nodes cannot check that the report exists; the transfer records (§ 2.4 item 2) show which station made the change.

- **Final Copies:** A station that receives a bundle marked `final` stores and delivers it, but **MUST NOT** forward it. The field is left out when it does not apply; `false` is not a valid value.

- **Area Destinations:** For a grid area (§ 2.1), `target_grid` is the area and `target_grid_seq` is `0`.

- **Deterministic Odd-Step Double-Hashing Bloom Filter (`m = 128`, `k = 4`):**
  - Compute `H = SHA-256(uppercase_ascii(callsign))`.
  - Extract two 64-bit unsigned little-endian integers and force `h2` odd so `gcd(h2, 128) = 1`:  
    `h1 = u64_le(H[0..8])`  
    `h2 = u64_le(H[8..16]) | 1`
  - For `i` in `0..4`, set bit index `(h1 + i * h2) mod 128`. Forcing `h2` odd guarantees all 4 probe indices per callsign are distinct, yielding an empirical false-positive rate of **≈ 0.444%** at `rf_hop_count = 8`.

### 3.4 BPv7 End-to-End Originator Auth Extension Block (`Block Type 193`)

- **Immutable Originator Block:** Never modified by intermediate relays.
- **Block Processing Control Flags:** **MUST** be set to **`0x00`**.

```cbor
{
  1: "W6XYZ",         ; signer_callsign (tstr): originating station callsign
  2: h'...'           ; ed25519_sig (bstr .size 64): Ed25519 signature over SHA-256(Block_0 || Block_1)
}
```

### 3.5 Area Transmission Frame

An area transmission sends one bundle for a grid area (§ 2.1) once by radio, to every station that can hear it. The frame is:

| Bytes | Content |
|---|---|
| 1 | `0x03` (a `ROUTE_ADV`, being a CBOR map, never starts with this value) |
| 64 | The transmitting station's Ed25519 signature, computed as for a transfer frame (§ 2.4 item 2), with an empty `receiver_callsign` |
| rest | The bundle, with `final` set in Block `192` and the transmitting station in its Previous Node block |

- It is sent as `ROUTE_ADV` is: after busy-channel detection, with no ARQ session up, in at most `8` parts, each sent once (§ 3.6). If the modem's broadcast frame holds `F` bytes, the bundle can therefore have at most `8 × (F − 4) − 65` bytes, e.g., `887` for `F = 123`. A receiver that misses a part does not get the bundle. A longer message goes in several bundles, each with a transmission of its own (§ 7.4).
- A station **MUST NOT** transmit a bundle this way unless all of these hold:
  - its address names a grid area and ends in a purpose mark (§ 2.1);
  - the originator's key is known and Block `193` verifies under it;
  - the originator is not on the station operator's list of blocked callsigns;
  - if the operator requires verified keys (§ 8 item 6), the originator's key is verified or the operator has approved the originator or the bundle;
  - the bundle requests no status reports.
- A receiver takes the bundle only if it is addressed to a grid area, is marked `final`, and passes the checks of § 7.1 item 2, with the station in the Previous Node block as `S`. It sends no acknowledgment.

### 3.6 RF Framing

This is what a node gives the modem to send, and what it gets from it. Over the back-net, `TCPCL` does this job.

**In an ARQ session,** each station sends a stream of frames, in both directions and in any order:

| Bytes | Content |
|---|---|
| 4 | Length of the rest of the frame, type included (unsigned, most significant byte first) |
| 1 | Type |
| rest | Content |

| Type | Content |
|---|---|
| `0x03` | **Transfer frame:** the 64-byte signature of the sending station (§ 2.4 item 2), then the bundle |
| `0x04` | **Acknowledgment:** a `CLA_PERSIST_ACK` (§ 7.1) |

- **Sender and receiver** are the two stations of the session, as the modem reports them (§ 2.6). A node processes no frame before it knows the other station's callsign.
- **Other types** are ignored. `0x00` to `0x02` are reserved for unsigned test frames and **MUST NOT** be accepted on the air.
- **Bad length:** After a length of `0`, or of more than `1 MiB`, the node discards what it has received and not yet processed.
- **End of a session:** An incomplete frame is discarded. A bundle that has not been acknowledged by then counts as not transferred, and is sent again later (§ 7.1), or from its last acknowledged fragment (§ 7.3). A receiver that has already stored it acknowledges the repeat.
- **Hanging up:** Only the station that called ends the session in the normal case, since the other may still be sending. It does so when it has nothing more to send, nothing of its own is unacknowledged, and nothing has arrived for `20 s`. It also does so if an acknowledgment is still missing `120 s` after the modem has delivered the bundle. Both times are defaults.
- **Length of a session:** If the modem does not send the station's call sign during a session, the session **MUST** end before the identification interval (§ 8 item 1) has passed.

**In broadcast frames,** a `ROUTE_ADV` (§ 3.1) or an area transmission (§ 3.5) is sent without a length, in `1` to `8` parts. Each part fills one broadcast frame of the modem, except that the last may be shorter:

| Bytes | Content |
|---|---|
| 2 | The first 2 bytes of the SHA-256 hash of the whole |
| 1 | Index of this part, from `0` |
| 1 | Number of parts |
| rest | This part of the content |

The receiver puts the parts together by index. The first byte of the whole tells what it is: `0x03` for an area transmission, otherwise a `ROUTE_ADV`.

---

## 4. Back-Net Control Plane (IP Only)

Nodes on the back-net keep a **gossip table** of signed records, one per station on the back-net, synchronized by push-pull gossip. Gossip is not sent over the RF plane; it lets any node on the back-net resolve the endpoints, public key and current grid of other stations there, and which RF-only stations each gateway can hear. A station on two networks passes the records of each to the other. A node may thus hold records of stations that it cannot connect to itself.

**Gossip Record** (one per station). A station re-signs its own record with an incremented `adv_seq` whenever any field changes, and at least every `ttl_s / 2` while it is on the back-net:

```cbor
{
  1: "W6XYZ-1",       ; callsign (tstr)
  2: "CM98jp",        ; grid6 (tstr): current 6-char Maidenhead grid square
  3: 2,               ; backnet_state (uint): as § 3.2
  4: [["w6xyz/bay", "10.4.0.1", 4556],
      ["internet", "2001:db8::1", 4556]],
                      ; endpoints (array, max 4), in the station's order of preference, each as
                      ;   [reachability label (§ 3.2), IPv4 or IPv6 address or host name (tstr), TCPCL port (uint)]
                      ;   (keys 5 and 6 are not used)
  7: 1042,            ; adv_seq (uint32): same per-station counter as ROUTE_ADV key 7
  8: 3600,            ; ttl_s (uint): record lifetime from receipt
  9: [[h'...', 12, 3]],; heard_rf: RF-only stations heard within neighbor_age (§ 5), each as
                      ;   [that station's latest signed ROUTE_ADV (bstr), margin_db (int), band index (uint)]
  10: h'...',         ; ed25519_pubkey (bstr .size 32)
  11: h'...'          ; ed25519_sig (bstr .size 64): signature over all other keys
}
```

**Gossip Frames**, carried as payloads of ordinary bundles (administrative-record flag clear) to `dtn://<callsign>/hgd-gossip` over `TCPCL` only:

```cbor
[0, [["W6XYZ-1", 1042], ...]]   ; SUMMARY: (callsign, adv_seq) for every record held
[1, ["K6ABC-2", ...]]           ; PULL: callsigns whose records the sender lacks or holds stale
[2, [h'...', ...]]              ; RECORDS: signed gossip records
[6, [h'...', ...]]              ; KEYS: key records (§ 2.5); types 3 to 5 are in § 4.2
[7, [h'...', ...]]              ; ACKS: CLA_PERSIST_ACKs for bundles handed over on the back-net (§ 7.1)
```

- **Exchange Schedule:** Every `60–120 s` (randomized), and immediately whenever its own record changes, a node sends `SUMMARY` to `2–3` peers with a usable endpoint, chosen at random from its table. While it holds no record of one or more of its configured bootstrap peers, at least one of the `2–3` **MUST** be such a peer, each in turn, even if the node knows other stations. The receiver answers with `RECORDS` for entries the sender lacks or holds at a lower `adv_seq`, and `PULL` for entries the receiver lacks or holds at a lower `adv_seq`.
- **Validation:** Discard any record whose `adv_seq` is not greater than the stored record's, or whose signature does not verify under the public key resolved for its callsign by § 2.5 (the pinned key, or TOFU for a callsign with no key on record). A record whose key 10 conflicts with the pinned key for that callsign is rejected. Records inside `heard_rf` are verified as `ROUTE_ADV` frames (§ 3.1) under the same rule before use.
- **Expiry:** A record expires `ttl_s` seconds after the receiving node first stored it. On expiry, the node keeps `(callsign, adv_seq)` as a tombstone for `24 h` and discards any record for that callsign with `adv_seq` at or below the tombstone, so an expired record cannot be re-imported from a peer that still holds it.
- **Host Names:** An address is preferred to a host name, which stops working when its name server cannot be reached.
- **Gateway Reachability:** A gateway lists in `heard_rf` the RF-only stations (`backnet_state = 0`) it has heard, so nodes on the back-net can reach an isolated station through a gateway that hears it (§ 6, Step 1a).

### 4.1 `GLOBAL` Distribution

A bundle addressed to `area.global` (§ 2.1) goes to every station that can be reached over the back-net. Only this section, not the steps of § 6, decides where it goes. Networks that share no station do not receive each other's `GLOBAL` bundles until one does; the comparison below then carries them across.

- **On the back-net (`backnet_state >= 1`):** A station keeps the bundle until it expires, delivers it locally, and sends a copy to `3` online peers chosen at random. It leaves out stations in `visited_bloom` and the one it got the bundle from, and replaces a peer whose transfer fails. With fewer peers known, it sends the remaining copies when more appear. The copies are not marked `final`: each receiver does the same. A station that already has the bundle ignores another copy.
- **Off the back-net (`backnet_state = 0`):** Only the station that originated the bundle sends it by radio, and only directly to a station heard within `neighbor_age` that reports `backnet_state >= 1`, one with state `2` if there is any, chosen by the weights of § 6 Step 2. It then gives up its copy. With no such station in range, it waits. Any other station keeps its copy until it is on the back-net again.
- **Arriving by radio:** A station off the back-net does not take a `GLOBAL` bundle by radio, unless the copy is marked `final`. The sender keeps its copy and may try again.
- **Never from the back-net to the RF plane,** except to a station that asks by radio (§ 4.2). `GLOBAL` bundles are not sent as area transmissions (§ 3.5).
- **Block `192`** is optional on these bundles, since there is no target grid.
- **Comparison:** On regaining back-net connectivity, and then about every `5 min`, a station asks one online peer chosen at random which `GLOBAL` bundles it holds, and requests those it lacks (§ 4.2).

### 4.2 Lists and Requests

A station can ask another which area, group and `GLOBAL` bundles it holds, and request copies. Three more frames in the format of § 4 serve this. `hash` is the first 16 bytes of SHA-256 over the bundle's encoded primary block, as in § 7.1; for a fragment (§ 7.4) it is the identifier of § 7.3, and each fragment is listed and requested by itself.

```cbor
[3, [["cm98", "W6XYZ-1", "all", h'...']]]     ; QUERY: area (a grid or "global"), originator's callsign, group, after (hash);
                                              ;   each may be null, and those given must all match
[4, [[query fields], [[h'...', "dtn://area.cm98/~all", "dtn://w6xyz-1/", 267, 1766400000], ...]]]
                                              ; LIST: the query, then hash, destination, source, size in bytes and
                                              ;   expiry (Unix seconds) of each bundle
[5, [h'...', ...]]                            ; GET: hashes
```

- **Two Addresses:** Frames sent to `dtn://<callsign>/hgd-gossip` go only over the back-net; the comparison of § 4.1 uses it. Frames sent to `dtn://<callsign>/hgd-list` are routed like any bundle for a station, by radio too. The answer goes to the same address at the asking station.
- **Who Is Answered:** Only a station whose Block `193` verifies under a key on record (§ 2.5). A frame from any other station is ignored.
- **`LIST`:** At most `20` unexpired bundles, in ascending order of hash, starting after `after`. A query for a 4-character grid also matches the 6-character grids in it, and the reverse. Bundles for a single station are not listed, nor are those created without a clock.
- **On Receiving a `LIST`:** The station sends a `GET` for the bundles that it lacks, did not originate, and that are addressed to its area and to `ALL` or a group it has joined, and for group definitions (§ 4.3). On the back-net it requests every `GLOBAL` bundle, whatever the group. It requests a bundle at most `3` times an hour. After a full `LIST` over the back-net it sends the next `QUERY`; after one that came to `hgd-list`, that is left to the operator.
- **Answering a `GET`** (at most `20` hashes): The station sends each bundle it holds straight to the asking station, over the back-net if it can, else by radio if the request came to `hgd-list` and it has heard the station within `neighbor_age`. The copy is marked `final` in Block `192`, which is added if missing with the sender's own grid as `target_grid`. The sender keeps its copy, even one marked `final` itself, and drops the request after `60 min`.
- **Outside the Area:** A station does not give out a bundle for an area it is not in. The asking station would hold a `final` copy, and could not pass the bundle on if it were later routed through it.
- **Radio Queries** are sent only when an operator asks.

### 4.3 Group Definitions

A station that proposes a group announces what it is for in a `GLOBAL` bundle (§ 4.1) to `dtn://area.global/~hgd-group`, which every station receives. Its payload:

```cbor
{
  1: "skywarn",       ; name (tstr): the group is <proponent callsign>/<name>, and the proponent is the licensee of the bundle's source
  2: 1766400000,      ; version (uint): higher than in any earlier definition, such as the Unix time
  3: "Storm spotters" ; description (tstr, at most 1000 bytes, no control characters), or null if the group is withdrawn
}
```

- **Who May Change It:** Any station of the proponent and nobody else, since the callsign is taken from the bundle's source, without its `-<n>` suffix. The definition is used only if Block `193` verifies under that station's pinned key (§ 2.5). Otherwise a station keeps it unused until the bundle expires, in case the key or a key change arrives later.
- **Which One Counts:** The highest version. Of two with the same version, the one with the higher description in byte order; `null` is lowest. A definition stays in use after its bundle has expired.
- **Invented Stations:** An SSID that nobody has used yet can be claimed by anyone, and its key is trusted on first use (§ 2.5). A station therefore shows its operator which station a definition came from, and whether that station's key is verified.
- **Effect:** Definitions only inform operators. Bundles to a group are routed and delivered with or without one. A station off the back-net gets definitions by asking for them (§ 4.2).

---

## 5. Neighbor State, Per-Band Tracking & Queue Inference

Each node maintains a `Heard_Neighbors` table keyed by **`(callsign, band)`**:

- **Per-Node Routing State:** `grid`, `backnet_state`, `ip_label`, `advertised_queue_depth`, `adv_seq`, `last_heard_local_tick`.
- **Per-Band Link Metrics:**
  - `margin_db`: Exponentially weighted moving average of the link margin (§ 2.6), updated from **any** frame from `N` that the modem decodes on `band`. It shows how well `S` hears `N`, not how well `N` hears `S`.
  - `last_call`: When `S` last called `N` on `band`, and whether that call **succeeded**, i.e., `N` acknowledged a bundle or fragment, whatever the status. It counts for `result_age`, `2 h`; after that there is no recent call.
  - `arq_fail_count` (reset on successful connect or `45 min` expiry) and `nvis_fail_count` (reset on fresh `ROUTE_ADV` or band change).
- **`neighbor_age`:** How long a station counts as heard. It is `2.4 * T`, with the node's own current interval `T` on that channel (§ 3.1), so `30 min` when `T` is `750 s`, and it grows with the interval. In traffic-only mode it is `30 min`.
- **Eligible:** An entry `(N, band)` is eligible as a next hop for a bundle if all of these hold:
  - `N` was heard on `band` within `neighbor_age`;
  - `margin_db >= 3`, or the last call succeeded and is recent;
  - `arq_fail_count < 2`;
  - `N` is not in the bundle's `visited_bloom`.
- **Preference:** Among eligible entries that a step of § 6 allows, `S` prefers those whose recent call succeeded, then those without a recent call, then those whose recent call failed. A successful call proves the link in both directions; margin does not. Within the first group the weight is `W(N, band) = 1 / (1 + Q_eff(N))`, and in the other two `W(N, band) = max(1.0, margin_db - 1.5 * Q_eff(N))`.
- **Propagation Model (optional):** A node **MAY** have a plug-in that predicts propagation. It can change the order of eligible entries within a step of § 6, and nothing else: it does not make an entry eligible or a step apply. A node **MUST** work without one, and **MUST NOT** assume that another node has one.
- **Active + Passive Virtual Queue (`inferred_sent_since_adv`):**
  - Reset to `0` whenever a `ROUTE_ADV` with higher `adv_seq` is received from `N`.
  - Incremented by `+1` whenever node `S` receives a **`CLA_PERSIST_ACK`** from `N` **OR**, if its modem can decode other stations' sessions (§ 2.6), an ARQ data/ACK frame addressed to `N` on the monitored channel.
  - Effective queue depth:  
    `Q_eff(N) = N.advertised_queue_depth + N.inferred_sent_since_adv`

---

## 6. Next-Hop Selection Algorithm

Let `D(A, B)` be the great-circle distance (km) between the centroids of grids `A` and `B`. Upon holding a persisted bundle (or on neighbor/timer wake), a node `S` checks the hop limit and executes the ordered evaluation below:

- **Hop-Limit Enforcement:** The limit is `8` hops by RF. It bounds relaying, and never prevents delivery to the destination:
  - At `rf_hop_count = 7`, `S` sends the bundle by RF only to the destination itself or, under Step 2, to a neighbor on the back-net. The last hop is thus kept for one that is likely to help.
  - At `rf_hop_count >= 8`, `S` sends it by RF only to the destination itself. Step 1 still applies.
  - Otherwise `S` holds the bundle until it expires.
  - A station that is not the destination and receives by RF a bundle whose `rf_hop_count` is then above `8` deletes it and emits a signed **RFC 9171 § 6.1.1 Status Report (`Deleted`, reason code `5`: *Hop limit exceeded*, with `Must Not Be Fragmented` set)** to `Report-To`.
- **Non-HF Links First:** If a non-HF link (the back-net, VHF or UHF) can take the bundle to its destination or closer to it, use that link; otherwise use HF. The one exception is a destination that only HF reaches and that `S` hears itself (Step 0.2).
- **Final Copies:** A bundle marked `final` (§ 3.3) is never forwarded.
- **`GLOBAL` Destinations:** See § 4.1; the steps below do not apply.
- **Grid-Area Destinations (§ 2.1):** Outside the area, the steps below carry a single copy toward it, with these changes:
  - `target_grid` is taken from the destination address, never from Block `192` as received.
  - Every station whose own grid square is in the area counts as the destination, and is preferred to any station outside it, even one closer to the area's center. A station in the area that is already in `visited_bloom` is not chosen.
  - Step 0.2 is used only if no non-HF link reaches a station in the area. It then applies at any distance, to stations in the area heard within `neighbor_age`; being within `100 km` of `target_grid` does not qualify a station outside the area.
  - Step 1b does not apply.
  - If `S` has held the bundle for `60 min`, knows of no station in the area, and has no next hop closer to it, `S` makes an area transmission (§ 3.5) if it is within `400 km` of `target_grid`. It keeps its copy, which still goes to a station in the area if one becomes known.
- **Inside the Area:** The first station in the area to receive the bundle keeps it until it expires, delivers it locally, and sends copies marked `final`:
  - one area transmission (§ 3.5), if the bundle qualifies;
  - one copy over the back-net to each other station it knows in the area that is online there, whether or not the bundle qualifies for transmission.

### Step 0: Local Delivery & Direct Last-Mile RF

1. **Terminal Mailbox Delivery:** If `target_grid` matches `S`'s immediate local VHF/UHF service area or the destination EID is registered locally, deliver over VHF/UHF or hold in local storage for attended pickup. Upon delivery, emit a signed **RFC 9171 § 6.1.1 Status Report (`Delivered`, with `Must Not Be Fragmented` set)** to `Report-To` and terminate forwarding.
2. **Direct Last-Mile RF:** If `Heard_Neighbors` contains an eligible `(N, band)` entry (§ 5) heard within a third of `neighbor_age` (`10 min` when `T` is `750 s`), with `nvis_fail_count < 1`, that either **is** the destination node, at any distance, or lies within `100 km` of `target_grid` while `D(S.grid, target_grid) <= 400 km`:
   
   - If `N` is the destination node, attempt immediate direct RF delivery on `band`, unless a non-HF link reaches the destination node itself: its last hop has to be HF anyway.
   
   - If `N` is only near `target_grid`, do so only if no non-HF link leads to a station closer to `target_grid`, or to one that lists the destination in its `heard_rf`.
   
   - If that single connect attempt fails (no `CLA_PERSIST_ACK`), increment `nvis_fail_count` for `(N, band)` and immediately fall through to **Step 1 / Step 2**.

### Step 1: Tier 1 — Direct Back-Net IP

- **Preconditions:** `S.backnet_state >= 1` **AND** `bundle_id_hash` is **not** in `S`'s node-local `ip_ejected_until` cache (meaning no active 900 s local IP backoff exists for this bundle).
- **1a. Closest-Peer Convergence:** Lookup peer `P` in the gossip table where:
  - `P` has a usable endpoint (§ 3.2) that is **not** in `S`'s local `failed_ip_peers` backoff cache (`15 min` TTL) and whose label is **not** in Block `192`'s `failed_ip_labels`, **AND**
  - `P` minimizes `D(P.grid, target_grid)`.  
    If `D(P.grid, target_grid) < D(S.grid, target_grid)` (or `P` hosts the destination EID, or lists the destination station in its `heard_rf`), transmit bundle to `P` over `TCPCL`, and await **`CLA_PERSIST_ACK`** if its originator asked for that (§ 7.1 item 4) (do **not** increment `rf_hop_count`).
  - **Bridging Two Networks:** If the gossip table lists the destination station but `S` has no usable endpoint for it, `S` first looks for a peer that has a usable endpoint as above, is not in `visited_bloom`, and also has an endpoint with the same label as one of the destination's. If there is one, `S` sends the bundle to it, whatever its distance, and it passes the bundle on.
- **1b. Skywave-Ring Terminal Fallback:** If `S` is already the closest online back-net gateway to an off-grid `target_grid` (`D(S.grid, target_grid) <= 300 km`), has failed to reach `target_grid` directly over RF for `60 min`, and `skywave_ring_attempts < 2`:
  - Increment `skywave_ring_attempts` by `1` in Block `192` (recomputing Block `192` CRC) and forward over `TCPCL` to an online back-net peer `P_ring` (with a usable endpoint as in Step 1a, and not in `visited_bloom`) located in the **optimal HF skywave ring** (`400 km <= D(P_ring.grid, target_grid) <= 1200 km`) so `P_ring` can illuminate `target_grid` over 40m/20m skywave.
- **1c. Granular Host vs. Network Partition Safeguard:**
  - If IP delivery to candidate peer `P` fails or times out, first record that **endpoint** in `S`'s local `failed_ip_peers` cache (`15 min` TTL). Try `P`'s next usable endpoint, then retry Step 1a with another peer that has the same label if one exists.
  - Append the endpoint's **label** to Block `192`'s `failed_ip_labels` (max 3, FIFO, recomputing Block `192` CRC) **only** when no remaining peers with that label are reachable (or ICMP `Net Unreachable` is received). **Never** append `internet`: if `S` alone has lost it, the label would keep the bundle from stations that still have it.
  - If **no** reachable back-net peer closer to `target_grid` (or in the skywave ring) exists outside `failed_ip_peers` and `failed_ip_labels`, record `ip_ejected_until[bundle_id_hash] = S.local_uptime + 900` in `S`'s node-local cache (and append `S`'s own `ip_label`, unless it is `internet`, to Block `192` *only* if `S.backnet_state == 1`), then fall through to **Step 2**.

### Step 2: Tier 2 — Load-Balanced RF Drain to Any Back-Net-Connected Node

- **Preconditions:** (`S.backnet_state == 0` **OR** `bundle_id_hash` is active in `S`'s local `ip_ejected_until` cache) **AND** `Heard_Neighbors` contains one or more eligible `(N, band)` entries (§ 5) where:
  - `N.backnet_state == 2`, or, if no eligible neighbor has state `2`, `N.backnet_state == 1` and `D(N.grid, target_grid) <= 400 km`, so that a local network carries local traffic when nothing wider is up, **AND**
  - `N.ip_label` is **not** in `failed_ip_labels`.
- **Load-Balanced Choice:** Take the candidates of the most preferred group (§ 5), whatever their distance. Select at random among the **3 with the highest weight** `W`, in proportion to `W`, and call that station. Increment `N.inferred_sent_since_adv` upon receiving `CLA_PERSIST_ACK`.

### Step 3: Tier 3 — RF Geographic Routing

- **Preconditions:** No Tier 1 or Tier 2 path is available. The candidates are the remaining eligible `(N, band)` entries (§ 5).
- **Step 1b Comes First:** While `S` meets the conditions of Step 1b except for the `60 min`, and knows a peer that Step 1b could use, it uses Step 3 only to send to the destination itself. Otherwise a relay by RF would take the bundle away before Step 1b's turn.
- **Destination First:** If the destination itself is a candidate, `S` sends the bundle to it, at any distance.
- **Holding:** If `S` is itself at a workable distance, `400 km <= D(S.grid, target_grid) <= 1200 km`, it is as well placed as the stations it would choose. It keeps the bundle for `60 min` after receiving it, while Steps 0 to 2 and the rule above still apply, and only then passes it on. Without this, a bundle for a station that is off the air would use up its hops within a short time.
- **Choice,** in this order, if `rf_hop_count < 7`:
  1. **Workable distance:** candidates with `400 km <= D(N.grid, target_grid) <= 1200 km`, a distance that HF normally covers. Among them, `S` chooses as in Step 2.
  2. **Nearest to the destination:** if there are none, the candidate with the smallest `D(N.grid, target_grid)`; if several are equally near, `S` chooses among them as in Step 2.
- **No Progress Required:** `N` can be farther from `target_grid` than `S` is. On HF, a station beyond the destination may reach it when a nearer one cannot. Holding, the hop limit and `visited_bloom` keep a bundle from wandering.
- **Grid-area destinations:** Holding does not apply, and only candidates closer to the area than `S` count, the nearest first, so that a station near the area can transmit to it (see above).

---

## 7. Hop-by-Hop CLA Persistence ACKs & End-to-End Receipts

Because RFC 9171 omits native hop-by-hop custody signals, **HGD-DTN defines hop-by-hop persistence acknowledgment at the Convergence Layer Adapter (CLA) boundary** (`ForwardDataResult` semantics) without BIBE outer-bundle encapsulation overhead:

### 7.1 Idempotent CLA Persistence Handshake (`CLA_PERSIST_ACK`)

- **Canonical Bundle Identifier (`bundle_id_hash`):** Defined across all whole bundles as the **first 16 bytes (128 bits)** of `SHA-256(canonical_cbor(Primary_Block_0))`. Fragments have their own (§ 7.3).
1. **Sender Retention:** Sender `S` retains the bundle in durable storage (`dtnd` holding queue pending `ForwardDataResult`) and executes exponential retransmission backoff (`5 min -> 15 min -> 45 min`) until its CLA receives a verified `CLA_PERSIST_ACK` from next hop `N` (or an end-to-end Status Report).
2. **Receiver Validation, Commit & Idempotent Duplicate Handling:** Upon receiving a CLA bundle frame over RF or IP (`TCPCL`), receiver `N`'s CLA:
   
   - Checks whether `Is a Fragment` (`0x000001`) is set in `Primary_Block_0`, and `Must Not Be Fragmented` is not. If so, § 7.3 applies, and the steps below apply to the rejoined bundle. If both are set, § 7.4 applies, and so do the steps below.
   
   - Validates `S`'s CLA frame signature (§ 2.4 item 2), requires Block `193` to be present, and, if `S` is the bundle's source, checks its signature as § 2.5 sets out.
   
   - Checks its persistent **Seen-Bundle Deduplication Store** keyed by `bundle_id_hash`:
    - **Case A (New Bundle):** `N`'s CLA updates Block `192` in place (inserting `S`'s callsign into `visited_bloom` via odd-step hashing, incrementing `rf_hop_count` by `1` if received over RF, and recomputing Block `192`'s CRC), hands the bundle to `dtnd`, awaits durable non-volatile commit (`fsync` / SQLite commit) of both the bundle and deduplication record, and then transmits a signed `CLA_PERSIST_ACK (PERSISTED)` CBOR frame:

      ```cbor
      {
        1: h'...',          ; bundle_id_hash (bstr .size 16): SHA-256(Primary_Block_0)[0..16]
        2: "K6ABC-2",       ; receiver_callsign (tstr)
        3: 1,               ; status (uint): 1 = PERSISTED, 2 = refused for good, 3 = not taken now,
                            ;                4 = wrong key, 5 = key needed (§ 2.5)
        4: h'...'           ; ed25519_sig (bstr .size 64): Ed25519 signature over keys 1..3
      }
      ```

    - **Case B (Already Persisted / Delivered Duplicate Retry):** If `N` already holds `bundle_id_hash` in its persistent store or deduplication log (because a prior `CLA_PERSIST_ACK` was lost to fading), `N` **MUST NOT** enqueue a duplicate copy and **MUST NOT** re-increment `rf_hop_count`, and **MUST immediately re-emit `CLA_PERSIST_ACK (PERSISTED)`** so `S` can release its forwarding copy.
3. **Sender Release:** Only upon receiving `CLA_PERSIST_ACK (PERSISTED)` with the `bundle_id_hash` of the whole bundle does `S`'s CLA report `ForwardDataResult::Succeeded` to `dtnd`, allowing `dtnd` to delete its active forwarding copy (retaining only its `bundle_id_hash` deduplication entry).
4. **Over the Back-Net, Only on Request:** Items 1 to 3 describe transfers by RF, where every one is acknowledged. Over the back-net, `N` acknowledges a bundle only if its originator set the flag **acknowledgment by application requested** (`0x000020`) in the primary block. Block `193` covers the flag, so no relay can change it.
   - `N` sends the acknowledgment, status `1`, in an `ACKS` frame (§ 4) to `S`'s `hgd-gossip`, once the bundle is in non-volatile storage, and again for a repeat. It goes back one hop and never by RF.
   - `S` keeps its copy until then. If none that verifies under `N`'s pinned key has come after `60 s`, the transfer has failed as if the connection had, and `S` chooses the next hop anew. `S` accepts an acknowledgment only from a station that it handed the bundle to, however late.
   - None is sent where `S` keeps its copy anyway: for `GLOBAL` bundles and `final` copies (§ 3.3).
   - Without the flag, `S` deletes its copy when `TCPCL` reports the transfer complete, which does not prove that `N` was the one to take it.

### 7.2 Link Hygiene & End-to-End Status Reports

- **Asymmetric Link Demotion:** If `2` consecutive ARQ connection attempts fail on `(N, band)` without receiving `CLA_PERSIST_ACK`, set `arq_fail_count = 2` for `(N, band)` and suppress connect attempts on that band for `45 min` (leaving other bands for `N` eligible). A session in which `N` acknowledged at least one fragment (§ 7.3) is not a failure.
- **End-to-End Delivery & Deletion Receipts (RFC 9171 § 6.1.1):**
  - **Delivered:** Generated by the final destination node upon local mailbox/application delivery (`reason = 0` / delivered flag set).
  - **Deleted:** Generated by any node that deletes a bundle over the hop limit (§ 6; `reason = 5`: *Hop limit exceeded*) or `Bundle Age` expiry (`reason = 1`: *Lifetime expired*).
  - **Area transmissions** (§ 3.5) produce neither: bundles that request reports are not sent that way.
  - Both are formatted as standard unfragmented BPv7 Administrative Records (`Bundle Status Report`) routed back to `Report-To` using Step 0 `->` Tier 3.

### 7.3 Fragments by RF

A broken session then costs one fragment, not the whole transfer. Fragments are those of RFC 9171 § 5.8, each sent in a transfer frame of its own (§ 3.6).

**Cutting:**

- The sending node, which need not be the originator, cuts the payload. In each fragment it sets `Is a Fragment`, the fragment offset and the total length in the primary block, and recomputes the CRC.
- The **first fragment** (offset `0`) has all other blocks, among them Block `192`, updated for this hop, and Block `193`, which covers the whole bundle. **Later fragments** have only those that are marked for replication in every fragment.
- The sender signs each fragment as § 2.4 item 2 says, using the fragment's own primary block and payload.
- A bundle with more than `10,000 bytes` of payload **MUST NOT** be sent in fragments.

**Size:** The sender chooses it. Any receiver **MUST** accept any size. Defaults:

| | |
|---|---|
| Bundle sent whole | up to `800 bytes`, headers included |
| First fragment of a session | `500 bytes` of payload |
| Later fragments | as much as the link, at the speed of the previous fragment, carries in `4 min`, but at least `300 bytes` of payload |

A sender **SHOULD NOT** begin a fragment that would not be finished by the end of the session. If the rest of the bundle could not arrive before its lifetime ends, the sender stops, and does not offer it to that station again for `45 min`. That is not a failure under § 7.2.

**Identifiers:** A fragment's is `SHA-256(canonical_cbor(Primary_Block_0) || cbor(payload length))[0..16]`, since its primary block does not show its length. The receiver finds the whole bundle's identifier from any fragment, by restoring the original primary block: it clears `Is a Fragment`, removes offset and total length, and recomputes the CRC. The sender **MUST NOT** cut a bundle whose primary block would not come out byte for byte the same.

**Sending:** One fragment at a time, in order. The next one goes out after the previous one is acknowledged. The sender keeps the whole bundle until the whole is acknowledged. It remembers how far each next hop's acknowledgments reach, and in a later session goes on from there. With another next hop it starts at offset `0`.

**Receiving:** `N` checks the frame signature of each fragment, as for a whole bundle. A fragment with `Must Not Be Fragmented` set is not one of these: `N` treats it as a whole bundle (§ 7.4). `N` refuses the bundle, with status `2`, if a fragment has a total length over `10,000 bytes`, no payload, or payload beyond the total length. Otherwise:

| The fragment | `N` |
|---|---|
| Begins where the stored part ends, or before | Adds what is new, commits it to non-volatile storage, and acknowledges |
| Begins at offset `0` | The same, and takes the other blocks from it, since they are newer |
| Begins after the stored part ends | Does not store it: status `3` |
| Completes the bundle | Rejoins the bundle, adds the time since its first fragment arrived to the Bundle Age block if there is one, and treats it as § 7.1 item 2 says. `rf_hop_count` rises by `1` for the whole bundle |
| Belongs to a bundle accepted before | Acknowledges the whole bundle, status `1` |

**Acknowledgments** are `CLA_PERSIST_ACK` frames. The identifier in key `1` tells what they are about:

| Identifier | Status | The sender |
|---|---|---|
| The fragment's | `1` | Sends the next fragment. It **MUST NOT** release its copy of the bundle |
| The fragment's | `3` | Starts again at offset `0`, but only once per session |
| The whole bundle's | any | Acts as for a bundle sent whole. After status `3` it can repeat the last fragment later |

A refusal always names the whole bundle, even on its first fragment.

**Storage:** `N` keeps parts separately for each sending station, until the bundle's lifetime ends. It **MAY** limit them for each station (default `50,000 bytes`) and delete the oldest first. After status `1` for the whole bundle it deletes the parts but remembers the bundle until its lifetime ends. After status `2`, `4` or `5` it deletes the parts. After `3` it keeps them.

### 7.4 Fragments for an Area

An area transmission is heard by many stations, is sent once and is not acknowledged, and it holds only a short bundle (§ 3.5). So the originating node cuts a longer message, and every station can check and use each fragment by itself.

**Cutting:** If a message is for a grid area and has a purpose mark (§ 2.1), but would be too long for one area transmission, the originating node **SHOULD** cut it. Without a mark, and to `GLOBAL`, a message is never sent as an area transmission, and stays whole.

- Only the originating node cuts, and only once: a message **MUST NOT** be cut in two different ways under the same source and creation timestamp.
- Each fragment has `Is a Fragment` and `Must Not Be Fragmented` set, and the fragment offset and total length as in RFC 9171 § 5.8. Apart from these fields, the CRC and the payload, all fragments are alike, and each has all the blocks of the message.
- Each fragment has its own Block `192`, and its own Block `193`, which covers that fragment.
- Each fragment **SHOULD** be short enough for one area transmission with everything that nodes add on the way: Blocks `192`, `193` and `194` and the Previous Node block.
- The whole message is limited to `10,000 bytes`. Every fragment has to be heard or requested later, so this suits messages of a few fragments.

**On the way:** Nodes store, list, request, transmit and pass on each fragment like any other bundle, over the back-net too. They neither cut nor rejoin it. Its identifier is that of § 7.3. A node **MUST** refuse for good (status `2`) a fragment with both flags that is not addressed to a grid area, has a total length over `10,000 bytes`, no payload, or payload beyond the total length.

**At the recipient:** The fragments of a message have the same source, creation timestamp, destination and total length. The recipient's application puts them together. It shows the message only when all of it is there, and uses only fragments whose Block `193` verifies under the key on record for the originator (§ 2.5). It **MAY** say which messages are incomplete. A station gets a fragment that it missed by asking another station for its list (§ 4.2).

---

## 8. Operation Under National Rules

This specification sets no radio regulations. Each station follows the rules of the country it operates in. [Operating HGD-DTN under U.S. rules](US_Operating_Rules.md) applies them for one country, as an example that others can follow. It is not part of this specification.

1. **Operating Limits:** The operator sets the frequencies on which the station may transmit, for automatic control and for local or remote control separately, the greatest bandwidth, how often the station identifies itself, and which purpose marks (item 4) it transmits. Software **MUST** keep every transmission within these limits, and **MUST NOT** transmit until they are set.

2. **No Encryption:** Nothing on the RF plane is encrypted. Some IP networks, such as AREDN, also run on amateur frequencies, and a node cannot tell whether a path includes such a link, so `TCPCL` connections of the back-net are not encrypted either. Signatures (§ 2.4) protect the content and hide nothing.

3. **Station Identification:** Every RF `ROUTE_ADV` and ARQ session transmits the station's assigned call sign, at the interval set under item 1 and at the end of each exchange.

4. **Area Transmissions:** These are one-way, and national rules may allow one-way transmissions only for some purposes. The purpose marks (§ 2.1) state the purpose. Software cannot tell whether a mark is true: it is the originator's signed statement, and operators can block an originator who misuses it. The Previous Node block carries the transmitting station's call sign.

5. **Being on the Back-Net Proves No License:** An IP connection does not show that a station's operator holds an amateur license, whichever network carries it. Stations rely on signatures and keys (§ 2.5), never on an address. What this means for relaying by RF is set out in item 6.

6. **Relaying for Unverified Originators:** A key that is only pinned shows that the same signer is back, not who holds the callsign. National rules may make a relay's operator answerable for messages from originators whose identity has not been established. This matters most at a **first forwarding station**, which for a bundle it did not originate is a station that:
   - received the bundle directly from its originator; or
   - would be the first to send the bundle by RF, however many IP hops came before: `rf_hop_count` is `0`, or there is no Block `192`.

   Each operator chooses one of two settings:

   - **Relay for all (default):** The station relays by RF whether or not the originator's key is verified (§ 2.5). Its operator accepts whatever responsibility national rules attach to that.
   - **Require verified keys:** Where it is the first forwarding station, the station sends a bundle by RF only if Block `193` verifies under the originator's verified key, or the operator has approved that bundle or originator. A bundle that the station could pass on only by RF, and may not, is refused for good (status `2`, § 7.1), so that the sender keeps its copy and chooses another station. Over `TCPCL` this refusal has the reason code `0xF0`, from the range that RFC 9174 reserves for private use. It concerns only that bundle: the sender **MUST NOT** treat it as a wrong key or as a link failure. If that becomes clear only after the station has taken the bundle, it holds it for the operator to decide until it expires.

   The software **MUST** explain the default and what it means to the operator at setup, and **MUST NOT** transmit until the operator has accepted it or chosen the other setting. It shows which bundles were relayed for originators whose keys are not verified. Since a node cannot tell whether a back-net link itself uses amateur radio (item 2), an operator who runs one takes that into account when choosing.

---

## 9. Conformance

1. **No Named Network:** A conforming implementation **MUST NOT** require any particular IP network, address block, DNS domain, organization's account, or external registry of keys or identities, for any function in this document.
2. **Test:** A conforming implementation **MUST** pass a test in which every function of this document that uses the back-net works between stations that have only private addresses, without internet access and without DNS.
3. **RF Only:** A station that is never on the back-net **MUST** still be able to originate, relay and receive bundles over the RF plane, pin and verify keys, and ask for bundles it lacks (§ 4.2).

---

## 10. Default Values

These are starting values, to be tuned with data from operation. An operator can change them, except where a minimum is given. All other values in this document are fixed, because stations have to agree on them.

| Value | Default | Used in |
|---|---|---|
| Time a node keeps transfer records | `30 days` | § 2.4 |
| Number of endorsers | `2` (minimum `2`) | § 2.5 |
| Waiting period before endorsers can replace a key | `7 days` | § 2.5 |
| Endorsements held from one licensee that is not an endorser here | `20` | § 2.5 |
| Pauses after key errors | `45 min`, `6 h` | § 2.5 |
| `adv_interval`, the shortest interval between advertisements | `750 s` | § 3.1 |
| `adv_share`, the share of airtime for advertisements | `0.05` | § 3.1 |
| Idle time before hanging up; wait for an acknowledgment | `20 s`; `120 s` | § 3.6 |
| `neighbor_age` | `2.4 * T` | § 5 |
| `result_age` | `2 h` | § 5 |
| Least link margin | `3 dB` | § 5 |
| Weight of a neighbor's queue | `1.5 dB` per bundle | § 5 |
| Greatest distance for delivery to a station near the destination | `400 km` | § 6 Step 0 |
| Distance that counts as near the destination | `100 km` | § 6 Step 0 |
| Workable HF distance (skywave ring) | `400–1,200 km` | § 6 Steps 1b and 3 |
| Gateway counts as close to the destination | `300 km` | § 6 Step 1b |
| Wait before the skywave ring or an area transmission, and time that a well-placed station holds a bundle | `60 min` | § 6 |
| Greatest distance for an area transmission | `400 km` | § 6 |
| Pauses after failed IP connections | `15 min` | § 6 Step 1 |
| Retransmission waits; pause after failed calls | `5, 15, 45 min`; `45 min` | § 7.1, § 7.2 |
| Fragment sizes; storage for parts | see § 7.3 | § 7.3 |

---

## 11. Terms

- **Automatic control:** A station transmits with no operator at the controls. Under **local or remote control,** an operator controls each transmission. National rules may define these terms more closely.
- **Back-net:** All IP paths between nodes over which `TCPCL` runs, whatever networks carry them (§ 1).
- **Confirmed key:** A pinned key that the node's operator has confirmed with its holder (§ 2.5).
- **Fragment:** Part of a bundle. Either for one RF hop, cut by the sending node and rejoined by the next (§ 7.3), or for an area, cut and signed by the originating node and put together by the recipient (§ 7.4).
- **Final copy:** A copy of a bundle marked `final`, which its receiver stores and delivers but does not forward (§ 3.3).
- **First forwarding station:** For a bundle it did not originate, a station that received it directly from its originator, or would be the first to send it by RF (§ 8 item 6).
- **First relay:** The first station to receive a bundle from its originator, by RF or over the back-net (§ 2.5). Every first relay is a first forwarding station, but not the reverse.
- **Gateway:** A station that is on the back-net and also has a radio, so that it can pass bundles between the two planes.
- **Node; station:** A node is the software and hardware that runs this protocol. A station is the amateur station it belongs to, named by its callsign and optional SSID.
- **Pinned key:** The one key that a node has on record for a callsign and accepts signatures from (§ 2.5). Pinned does not mean verified.
- **RF plane:** The radio links that do not carry `TCPCL` (§ 1).
- **Verified key:** A pinned key that is confirmed, or that enough endorsers have endorsed, at that node (§ 2.5).

---

## 12. Changes

### Version 0.5 (draft)

The first version with the number of the proposal. It replaces the text labeled v1.0.1, which was never a stable release. References are to issues in the project's repository.

- The back-net is any IP path that carries `TCPCL`, with reachability labels, several endpoints for each station, and back-net state judged by which stations can be reached. No network is named or needed (§ 1, § 3.2, § 4, § 6, § 9; issue 4).
- A node can require verified keys before it relays by RF. U.S. rules are no longer part of this document (§ 8; issue 5).
- Recovery keys, a waiting period for endorsers, stricter rules on who can endorse, and withdrawal of trust. The DNS check of keys is gone (§ 2.5; issues 4 and 6).
- Nodes keep signed records of the bundles they receive, so that a wrong destination grid can be traced (§ 2.4, § 3.3; issue 7).
- Advertisements are limited to a share of airtime, and neighbor age follows their interval (§ 3.1, § 5; issue 8).
- Link margin and the results of recent calls replace the signal-to-noise ratio. A propagation model is an optional plug-in (§ 2.6, § 5, § 6; issue 9).
- Hops by RF no longer have to end nearer the destination, and stations at a workable HF distance from it are preferred, and hold the bundle for a while. The hop limit no longer deletes a bundle that waits for its destination (§ 6; issue 10).
- What a modem has to provide, and how frames are sent through it. No modem is named (§ 2.6, § 3.6).
- Fragments within one RF hop, which were forbidden before (§ 2.3, § 7.3; issue 11).
- Fragments for a grid area, cut and signed by the originating node, so that a message can be longer than one area transmission (§ 2.3, § 7.4).
- A node keeps sending gossip to configured bootstrap peers until it holds their records, also when it knows other stations (§ 4).
- Requirement words, default values, terms and this list (§ 1, § 10 to § 12; issue 11).
