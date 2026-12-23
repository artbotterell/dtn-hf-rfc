# HGD-DTN: Hybrid 44net + HF Geographic Delay-Tolerant Networking

**HGD-DTN** is the routing protocol of **GeoNet**, a decentralized amateur radio message-passing network that automatically delivers digital messages across long distances without relying on central servers or pre-configured relay routes.

Think of it like an automated **"bucket brigade" for digital messages**, where every participating station acts as a self-organizing post office. Instead of requiring a fixed server or pre-arranged pickup schedule, stations discover each other over the air and pass messages hop-by-hop—using the amateur radio IP network ([44net](https://ardc.net/)) whenever it is available, and falling back to radio-to-radio links whenever it is not.

> **Protocol Specification:** See `docs/HGD-DTN-v1.0.1.md` for the complete normative wire format, routing state machine, and FCC Part 97 compliance rules, and the [GeoNet project overview](../Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md) for the network's goals.

---

## How It Works

- **Every message to a station carries a map location.** It is addressed to the recipient's call sign. Instead of needing a central directory to find where an operator is, every bundle also carries the recipient's **Maidenhead grid square** (a standard geographic coordinate used by amateur radio operators), which stations along the way update if the recipient has moved.
- **Stations announce where they are and what links are up.** Periodically, automated stations send a brief, cryptographically signed link-establishment announcement (`ROUTE_ADV`) over the air containing their call sign, 6-character grid square, current queue load, and whether they have an active 44net connection.
- **Automatic three-step routing.** Whenever a station holds a message, it selects the best available path by grid square:
  
  1. **Use 44net first (Tier 1):** If the station has a working 44net IP connection, it sends the message straight across IP to the online station closest to the recipient's grid square, saving scarce radio spectrum.
  
  2. **Escape to the nearest online station over radio (Tier 2):** If a local outage knocks out a town's internet, an offline station listens for *any* distant station on HF radio that still has a working 44net connection and hands the message off so it can travel the rest of the way over IP.
  
  3. **Pure radio-to-radio bucket brigade (Tier 3):** If an entire region is offline, stations pass the message over HF and VHF/UHF radio from one station to the next—picking neighbors closer to the destination grid—until it arrives.
- **Messages can go to a whole area or a group.** The sender can address every station in a grid square, a named group of stations there, or all of 44net (`GLOBAL`).

  - One copy travels to the grid square. The first station there keeps it, transmits it once by radio for all who can hear, and sends copies over 44net to the others it knows in the area. The rest do not repeat it.

  - Amateur rules restrict one-way transmissions, so the radio transmission is made only if the sender has marked the message as emergency, bulletin or telemetry. Other messages to an area reach stations there over 44net only, unless a station asks for them.

  - A `GLOBAL` message spreads from station to station over 44net, and goes by radio only from a sender without 44net, or to a station that asks.

  - Nobody confirms a transmission to an area, so a station can miss it. It can ask another station what it holds, and request what it lacks.
- **By radio, no message is dropped until the next station saves it.** A station keeps a message in its own storage until the next station in line commits it to disk (`fsync`) and returns a signed receipt (`CLA_PERSIST_ACK`). Over 44net, stations do this only if the sender asks for it, to limit traffic. The sender can also ask for a delivery report from the destination.
- **Every message and every transfer is signed.** The originating station signs the message, and each station that passes it on signs the transfer. The first station to take a message from its originator checks the originator's signature, so messages that cannot be traced stay off the network. The recipient sees whether the signature checks out. Nothing is encrypted.
- **Designed for shared HF subbands.** Unattended HF stations operate only inside the FCC's automatic-control subbands ([47 CFR § 97.221(b)](https://ecfr.gov/)), and the 44net back-net carries traffic whenever it is up, to reduce load on those subbands.

---

## System Architecture

![HGD-DTN node stack: bundle agent (dtnd) and HGD external router above the HGD convergence layer adapter, which feeds the 44net back-net (TCPCL / UDPCL) for Tier 1 and an HF / VHF / UHF soundcard modem (Mercury / ARDOPCF) for Tiers 2 and 3.](hgd-node-stack.svg)

---

## Routing Overview

![HGD-DTN message flow: off-grid originator (CM98) drains to a 44net edge gateway (DM79) over RF, the gateway forwards over 44net toward FN31, last-mile RF delivers to the off-grid recipient, and a signed delivery receipt returns to the originator.](hgd-message-flow.svg)

---

## Key Protocol Highlights (`v1.0.1`)

| Component                | Design Choice                                                                                                                                                                       |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ****Bundle Layer****     | [RFC 9171](https://rfc-editor.org/) (BPv7) with `Must Not Be Fragmented` (`0x000004`) and `Bundle Age` (`Block 7`) for RTC-drift resilience.                                        |
| ****Extension Blocks**** | `Block 192` (mutable per-hop geographic routing, 128-bit odd-step Bloom filter, `rf_hop_count < 8`), `Block 193` (immutable E2E Ed25519 signature) and `Block 194` (signature of each transfer over 44net). All set block flags `0x00`. |
| ****Hop Reliability****  | Convergence-layer `CLA_PERSIST_ACK` emitted only after durable non-volatile commit (`fsync`), driving `ForwardDataResult` retries (`5 → 15 → 45 min`). Always by radio; over 44net only on the originator's request. |
| ****Key Discovery****    | Zero-PKI offline resolution via pre-loaded community keyrings, 44net gossip sync, and self-signed `ROUTE_ADV` public keys with TOFU pinning. A key is replaced by a change signed with the old key, or by two endorsements from other licensees. |
| ****Areas & Groups****   | Addresses such as `dtn://area.cm98/~all/bulletin`: a grid square or `global`, a group or `all`, and an optional purpose mark, all covered by the originator's signature. |
| ****FCC Compliance****   | Unattended HF transmissions restricted to 47 CFR § 97.221(b) segments, within the § 97.307(f)(3) 2.8 kHz limit. One-way transmissions to an area only with a purpose mark and a valid signature under a known key (§ 97.113(b)). |
