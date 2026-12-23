# dtn-hf-rfc

GeoNet: a proposed store-and-forward messaging network for amateur radio, built
on Bundle Protocol version 7 (RFC 9171). HGD-DTN (Hybrid 44net + HF Geographic
Delay-Tolerant Networking) is its routing protocol. It routes messages over the
amateur IP network (AMPRNet / 44net) when that is up, and over HF and VHF/UHF
radio when it is not.

**Status: tested in simulation only.** This repository holds the proposal and the
HGD-DTN specification. The router, the adapter for the Mercury modem and the
operator's web interface are built, but not yet published. They pass their tests
with up to four simulated stations on one computer; see the
[proposal](GeoNet-Proposal.md) §4. Nothing has been tested on the air or over a real 44net link.

## Documents

- [GeoNet proposal](GeoNet-Proposal.md): the request for comment (version 0.4,
  draft; formerly RFC-001).
- [GeoNet project overview](Amateur%20Radio%20%22GeoNet%22%20Project%20Overview.md):
  goals and rules of the network.
- [HGD-DTN specification](docs/HGD-DTN-v1.0.1.md): wire formats, routing
  rules and Part 97 guardrails.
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
  group, in a grid square or on all of 44net (`GLOBAL`). In a grid square, the
  first station to get it transmits it once by radio, if the sender marked it as
  emergency, bulletin or telemetry, and sends copies over 44net. A station that
  missed a message can ask for it.
- **Two planes.** 44net carries bundles over IP when a station has it. HF
  links run under automatic control inside the §97.221(b) segments; VHF/UHF
  links run on 6 m and shorter.
- **Tiered routing.** A station holding a message tries, in order: local
  delivery; 44net to the online station closest to the destination grid; HF
  to any heard station that still has 44net; radio relay to a heard neighbor
  closer to the destination.
- **Signed routing advertisements.** Stations announce their callsign, grid,
  queue load and 44net state in brief signed frames, and also learn about
  neighbors from overheard traffic.
- **Hop-by-hop persistence acknowledgments.** By radio, a station keeps a
  message until the next station confirms, with a signed acknowledgment, that it
  has stored the message on disk. Over 44net it does so only if the sender asks,
  to limit traffic. A delivery report from the destination is optional too.
- **Open content, signed.** Messages are never encrypted, because amateur
  rules forbid it. Originators sign each message with Ed25519 in an extension
  block, and each station that passes it on signs the transfer. Keys are checked
  without a central certificate authority.

## Regulatory note

Unattended HF operation is restricted. In the US, automatically controlled
digital stations are limited by 47 CFR §97.221, and messages must not be
encoded to obscure their meaning (§97.113). The specification's Part 97
guardrails and the proposal's §5.2 and §5.9 discuss the open questions, including
one-way transmissions to an area (§97.113(b)). Anyone running a node
is responsible for following the rules where they operate. This project does
not claim that any configuration is legal.

## Building on existing work

- RFC 9171 (BPv7) and RFC 9174 (TCP convergence layer)
- [dtn7-rs](https://github.com/dtn7/dtn7-rs): Bundle Protocol agent
- [Mercury](https://github.com/Rhizomatica/mercury) and ARDOPCF: HF modems
- AMPRNet / 44net: amateur IP network

## Contributing

The design is still open. Comments on the [proposal](GeoNet-Proposal.md) are welcome as
issues, especially from people who run HF digital nets, 44net nodes or
emergency traffic; see its §7.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`.
