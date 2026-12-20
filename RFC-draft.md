# RFC: Delay-Tolerant Networking over Amateur HF

**Author:** Art Botterell, KD6O
**Date:** 2026-12-19
**Intended outcome:** A scoped community development and evaluation program
**License:** © 2026 Art Botterell, KD6O. Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`.

---

## 1. Purpose of this RFC

This RFC asks the amateur digital-communications community whether a store-and-forward messaging capability based on the IETF Bundle Protocol (BPv7, RFC 9171) is worth building and evaluating over HF, and if so, how such a program should be scoped. It proposes an approach but treats every element of it as open to comment.

The core technology proposed is Delay Tolerant Networking as described in the accompanying document "About_DTN.md".

## 2. Problem statement

HF messaging systems in current amateur use either depend on internet-connected infrastructure for routing and delivery, or require both stations to be on the air and in propagation at the same time. When a path closes mid-transfer, or when no internet gateway is reachable, traffic stalls or fails.

Delay-Tolerant Networking treats disconnection as the normal case: each node holds traffic in persistent storage and forwards it when any suitable link becomes available, across any mix of transports. The question this RFC poses is whether that model delivers practical benefit on narrowband, stochastic HF links, at acceptable airtime cost, within Part 97. For DTN's origins in the Interplanetary Network and its path to the Bundle Protocol, see [docs/history.md](docs/history.md).

If it proves workable, the approach could serve several of the purposes set out in §97.1. For emergency communications (§97.1(a)), traffic could be accepted at any participating station and moved toward its destination as HF propagation, VHF links, or internet connectivity permit, without requiring an end-to-end path or a central server to be available when the message is originated. For advancement of the radio art (§97.1(b)), it would apply a standards-track networking protocol, also used in space-communications research, to amateur HF links, where, in preparing this RFC, no prior Bundle Protocol experiments on amateur HF frequencies were identified. The evaluation program itself would give operators and technicians practical experience with adaptive HF modems, store-and-forward networking, and automatic-station compliance (§97.1(c), (d)). Because the Bundle Protocol is an IETF standard rather than an amateur-specific format, it could also let amateur networks interoperate with DTN work elsewhere, including international amateur-satellite efforts such as RADIANT (§97.1(e)).

## 3. Proposed approach (for comment)

### 3.1 Components

Figure 1 ([figure1-dtn-hf-architecture.svg](docs/figure1-dtn-hf-architecture.svg)) shows how these components stack, from application to transceiver.

![Figure 1: Proposed BPv7-over-Mercury architecture with Part 97 transmit interlock](docs/figure1-dtn-hf-architecture.svg)

| Layer | Candidate | Basis |
|---|---|---|
| Bundle agent | dtn7-rs (Rust, RFC 9171) | Implements TCPCLv4, MTCP, HTTP, UDP convergence layers; spray-and-wait, flooding, epidemic, static and sink routing; external routing and external convergence-layer (ECLA) interfaces. Source: dtn7-rs README. |
| HF modem | Mercury (Rhizomatica / HERMES) | Adaptive OFDM/MFSK ARQ with VARA-style TCP interface (control 8300, data 8301), broadcast mode on its own TCP port (8100), PTT delegable to the client (`-P none`); runs on Linux, Windows, macOS. ARDC-funded. Source: Mercury README. |
| Adapter | New: Mercury convergence-layer adapter | The development deliverable. Attaches to dtn7-rs via ECLA (preferred) or a loopback CL, and to Mercury via ARQ and/or broadcast ports. |
| Transmit safety | New: Part 97 interlock in the adapter | Verifies occupied RF passband against permitted segments and channel-busy state before every key-up; handles station ID. |

### 3.2 Regulatory posture

- No confidentiality encryption: BPSec confidentiality blocks are not used. Integrity/authentication without obscuring meaning is a question for comment (§5.4).
- Station identification by callsign in node identity and by the modem or interlock at the required interval.
- Occupied bandwidth computed from dial frequency plus audio passband edges, not dial frequency alone.
- Whether nodes operate under local, remote, or automatic control is unresolved and shapes the architecture (§5.2).

## 4. Prior art

| Effort | Relevance | Status |
|---|---|---|
| Reticulum / LXMF over Mercury | Mercury's README documents Reticulum carried over its KISS-over-TCP broadcast port ("verified") and as an ARQ backbone. Closest existing alternative. | Confirmed (Mercury README) |
| dtn7-rs testing in CORE emulator | dtn7-rs repository includes Docker/coreemu test harnesses. | Confirmed (dtn7-rs README) |
| Project RADIANT (AMSAT-UK) | BPv7 over LTP wrapped in KISS; two-node terrestrial network operational (Raspberry Pi, Mobilinkd TNC4, Yaesu FT-817, 9600 baud G3RUH GFSK, VHF/UHF); ping and store-and-forward validated; no encryption; QO-100, CubeSat and cislunar phases planned; source not yet public. Project site names JPL ION-DTN as the bundle agent; a Libre Space forum post names NASA HDTN. | Confirmed (radiant.amsat-uk.org, 2026-12-19); stack discrepancy unresolved |
| DTN2 AX.25 convergence layer; AX.25 and multi-hop D-STAR trials (Ronan EI7IG, Walsh, Long G0HWW) | RFC 5050 (BPv6) bundles over a DTN2 AX.25 connected-mode convergence layer at 1200 baud; D-STAR tests (Icom ID-1) used the DTN2 TCP convergence layer. Reported DTN "marginally better" than TCP/IP, better with hidden transmitters, more compact link utilisation; multi-hop D-STAR results showed high variance from hidden-transmitter interference; malformed bundles could crash dtnd. Follow-on: MobiOpp '10 evaluation paper; TAPR DCC 2011. | Confirmed (2009 paper, full text) |
| Small-satellite Bundle Protocol flights | No amateur-band CubeSat BP flight identified. ESA OPS-SAT flew µD3TN and ION (amateur band not indicated); NASA TechEdSat-11 reported as a DTN experiment. | Searched 2026-12-19; no amateur-band example found |
| Winlink, JS8Call, BPQ forwarding | Incumbent HF messaging and store-and-forward systems; baseline for comparison. | Known; characterization to be sourced |

## 5. Questions for comment

### 5.1 Why DTN rather than Reticulum over Mercury?
Reticulum already runs over Mercury. What capability does BPv7 add — custody transfer, multi-transport convergence, standards alignment with space DTN, interoperability with non-amateur DTN systems — and is that worth a parallel stack? Conversely, what would Reticulum need to meet the same requirements, including Part 97 encryption constraints?

### 5.2 Attended or automatic operation?
DTN's value comes partly from nodes forwarding without an operator. On HF, §97.221(b) permits automatic control of RTTY/data emissions only in the 3.585–3.600, 7.100–7.105, 10.140–10.150, 14.0950–14.0995, 14.1005–14.112, 18.105–18.110, 21.090–21.100, 24.925–24.930 and 28.120–28.189 MHz segments; the 40 m segment is 5 kHz wide. §97.221(c) also permits automatic control on other data frequencies when the station is responding to interrogation by a locally or remotely controlled station and occupies no more than 500 Hz. Mercury offers a BW500 ladder (Mercury README), so a narrowband responder mode is a candidate. Should the program target automatic operation within the §97.221(b) segments, §97.221(c) 500 Hz responder operation, attended/remote-controlled operation anywhere data is permitted, or a combination? Is a rule-change petition in scope?

### 5.3 Routing over stochastic HF paths
dtn7-rs offers spray-and-wait, static, epidemic, flooding and sink routing; it does not include PRoPHET or Contact Graph Routing. Which strategy fits HF? Is propagation prediction (e.g., VOACAP-class forecasts) a usable contact plan? Should routing research be in scope or deferred?

### 5.4 Overhead on low-rate links
BPv7 primary blocks, extension blocks and string-form endpoint IDs add overhead per bundle. Proposed mitigations: numeric `ipn:` endpoint IDs, aggregation of small messages, omission of optional blocks, CRC policy matched to the modem's own integrity checks, header compression in the adapter. Which are compatible with RFC 9171 interoperability, and what overhead is acceptable?

### 5.5 Authentication without confidentiality
Is signed-but-cleartext bundle integrity (BPSec BIB) desirable and clearly permissible under Part 97?

### 5.6 Modem version stability
Mercury 1.9.2x releases interoperate only with matching versions over the air (Mercury README). How should an evaluation program pin and track modem versions? Is an adapter interface stable enough to build on before Mercury 2.0?

### 5.7 Who would use it?
No HF DTN user base exists. Which communities — emcomm groups, maritime, expeditions, multi-site personal networks — have a need that existing tools do not meet?

## 6. Proposed development and evaluation program (strawman)

To test feasibility incrementally before committing significant hardware or operational resources, the work is structured into three phases:

**Phase 1 — Adapter and bench test.** Mercury convergence-layer adapter for dtn7-rs (ARQ mode first, broadcast second) with Part 97 transmit interlock. Bench-tested over audio loopback / Mercury's test backends.

**Phase 2 — Two-station HF evaluation.** Fixed stations on scheduled and unscheduled paths, NVIS and skywave.

**Phase 3 — Small multi-node network.** Three to five nodes, at least one with a non-HF transport (VHF packet or IP), exercising store-and-forward and transport failover.

### Evaluation metrics (for comment)
- Bundle delivery ratio and end-to-end latency distribution
- Airtime consumed per delivered payload byte, versus a Reticulum-over-Mercury and Winlink baseline
- Overhead fraction per bundle at representative message sizes
- Interlock behavior under fault injection: out-of-segment VFO, busy channel, stuck PTT, adapter crash
- Behavior across propagation outages of hours to days

### Deliverables
Open-source adapter and interlock (released under an OSI-approved license); configuration and operating guide; reproducible test data and analysis report; recommendations on routing and Part 97 posture for wider community adoption.

## 7. How to comment

Comments are collected as issues on this RFC's public repository: https://github.com/artbotterell/dtn-hf-rfc.

Open-ended discussion, questions, and ideas that are not yet specific comments on the text are welcome in the repository's Discussions: https://github.com/artbotterell/dtn-hf-rfc/discussions.

- Open one issue per topic, and begin the title with the section number it addresses (for example, "§5.2: responder-mode bandwidth").
- Comments on the RFC as a whole may use "General" in place of a section number.
- Proposed wording changes are welcome as pull requests against `RFC-draft.md`; substantive changes should be discussed in an issue first.
- Supporting data, test results, or references to prior work are especially useful; link or attach them to the issue.

There is no fixed comment deadline. Revisions of this draft will be tagged in the repository, and each revision will note which issues it addresses.

## 8. References

- RFC 9171 — Bundle Protocol Version 7
- RFC 9174 — TCP Convergence Layer v4
- dtn7-rs — https://github.com/dtn7/dtn7-rs
- Mercury — https://github.com/Rhizomatica/mercury
- Reticulum — https://github.com/markqvist/reticulum
- 47 CFR Part 97 — §§97.113, 97.119, 97.221 (text checked against eCFR, up to date as of 2026-12-17)
- RADIANT — https://radiant.amsat-uk.org/
- Ronan, J., Walsh, K., Long, D., "Experiments with Delay and Disruption Tolerant Networking in AX.25 and D-Star Networks," 28th ARRL and TAPR Digital Communications Conference, 2009 — https://www.jronan.com/papers/2009_DCC_Ronan_et_al_submitted.pdf (also https://repository.wit.ie/1479)
- Ronan, J., Walsh, K., Long, D., "Evaluation of a DTN convergence layer for the AX.25 network protocol," MobiOpp '10, pp. 72–78, 2010 — doi:10.1145/1755743.1755757
- EI7IG, G0HHW, Walsh, TAPR DCC 2011 — https://files.tapr.org/meetings/DCC_2011/DCC2011-DelayTolerantAX25-EI7IG-G0HHW-Walsh.pdf
