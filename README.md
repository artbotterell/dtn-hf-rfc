# dtn-hf-rfc

GeoNet: a proposed store-and-forward messaging network for amateur radio, built
on Bundle Protocol version 7 (RFC 9171). HGD-DTN (Hybrid IP + HF Geographic
Delay-Tolerant Networking) is its routing protocol. It routes messages over any
IP network that stations share (the *back-net*) when one is up, and over HF and
VHF/UHF radio when none is.

**Status: tested in simulation only.** This repository holds the proposal and the
HGD-DTN specification. The router, the adapter for the Mercury modem and the
operator's web interface are built, but not yet published. They pass their tests
with up to four simulated stations on one computer; see the
[proposal](GeoNet-Proposal.md) §4. The changes in version 0.5 are built, among them the
transmit interlock, which keeps a station within its operator's limits. It has been
tested only with simulated radios.
Nothing has been tested on the air or over a real network between stations.

## Documents

- [GeoNet proposal](GeoNet-Proposal.md): the request for comment (version 0.5,
  draft).
- [GeoNet project overview](Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md):
  goals and rules of the network.
- [HGD-DTN specification](docs/HGD-DTN.md): wire formats and routing
  rules (version 0.5, draft). Only this document sets requirements.
- [Operating HGD-DTN under U.S. rules](docs/US_Operating_Rules.md): one country's
  rules, as an example.
- [GeoNet plan](docs/GeoNet_Plan.md): design decisions and build steps.
- [HGD-DTN narrative](docs/HGD-DTN-Narrative.md): plain-language description.
- [Executive summary](docs/HGD-DTN-executive-summary.md).
- [About_DTN.md](About_DTN.md): background on Delay-Tolerant Networking.
- [docs/archive/](docs/archive/): earlier design documents, superseded by
  HGD-DTN.

## What it is for

Emergency communications (EMCOMM) and general messaging, particularly when
the internet and commercial networks are down or out of reach. Each station
stores messages and forwards them as links become available, so no
end-to-end path or central server is needed when a message is sent.

## How it works, in brief

- **Geographic routing.** Stations are addressed by call sign
  (`dtn://<callsign>/`). Messages also carry the destination's current
  Maidenhead grid square in a routing extension block, which relays may update
  when a station moves. No central directory is needed.
- **Areas and groups.** A message can also go to every station, or to a named
  group, in a grid square or on the whole back-net (`GLOBAL`). In a grid square, the
  first station to get it transmits it once by radio, if the sender marked it as
  emergency, bulletin or telemetry, and sends copies over the back-net. A station that
  missed a message can ask for it.
- **Two planes.** The back-net carries bundles over any IP path: the internet, a
  private or club network, a radio mesh such as AREDN, or 44net. None of them is
  required. The RF plane is HF and VHF/UHF links, under automatic control where
  national rules allow it.
- **Tiered routing.** A station holding a message tries, in order: local
  delivery, or the destination itself if it can be heard; the back-net, to the
  online station closest to the destination grid; radio, to any heard station
  that still has back-net access; radio, to a heard neighbor at a distance from
  the destination that HF can normally cover.
- **Signed routing advertisements.** Stations announce their callsign, grid,
  queue load and back-net state in brief signed frames, which are limited to a
  small share of the channel's airtime.
- **Any suitable modem.** The specification lists the functions it needs from a
  modem and names none.
- **Hop-by-hop persistence acknowledgments.** By radio, a station keeps a
  message until the next station confirms, with a signed acknowledgment, that it
  has stored the message on disk. Over the back-net it does so only if the sender asks,
  to limit traffic. A delivery report from the destination is optional too.
- **Open content, signed.** Messages are never encrypted, because amateur
  rules generally forbid it. Originators sign each message with Ed25519 in an extension
  block, and each station that passes it on signs the transfer. Keys are checked
  without a central authority or registry.

## Regulatory note

Every operator is subject to the rules where the station operates, whatever
these documents say. The specification sets no radio regulations: the operator
sets the permitted frequencies and bandwidth, and the software keeps to them.
[Operating HGD-DTN under U.S. rules](docs/US_Operating_Rules.md) applies 47 CFR
Part 97 as an example. The proposal's §5.2, §5.5 and §5.9 discuss open questions.
This project does not claim that any configuration is legal.

## Building on existing work

- RFC 9171 (BPv7) and RFC 9174 (TCP convergence layer)
- [dtn7-rs](https://github.com/dtn7/dtn7-rs): Bundle Protocol agent
- [Mercury](https://github.com/Rhizomatica/mercury) and ARDOPCF: candidate HF modems

## Contributing

The design is still open. Comments on the [proposal](GeoNet-Proposal.md) are welcome as
issues, especially from people who run HF digital nets, amateur IP
networks or emergency traffic; see its §7.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`.
