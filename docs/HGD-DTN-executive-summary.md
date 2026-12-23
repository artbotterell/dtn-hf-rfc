# Executive Summary

GeoNet is an open-source project to build a resilient, decentralized digital messaging network for amateur radio. HGD-DTN (Hybrid 44net + HF Geographic Delay-Tolerant Networking) is its routing protocol. The network is designed to work without commercial internet infrastructure, central servers, or proprietary hardware. Amateur stations route messages automatically across neighborhoods and regions, even during severe infrastructure outages.

**The Challenge: Single Points of Failure in Digital EmComm**

Existing amateur digital messaging systems typically rely on hierarchical architectures that assume stable commercial internet connectivity at central message servers or regional gateways. When natural disasters, wildfires, earthquakes, or grid failures cut regional internet backbones, pre-configured routing often breaks down. Isolated communities are then unable to pass traffic beyond local line-of-sight range. Proprietary radio modems and closed-source protocols also create financial and technical barriers that limit community experimentation, reproducibility, and long-term sustainability.

**Our Solution: A Self-Organizing Radio and 44net "Bucket Brigade"**

HGD-DTN treats amateur message delivery as a peer-to-peer store-and-forward network built on the IETF's open Delay-Tolerant Networking standard, Bundle Protocol Version 7 (RFC 9171). Instead of central servers or manually maintained relay schedules, every participating station acts as an autonomous post office:

- **Geographic routing without central directories:** Messages are addressed to the recipient's call sign and routed by the recipient's Maidenhead grid square, a coordinate system amateur operators already use, which relays update when a station moves. No central user database or internet lookup is needed.
- **Bridging between 44net and radio:** Stations periodically share brief, cryptographically signed link-availability announcements over the air.
  - When the amateur IP network (AMPRNet / 44net) is working, HGD-DTN routes messages across 44net to save scarce radio spectrum.
  - If a disaster cuts a community's internet, isolated stations look for a distant HF station that still has 44net access and hand the message to it.
  - When a whole region is dark, stations fall back to a radio-only relay chain across HF, VHF, and UHF.
- **Messages to areas and groups:** A message can also go to every station, or to a named group, in a grid square or across 44net. In a grid square, one radio transmission can serve all stations in range. Because amateur rules restrict one-way transmissions, it is made only for messages marked as emergency, bulletin or telemetry. Stations that missed a message can request it.
- **Hop-by-hop acknowledgment and offline authentication:** By radio, each station keeps a message in local storage until the next station confirms, with a signed receipt, that it has stored the message on disk, and retries lost transfers. Over 44net the sender can request the same. Stations sign the messages they originate and the transfers they make, so a message can be checked offline, without an external certificate authority. Messages are signed, not encrypted, in line with Part 97's prohibition on obscuring message content.
- **Spectrum-respectful design:** Unattended HF links operate only inside the 47 CFR § 97.221(b) automatic-control segments, and the 44net back-net carries traffic whenever it is up, to reduce load on those segments.

**Project Status**

- **Specification:** The GeoNet proposal and request for comment, which includes an evaluation program, and the HGD-DTN routing protocol specification (`v1.0.1`) are public under CC BY 4.0.
- **Software:** The router, the adapter for the Mercury modem and a web interface for operators and readers are built. They are not yet published.
- **Network simulation:** Up to four complete stations on one computer, with simulated HF channels, pass 37 test scenarios. These cover routing, loss and recovery of 44net, areas and groups, signatures, and programs killed in mid-transfer. They test function, not performance.
- **HF link simulation:**
  - The setup was two Bundle Protocol nodes (`dtn7-rs`) linked by Mercury modems through Mercury's HF channel simulator (AWGN and CCIR good, moderate, and poor fading).
  - All 24 runs of the channel test matrix delivered every message exactly once, with no losses or duplicates.
  - A message deliberately lost in transit was detected and resent.
- **Not yet tested:** Nothing has run on the air or over a real 44net link.
- **Bundle agent changes:** HGD-DTN needs changes to `dtn7-rs`, now working in a development branch. The main ones:
  - convergence layers can report transfer success or failure, and learn when a bundle has been safely stored;
  - the router can check each received bundle, set routing and signature blocks for each next hop, and learn why a station refused a bundle;
  - stored bundles survive a crash;
  - the agent's web port answers only programs on the same computer;
  - fixes for bundle CRCs and for a race that could leave a stale bundle in storage.
- **Upstream engagement:**
  - `dtn7-rs` issues `#103` and `#104` and pull requests `#105` and `#106` are open.
  - Mercury issue `#834` was closed as completed.

**Roadmap**

- Build the transmit interlock that keeps an automatic station inside its permitted segments and off a busy channel.
- Run the software on separate computers over a real 44net link, then test on the air.
- Integrate the ARDOPCF modem.
- Contribute the remaining `dtn7-rs` changes upstream as pull requests to the `dtn7-rs` project, working with its maintainers so HGD-DTN runs on released `dtn7-rs` instead of a maintained fork.

**Open-Source Commitment & Community Impact**

All HGD-DTN deliverables will be released as open source:

- the protocol specification, under CC BY 4.0;
- contributions to `dtn7-rs`, under its MIT OR Apache-2.0 license;
- code derived from Mercury, under GPLv3;
- new HGD components, under an OSI-approved license.

Integration uses the open-source soundcard modems ARDOPCF and Mercury. The system is designed to run on affordable single-board computers such as the Raspberry Pi with existing amateur transceivers. Local radio clubs, ARES/RACES groups, and rural communities can then deploy and maintain interoperable, subscription-free emergency messaging infrastructure that belongs to the amateur radio community.
