# HGD-DTN: Hybrid IP + HF Geographic Delay-Tolerant Networking

**HGD-DTN** is the routing protocol of **GeoNet**, a decentralized amateur radio message-passing network that automatically delivers digital messages across long distances without relying on central servers or pre-configured relay routes.

Think of it like an automated **"bucket brigade" for digital messages**, where every participating station acts as a self-organizing post office. Instead of requiring a fixed server or pre-arranged pickup schedule, stations discover each other over the air and pass messages hop-by-hop—using any IP network the stations share (the **back-net**) whenever one is available, and falling back to radio-to-radio links whenever none is. The back-net can be the internet, a club's private network, a radio mesh such as AREDN, 44net, or several of these at once. None of them is required.

> **Protocol Specification:** See `docs/HGD-DTN.md` for the complete normative wire format and routing rules (version 0.5, draft), and the [GeoNet project overview](../Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md) for the network's goals.

---

## How It Works

- **Every message to a station carries a map location.** It is addressed to the recipient's call sign. Instead of needing a central directory to find where an operator is, every bundle also carries the recipient's **Maidenhead grid square** (a standard geographic coordinate used by amateur radio operators), which stations along the way update if the recipient has moved.
- **Stations announce where they are and what links are up.** Periodically, automated stations send a brief, cryptographically signed link-establishment announcement (`ROUTE_ADV`) over the air containing their call sign, 6-character grid square, current queue load, and whether they can reach other stations over the back-net, nearby only or farther away. The more stations share a channel, the less often each one announces, so that announcements take up only a small part of the airtime.
- **Automatic three-step routing.** Whenever a station holds a message, it selects the best available path by grid square:
  
  1. **Use the back-net first (Tier 1):** If the station can reach others over IP, it sends the message straight to the online station closest to the recipient's grid square, saving scarce radio spectrum.
  
  2. **Escape to an online station over radio (Tier 2):** If a local outage knocks out a town's internet, an offline station listens for *any* distant station on HF radio that still has back-net access and hands the message off so it can travel the rest of the way over IP.
  
  3. **Pure radio-to-radio bucket brigade (Tier 3):** If an entire region is offline, stations pass the message over HF and VHF/UHF radio from one station to the next until it arrives. On HF, the nearest station is often the hardest to reach, because signals skip over it. So a station prefers a neighbor at a distance from the destination that HF normally covers (400–1,200 km to start with), even if that neighbor is farther away than itself.

  If a station can hear the recipient itself, it sends the message straight there. If the recipient is off the air, well-placed stations hold the message for a while instead of passing it around.
- **Messages can go to a whole area or a group.** The sender can address every station in a grid square, a named group of stations there, or the whole back-net (`GLOBAL`).

  - One copy travels to the grid square. The first station there keeps it, transmits it once by radio for all who can hear, and sends copies over the back-net to the others it knows in the area. The rest do not repeat it.

  - Amateur rules often restrict one-way transmissions, so the radio transmission is made only if the sender has marked the message as emergency, bulletin or telemetry. Other messages to an area reach stations there over the back-net only, unless a station asks for them.

  - A `GLOBAL` message spreads from station to station over the back-net, and goes by radio only from a sender without back-net access, or to a station that asks.

  - Nobody confirms a transmission to an area, so a station can miss it. It can ask another station what it holds, and request what it lacks.
- **By radio, no message is dropped until the next station saves it.** A station keeps a message in its own storage until the next station in line commits it to disk (`fsync`) and returns a signed receipt (`CLA_PERSIST_ACK`). Over the back-net, stations do this only if the sender asks for it, to limit traffic. The sender can also ask for a delivery report from the destination.
- **Every message and every transfer is signed.** The originating station signs the message, and each station that passes it on signs the transfer. The first station to take a message from its originator checks the originator's signature, so messages that cannot be traced stay off the network. The recipient sees whether the signature checks out. Each station also keeps a signed record of what it was handed, so a misdirected message can be traced. Nothing is encrypted.
- **A long message can be sent in pieces.** Over a slow radio link, a station can cut a message into fragments, which the next station puts back together. A broken connection then costs one fragment, not the whole message. A message to everyone in an area can be cut too: there the author's station cuts and signs the pieces, and each reader's station shows the message once it has them all.
- **Choosing neighbors by experience.** A station prefers neighbors that its recent calls have reached, and otherwise those whose signals are well above what its modem needs. It can use a propagation forecast if it has one, but does not depend on it.
- **Designed for shared HF bands, under local rules.** Each operator sets the frequencies and bandwidth that the station's national rules allow, and the software keeps to them (e.g., in the U.S., the automatic-control segments of [47 CFR § 97.221(b)](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97)). The back-net carries traffic whenever it is up, to reduce the load on those bands.

---

## System Architecture

![HGD-DTN node stack: bundle agent (dtnd) and HGD external router above the HGD convergence layer adapter, with the back-net (TCPCL over any IP network) for Tier 1 and an HF / VHF / UHF modem for Tiers 2 and 3.](hgd-node-stack.svg)

---

## Routing Overview

![HGD-DTN message flow: off-grid originator (CM98) drains to a back-net gateway (DM79) over RF, the gateway forwards over the back-net toward FN31, last-mile RF delivers to the off-grid recipient, and, if requested, a signed delivery receipt returns to the originator.](hgd-message-flow.svg)

---

## Key Protocol Highlights (version 0.5, draft)

| Component                | Design Choice                                                                                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ****Bundle Layer****     | [RFC 9171](https://rfc-editor.org/) (BPv7), with `Bundle Age` (`Block 7`) for stations without a reliable clock. Fragments are used within one radio hop, and for messages to an area.                                        |
| ****Extension Blocks**** | `Block 192` (mutable per-hop geographic routing, 128-bit odd-step Bloom filter, at most 8 radio hops before the last one to the destination), `Block 193` (immutable E2E Ed25519 signature) and `Block 194` (signature of each transfer over the back-net). All set block flags `0x00`. |
| ****Hop Reliability****  | Convergence-layer `CLA_PERSIST_ACK` emitted only after durable non-volatile commit (`fsync`), driving `ForwardDataResult` retries (`5 → 15 → 45 min`). Always by radio; over the back-net only on the originator's request. |
| ****Key Discovery****    | Zero-PKI offline resolution via optional pre-loaded keyrings, gossip over the back-net, and self-signed `ROUTE_ADV` public keys with TOFU pinning. A key is replaced by a change signed with the old key, by the station's offline recovery key, or, after a waiting period, by at least two endorsers whose keys the operator has confirmed. No registry is needed. |
| ****Areas & Groups****   | Addresses such as `dtn://area.cm98/~all/bulletin`: a grid square or `global`, a group or `all`, and an optional purpose mark, all covered by the originator's signature. |
| ****Modem****            | Any that provides the functions listed in the specification (§ 2.6), such as error-corrected sessions, broadcast frames and a reading of link margin. |
| ****National Rules****   | The operator sets the station's limits, and the software keeps to them. One-way transmissions to an area only with a purpose mark and a valid signature under a known key. [U.S. rules](US_Operating_Rules.md) are worked out as an example. |
