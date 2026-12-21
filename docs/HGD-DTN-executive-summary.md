# Executive Summary

HGD-DTN (Hybrid 44net + HF Geographic Delay-Tolerant Networking) is an open-source project to build a resilient, decentralized digital messaging network for amateur radio. It is designed to work without commercial internet infrastructure, central servers, or proprietary hardware. Amateur stations route messages automatically across neighborhoods and regions, even during severe infrastructure outages.

**The Challenge: Single Points of Failure in Digital EmComm**

Existing amateur digital messaging systems typically rely on hierarchical architectures that assume stable commercial internet connectivity at central message servers or regional gateways. When natural disasters, wildfires, earthquakes, or grid failures cut regional internet backbones, pre-configured routing often breaks down. Isolated communities are then unable to pass traffic beyond local line-of-sight range. Proprietary radio modems and closed-source protocols also create financial and technical barriers that limit community experimentation, reproducibility, and long-term sustainability.

**Our Solution: A Self-Organizing Radio and 44net "Bucket Brigade"**

HGD-DTN treats amateur message delivery as a peer-to-peer store-and-forward network built on the IETF's open Delay-Tolerant Networking standard, Bundle Protocol Version 7 (RFC 9171). Instead of central servers or manually maintained relay schedules, every participating station acts as an autonomous post office:

- **Geographic routing without central directories:** Messages are addressed to the recipient's call sign and routed by the recipient's Maidenhead grid square, a coordinate system amateur operators already use, which relays update when a station moves. No central user database or internet lookup is needed.
- **Bridging between 44net and radio:** Stations periodically share brief, cryptographically signed link-availability announcements over the air.
  - When the amateur IP network (AMPRNet / 44net) is working, HGD-DTN routes messages across 44net to save scarce radio spectrum.
  - If a disaster cuts a community's internet, isolated stations look for a distant HF station that still has 44net access and hand the message to it.
  - When a whole region is dark, stations fall back to a radio-only relay chain across HF, VHF, and UHF.
- **Hop-by-hop acknowledgment and offline authentication:** Each station keeps a message in local storage until the next station confirms, with a signed receipt, that it has stored the message on disk. Lost transfers are retried rather than silently dropped. End-to-end signatures let the recipient check a message's authenticity offline, without an external certificate authority. Messages are signed, not encrypted, in line with Part 97's prohibition on obscuring message content.
- **Spectrum-respectful design:** Unattended HF links operate only inside the 47 CFR § 97.221(b) automatic-control segments, and the 44net back-net carries traffic whenever it is up, to reduce load on those segments.

**Project Status**

- **Specification:** An Internet-Draft proposing a BPv7-over-HF evaluation program is public under CC BY 4.0, and the HGD-DTN routing protocol specification (`v1.0.1`) is drafted.
- **Simulation results:**
  - The setup was two Bundle Protocol nodes (`dtn7-rs`) linked by Mercury modems through Mercury's HF channel simulator (AWGN and CCIR good, moderate, and poor fading).
  - All 24 runs of the channel test matrix delivered every message exactly once, with no losses or duplicates.
  - A message deliberately lost in transit was detected and resent.
- **Bundle agent changes:** Reliable delivery over HF needed five changes to `dtn7-rs`, now working in a development branch:
  - convergence layers can report transfer success or failure;
  - a receiving convergence layer learns when a bundle has been safely stored;
  - a fix for a race that could leave a stale bundle in storage;
  - a fix for bundle CRCs;
  - a dependency correction.
- **Upstream engagement:**
  - `dtn7-rs` issues `#103` and `#104` are open.
  - Mercury issue `#834` was closed as completed.

**Roadmap**

- Build the HGD routing software and convergence-layer adapters.
- Run multi-node simulation and on-air tests.
- Integrate the ARDOPCF modem.
- Contribute the `dtn7-rs` changes upstream as pull requests to the `dtn7-rs` project, working with its maintainers so HGD-DTN runs on released `dtn7-rs` instead of a maintained fork.

**Open-Source Commitment & Community Impact**

All HGD-DTN deliverables will be released as open source:

- the protocol specification, under CC BY 4.0;
- contributions to `dtn7-rs`, under its MIT OR Apache-2.0 license;
- code derived from Mercury, under GPLv3;
- new HGD components, under an OSI-approved license.

Integration uses the open-source soundcard modems ARDOPCF and Mercury. The system is designed to run on affordable single-board computers such as the Raspberry Pi with existing amateur transceivers. Local radio clubs, ARES/RACES groups, and rural communities can then deploy and maintain interoperable, subscription-free emergency messaging infrastructure that belongs to the amateur radio community.
