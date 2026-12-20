# dtn-hf-rfc

A delay-tolerant network (DTN) for amateur HF radio, built on Bundle Protocol
version 7 (RFC 9171) and Rhizomatica's [Mercury](https://github.com/Rhizomatica/mercury)
HF modem.

**Status: design stage.** This repository holds the architecture and its open
questions. There is no working code yet.

## What it is for

This project is for emergency communications (EMCOMM), general messaging, and 
off-grid telemetry, particularly for cases
when the internet and commercial networks are down or out of reach. Messages
are stored at each station and forwarded over HF as links become available.
The network handles traffic for two kinds of destination:

- **Named stations**: addressed by callsign (`dtn://<callsign>.ham/<app>`, or
  `ipn:` numbers).
- **Geographic regions**: addressed by Maidenhead grid
  (`dtn://geo.ham/~grid/CM98`), for alerts and for NTS-style delivery to
  whoever can reach the addressee.

Internet and 44net (AMPRNet) gateways can shorten routes when they are up.
The network never depends on them: RF routing is the normal path, not a
fallback.

## How it works, in brief

- **Two air-interface planes.** A connectionless broadcast plane (Mercury's
  KISS-over-TCP port) carries beacons, alerts and file carousels. An ARQ plane
  (Mercury's VARA-style TNC ports) carries addressed traffic between pairs of
  stations.
- **Scheduled rendezvous.** Fixed hubs scan a published UTC schedule across
  the NVIS bands (80/60/40 m) and skip bands (30/20 m). Portable and mobile
  stations call hubs at known times on known frequencies.
- **Mixed fleet.** Automated fixed hubs, optional gateways, battery-powered
  portable stations, and mobile stations that carry data physically between
  contacts.
- **NTS-style precedence.** Emergency, Priority, Welfare and Routine traffic
  are queued in that order. Precedence travels in a BPv7 extension block.
- **Copy policy by traffic class.** Addressed messages go one copy at a time,
  with a signed handoff at each hop. Region alerts are sent to a bounded
  number of stations, then flooded once within the target region.
- **Open content, signed.** Messages are never encrypted, because amateur
  rules forbid it. BPSec integrity signatures protect bundles and delivery
  receipts from forgery.

## Regulatory note

Unattended HF operation is restricted. In the US, automatically controlled
digital stations are limited by 47 CFR §97.221, and messages must not be
encoded to obscure their meaning (§97.113). Anyone running a node is
responsible for following the rules where they operate. This project does not
claim that any configuration is legal.

## Building on existing work

- [Mercury](https://github.com/Rhizomatica/mercury): HF modem, ARQ, and a
  RaptorQ broadcast carousel
- RFC 9171 (BPv7), RFC 9172 (BPSec)
- PRoPHET and Spray-and-Focus routing from the DTN research literature
- The ARRL National Traffic System and its Radiogram format
- The [Common Alerting Protocol] (https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html): Format for public alerts and warnings.

## Contributing

The design is still open. Issues that question an assumption are welcome,
especially from people who run HF digital nets or handle NTS traffic.

## License

TBD
