# GeoNet: A Proposal and Request for Comment

*Delay-tolerant networking over amateur HF radio and 44net*

**Author:** Art Botterell, KD6O
**Version:** 0.4 (draft)
**Date:** 2026-12-23
**Intended outcome:** A scoped community development and evaluation program
**License:** © 2026 Art Botterell, KD6O. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`.

---

## 1. Purpose of this proposal

This proposal asks the amateur digital-communications community whether a store-and-forward messaging capability based on the IETF Bundle Protocol (BPv7, RFC 9171) is worth building and evaluating over HF radio and the amateur IP network (AMPRNet / 44net), and if so, how such a program should be scoped. It proposes a network, GeoNet, and a specific routing protocol for it, HGD-DTN (Hybrid 44net + HF Geographic DTN), but treats every element of both as open to comment.

The core technology proposed is Delay Tolerant Networking as described in the accompanying document "About_DTN.md". The network's goals and rules are described in the [GeoNet project overview](Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md). The protocol is specified in [docs/HGD-DTN-v1.0.1.md](docs/HGD-DTN-v1.0.1.md) and summarized in [docs/HGD-DTN-Narrative.md](docs/HGD-DTN-Narrative.md).

## 2. Problem statement

HF messaging systems in current amateur use either depend on internet-connected infrastructure for routing and delivery, or require both stations to be on the air and in propagation at the same time. When a path closes mid-transfer, or when no internet gateway is reachable, traffic stalls or fails.

Delay-Tolerant Networking treats disconnection as the normal case: each node holds traffic in persistent storage and forwards it when any suitable link becomes available, across any mix of transports. The design proposed here uses 44net when it is up, because IP links save scarce HF airtime, and falls back to HF and VHF/UHF radio when it is not, so that no single network is required for delivery. The question this proposal poses is whether that model delivers practical benefit on narrowband, stochastic HF links, at acceptable airtime cost, within Part 97. For DTN's origins in the Interplanetary Network and its path to the Bundle Protocol, see [docs/archive/history.md](docs/archive/history.md).

If it proves workable, the approach could serve several of the purposes set out in §97.1. For emergency communications (§97.1(a)), traffic could be accepted at any participating station and moved toward its destination as HF propagation, VHF links, or 44net connectivity permit, without requiring an end-to-end path or a central server to be available when the message is originated. For advancement of the radio art (§97.1(b)), it would apply a standards-track networking protocol, also used in space-communications research, to amateur HF links, where, in preparing this proposal, no prior Bundle Protocol experiments on amateur HF frequencies were identified. The evaluation program itself would give operators and technicians practical experience with adaptive HF modems, store-and-forward networking, and automatic-station compliance (§97.1(c), (d)). Because the Bundle Protocol is an IETF standard rather than an amateur-specific format, it could also let amateur networks interoperate with DTN work elsewhere, including international amateur-satellite efforts such as RADIANT (§97.1(e)).

## 3. Proposed approach (for comment)

### 3.1 Design summary

HGD-DTN routes BPv7 bundles across two planes:

1. **Back-net plane (IP):** AMPRNet / 44net, using the standard TCP convergence layer, whenever a station has working 44net connectivity.
2. **RF plane:** HF links under automatic control inside the §97.221(b) segments, VHF/UHF links on 6 m and shorter, and attended links.

A bundle is addressed to one station, by its call sign, or to an area (below). A bundle for one station also carries the destination's Maidenhead grid square in a routing extension block, as a routing hint that relays may update when a station moves, so no central directory is needed to find a station. A station holding a bundle chooses its next hop in a fixed order:

- **Step 0, local delivery:** deliver locally, or hand directly to a heard neighbor at or near the destination.
- **Tier 1, 44net:** send over IP to the online peer closest to the destination grid.
- **Tier 2, RF drain:** if the station is off the back-net, hand the bundle over HF to any heard station that still has 44net access.
- **Tier 3, RF greedy:** if no back-net path exists, hand it over radio to a heard neighbor geographically closer to the destination.

Stations learn about each other from brief signed routing advertisements (`ROUTE_ADV`) and from overheard traffic. On 44net, stations also exchange signed records by gossip; gateways list in their records the RF-only stations they hear, so 44net stations can reach an isolated station through a gateway that hears it.

**Areas and groups.** A bundle can also be addressed to a Maidenhead grid square of 4 or 6 characters, or to `GLOBAL`, and there to every station (`ALL`) or to a named group that stations join.

- For a grid square, one copy travels to the area. The first station there transmits it once by radio to all who can hear, and sends copies over 44net to the other stations it knows in the area. No receiver repeats it. The radio transmission is not acknowledged. It is made only if the originator has marked the message as emergency, bulletin or telemetry (§3.3, §5.9).
- A `GLOBAL` bundle spreads from station to station over 44net. It goes by radio only from an originator without 44net to a station that has it, or to a station that asks.
- A station that missed such a bundle can ask another for a list of those it holds, and then for the bundle.

**Acknowledgment.** By radio, each hop keeps a bundle until the next station confirms, with a signed persistence acknowledgment (`CLA_PERSIST_ACK`), that it has committed the bundle to durable storage. Over 44net a station does the same only if the originator asked for it, to limit traffic; otherwise it relies on the TCP convergence layer's own, unsigned confirmation. An originator can also request an RFC 9171 delivery status report for a bundle to a single station.

**Signatures.** The originator signs each bundle end to end with Ed25519 in a private-range extension block (Block 193). Each station that hands a bundle on signs that transfer too: in the radio frame, or over 44net in a second block (Block 194). The first station to take a bundle from its originator refuses it if the signature is wrong for the key it knows, or, if it knows none, until the originator has sent its key. The recipient's station delivers it in any case and shows whether the signature checks out. Nothing is encrypted. Each station keeps a permanent copy of the messages it originates.

### 3.2 Components

The [HF node stack diagram](docs/hgd-hf-node-stack.svg) shows how these elements fit together on a typical HF node. The [HF node hardware diagram](docs/hgd-hf-node-hardware.svg) shows the equipment they run on: the radios, the node controller with its local storage, and the IP interfaces for bundle transport, operator control and messaging users.

| Layer | Candidate | Basis |
|---|---|---|
| Bundle agent | dtn7-rs (Rust, RFC 9171) | Implements TCPCLv4, MTCP, HTTP, UDP convergence layers; external routing and external convergence-layer (ECLA) interfaces. Source: dtn7-rs README. HGD-DTN needs agent features that released dtn7-rs lacks (spec §2.2), among them a transfer result reported by the convergence layer and a check of received bundles by the router. They are implemented in a development branch and are not yet upstream (see §5.8). |
| HGD router | New: external router. Built; tested in simulation | Runs the Step 0 to Tier 3 next-hop decision, keeps the 44net gossip table and the table of heard RF neighbors, and enforces the hop limit. Makes and checks all signatures, keeps the stations' keys, and handles areas, groups and lists. |
| HGD convergence-layer adapter | New: RF adapter (ECLA). Built for Mercury; tested in simulation | Carries bundles, `ROUTE_ADV` frames and area transmissions over the modem, and runs the `CLA_PERSIST_ACK` exchange. Has the router sign and check them. |
| Operator and reader interface | New: web program. Built | Lets the station's operator write and read messages, locally or after login over HTTPS. HTTPS encrypts, so it is not for use over amateur radio links. Anyone who can reach its public port can read messages to areas and groups. |
| HF modems | Mercury (Rhizomatica / HERMES); ARDOPCF | Mercury: adaptive OFDM/MFSK ARQ with a VARA-style TCP interface, a BW500 bandwidth ladder, PTT delegable to the client; runs on Linux, Windows, macOS; ARDC-funded (Mercury README). ARDOPCF: to be characterized; basis not yet sourced. |
| Back-net | AMPRNet / 44net | Amateur IP address space and tunnels; the design uses it as an optional, faster path. Basis to be sourced. |
| Transmit safety | New: Part 97 interlock in the adapter. Not built | Verifies occupied RF passband against permitted segments and channel-busy state before every key-up; handles station ID. |

### 3.3 Regulatory posture

- **No encryption:** Nothing is encrypted (§97.113(a)(4)). Integrity and origin authentication use Ed25519 signatures in cleartext extension blocks, not BPSec confidentiality.
- **Unattended HF operation:** limited to the §97.221(b) segments, within the §97.307(f)(3) 2.8 kHz bandwidth limit. The bandwidth HGD links should use is an open question (§5.2).
- **Routing advertisements:** the spec treats `ROUTE_ADV` frames as brief transmissions necessary to establish two-way communications (§97.111(b)(2)), not as beacon-station transmissions. This reading is open to comment (§5.2).
- **One-way transmissions:** §97.113(b) forbids them except where the rules list them. An area transmission is therefore made only for messages that their originator has marked as emergency communications, an information bulletin for amateurs, or telemetry (§97.111(b)(4), (6), (7)). It also requires a valid signature under a known key, and an operator can block an originator (§5.9).
- **Accountability:** every bundle is signed by the station that originated it, and the first forwarding station checks that signature (§97.219).
- **Station identification:** by callsign in every advertisement and ARQ session, at least every 10 minutes and at the end of each exchange (§97.119).
- **Bandwidth computation:** occupied bandwidth is computed from dial frequency plus audio passband edges, not dial frequency alone.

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
| This project: network simulation | Up to four complete nodes on one computer, with 44net replaced by local TCP connections and HF by Mercury modems on a simulated channel. 37 scenarios pass. They cover the routing tiers, 44net loss and recovery, areas, groups and `GLOBAL`, lists and requests, keys and signatures, acknowledgments, and programs killed in mid-transfer. They test function, not performance. No on-air test and no real 44net link. | Results 2026-12-23 |

## 5. Questions for comment

### 5.1 Why DTN rather than Reticulum over Mercury?
Reticulum already runs over Mercury. What capability does BPv7 add (multi-transport convergence across 44net and RF, standards alignment with space DTN, interoperability with non-amateur DTN systems), and is that worth a parallel stack? Custody transfer is not among them: RFC 9171 moved it out of the Bundle Protocol into the separate bundle-in-bundle encapsulation (BIBE) specification, so HGD-DTN defines hop-by-hop acknowledgment at the convergence layer instead. Conversely, what would Reticulum need to meet the same requirements, including Part 97 encryption constraints?

### 5.2 Automatic operation and routing advertisements
HGD-DTN proposes automatic HF operation inside the §97.221(b) segments and attended links as needed. Two points need comment:

- **Link bandwidth and segment capacity.** The 40 m automatic-control segment (7.100–7.105 MHz) is 5 kHz wide. The spec sets no link bandwidth below the §97.307(f)(3) 2.8 kHz maximum. Wider links move more traffic per contact; narrower links let more stations share a segment. The 44net back-net carries traffic whenever it is up, which may reduce HF load enough to make wider links acceptable. Should HGD links be held to a narrower bandwidth, such as 500 Hz, and should the design prefer some bands over others?
- **Advertisement status.** §97.221(a) excludes beacon stations from §97.221, and §97.203(d) allows automatically controlled HF beacons only at 28.20–28.30 MHz. A beacon is a station transmitting "for the purposes of observation of propagation and reception or other related experimental activities" (§97.3(a)(9)). The spec treats periodic `ROUTE_ADV` frames as brief transmissions to establish two-way communications (§97.111(b)(2)), not beacon transmissions, but receivers also use them to estimate link SNR. Is that reading sound? Should advertisements be limited to traffic-driven discovery on HF (the spec's optional traffic-only mode), with periodic advertisements only on 6 m and shorter? Is a request for FCC guidance in scope?

### 5.3 Routing over stochastic HF paths
HGD-DTN routes by grid-square distance, preferring 44net, then any RF neighbor with 44net access, then RF neighbors closer to the destination, with a skip-zone fallback that allows limited overshoot. Is geographic distance a usable proxy on HF, where skip distance often makes nearer stations unreachable and farther ones easy? Are the spec's thresholds (SNR of +3 dB or better, 30-minute neighbor age, 400 km direct-delivery radius, 400–1,200 km skywave ring) reasonable starting values? Should propagation prediction (e.g., VOACAP-class forecasts) inform next-hop choice?

### 5.4 Overhead on low-rate links
BPv7 primary blocks, extension blocks and string-form endpoint IDs add overhead per bundle, and HGD-DTN adds more: a 64-byte originator signature per bundle, a 64-byte signature per transfer and per acknowledgment, a routing block, and advertisements of about 115 bytes. At the 5–21 bytes per second Mercury's own measurements show for weak fading channels, a 64-byte signature costs 3–13 seconds of airtime. Proposed mitigations: numeric `ipn:` endpoint IDs, aggregation of small messages, omission of optional blocks, CRC policy matched to the modem's own integrity checks, and header compression in the adapter. Which are compatible with RFC 9171 interoperability, and what overhead is acceptable?

### 5.5 Authentication without confidentiality
The BPSec default security contexts (RFC 9173) define only a symmetric HMAC integrity context, which needs shared keys and so cannot authenticate individual originators without key distribution. HGD-DTN therefore signs bundles with Ed25519 in its own extension block (Block 193) instead of a BPSec block, and resolves public keys from a community keyring, 44net gossip records, or trust on first use. Is this signed-but-cleartext approach clearly permissible under Part 97?

Trust on first use shows only that the same signer is back, not that the signer holds the callsign. A key counts as verified once the operator has confirmed it, or two other stations with verified keys, held by different licensees, have endorsed it. The spec also provides for a matching record in 44net DNS, whose format is not yet defined. A station can change its key with its old key, or after losing it with two such endorsements. Is this acceptable for an emergency network? How should callsign reuse be handled?

44net connections are not encrypted either, because they may run over radio. Anyone on the path can read bundles, but cannot change their content unnoticed.

### 5.6 Modem version stability
Mercury 1.9.2x releases interoperate only with matching versions over the air (Mercury README). How should an evaluation program pin and track modem versions across Mercury and ARDOPCF? Is an adapter interface stable enough to build on before Mercury 2.0?

### 5.7 Who would use it?
No HF DTN user base exists. Which communities (emcomm groups, maritime, expeditions, multi-site personal networks) have a need that existing tools do not meet?

### 5.8 Dependence on bundle-agent changes
HGD-DTN's hop-by-hop acknowledgment needs bundle-agent features that stock dtn7-rs does not have: the convergence layer must report whether a transfer succeeded, and must learn when a received bundle is durably stored. Without them, a lost bundle is reported as delivered; the bench simulation saw this before the changes were made. The development branch also lets the router check each received bundle and set blocks for each next hop, reports why a 44net peer refused a bundle, makes the bundle store safe against a crash, and closes the agent's web port to other computers and to websites. Two of its fixes are proposed upstream ([#105](https://github.com/dtn7/dtn7-rs/pull/105), [#106](https://github.com/dtn7/dtn7-rs/pull/106)); both are open. Should the program depend on getting these changes accepted upstream, or plan for a maintained fork? Are other bundle agents (µD3TN, ION) better suited?

### 5.9 Messages to areas and groups
An area transmission is one-way: many stations receive it and none acknowledges it. Three points need comment:

- **Purpose marks.** The originator states, in the signed address, that a message is emergency, bulletin or telemetry. Software cannot tell whether that is true. Are the mark, the signature and each operator's block list enough for a station under automatic control to transmit such messages?
- **Message forwarding systems.** §97.219 makes the control operator of the originating station primarily accountable for a message. The first forwarding station must authenticate the station it accepts messages from, or accept accountability itself. Does a check against a key trusted on first use count as authentication? Does an area transmission count as part of a message forwarding system?
- **Reach.** One unacknowledged transmission does not reach every station, and stations that missed it have to ask. Should it be repeated, or sent with loss correction, at the cost of airtime?

## 6. Proposed development and evaluation program (strawman)

To test feasibility incrementally before committing significant hardware or operational resources, the work is structured into three phases:

**Phase 1: Adapter and bench test.** Convergence-layer adapters for dtn7-rs over Mercury and ARDOPCF, with the Part 97 transmit interlock, bench-tested over audio loopback and channel simulation. *Status:* the router, the Mercury adapter, area transmissions and the operator interface are built and pass their tests in simulation (§4). The interlock and ARDOPCF support are not yet built, and audio loopback has not been tested.

**Phase 2: Two-station HF evaluation.** Fixed stations on scheduled and unscheduled paths, NVIS and skywave, within the §97.221(b) segments.

**Phase 3: Small hybrid network.** Three to five nodes, at least two with 44net connectivity, exercising all three routing tiers, back-net loss and recovery, store-and-forward across outages, and messages to areas and groups.

### Evaluation metrics (for comment)
- Bundle delivery ratio and end-to-end latency distribution
- Airtime consumed per delivered payload byte, versus a Reticulum-over-Mercury and Winlink baseline
- Overhead fraction per bundle at representative message sizes, including signatures and advertisements
- Share of the stations in an area that receive an area transmission, and that have the bundle after asking for it
- Routing-tier usage and failover time when 44net connectivity is lost or restored
- Interlock behavior under fault injection: out-of-segment VFO, busy channel, stuck PTT, adapter crash
- Behavior across propagation outages of hours to days

### Deliverables
- The HGD-DTN specification, under CC BY 4.0.
- An open-source router, adapters, operator interface and interlock, under OSI-approved licenses (code derived from Mercury under GPLv3).
- Contributions of the required dtn7-rs changes upstream, under dtn7-rs's MIT OR Apache-2.0 license, so HGD-DTN can run on released dtn7-rs.
- A configuration and operating guide.
- Reproducible test data and an analysis report.
- Recommendations on routing and Part 97 posture for wider community adoption.

## 7. How to comment

Comments are collected as issues on this proposal's public repository: https://github.com/artbotterell/dtn-hf-rfc.

Open-ended discussion, questions, and ideas that are not yet specific comments on the text are welcome in the repository's Discussions: https://github.com/artbotterell/dtn-hf-rfc/discussions.

- Open one issue per topic, and begin the title with the section number it addresses (for example, "§5.2: responder-mode bandwidth").
- Comments on the proposal as a whole may use "General" in place of a section number.
- Proposed wording changes are welcome as pull requests against `GeoNet-Proposal.md`; substantive changes should be discussed in an issue first.
- Supporting data, test results, or references to prior work are especially useful; link or attach them to the issue.

There is no fixed comment deadline. Revisions of this draft will be tagged in the repository, and each revision will note which issues it addresses.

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
- HGD-DTN specification — [docs/HGD-DTN-v1.0.1.md](docs/HGD-DTN-v1.0.1.md)
- dtn7-rs — https://github.com/dtn7/dtn7-rs
- Mercury — https://github.com/Rhizomatica/mercury
- Reticulum — https://github.com/markqvist/reticulum
- Winlink Hybrid Network — https://winlink.org/node/38
- 47 CFR Part 97 — §§97.3, 97.111, 97.113, 97.119, 97.203, 97.221, 97.303, 97.307 (text checked against eCFR, up to date as of 2026-12-17); §97.219 (same date); §97.1
- RADIANT — https://radiant.amsat-uk.org/
- Ronan, J., Walsh, K., Long, D., "Experiments with Delay and Disruption Tolerant Networking in AX.25 and D-Star Networks," 28th ARRL and TAPR Digital Communications Conference, 2009 — https://www.jronan.com/papers/2009_DCC_Ronan_et_al_submitted.pdf (also https://repository.wit.ie/1479)
- Ronan, J., Walsh, K., Long, D., "Evaluation of a DTN convergence layer for the AX.25 network protocol," MobiOpp '10, pp. 72–78, 2010 — doi:10.1145/1755743.1755757
- EI7IG, G0HHW, Walsh, TAPR DCC 2011 — https://files.tapr.org/meetings/DCC_2011/DCC2011-DelayTolerantAX25-EI7IG-G0HHW-Walsh.pdf
