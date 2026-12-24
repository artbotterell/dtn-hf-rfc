# Hybrid 44net + HF Geographic DTN Routing Protocol (HGD-DTN) v1.0.1

## Table of Contents

1. Overview & Architecture
2. Agent Requirements, Component Split & Integrity Scoping
   
   - 2.1 Endpoint Identifiers (EIDs)
   
   - 2.2 Required BPv7 Agent Capabilities & Component Boundary
   
   - 2.3 Atomic Bundle Rule & Clock-Drift-Safe Bundle Lifetime
   
   - 2.4 Split Integrity Architecture (Asymmetric Ed25519 Without Custom BPSec)
   
   - 2.5 Offline Public Key Resolution (Zero-PKI)
3. Wire Formats (CBOR & RFC 9171 Block Rules)
   
   - 3.1 Link-Establishment Routing Advertisement (`ROUTE_ADV`)
   
   - 3.2 Back-Net Health Liveness & State-Transition `ROUTE_ADV`
   
   - 3.3 BPv7 Geographic Routing Extension Block (`Block Type 192`)
   
   - 3.4 BPv7 End-to-End Originator Auth Extension Block (`Block Type 193`)
   
   - 3.5 Area Transmission Frame
4. 44net Control Plane (IP Only)
   
   - 4.1 `GLOBAL` Distribution
   - 4.2 Lists and Requests
   - 4.3 Group Definitions
5. Neighbor State, Per-Band Tracking & Queue Inference
6. Next-Hop Selection Algorithm
   
   - Step 0: Local Delivery & Direct Last-Mile RF
   
   - Step 1: Tier 1 — Direct 44net Back-Room IP
   
   - Step 2: Tier 2 — Load-Balanced RF Drain to Any Back-Net-Connected Node
   
   - Step 3: Tier 3 — RF Geographic Greedy Routing
7. Hop-by-Hop CLA Persistence ACKs & End-to-End Receipts
   
   - 7.1 Idempotent CLA Persistence Handshake (`CLA_PERSIST_ACK`)
   
   - 7.2 Link Hygiene & End-to-End Status Reports
8. Regulatory Guardrails (47 CFR Part 97)

---

## 1. Overview & Architecture

