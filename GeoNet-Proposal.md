# GeoNet: A Proposal and Request for Comment

*Delay-tolerant networking over amateur HF radio and IP networks*

**Author:** Art Botterell, KD6O
**Version:** 0.5 (draft)
**Date:** 2026-12-27
**Intended outcome:** A scoped community development and evaluation program
**License:** © 2026 Art Botterell, KD6O. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`.

---

## 1. Purpose of this proposal

This proposal asks the amateur digital-communications community whether a store-and-forward messaging capability based on the IETF Bundle Protocol (BPv7, RFC 9171) is worth building and evaluating over HF radio and whatever IP networks amateurs have available, and if so, how such a program should be scoped. It proposes a network, GeoNet, and a specific routing protocol for it, HGD-DTN (Hybrid IP + HF Geographic DTN), but treats every element of both as open to comment.

The core technology proposed is Delay Tolerant Networking as described in the accompanying document "About_DTN.md". The network's goals and rules are described in the [GeoNet project overview](Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md). The protocol is specified in [docs/HGD-DTN.md](docs/HGD-DTN.md) and summarized in [docs/HGD-DTN-Narrative.md](docs/HGD-DTN-Narrative.md).

**Which document governs.** Only the [HGD-DTN specification](docs/HGD-DTN.md) sets requirements for implementations. This proposal explains the design and asks for comment on it. The project overview, the narrative, the plans and the other notes in the repository are for information, and may describe work that is planned or not yet in the specification.

**Local rules come first.** Every station operator is subject to the regulations that apply where the station operates, whatever this proposal or the specification says. Nothing in either document authorizes a transmission. U.S. regulations are cited only as examples (§ numbers beginning with 97 refer to 47 CFR Part 97), and other countries' rules may differ.

## 2. Problem statement

HF messaging systems in current amateur use either depend on internet-connected infrastructure for routing and delivery, or require both stations to be on the air and in propagation at the same time. When a path closes mid-transfer, or when no internet gateway is reachable, traffic stalls or fails.

Delay-Tolerant Networking treats disconnection as the normal case: each node holds traffic in persistent storage and forwards it when any suitable link becomes available, across any mix of transports. The design proposed here uses an IP network when one is up, because IP links save scarce HF airtime, and falls back to HF and VHF/UHF radio when it is not, so that no single network is required for delivery. That applies to IP networks too: the design names none and depends on none. The question this proposal poses is whether that model delivers practical benefit on narrowband, stochastic HF links, at acceptable airtime cost, within the rules of the amateur service (e.g., Part 97 in the U.S.). For DTN's origins in the Interplanetary Network and its path to the Bundle Protocol, see [docs/archive/history.md](docs/archive/history.md).

If it proves workable, the approach could serve several purposes of the amateur service (e.g., those in §97.1). For emergency communications (e.g., §97.1(a)), traffic could be accepted at any participating station and moved toward its destination as HF propagation, VHF links, or IP connectivity permit, without requiring an end-to-end path or a central server to be available when the message is originated. For advancement of the radio art (e.g., §97.1(b)), it would apply a standards-track networking protocol, also used in space-communications research, to amateur HF links, where, in preparing this proposal, no prior Bundle Protocol experiments on amateur HF frequencies were identified. The evaluation program itself would give operators and technicians practical experience with adaptive HF modems, store-and-forward networking, and automatic-station compliance (e.g., §97.1(c), (d)). Because the Bundle Protocol is an IETF standard rather than an amateur-specific format, it could also let amateur networks interoperate with DTN work elsewhere, including international amateur-satellite efforts such as RADIANT (e.g., §97.1(e)).

## 3. Proposed approach (for comment)

### 3.1 Design summary

HGD-DTN routes BPv7 bundles across two planes:

1. **Back-net plane (IP):** any IP path between stations, using the standard TCP convergence layer: the internet, a private or club network, or a radio mesh such as AREDN. Several separate networks can serve at once, and a station on two of them passes traffic between them. 44net is one option among these (§3.4).
2. **RF plane:** radio links that do not carry IP: HF and VHF/UHF, under automatic control where national rules allow it, and otherwise attended.

A bundle is addressed to one station, by its call sign, or to an area (below). A bundle for one station also carries the destination's Maidenhead grid square in a routing extension block, as a routing hint that relays may update when a station moves, so no central directory is needed to find a station. A station holding a bundle chooses its next hop in a fixed order:

- **Step 0, local delivery:** deliver locally, or hand directly to a heard neighbor at or near the destination.
- **Tier 1, back-net:** send over IP to the online peer closest to the destination grid.
- **Tier 2, RF drain:** if the station is off the back-net, hand the bundle over HF to a heard station that still has back-net access, preferring one whose access reaches beyond its own region.
- **Tier 3, RF greedy:** if no back-net path exists, hand it over radio to a heard neighbor that is at a workable HF distance from the destination, or otherwise to the one nearest the destination (§5.3).

Stations learn about each other from brief signed routing advertisements (`ROUTE_ADV`) and from overheard traffic. A station judges its back-net access only by which other stations it can reach, not by any central server. On the back-net, stations also exchange signed records by gossip; gateways list in their records the RF-only stations they hear, so back-net stations can reach an isolated station through a gateway that hears it.

**Areas and groups.** A bundle can also be addressed to a Maidenhead grid square of 4 or 6 characters, or to `GLOBAL`, and there to every station (`ALL`) or to a named group that stations join.

- For a grid square, one copy travels to the area. The first station there transmits it once by radio to all who can hear, and sends copies over the back-net to the other stations it knows in the area. No receiver repeats it. The radio transmission is not acknowledged. It is made only if the originator has marked the message as emergency, bulletin or telemetry (§3.3, §5.9).
- A `GLOBAL` bundle spreads from station to station over the back-net. It goes by radio only from an originator off the back-net to a station that is on it, or to a station that asks.
- A station that missed such a bundle can ask another for a list of those it holds, and then for the bundle.

**Acknowledgment.** By radio, each hop keeps a bundle until the next station confirms, with a signed persistence acknowledgment (`CLA_PERSIST_ACK`), that it has committed the bundle to durable storage. Over the back-net a station does the same only if the originator asked for it, to limit traffic; otherwise it relies on the TCP convergence layer's own, unsigned confirmation. An originator can also request an RFC 9171 delivery status report for a bundle to a single station.

**Signatures.** The originator signs each bundle end to end with Ed25519 in a private-range extension block (Block 193). Each station that hands a bundle on signs that transfer too: in the radio frame, or over the back-net in a second block (Block 194). The first station to take a bundle from its originator refuses it if the signature is wrong for the key it knows, or, if it knows none, until the originator has sent its key. The recipient's station delivers it in any case and shows whether the signature checks out. Nothing is encrypted. Each station keeps a permanent copy of the messages it originates.

### 3.2 Components

The [HF node stack diagram](docs/hgd-hf-node-stack.svg) shows how these elements fit together on a typical HF node. The [HF node hardware diagram](docs/hgd-hf-node-hardware.svg) shows the equipment they run on: the radios, the node controller with its local storage, and the IP interfaces for bundle transport, operator control and messaging users.

| Layer | Candidate | Basis |
|---|---|---|
| Bundle agent | dtn7-rs (Rust, RFC 9171) | Implements TCPCLv4, MTCP, HTTP, UDP convergence layers; external routing and external convergence-layer (ECLA) interfaces. Source: dtn7-rs README. HGD-DTN needs agent features that released dtn7-rs lacks (spec §2.2), among them a transfer result reported by the convergence layer and a check of received bundles by the router. They are implemented in a development branch and are not yet upstream (see §5.8). |
| HGD router | New: external router. Built, with the version 0.5 changes (see the end of §7); tested in simulation | Runs the Step 0 to Tier 3 next-hop decision, keeps the gossip table and the table of heard RF neighbors, and enforces the hop limit. Makes and checks all signatures, keeps the stations' keys, and handles areas, groups and lists. |
| HGD convergence-layer adapter | New: RF adapter (ECLA). Built for Mercury; tested in simulation | Carries bundles, `ROUTE_ADV` frames and area transmissions over the modem, and runs the `CLA_PERSIST_ACK` exchange. Has the router sign and check them. |
| Operator and reader interface | New: web program. Built | Lets the station's operator write and read messages, locally or after login over HTTPS. HTTPS encrypts, so it is not for use over amateur radio links. Anyone who can reach its public port can read messages to areas and groups. |
| HF modems | Any that provide the functions listed in spec §2.6. Candidates: Mercury (Rhizomatica / HERMES); ARDOPCF | Mercury: adaptive OFDM/MFSK ARQ with a VARA-style TCP interface, a BW500 bandwidth ladder, PTT delegable to the client; runs on Linux, Windows, macOS; ARDC-funded (Mercury README). ARDOPCF: to be characterized; basis not yet sourced. |
| Back-net | Any IP network | An optional, faster path. Needs only TCP connections between stations; see §3.4 for examples. |
| Transmit safety | New: transmit interlock, a separate program between the modem and the radio's control program (Hamlib's `rigctld`). Built for Mercury; tested in simulation | Before every key-up, checks the occupied RF passband against the segments and bandwidth the operator has set for the station's country, and unkeys the radio if a program fails or the frequency changes. Works with the adapter, which starts a call, an advertisement or an area transmission only on a clear channel, and ends sessions in time for the station ID. Within a session the channel is not checked, because the signal heard is normally the other station. |

### 3.3 Regulatory posture

The protocol is not tied to any country's rules. Each operator sets the frequencies, bandwidths and kinds of control that their national rules allow, and the software keeps to them (spec §8). The evaluation program in §6 is planned under U.S. rules. [Operating HGD-DTN under U.S. rules](docs/US_Operating_Rules.md) sets out how the design is meant to comply with 47 CFR Part 97, as an example. In short:

- **No encryption:** Nothing is encrypted (e.g., §97.113(a)(4)). Signatures are sent in the clear.
- **Automatic control on HF** (transmitting with no operator at the controls): only in the segments and within the bandwidth that national rules allow for it (e.g., the §97.221(b) segments and 2.8 kHz, §97.307(f)(3)).
- **One-way transmissions:** only for messages marked as emergency, bulletin or telemetry (e.g., §97.111(b), §97.113(b)).
- **Accountability:** every bundle is signed by the station that originated it. By default, the operator of the first station to relay a bundle by radio accepts accountability for it if the originator's key is not verified. An operator can instead require verified keys (e.g., §97.219(d)).
- **Third-party traffic:** is for the originating operator to judge, since the rules concern the stations at each end of a message and the person it is sent for (e.g., §97.3(a)(47), §97.115, §97.219(b)). A relay cannot tell such messages from others. Where the rules hold a relay responsible for that judgment, stations should not relay automatically.

Comments on these readings are invited in §5.2, §5.5 and §5.9. Accounts of how the design fits other countries' rules are welcome too.

### 3.4 Back-net examples

These are illustrations. The specification requires none of them and prefers none, and stations can use several at once.

| Network | Notes |
|---|---|
| Public internet | Widely available. Stations behind address translation may need a tunnel or a forwarded port to accept connections. |
| Private or club network | Any addresses, with no internet connection or DNS needed. |
| AREDN or another radio mesh | IP over amateur microwave links, so it can work without the internet. Amateur rules (e.g., Part 97) apply to what it carries. |
| 44net | Address space for licensed amateurs, assigned by Amateur Radio Digital Communications (ARDC). Common ways to connect use tunnels over the internet. |

## 4. Prior art and current work

| Effort | Relevance | Status |
|---|---|---|
| Reticulum / LXMF over Mercury | Mercury's README documents Reticulum carried over its KISS-over-TCP broadcast port ("verified") and as an ARQ backbone. Closest existing alternative. | Confirmed (Mercury README) |
| Winlink | Incumbent HF messaging system. Conventional operation routes mail through central message servers; a Radio-Only Hybrid Network lets gateway stations exchange messages by radio when the internet is down, and peer-to-peer sessions move messages directly between two stations. | Confirmed ([Winlink Hybrid Network](https://winlink.org/node/38), [Using the Hybrid Network](https://winlink.org/node/350)) |
| JS8Call, BPQ forwarding | Other HF messaging and store-and-forward systems; baseline for comparison. | Known; characterization to be sourced |
| dtn7-rs testing in CORE emulator | dtn7-rs repository includes Docker/coreemu test harnesses. | Confirmed (dtn7-rs README) |
| Project RADIANT (AMSAT-UK) | BPv7 over LTP wrapped in KISS; two-node terrestrial network operational (Raspberry Pi, Mobilinkd TNC4, Yaesu FT-817, 9600 baud G3RUH GFSK, VHF/UHF); ping and store-and-forward validated; no encryption; QO-100, CubeSat and cislunar phases planned; source not yet public. Project site names JPL ION-DTN as the bundle agent; a Libre Space forum post names NASA HDTN. | Confirmed (radiant.amsat-uk.org, 2026-12-19); stack discrepancy unresolved |
| DTN2 AX.25 convergence layer; AX.25 and multi-hop D-STAR trials (Ronan EI7IG, Walsh, Long G0HWW) | RFC 5050 (BPv6) bundles over a DTN2 AX.25 connected-mode convergence layer at 1200 baud; D-STAR tests (Icom ID-1) used the DTN2 TCP convergence layer. Reported DTN "marginally better" than TCP/IP, better with hidden transmitters, more compact link utilisation; multi-hop D-STAR results showed high variance from hidden-transmitter interference; malformed bundles could crash dtnd. Follow-on: MobiOpp '10 evaluation paper; TAPR DCC 2011. | Confirmed (2009 paper, full text) |
| Small-satellite Bundle Protocol flights | No amateur-band CubeSat BP flight identified. ESA OPS-SAT flew µD3TN and ION (amateur band not indicated); NASA TechEdSat-11 reported as a DTN experiment. | Searched 2026-12-19; no amateur-band example found |
| This project: bench simulation | Two dtn7-rs nodes (development branch) linked by two Mercury modems through Mercury's HF channel simulator: AWGN and CCIR good, moderate and poor fading at three noise levels, two seeds each. With per-bundle end-to-end acknowledgments, all 24 runs delivered every bundle exactly once, with no losses or duplicates. A deliberately dropped frame was detected and resent. Two nodes only, simulated channel, no on-air test. | Results 2026-12-20; upstream reports: [dtn7-rs #103](https://github.com/dtn7/dtn7-rs/issues/103), [dtn7-rs #104](https://github.com/dtn7/dtn7-rs/issues/104), [Mercury #834](https://github.com/Rhizomatica/mercury/issues/834) (closed 2026-12-21) |
| This project: network simulation | Up to four complete nodes on one computer, with the back-net carried by local TCP connections and HF by Mercury modems on a simulated channel. 72 scenarios pass, counting variants. They cover the routing tiers, back-net loss and recovery, areas, groups and `GLOBAL`, lists and requests, keys and signatures, acknowledgments, fragments, relaying only for verified keys, the transmit interlock, and programs killed in mid-transfer. They test function, not performance. No on-air test and no real network between stations. These runs include the version 0.5 changes. | Results 2026-12-29 |

## 5. Questions for comment

### 5.1 Why DTN rather than Reticulum over Mercury?
Reticulum already runs over Mercury. What capability does BPv7 add (multi-transport convergence across IP and RF, standards alignment with space DTN, interoperability with non-amateur DTN systems), and is that worth a parallel stack? Custody transfer is not among them: RFC 9171 moved it out of the Bundle Protocol into the separate bundle-in-bundle encapsulation (BIBE) specification, so HGD-DTN defines hop-by-hop acknowledgment at the convergence layer instead. Conversely, what would Reticulum need to meet the same requirements, including the ban on encryption in amateur rules (e.g., §97.113(a)(4))?

### 5.2 Automatic operation and routing advertisements
Under U.S. rules, HGD-DTN would operate automatically on HF inside the §97.221(b) segments, with attended links as needed. Four points need comment:

- **Link bandwidth and segment capacity.** The U.S. 40 m automatic-control segment (7.100–7.105 MHz) is 5 kHz wide. The design sets no link bandwidth below the §97.307(f)(3) 2.8 kHz maximum. Wider links move more traffic per contact; narrower links let more stations share a segment. The back-net carries traffic whenever it is up, which may reduce HF load enough to make wider links acceptable. Should HGD links be held to a narrower bandwidth, such as 500 Hz, and should the design prefer some bands over others?
- **Advertisement status.** In the U.S., §97.221(a) excludes beacon stations from §97.221, and §97.203(d) allows automatically controlled HF beacons only at 28.20–28.30 MHz. A beacon is a station transmitting "for the purposes of observation of propagation and reception or other related experimental activities" (§97.3(a)(9)). The design treats periodic `ROUTE_ADV` frames as brief transmissions to establish two-way communications (§97.111(b)(2)), not beacon transmissions, but receivers also use them to judge how good the link is. Is that reading sound? Should advertisements be limited to traffic-driven discovery on HF (the spec's optional traffic-only mode), with periodic advertisements only on 6 m and shorter? Is a request for FCC guidance in scope?
- **Airtime for advertisements.** If `N` stations share a channel, one advertisement takes `A` seconds to send, and each station sends one every `T` seconds, advertisements take up a share `N × A / T` of the airtime. `A` depends on the modem. For example, in simulation with Mercury `A` is about 7.6 seconds, so 20 stations at a mean interval of 750 seconds would use about 20% of a channel before any message is sent. Collisions, and stations out of each other's hearing, make it worse. The design therefore limits the share: each station counts the stations it hears on the channel, itself included, and lengthens its interval so that all of them together stay under 5%. It never advertises more often than now. The cost is that stations on a busy channel find each other more slowly, and the time after which a silent neighbor is dropped has to grow with the interval. Is 5% a good starting value? Is a rule that each station applies by itself enough?
- **Hidden stations.** Checking for a busy channel before transmitting shows only what the sender can hear. On skywave paths, a station that the sender cannot hear may be transmitting to the same receiver. In a session, the far station has to answer the call, and lost data is sent again. Advertisements and area transmissions have no such protection, so some will be lost. Is more needed?

### 5.3 Routing over stochastic HF paths
HGD-DTN routes by grid-square distance, preferring the back-net, then an RF neighbor with back-net access, then other RF neighbors. Reaching the destination is the goal, but on HF a hop that ends nearer to it is not always a step toward it: skip distance often makes nearer stations unreachable and farther ones easy. A station 900 km beyond the destination may reach it when one 200 km away cannot. A neighbor with useful back-net access comes first (Tier 2, §3.1). Only when no such neighbor can be heard does a station choose among the others, in this order:

1. A neighbor whose distance from the destination is normally workable by HF, with 400–1,200 km as the starting value.
2. If there is none, whichever neighbor is nearest the destination. That neighbor may be farther from the destination than the sending station, but it may hear stations that the sender cannot.

If the destination itself can be heard, the bundle goes straight to it. A bundle for a station that is off the air must not use up its hops while it waits, so two rules hold it back:

- A station that is itself at a workable distance from the destination keeps the bundle for 60 minutes before it passes it on.
- After 7 of the 8 hops allowed by radio, a station passes the bundle only to the destination or to a neighbor with back-net access. Otherwise it holds the bundle until it expires.

Version 0.4 required each hop to end nearer the destination, with an exception after 60 minutes. In a simulation of randomly placed stations with ring-shaped coverage, counting only cases that needed a relay and had a route, that rule delivered 9% to 100% of bundles depending on the ring, even without its wait. The order above delivered 97% to 100%, although its 400–1,200 km did not match the simulated rings. The simulation covers geometry only: no fading, no change of band or time of day, and no back-net.

A second simulation of the same kind had the destination off the air for 24 hours, with 20 or 50 stations. Without the two holding rules, 70% to 100% of bundles were deleted at the hop limit. With them none were, and 45% to 90% were delivered within 48 hours; the rest were held where the destination could not hear them, since the simulated coverage never changes. Is this the right order? Is 60 minutes a good starting value for holding?

A station judges its radio neighbors by two things:

- **Results.** It records how its recent calls to each neighbor went, by band, and prefers neighbors that it has reached. A completed session proves the link in both directions.
- **Link margin,** where there are no recent results. This is how many decibels a neighbor's signal is above the weakest one with which the modem can hold a session, both measured in the same bandwidth. A plain signal-to-noise ratio depends on the bandwidth it is measured in, and the same ratio can be ample for one modem and too low for another. Margin can be compared between modems. It still shows only how well the neighbor is heard, not how well it hears.

**Propagation models** are an optional plug-in at each node. If a node has one (e.g., a VOACAP-class forecast), it can help rank the neighbors that are otherwise eligible. Nodes need not have the same one, or any. The protocol works without them, and no node assumes that another has one.

The thresholds and weights are placeholders, to be tuned with data from Phases 2 and 3 (§6). They are settings, not fixed parts of the protocol. Among them are a margin of 3 dB, a neighbor age of 30 minutes, a direct-delivery radius of 400 km, a workable HF distance of 400–1,200 km, and the weight given to a neighbor's queue. Are these reasonable starting values? How long should results count, given how fast HF paths change?

### 5.4 Overhead on low-rate links
BPv7 primary blocks, extension blocks and string-form endpoint IDs add overhead per bundle, and HGD-DTN adds more. These are the sizes that the project's code produces for a message of 100 bytes to one station:

| Item | Bytes |
|---|---|
| Primary block and payload header | 83 |
| Blocks that the bundle agent adds (hop count, previous node) | 39 |
| Routing block (192) | 50 |
| Originator's signature block (193) | 90 |
| Transfer signature and framing | 69 |
| Signed acknowledgment and framing | 102 |
| **Overhead per radio hop** | **433** |

The overhead is nearly the same for longer messages. An advertisement is 130 to 142 bytes. Modems add framing of their own. What this costs depends on the link: at 5 to 21 bytes per second, which Mercury's own measurements show for weak fading channels, 433 bytes take about 21 to 87 seconds, and one 64-byte signature 3 to 13 seconds.

Proposed mitigations: numeric `ipn:` endpoint IDs, aggregation of small messages, omission of optional blocks, CRC policy matched to the modem's own integrity checks, and header compression in the adapter. Replacing the signatures on each hop with a short tag made from a shared session key is not proposed: either station could have made such a tag, so it could not show others who handed over a bundle (§5.5). Which mitigations are compatible with RFC 9171 interoperability, and what overhead is acceptable?

### 5.5 Authentication without confidentiality
The BPSec default security contexts (RFC 9173) define only a symmetric HMAC integrity context, which needs shared keys and so cannot authenticate individual originators without key distribution. HGD-DTN therefore signs bundles with Ed25519 in its own extension block (Block 193) instead of a BPSec block, and resolves public keys from an optional pre-loaded keyring, gossip records, or trust on first use. Is this signed-but-cleartext approach clearly permissible under amateur rules (e.g., Part 97)?

Trust on first use shows only that the same signer is back, not that the signer holds the callsign. A key counts as verified at a station once that station's operator has confirmed it, or at least two endorsers have vouched for it. Only stations whose keys the operator has personally confirmed count as endorsers, so invented stations cannot vouch for each other. The design needs no external registry of keys or identities, and none is planned. The cost is reach: many distant stations will stay unverified. Their messages are still delivered, and flagged.

A station can change its key with its old key. If that is lost or stolen, it uses a recovery key that its operator made at setup and keeps offline. As a fallback, endorsers can replace a key, but only after a waiting period, 7 days by default, in which nothing signed with the old key is heard. An operator who stops trusting an endorser can undo what that endorser did. Is this acceptable for an emergency network? Is 7 days a good default? Is the fallback also adequate for reissued callsigns?

Being on an IP network does not show that a station's operator is licensed. By default a relay still transmits bundles by radio for originators whose keys are not verified, and its operator accepts accountability for them; an operator can require verified keys instead (§3.3). Requiring them by default would keep out unlicensed originators, but also many legitimate stations, since few keys will be verified at distant stations. Is this the right default?

Back-net connections are not encrypted either, because they may run over amateur radio links. Anyone on the path can read bundles, but cannot change their content unnoticed.

**What relays are trusted to do.** The originator's signature protects a message's content, author and addressee from every relay. It does not protect the routing information, which relays must change along the way. A faulty or dishonest relay can therefore lose, delay or misdirect a bundle. The design accepts this, because responsibility can be traced. Each station signs what it hands over, including the destination grid, and the receiving station keeps that signed record for a period. A wrong grid can be followed back to the station that introduced it, as far as the stations along the way still hold their records. The hop limit bounds the airtime wasted, and an originator who needs to know that a message arrived can ask for a delivery report. Is that enough, or should a relay that changes the destination's grid square have to attach that station's signed location report, at a cost of about 90 bytes?

### 5.6 Modem choice and version stability
The protocol does not require a particular modem, only certain functions, such as error-corrected sessions, broadcast frames and a reading of link margin (§5.3, spec §2.6). Stations can still talk by radio only if their modems work with each other. Is the list of functions right? Should stations in a region agree on one modem, and how?

Mercury 1.9.2x releases interoperate only with matching versions over the air (Mercury README). How should an evaluation program pin and track modem versions across Mercury and ARDOPCF? Is an adapter interface stable enough to build on before Mercury 2.0?

### 5.7 Who would use it?
No HF DTN user base exists. Which communities (emcomm groups, maritime, expeditions, multi-site personal networks) have a need that existing tools do not meet?

### 5.8 Dependence on bundle-agent changes
HGD-DTN's hop-by-hop acknowledgment needs bundle-agent features that stock dtn7-rs does not have: the convergence layer must report whether a transfer succeeded, and must learn when a received bundle is durably stored. Without them, a lost bundle is reported as delivered; the bench simulation saw this before the changes were made. The development branch also lets the router check each received bundle and set blocks for each next hop, reports why a back-net peer refused a bundle, makes the bundle store safe against a crash, and closes the agent's web port to other computers and to websites. Two of its fixes are proposed upstream ([#105](https://github.com/dtn7/dtn7-rs/pull/105), [#106](https://github.com/dtn7/dtn7-rs/pull/106)); both are open. Should the program depend on getting these changes accepted upstream, or plan for a maintained fork? Are other bundle agents (µD3TN, ION) better suited?

### 5.9 Messages to areas and groups
An area transmission is one-way: many stations receive it and none acknowledges it. Three points need comment:

- **Purpose marks.** The originator states, in the signed address, that a message is emergency, bulletin or telemetry. Software cannot tell whether that is true. Are the mark, the signature and each operator's block list enough for a station under automatic control to transmit such messages?
- **Message forwarding systems.** In the U.S., §97.219 makes the control operator of the originating station primarily accountable for a message. The first forwarding station must authenticate the station it accepts messages from, or accept accountability itself. This project's reading counts only a verified key as authentication, and treats the first station to send a bundle by radio as a first forwarding station even if the bundle came to it over several IP hops ([U.S. rules](docs/US_Operating_Rules.md), section 4). Are those readings sound? Does an area transmission count as part of a message forwarding system?
- **Reach.** One unacknowledged transmission does not reach every station, and stations that missed it have to ask. Should it be repeated, or sent with loss correction, at the cost of airtime?

## 6. Proposed development and evaluation program (strawman)

To test feasibility incrementally before committing significant hardware or operational resources, the work is structured into three phases:

**Phase 1: Adapter and bench test.** Convergence-layer adapters for dtn7-rs over Mercury and ARDOPCF, with the transmit interlock, bench-tested over audio loopback and channel simulation. *Status:* the router, the Mercury adapter, area transmissions and the operator interface are built, with the version 0.5 changes, and pass their tests in simulation (§4). The interlock is built and tested with simulated radios, for automatic control only: it does not yet support other frequencies with an operator at the controls. ARDOPCF support is not yet built, and audio loopback has not been tested.

**Phase 2: Two-station HF evaluation.** Fixed stations on scheduled and unscheduled paths, NVIS and skywave, within the segments that local rules allow (e.g., the §97.221(b) segments).

**Phase 3: Small hybrid network.** Three to five nodes, at least two with back-net connectivity, exercising all three routing tiers, back-net loss and recovery, store-and-forward across outages, and messages to areas and groups. At least one run uses private addresses only, without internet access or DNS (spec §9).

### Evaluation metrics (for comment)
- Bundle delivery ratio and end-to-end latency distribution
- Airtime consumed per delivered payload byte, versus a Reticulum-over-Mercury and Winlink baseline
- Overhead fraction per bundle at representative message sizes, including signatures and advertisements
- Share of the stations in an area that receive an area transmission, and that have the bundle after asking for it
- For every neighbor heard: distance, band, time, link margin and the results of calls; and how often a bundle had an eligible next hop
- Routing-tier usage and failover time when back-net connectivity is lost or restored
- Interlock behavior under fault injection: out-of-segment VFO, busy channel, stuck PTT, adapter crash
- Behavior across propagation outages of hours to days

### Deliverables
- The HGD-DTN specification, under CC BY 4.0.
- An open-source router, adapters, operator interface and interlock, under OSI-approved licenses (code derived from Mercury under GPLv3).
- Contributions of the required dtn7-rs changes upstream, under dtn7-rs's MIT OR Apache-2.0 license, so HGD-DTN can run on released dtn7-rs.
- A configuration and operating guide.
- Reproducible test data and an analysis report.
- Recommendations on routing and regulatory posture (e.g., under Part 97) for wider community adoption.

## 7. How to comment

Comments are collected as issues on this proposal's public repository: https://github.com/artbotterell/dtn-hf-rfc.

Open-ended discussion, questions, and ideas that are not yet specific comments on the text are welcome in the repository's Discussions: https://github.com/artbotterell/dtn-hf-rfc/discussions.

- Open one issue per topic, and begin the title with the section number it addresses (for example, "§5.2: responder-mode bandwidth").
- Comments on the proposal as a whole may use "General" in place of a section number.
- Proposed wording changes are welcome as pull requests against `GeoNet-Proposal.md`; substantive changes should be discussed in an issue first.
- Supporting data, test results, or references to prior work are especially useful; link or attach them to the issue.

There is no fixed comment deadline. Each revision will note which issues it addresses.

**Versions.** From version 0.5 on, the proposal and the specification share one version number, below 1.0 while the design is open to comment. The number goes up with every published change to a requirement. Each published version carries its date, a list of changes and a tag in the repository, so that a comment can cite an exact text. The specification was labeled v1.0.1 before that, although it was never a stable release.

### Changes in version 0.5
Version 0.5 responds to reviews of version 0.4, the first of which found that the design depended on 44net. It:

- defines the back-net as any IP path that carries the TCP convergence layer, and renames the protocol to match (§1, §3.1);
- describes 44net as one example of a back-net among several (§3.4);
- lets a station have several back-net endpoints, by IPv4, IPv6 or host name, each labeled with the network it belongs to (spec §3.2, §4);
- judges back-net access by which stations can be reached, in place of 44net anchor hubs, and lets a local network carry local traffic when nothing wider is up (spec §3.2, §6);
- drops the 44net DNS check of keys, and states that no external registry is needed (§5.5);
- adds recovery keys, a waiting period before endorsers can replace a key, and stricter rules on who can endorse, after a comment that two stations acting together could take over any station's identity (§5.5, spec §2.5);
- reminds operators that their local rules always apply, and marks citations of U.S. rules as examples (§1);
- removes U.S. rules from the specification, which now applies in any country, and collects them in a separate document (§3.3, spec §8);
- states who is responsible for third-party traffic (§3.3);
- states what relays are trusted to do, and has them keep signed records of what they receive, so that a wrong destination grid can be traced (§5.5);
- sets out who is accountable for messages relayed by radio, and lets operators require verified keys (§3.3, §5.5, spec §8);
- lists the functions the protocol needs from a modem, and requires no particular one (§5.6, spec §2.6);
- specifies how bundles and acknowledgments are framed by radio, which until now only the code did (spec §3.6);
- lets a station send a long bundle over one radio hop in fragments, which the next station rejoins (spec §7.3), and a long message to an area in fragments that the originating station cuts and signs (spec §7.4);
- limits the share of airtime that advertisements may use, and gives measured sizes in place of estimates (§5.2, §5.4);
- chooses radio neighbors by the results of recent calls and by link margin in place of signal-to-noise ratio, allows propagation models as an optional plug-in, and marks thresholds as placeholders (§5.3);
- no longer requires each radio hop to end nearer the destination, prefers relays at a workable HF distance from it, and has them hold a bundle whose destination cannot be heard (§3.1, §5.3);
- says what checking for a busy channel cannot do (§5.2);
- says which document sets requirements, and gives the proposal and the specification one version number (§1, §7);
- adds conformance rules, with a test that uses no particular network (spec §9).

### Changes in version 0.4
Version 0.4 aligns the proposal with the GeoNet project overview and with what has been built since version 0.3. No issues had been filed against version 0.3. It:

- renames the document, formerly `RFC-001.md`, so that it is not mistaken for an IETF RFC;
- introduces GeoNet as the network and HGD-DTN as its routing protocol (§1);
- adds messages to areas, to groups and to `GLOBAL`, and lists and requests (§3.1);
- limits signed acknowledgments over 44net to bundles whose originator asks for them, and makes delivery reports optional (§3.1);
- adds signatures for each transfer over 44net, and the rules for unknown and wrong keys (§3.1, §5.5);
- states what is built, and adds the operator interface (§3.2, §6);
- adds one-way transmissions and accountability to the regulatory posture (§3.3), and question 5.9;
- adds the network simulation results (§4) and updates the state of the bundle-agent changes (§5.8).

### Changes in version 0.3
[Text of version 0.3](https://github.com/artbotterell/dtn-hf-rfc/tree/v0.3)

Version 0.3 follows revisions to the HGD-DTN specification:

- drops interrogated operation outside the §97.221(b) segments; the RF plane is automatic operation inside those segments, VHF/UHF on 6 m and shorter, and attended links (§3.1, §3.3, §5.2);
- removes the 500 Hz limit on HF links and makes link bandwidth an open question, noting that 44net may carry enough traffic to relieve the segments (§3.3, §5.2);
- addresses stations by call sign alone; the destination's grid square travels as a routing hint that relays may update when a station moves (§3.1);
- replaces the 44net peer directory with signed gossip, in which gateways list the RF-only stations they hear (§3.1, §3.2, §5.5);
- links the HF node stack and hardware diagrams (§3.2).

### Changes since version 0.1
Version 0.1 was published as `RFC-draft.md`. No issues had been filed against it. Version 0.2 aligns the proposal with the HGD-DTN design:

- adds 44net as a transport plane and the HGD routing tiers (§3.1);
- adds the router, the HGD adapter, ARDOPCF and the required agent features to the component table (§3.2);
- updates the regulatory posture (§3.3);
- adds Winlink's radio-only modes and this project's bench results to prior art (§4);
- revises questions 5.1–5.5 to address HGD-DTN's choices, and adds question 5.8;
- updates the program to include 44net and upstream contributions (§6).

The Figure 1 architecture diagram, which showed the earlier Mercury-only design, was removed. It remains in `docs/archive/`.

## 8. References

- RFC 9171 — Bundle Protocol Version 7
- RFC 9172 — Bundle Protocol Security (BPSec)
- RFC 9173 — Default Security Contexts for BPSec
- RFC 9174 — TCP Convergence Layer v4
- GeoNet project overview — [Amateur Radio "GeoNet" Project Overview](Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md)
- HGD-DTN specification — [docs/HGD-DTN.md](docs/HGD-DTN.md)
- Operating HGD-DTN under U.S. rules — [docs/US_Operating_Rules.md](docs/US_Operating_Rules.md)
- dtn7-rs — https://github.com/dtn7/dtn7-rs
- Mercury — https://github.com/Rhizomatica/mercury
- Reticulum — https://github.com/markqvist/reticulum
- Winlink Hybrid Network — https://winlink.org/node/38
- 47 CFR Part 97 — §§97.3, 97.111, 97.113, 97.119, 97.203, 97.221, 97.303, 97.307 (text checked against eCFR, up to date as of 2026-12-17); §97.219 (same date); §97.115 (as of 2026-12-22); §97.1
- RADIANT — https://radiant.amsat-uk.org/
- Ronan, J., Walsh, K., Long, D., "Experiments with Delay and Disruption Tolerant Networking in AX.25 and D-Star Networks," 28th ARRL and TAPR Digital Communications Conference, 2009 — https://www.jronan.com/papers/2009_DCC_Ronan_et_al_submitted.pdf (also https://repository.wit.ie/1479)
- Ronan, J., Walsh, K., Long, D., "Evaluation of a DTN convergence layer for the AX.25 network protocol," MobiOpp '10, pp. 72–78, 2010 — doi:10.1145/1755743.1755757
- EI7IG, G0HHW, Walsh, TAPR DCC 2011 — https://files.tapr.org/meetings/DCC_2011/DCC2011-DelayTolerantAX25-EI7IG-G0HHW-Walsh.pdf