**HGD-DTN** is a decentralized, store-carry-forward Delay-Tolerant Networking (DTN) routing protocol built on **Bundle Protocol Version 7 ([RFC 9171](https://www.rfc-editor.org/info/rfc9171/))**. It routes cryptographically authenticated, unfragmented bundles across two planes without requiring central servers, custom BPSec contexts, or internet DNS/PKI:

1. **Back-Net Plane (IP):** AMPRNet / 44net IPv4 tunnels/mesh (`TCPCL` / `UDPCL`) when available.
2. **RF Plane (Amateur Radio):** Unattended HF links inside [47 CFR § 97.221(b)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-C/section-97.221) frequency segments, VHF/UHF/microwave links (6 meters and shorter under § 97.221(b)), and attended links under local or remote control.

---

## 2. Agent Requirements, Component Split & Integrity Scoping

### 2.1 Endpoint Identifiers (EIDs)

- **Node EID:** `dtn://<callsign>/` (e.g., `dtn://w6xyz-1/`), where `<callsign>` is the station's call sign and optional SSID, in lowercase.
- **User EID:** `dtn://<callsign>/<mailbox>`
- **Location Is a Routing Hint, Not an Address:** EIDs carry no grid square, so a mobile or relocated station keeps its EID. A station's current grid travels only in its `ROUTE_ADV` frames (§ 3.1), its 44net gossip record (§ 4), and Block `192`'s `target_grid` (§ 3.3).
- **Area and Group EID:** `dtn://area.<area>/~<group>[/<mark>]`, all in lowercase:
  - `<area>` is a 4- or 6-character Maidenhead grid square, or `global`. A station is inside a grid area if its own grid square begins with `<area>`; every station is inside `global`. The `area.` prefix keeps grids apart from callsigns, some of which (e.g., `GB50RS`) are also valid grid squares.
  - `<group>` is `all` for every station in the area, or `<proponent callsign>/<name>` (e.g., `w6xyz/skywarn`) for the stations there that have joined that group. The proponent is a licensee, so the callsign is without an SSID. `hgd-group` is reserved for group definitions (§ 4.3). `<name>` uses the letters `a`–`z`, digits, `-` and `_`.
  - `<mark>` is `emergency`, `bulletin` or `telemetry`: the originator's declaration of what the message is. Any other word is not a mark.
  - Unlike `target_grid`, the area is part of the destination address, so relays cannot change it without breaking the originator's signature (§ 2.4).

### 2.2 Required BPv7 Agent Capabilities & Component Boundary

Because stock fire-and-forget BPv7 convergence layers report transfers as succeeded upon socket handoff without confirming remote disk persistence, **an HGD-DTN node requires a BPv7 agent and adapter stack providing three explicit primitives**:

1. **Deferred Outbound Transfer Result (`ForwardDataResult`):** The bundle agent (`dtnd`) must retain an outbound bundle in durable storage until the Convergence Layer Adapter (CLA) explicitly reports `Succeeded` (after receiving `CLA_PERSIST_ACK`) or `Failed` (triggering exponential backoff).
2. **Durable Inbound Persistence Signal:** On receipt, the agent (or a CLA-managed write-ahead bundle store) must commit the bundle to non-volatile storage (`fsync` / database commit) *before* authorizing the adapter to transmit `CLA_PERSIST_ACK`.
3. **Opaque Extension Block Preservation:** The agent must store and forward unrecognized extension blocks (`192` and `193`) intact without stripping them.

**Execution Split Across Node Components:**

- **Bundle Agent (`dtnd`):** Owns durable bundle storage, primary/payload block lifecycle, deduplication state, and RFC 9171 § 6.1.1 status report generation.
- **HGD External Router:** Executes the `Step 0 → Step 3` decision tree (§ 6), maintains the 44net gossip table (§ 4), `Heard_Neighbors` table, and node-local `ip_ejected_until` cache, enforces `rf_hop_count < 8`, and dispatches next-hop forwarding directives.
- **HGD Convergence Layer Adapter (ECLA / CLA):** Manages `ROUTE_ADV` framing, rejects fragmented bundles, verifies Block `193` on ingress, rewrites Block `192` in place (recomputing its block CRC), signs/verifies outbound CLA frames, and executes the `CLA_PERSIST_ACK` handshake (§ 7.1).

### 2.3 Atomic Bundle Rule & Clock-Drift-Safe Bundle Lifetime

1. **Originator Flag Mandate:** Every originating node **must** set the **`Must Not Be Fragmented` (`0x000004`)** Bundle Processing Control Flag in the Primary Block (`Block 0`) of all HGD-DTN bundles and status reports. (Multi-part files must be chunked at the application layer into self-contained bundles accompanied by an application manifest bundle.)
2. **Ingress Fragment Rejection:** Receiving CLAs **must** inspect Primary Block flags before processing and immediately reject any bundle where **`Is a Fragment` (`0x000001`)** is set or **`Must Not Be Fragmented` (`0x000004`)** is absent.
3. **RTC-Drift-Safe Lifetime ([RFC 9171 § 4.4.2](https://www.rfc-editor.org/info/rfc9171/)):** Off-grid originators without synchronized GPS/NTP clocks **must** set Primary Block `Creation Timestamp = 0` and include standard **Bundle Age Extension Block (`Block Type 7`)**, incrementing elapsed dwell time via monotonic uptime ticks at each hop so dead-CMOS RTC jumps never prematurely expire valid bundles.

### 2.4 Split Integrity Architecture (Asymmetric Ed25519 Without Custom BPSec)

Because [RFC 9173](https://www.rfc-editor.org/info/rfc9173/) defines only symmetric `BIB-HMAC-SHA2` contexts and lacks an Ed25519 context, **HGD-DTN** performs asymmetric authentication outside BPSec using private-range BPv7 extension blocks (`192`, `193` and `194`) and CLA frame signatures (no payload encryption is used over amateur RF per [47 CFR § 97.113(a)(4)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-B/section-97.113)):

1. **End-to-End Originator Integrity (Extension Block `193`, Immutable):**
   
   - The originating node attaches **Block `193`** (`E2E_AUTH`), containing its `signer_callsign` and a 64-byte Ed25519 signature computed over:  
    `SHA-256(canonical_cbor(Primary_Block_0) || payload_bytes(Block_1))`
   
   - Relay nodes **must not** modify Blocks `0`, `1`, or `193`, preserving end-to-end non-repudiation across any number of hops.
   - **Permanent record:** The originating node keeps a copy of every bundle it originates, with its Block `193`, permanently. The copy must be in non-volatile storage before the first transfer; a node that cannot store it holds the bundle. Routine frames to `hgd-gossip` and `hgd-list` (§ 4) are exempt.
2. **Hop-by-Hop Integrity (CLA Frame Signature by RF, Block `194` over 44net):**
   
   - Before transmitting a bundle over RF, forwarding node `S` updates mutable **Block `192`** (`rf_hop_count`, `visited_bloom`, `failed_ip_prefixes`, `skywave_ring_attempts`), recomputes Block `192`'s CRC, and signs the outbound **CLA transfer frame**, using `S`'s Ed25519 node private key, over  
    `SHA-256(cbor(["hgd-hop", receiver_callsign, content]))`, where `content` is  
    `SHA-256(cbor([Primary_Block_0, SHA-256(payload), data(Block_192), data(Block_193)]))`,  
    each part a byte string, empty if the block is absent. The frame carries only the signature. For an area transmission (§ 3.5) `receiver_callsign` is empty.
   - So nobody on the path can change the bundle, or pass the copy on to another station (an area transmission names none, and can be repeated).
   
   - Receiving node `N` verifies the CLA frame signature against `S`'s Ed25519 public key before accepting the bundle or Block `192` state transitions.
   - Over 44net, `S` updates Block `192` in the same way and signs the copy in extension **Block `194`**, encoded like Block `193`: `S`'s callsign and the same signature as by RF. The next forwarding node replaces the block; for a hop by RF it empties one that is there, and adds none.

### 2.5 Offline Public Key Resolution (Zero-PKI)

Nodes resolve peer `callsign -> ed25519_pubkey` mappings locally without central certificate servers using three offline mechanisms in priority order:

1. **Pre-Loaded Community Keyring:** Local signed keyring file distributed with node software, over 44net, or via offline media (USB/QR).
2. **44net Gossip Sync:** Nodes with `backnet_state >= 1` propagate peer 32-byte Ed25519 public keys inside 44net gossip records (§ 4), caching them persistently for off-grid use.
3. **Always-Present `ROUTE_ADV` Key + TOFU:** Every `ROUTE_ADV` frame includes the sender's 32-byte Ed25519 public key (`key 8`) self-signed by `key 9`. Receivers pin previously unknown callsigns via **Trust On First Use (TOFU)**, and reject a different key for a pinned callsign, however long the callsign has been silent, unless one of these vouches for it:
   - a key change signed by the pinned key;
   - after the loss of a private key, endorsements of the new key by two other stations, as set out under **Key Records** below;
   - a trusted keyring maintainer's signature.

A pinned key is **verified** once it matches the station's 44net DNS `TXT` record, the local operator has confirmed it by other means, or two other stations have endorsed it (**Key Records** below). The format of the `TXT` record is not yet defined.

**Where Block `193` is checked.** Every bundle carries Block `193`; any node refuses one without it. The signature is checked as follows, so that a failed check causes no traffic beyond the first hop:

| Node | Check |
|---|---|
| **First relay:** the bundle's source is the sending station `S` itself | Refuses the bundle unless Block `193` verifies under the key pinned for `S`. The refusal says which error applies: **wrong key**, or **key needed** if no key is pinned. |
| **Later relays** | Do not refuse a bundle because of its signature, since they may not yet have heard of a key change. |
| **Recipient** | Delivers the bundle in any case, flagged as *verified*, *unverified* (the key is not pinned, or is pinned but not verified) or *wrong key*. |

- On **key needed**, `S` sends its key (a `ROUTE_ADV` by radio, its gossip record over 44net) and then the bundle again. If the key still has not arrived after three tries, `S` leaves that node alone for `45 min`. On **wrong key**, `S` tells its operator and sends the bundle to no one for `6 h`, since it does not hear when its key change is accepted. The exception is a station that holds a record of its own key change (next item). Neither error counts as a link failure.
- The errors travel in the acknowledgment by radio (§ 7.1, status `4` and `5`). Over `TCPCL` they are refusal reasons: `Not Acceptable` for a wrong key, `Unknown` for key needed. If `S` has changed its key, it answers a wrong key by sending its key change, and then the bundle again: over 44net in a `KEYS` frame, by radio as set out under **Key Records**. If that is refused as a wrong key too, the `6 h` apply.
- **Any station that hands over a bundle** must have its key pinned, or gets **key needed**; otherwise an unknown station could claim to relay what it wrote itself. Its signature (§ 2.4 item 2) must verify under that key, or it gets **wrong key**. Over 44net, a bundle without Block `194`, or with one by another station than the previous node, is refused for good.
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

| Use | Signer | Key 4 | Effect |
|---|---|---|---|
| Key change | The station itself, with its old key | Old key | Replaces the pinned key. The new key is verified if the old one was. |
| Lost or stolen key | Two other stations | Old key | Replaces the pinned key. The new key is verified. |
| Vouching for a key | Two other stations | `null` | Marks the pinned key verified. |

- **Matching:** A replacement counts only if key 4 equals the key now pinned for the station. A key that has been replaced is never accepted again. A vouching record counts only if key 3 equals the pinned key.
- **Endorsers:** Both must have verified keys, and must be different licensees, neither of them the station's own: their callsigns without the `-<n>` suffix must differ from each other and from the station's.
- **Stolen Keys:** If a thief has used a stolen key to make a key change, two endorsements that name the thief's key in key 4 undo it.
- **Over 44net,** records travel in the `KEYS` frame of § 4, sent just before any gossip record that depends on them. Stations keep the records they accept, so that one that missed several changes can follow them in order. For a day after accepting a record, a station also sends it with its own record to every gossip peer. Without that, two endorsements that enter the network at different stations might never meet.
- **By radio,** an array of records is the payload of an ordinary bundle to `dtn://<callsign>/hgd-key`. For a key change the station sends it, and signs both the bundle and its transfer frame with its old key, which it therefore keeps. It signs nothing else with that key, and sends the change to a neighbor only when that neighbor has refused a bundle over the key, at most twice before it leaves the neighbor alone for `45 min`. Only the last old key is kept, so a neighbor that missed two changes needs 44net or endorsements. For a lost or stolen key an endorser sends it. The first relay thus always sees a key it has pinned.

---

## 3. Wire Formats (CBOR & RFC 9171 Block Rules)

### 3.1 Link-Establishment Routing Advertisement (`ROUTE_ADV`)

Transmitted unattended inside § 97.221(b) subbands (`~115 bytes` CBOR + Callsign ID) every `600–900 s` (randomized ±120 s jitter) after passing busy-channel detection strictly as a **two-way link-establishment and routing-state frame** under [47 CFR § 97.111(b)(2)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-B/section-97.111) (not a propagation beacon under § 97.3(a)(9)):

```cbor
{
  1: "W6XYZ-1",       ; callsign (tstr) - satisfies 47 CFR 97.119
  2: "CM98jp",        ; 6-char Maidenhead grid square (tstr)
  3: 2,               ; backnet_state (uint): 0=Off-grid, 1=Regional IP, 2=Core 44net
  4: "44.4.0.0/16",   ; ampr_prefix (tstr or null): advertised local 44net subnet prefix
  5: 4,               ; queue_depth (uint, 0-255): active outbound RF bundle queue count
  6: 0x001C,          ; rx_band_mask (uint): bitmask of monitored HF/VHF channels
  7: 1042,            ; adv_seq (uint32): monotonic sequence counter (GPS/NTP-independent)
  8: h'...',          ; ed25519_pubkey (bstr .size 32): node Ed25519 public key
  9: h'...'           ; ed25519_sig (bstr .size 64): full 64-byte Ed25519 signature over keys 1..8
}
```

- **Optional Traffic-Only Discovery Mode:** On heavily congested subbands (e.g., 40m `7.100–7.105 MHz`), a node may suppress periodic `ROUTE_ADV` transmissions (`adv_interval = 0`) and populate `Heard_Neighbors` passively by overhearing active ARQ bundles and `CLA_PERSIST_ACK` exchanges, restricting periodic `ROUTE_ADV` frames to 30m/20m/17m or 6m and shorter.
- **Clock-Drift Independence:** Replay protection uses monotonic sequence comparison (`new.adv_seq > last_seen.adv_seq`, with 32-bit wrap-around tolerance) rather than wall-clock timestamps.

### 3.2 Back-Net Health Liveness & State-Transition `ROUTE_ADV`

- `backnet_state = 2` (**Core 44net**): Node successfully completes BPv7/ICMP probes to `>= 2` geographically distinct 44net anchor hubs within the last `180 s`.
- `backnet_state = 1` (**Regional IP**): Local 44net/44-tunnel reachable, but core anchors unreachable (partitioned island).
- `backnet_state = 0` (**Off-grid**): No verified IP connectivity (triggers immediately after `3` consecutive `60 s` probe failures).
- **Immediate Back-Net Loss `ROUTE_ADV`:** Whenever `backnet_state` transitions downward (`2 -> 1`, `2 -> 0`, or `1 -> 0`), the node schedules a single **priority `ROUTE_ADV` frame** (within `5–15 s` random jitter after passing busy-channel detection) with incremented `adv_seq` and `ampr_prefix = null`.

### 3.3 BPv7 Geographic Routing Extension Block (`Block Type 192`)

- **Mutable Per-Hop Block:** Updated by each relay CLA prior to forwarding.
- **Block Processing Control Flags (RFC 9171 § 4.2.4):** Must be set to **`0x00`** (preventing intermediate non-HGD nodes from deleting the bundle under flag `0x04` or discarding the block under flag `0x10`).
- **CRC Requirement (RFC 9171 § 5.6 Step 3):** Whenever a node modifies any field in Block `192`, it **must recompute and update Block `192`'s block CRC** (matching the block's CRC type field) before passing the bundle to `dtnd` or transmitting it onward.

```cbor
{
  1: "FN31pr",        ; target_grid (tstr): 4- or 6-char destination grid
  2: 0,               ; rf_hop_count (uint): incremented ONLY on RF persistence transfers (max = 8)
  3: h'0000...00',    ; visited_bloom (bstr .size 16): 128-bit Bloom filter, k=4 odd-step hashes
  4: ["44.12.0.0/16"],; failed_ip_prefixes (array of tstr, max 3): unreachable 44net subnets
  5: 0,               ; skywave_ring_attempts (uint): outer-ring 44net skywave hops tried (max = 2)
  6: 1042,            ; target_grid_seq (uint32): adv_seq of the location report target_grid came from (0 = supplied by originator's user)
  7: true             ; final (bool): present only when true
}
```

- **Location Hint Update (Mobile Destinations):** The originator sets `target_grid` from the newest location report it holds for the destination station (a verified `ROUTE_ADV` or gossip record) and sets `target_grid_seq` to that report's `adv_seq`, or to `0` if the grid was supplied by the user. A relay holding a verified report from the destination station with `adv_seq > target_grid_seq` (with the § 3.1 wrap-around tolerance) replaces `target_grid` and `target_grid_seq` from that report before routing, recomputing the Block `192` CRC.

- **Final Copies:** A station that receives a bundle marked `final` stores and delivers it, but **must not** forward it. The field is left out when it does not apply; `false` is not a valid value.

- **Area Destinations:** For a grid area (§ 2.1), `target_grid` is the area and `target_grid_seq` is `0`.

- **Deterministic Odd-Step Double-Hashing Bloom Filter (`m = 128`, `k = 4`):**
  - Compute `H = SHA-256(uppercase_ascii(callsign))`.
  - Extract two 64-bit unsigned little-endian integers and force `h2` odd so `gcd(h2, 128) = 1`:  
    `h1 = u64_le(H[0..8])`  
    `h2 = u64_le(H[8..16]) | 1`
  - For `i` in `0..4`, set bit index `(h1 + i * h2) mod 128`. Forcing `h2` odd guarantees all 4 probe indices per callsign are distinct, yielding an empirical false-positive rate of **≈ 0.444%** at `rf_hop_count = 8`.

### 3.4 BPv7 End-to-End Originator Auth Extension Block (`Block Type 193`)

- **Immutable Originator Block:** Never modified by intermediate relays.
- **Block Processing Control Flags:** Must be set to **`0x00`**.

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

- It is sent as `ROUTE_ADV` is: after busy-channel detection, with no ARQ session up, in at most `8` parts, each sent once. With DATAC3 the bundle can have at most `887 bytes`. A receiver that misses a part does not get the bundle.
- A station **must not** transmit a bundle this way unless all of these hold:
  - its address names a grid area and ends in a purpose mark (§ 2.1);
  - the originator's key is known and Block `193` verifies under it;
  - the originator is not on the station operator's list of blocked callsigns;
  - the bundle requests no status reports.
- A receiver takes the bundle only if it is addressed to a grid area, is marked `final`, and passes the checks of § 7.1 item 2, with the station in the Previous Node block as `S`. It sends no acknowledgment.

---

## 4. 44net Control Plane (IP Only)

Nodes with `backnet_state >= 1` keep a **44net gossip table** of signed records, one per 44net-connected station, synchronized by push-pull gossip. Gossip never traverses RF; it lets any 44net-connected node resolve the IP address, subnet prefix, public key and current grid of online 44net peers, and which RF-only stations each gateway can hear.

**Gossip Record** (one per station). A station re-signs its own record with an incremented `adv_seq` whenever any field changes, and at least every `ttl_s / 2` while it has 44net connectivity:

```cbor
{
  1: "W6XYZ-1",       ; callsign (tstr)
  2: "CM98jp",        ; grid6 (tstr): current 6-char Maidenhead grid square
  3: 2,               ; backnet_state (uint): as § 3.2
  4: h'2C040001',     ; ampr_ip (bstr .size 4): TCPCL address
  5: 4556,            ; tcpcl_port (uint)
  6: "44.4.0.0/16",   ; ampr_prefix (tstr)
  7: 1042,            ; adv_seq (uint32): same per-station counter as ROUTE_ADV key 7
  8: 3600,            ; ttl_s (uint): record lifetime from receipt
  9: [[h'...', 12, 3]],; heard_rf: RF-only stations heard in the last 30 min, each as
                      ;   [that station's latest signed ROUTE_ADV (bstr), snr_db (int), band index (uint)]
  10: h'...',         ; ed25519_pubkey (bstr .size 32)
  11: h'...'          ; ed25519_sig (bstr .size 64): signature over keys 1..10
}
```

**Gossip Frames**, carried as payloads of ordinary bundles (administrative-record flag clear) to `dtn://<callsign>/hgd-gossip` over `TCPCL` only:

```cbor
[0, [["W6XYZ-1", 1042], ...]]   ; SUMMARY: (callsign, adv_seq) for every record held
[1, ["K6ABC-2", ...]]           ; PULL: callsigns whose records the sender lacks or holds stale
[2, [h'...', ...]]              ; RECORDS: signed gossip records
[6, [h'...', ...]]              ; KEYS: key records (§ 2.5); types 3 to 5 are in § 4.2
[7, [h'...', ...]]              ; ACKS: CLA_PERSIST_ACKs for bundles handed over on 44net (§ 7.1)
```

- **Exchange Schedule:** Every `60–120 s` (randomized), and immediately whenever its own record changes, a node sends `SUMMARY` to `2–3` peers chosen at random from its table (falling back to configured bootstrap peers). The receiver answers with `RECORDS` for entries the sender lacks or holds at a lower `adv_seq`, and `PULL` for entries the receiver lacks or holds at a lower `adv_seq`.
- **Validation:** Discard any record whose `adv_seq` is not greater than the stored record's, or whose signature does not verify under the public key resolved for its callsign by § 2.5 (keyring, then previously pinned key, then TOFU for a callsign with no key on record). A record whose key 10 conflicts with a keyring or pinned key for that callsign is rejected. Records inside `heard_rf` are verified as `ROUTE_ADV` frames (§ 3.1) under the same rule before use.
- **Expiry:** A record expires `ttl_s` seconds after the receiving node first stored it. On expiry, the node keeps `(callsign, adv_seq)` as a tombstone for `24 h` and discards any record for that callsign with `adv_seq` at or below the tombstone, so an expired record cannot be re-imported from a peer that still holds it.
- **Gateway Reachability:** A gateway lists in `heard_rf` the RF-only stations (`backnet_state = 0`) it has heard, so 44net nodes can reach an isolated station through a gateway that hears it (§ 6, Step 1a).

### 4.1 `GLOBAL` Distribution

A bundle addressed to `area.global` (§ 2.1) goes to every station on 44net. Only this section, not the steps of § 6, decides where it goes:

- **On 44net (`backnet_state >= 1`):** A station keeps the bundle until it expires, delivers it locally, and sends a copy to `3` online peers chosen at random. It leaves out stations in `visited_bloom` and the one it got the bundle from, and replaces a peer whose transfer fails. With fewer peers known, it sends the remaining copies when more appear. The copies are not marked `final`: each receiver does the same. A station that already has the bundle ignores another copy.
- **Off 44net (`backnet_state = 0`):** Only the station that originated the bundle sends it by radio, and only directly to a station heard within `30 min` that reports `backnet_state >= 1`, chosen by the weights of § 6 Step 2. It then gives up its copy. With no such station in range, it waits. Any other station keeps its copy until it is on 44net again.
- **Arriving by radio:** A station without 44net connectivity does not take a `GLOBAL` bundle by radio, unless the copy is marked `final`. The sender keeps its copy and may try again.
- **Never from 44net to radio,** except to a station that asks by radio (§ 4.2). `GLOBAL` bundles are not sent as area transmissions (§ 3.5).
- **Block `192`** is optional on these bundles, since there is no target grid.
- **Comparison:** On regaining 44net connectivity, and then about every `5 min`, a station asks one online peer chosen at random which `GLOBAL` bundles it holds, and requests those it lacks (§ 4.2).

### 4.2 Lists and Requests

A station can ask another which area, group and `GLOBAL` bundles it holds, and request copies. Three more frames in the format of § 4 serve this. `hash` is the first 16 bytes of SHA-256 over the bundle's encoded primary block, as in § 7.1.

```cbor
[3, [["cm98", "W6XYZ-1", "all", h'...']]]     ; QUERY: area (a grid or "global"), originator's callsign, group, after (hash);
                                              ;   each may be null, and those given must all match
[4, [[query fields], [[h'...', "dtn://area.cm98/~all", "dtn://w6xyz-1/", 267, 1766400000], ...]]]
                                              ; LIST: the query, then hash, destination, source, size in bytes and
                                              ;   expiry (Unix seconds) of each bundle
[5, [h'...', ...]]                            ; GET: hashes
```

- **Two Addresses:** Frames sent to `dtn://<callsign>/hgd-gossip` go only over 44net; the comparison of § 4.1 uses it. Frames sent to `dtn://<callsign>/hgd-list` are routed like any bundle for a station, by radio too. The answer goes to the same address at the asking station.
- **Who Is Answered:** Only a station whose Block `193` verifies under a key on record (§ 2.5). A frame from any other station is ignored.
- **`LIST`:** At most `20` unexpired bundles, in ascending order of hash, starting after `after`. A query for a 4-character grid also matches the 6-character grids in it, and the reverse. Bundles for a single station are not listed, nor are those created without a clock.
- **On Receiving a `LIST`:** The station sends a `GET` for the bundles that it lacks, did not originate, and that are addressed to its area and to `ALL` or a group it has joined, and for group definitions (§ 4.3). On 44net it requests every `GLOBAL` bundle, whatever the group. It requests a bundle at most `3` times an hour. After a full `LIST` over 44net it sends the next `QUERY`; after one that came to `hgd-list`, that is left to the operator.
- **Answering a `GET`** (at most `20` hashes): The station sends each bundle it holds straight to the asking station, over 44net if it can, else by radio if the request came to `hgd-list` and it has heard the station within `30 min`. The copy is marked `final` in Block `192`, which is added if missing with the sender's own grid as `target_grid`. The sender keeps its copy, even one marked `final` itself, and drops the request after `60 min`.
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
- **Effect:** Definitions only inform operators. Bundles to a group are routed and delivered with or without one. A station off 44net gets definitions by asking for them (§ 4.2).

---

## 5. Neighbor State, Per-Band Tracking & Queue Inference

Each node maintains a `Heard_Neighbors` table keyed by **`(callsign, band)`**:

- **Per-Node Routing State:** `grid`, `backnet_state`, `ampr_prefix`, `advertised_queue_depth`, `adv_seq`, `last_heard_local_tick`.
- **Per-Band Link Metrics:**
  - `snr_db`: Exponentially weighted moving average of modem SNR updated passively from **any** decoded frame from `N` on `band` (data bundles, `CLA_PERSIST_ACK` frames, or `ROUTE_ADV` frames).
  - `arq_fail_count` (reset on successful connect or `45 min` expiry) and `nvis_fail_count` (reset on fresh `ROUTE_ADV` or band change).
- **Active + Passive Virtual Queue (`inferred_sent_since_adv`):**
  - Reset to `0` whenever a `ROUTE_ADV` with higher `adv_seq` is received from `N`.
  - Incremented by `+1` whenever node `S` receives a **`CLA_PERSIST_ACK`** from `N` **OR** passively decodes an ARQ data/ACK frame addressed to `N` on the monitored channel.
  - Effective queue depth:  
    `Q_eff(N) = N.advertised_queue_depth + N.inferred_sent_since_adv`

---

## 6. Next-Hop Selection Algorithm

Let `D(A, B)` be the great-circle distance (km) between the centroids of grids `A` and `B`. Upon holding a persisted bundle (or on neighbor/timer wake), a node `S` checks the hop limit and executes the ordered evaluation below:

- **Hop-Limit Enforcement:** If `rf_hop_count >= 8`, drop the bundle and emit a signed **RFC 9171 § 6.1.1 Status Report (`Deleted`, reason code `5`: *Hop limit exceeded*, with `Must Not Be Fragmented` set)** to `Report-To`.
- **Non-HF Links First:** If a non-HF link (44net, AREDN, VHF or UHF) can take the bundle to its destination or closer to it, use that link; otherwise use HF. The one exception is a destination that only HF reaches and that `S` hears itself (Step 0.2).
- **Final Copies:** A bundle marked `final` (§ 3.3) is never forwarded.
- **`GLOBAL` Destinations:** See § 4.1; the steps below do not apply.
- **Grid-Area Destinations (§ 2.1):** Outside the area, the steps below carry a single copy toward it, with these changes:
  - `target_grid` is taken from the destination address, never from Block `192` as received.
  - Every station whose own grid square is in the area counts as the destination, and is preferred to any station outside it, even one closer to the area's center. A station in the area that is already in `visited_bloom` is not chosen.
  - Step 0.2 is used only if no non-HF link reaches a station in the area. It then applies at any distance, to stations in the area heard within `30 min`; being within `100 km` of `target_grid` does not qualify a station outside the area.
  - Step 1b does not apply.
  - If `S` has held the bundle for `60 min`, knows of no station in the area, and has no next hop closer to it, `S` makes an area transmission (§ 3.5) if it is within `400 km` of `target_grid`. It keeps its copy, which still goes to a station in the area if one becomes known.
- **Inside the Area:** The first station in the area to receive the bundle keeps it until it expires, delivers it locally, and sends copies marked `final`:
  - one area transmission (§ 3.5), if the bundle qualifies;
  - one copy over 44net to each other station it knows in the area that is online there, whether or not the bundle qualifies for transmission.

### Step 0: Local Delivery & Direct Last-Mile RF

1. **Terminal Mailbox Delivery:** If `target_grid` matches `S`'s immediate local VHF/UHF service area or the destination EID is registered locally, deliver over VHF/UHF or hold in local storage for attended pickup. Upon delivery, emit a signed **RFC 9171 § 6.1.1 Status Report (`Delivered`, with `Must Not Be Fragmented` set)** to `Report-To` and terminate forwarding.
2. **Direct Last-Mile RF:** If `D(S.grid, target_grid) <= 400 km` **AND** `Heard_Neighbors` contains an eligible `(N, band)` entry heard within `10 min` (`SNR >= +3 dB`, `arq_fail_count < 2`, `nvis_fail_count < 1`, not in `visited_bloom`) that either **is** the destination node or lies within `100 km` of `target_grid`:
   
   - If `N` is the destination node, attempt immediate direct RF delivery on `band`, unless a non-HF link reaches the destination node itself: its last hop has to be HF anyway.
   
   - If `N` is only near `target_grid`, do so only if no non-HF link leads to a station closer to `target_grid`, or to one that lists the destination in its `heard_rf`.
   
   - If that single connect attempt fails (no `CLA_PERSIST_ACK`), increment `nvis_fail_count` for `(N, band)` and immediately fall through to **Step 1 / Step 2**.

### Step 1: Tier 1 — Direct 44net Back-Room IP

- **Preconditions:** `S.backnet_state >= 1` **AND** `bundle_id_hash` is **not** in `S`'s node-local `ip_ejected_until` cache (meaning no active 900 s local IP backoff exists for this bundle).
- **1a. Closest-Peer Convergence:** Lookup reachable peer `P` in the 44net gossip table where:
  - `P.ampr_ip` is **not** in `S`'s local `failed_ip_peers` backoff cache (`15 min` TTL),
  - `P.ampr_prefix` is **not** in Block `192`'s `failed_ip_prefixes`, **AND**
  - `P` minimizes `D(P.grid, target_grid)`.  
    If `D(P.grid, target_grid) < D(S.grid, target_grid)` (or `P` hosts the destination EID, or lists the destination station in its `heard_rf`), transmit bundle to `P` over `TCPCL`, and await **`CLA_PERSIST_ACK`** if its originator asked for that (§ 7.1 item 4) (do **not** increment `rf_hop_count`).
- **1b. Skywave-Ring Terminal Fallback:** If `S` is already the closest online 44net gateway to an off-grid `target_grid` (`D(S.grid, target_grid) <= 300 km`), has failed to reach `target_grid` directly over RF for `60 min`, and `skywave_ring_attempts < 2`:
  - Increment `skywave_ring_attempts` by `1` in Block `192` (recomputing Block `192` CRC) and forward over `TCPCL` to an online 44net peer `P_ring` (not in `failed_ip_peers`, `failed_ip_prefixes`, or `visited_bloom`) located in the **optimal HF skywave ring** (`400 km <= D(P_ring.grid, target_grid) <= 1200 km`) so `P_ring` can illuminate `target_grid` over 40m/20m skywave.
- **1c. Granular Host vs. Subnet Partition Safeguard:**
  - If IP delivery to candidate peer `P` fails or times out, first record **`P.ampr_ip`** in `S`'s local `failed_ip_peers` cache (`15 min` TTL) and retry Step 1a with another peer in the same subnet if one exists.
  - Append **`P.ampr_prefix`** to Block `192`'s `failed_ip_prefixes` (max 3, FIFO, recomputing Block `192` CRC) **only** when no remaining peers in `P.ampr_prefix` are reachable (or ICMP `Net Unreachable` is received).
  - If **no** reachable 44net peer closer to `target_grid` (or in the skywave ring) exists outside `failed_ip_peers` and `failed_ip_prefixes`, record `ip_ejected_until[bundle_id_hash] = S.local_uptime + 900` in `S`'s node-local cache (and append `S`'s own `ampr_prefix` to Block `192` *only* if `S.backnet_state == 1`), then fall through to **Step 2**.

### Step 2: Tier 2 — Load-Balanced RF Drain to Any Back-Net-Connected Node

- **Preconditions:** (`S.backnet_state == 0` **OR** `bundle_id_hash` is active in `S`'s local `ip_ejected_until` cache) **AND** `Heard_Neighbors` contains one or more eligible `(N, band)` entries (heard within `30 min`, `SNR >= +3 dB`, `arq_fail_count < 2`, not in `visited_bloom`) where:
  - `N.backnet_state == 2`, **AND**
  - `N.ampr_prefix` is **not** in `failed_ip_prefixes`.
- **Normalized Load-Balanced Scoring Rule:** Compute a strictly positive selection weight for each eligible candidate regardless of distance:  
  `W(N, band) = max(1.0, SNR_dB(N, band) - (1.5 * Q_eff(N)))`  
  Select randomly among the **top 3 highest-weight candidates** (proportional to `W`) and initiate ARQ transfer over RF. Increment `N.inferred_sent_since_adv` upon receiving `CLA_PERSIST_ACK`.

### Step 3: Tier 3 — RF Geographic Greedy Routing

- **Preconditions:** No Tier 1 or Tier 2 path is available. Filter remaining eligible `(N, band)` entries (`SNR >= +3 dB`, `arq_fail_count < 2`, not in `visited_bloom`).
- **Primary Greedy Rule:** Select `(N, band)` minimizing `D(N.grid, target_grid)` subject to:  
  `D(N.grid, target_grid) < D(S.grid, target_grid)`
- **Skip-Zone Overshoot Fallback:** If no neighbor satisfies strict progress and the bundle has waited `> 60 min` across at least one diurnal band transition, select the highest-SNR eligible `(N, band)` satisfying:  
  `D(N.grid, target_grid) <= 1.5 * D(S.grid, target_grid)`

---

## 7. Hop-by-Hop CLA Persistence ACKs & End-to-End Receipts

Because RFC 9171 omits native hop-by-hop custody signals, **HGD-DTN defines hop-by-hop persistence acknowledgment at the Convergence Layer Adapter (CLA) boundary** (`ForwardDataResult` semantics) without BIBE outer-bundle encapsulation overhead:

### 7.1 Idempotent CLA Persistence Handshake (`CLA_PERSIST_ACK`)

- **Canonical Bundle Identifier (`bundle_id_hash`):** Defined across all unfragmented bundles as the **first 16 bytes (128 bits)** of `SHA-256(canonical_cbor(Primary_Block_0))`.
1. **Sender Retention:** Sender `S` retains the bundle in durable storage (`dtnd` holding queue pending `ForwardDataResult`) and executes exponential retransmission backoff (`5 min -> 15 min -> 45 min`) until its CLA receives a verified `CLA_PERSIST_ACK` from next hop `N` (or an end-to-end Status Report).
2. **Receiver Validation, Commit & Idempotent Duplicate Handling:** Upon receiving a CLA bundle frame over RF (`ARDOPCF` / `Mercury`) or IP (`TCPCL`), receiver `N`'s CLA:
   
   - Verifies that `Primary_Block_0` has `Must Not Be Fragmented` (`0x000004`) set and `Is a Fragment` (`0x000001`) clear (rejecting fragments immediately without ACK).
   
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

    - **Case B (Already Persisted / Delivered Duplicate Retry):** If `N` already holds `bundle_id_hash` in its persistent store or deduplication log (because a prior `CLA_PERSIST_ACK` was lost to fading), `N` **must not** enqueue a duplicate copy and **must not** re-increment `rf_hop_count`, and **must immediately re-emit `CLA_PERSIST_ACK (PERSISTED)`** so `S` can release its forwarding copy.
3. **Sender Release:** Only upon receiving `CLA_PERSIST_ACK (PERSISTED)` does `S`'s CLA report `ForwardDataResult::Succeeded` to `dtnd`, allowing `dtnd` to delete its active forwarding copy (retaining only its `bundle_id_hash` deduplication entry).
4. **Over 44net, Only on Request:** Items 1 to 3 describe transfers by RF, where every one is acknowledged. Over 44net, `N` acknowledges a bundle only if its originator set the flag **acknowledgment by application requested** (`0x000020`) in the primary block. Block `193` covers the flag, so no relay can change it.
   - `N` sends the acknowledgment, status `1`, in an `ACKS` frame (§ 4) to `S`'s `hgd-gossip`, once the bundle is in non-volatile storage, and again for a repeat. It goes back one hop and never by RF.
   - `S` keeps its copy until then. If none that verifies under `N`'s pinned key has come after `60 s`, the transfer has failed as if the connection had, and `S` chooses the next hop anew. `S` accepts an acknowledgment only from a station that it handed the bundle to, however late.
   - None is sent where `S` keeps its copy anyway: for `GLOBAL` bundles and `final` copies (§ 3.3).
   - Without the flag, `S` deletes its copy when `TCPCL` reports the transfer complete, which does not prove that `N` was the one to take it.

### 7.2 Link Hygiene & End-to-End Status Reports

- **Asymmetric Link Demotion:** If `2` consecutive ARQ connection attempts fail on `(N, band)` without receiving `CLA_PERSIST_ACK`, set `arq_fail_count = 2` for `(N, band)` and suppress connect attempts on that band for `45 min` (leaving other bands for `N` eligible).
- **End-to-End Delivery & Deletion Receipts (RFC 9171 § 6.1.1):**
  - **Delivered:** Generated by the final destination node upon local mailbox/application delivery (`reason = 0` / delivered flag set).
  - **Deleted:** Generated by any node dropping a bundle at `rf_hop_count >= 8` (`reason = 5`: *Hop limit exceeded*) or `Bundle Age` expiry (`reason = 1`: *Lifetime expired*).
  - **Area transmissions** (§ 3.5) produce neither: bundles that request reports are not sent that way.
  - Both are formatted as standard unfragmented BPv7 Administrative Records (`Bundle Status Report`) routed back to `Report-To` using Step 0 `->` Tier 3.

---

## 8. Regulatory Guardrails ([47 CFR Part 97](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97))

1. **Legal Basis for Unattended `ROUTE_ADV` Frames (§ 97.111(b)(2) & § 97.221(b)):** Periodic and state-change `ROUTE_ADV` frames are brief network-control data transmissions necessary for establishing two-way communications under [§ 97.111(b)(2)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-B/section-97.111), permitted under automatic control inside the [§ 97.221(b)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-C/section-97.221) frequency segments (`3.585–3.600`, `7.100–7.105`, `10.140–10.150`, `14.0950–14.0995`, `14.1005–14.112`, `18.105–18.110`, `21.090–21.100`, `24.925–24.930`, `28.120–28.189 MHz`, and all bands 6 meters and shorter). They are **not** propagation beacons under § 97.3(a)(9) or § 97.203.

2. **HF Bandwidth Standards (§ 97.307(f)(3)):** All HF RTTY and data emissions must not exceed **2.8 kHz** occupied bandwidth ([47 CFR § 97.307(f)(3)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-D/section-97.307)). The bandwidth of unattended HF links within that limit is not yet fixed; see the [GeoNet proposal](../GeoNet-Proposal.md) §5.2.

3. **Station Identification (§ 97.119):** Every RF `ROUTE_ADV` and ARQ session transmits the control operator's assigned call sign at intervals not exceeding 10 minutes and at the end of each exchange.

4. **Area Transmissions (§ 97.113(b)):** One-way transmissions are allowed only where the rules list them. The purpose marks correspond to the ones that fit: emergency communications, information bulletins and telemetry ([§ 97.111(b)(4), (6) and (7)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97/subpart-B/section-97.111)). A bulletin must be directed only to amateurs and concern the amateur service (§ 97.3(a)(26)). Software cannot tell whether a mark is true: it is the originator's signed statement, and operators can block an originator who misuses it. The Previous Node block carries the transmitting station's call sign. This is a reading of the rules, not legal advice; other countries' rules apply outside the US.
