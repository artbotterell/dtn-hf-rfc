# Operating HGD-DTN under U.S. rules

This document applies the [HGD-DTN specification](HGD-DTN.md) to stations where the FCC regulates the amateur service. The specification itself does not depend on it, and stations elsewhere follow their own national rules. It is a reading of [47 CFR Part 97](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-D/part-97) (text as of 2026-12-22), not legal advice. Points on which the reading is unsettled are open for comment in the [GeoNet proposal](../GeoNet-Proposal.md) (§5.2, §5.5, §5.9).

## 1. Settings

These are the values for the operating limits of spec § 8 item 1.

| Limit | Value | Rule |
|---|---|---|
| Automatic control, HF | `3.585–3.600`, `7.100–7.105`, `10.140–10.150`, `14.0950–14.0995`, `14.1005–14.112`, `18.105–18.110`, `21.090–21.100`, `24.925–24.930`, `28.120–28.189 MHz` | § 97.221(b) |
| Automatic control, VHF and up | 6 m and shorter wavelength bands | § 97.221(b) |
| Bandwidth, HF | At most `2.8 kHz`. The bandwidth of links under automatic control within that limit is not yet fixed (proposal §5.2). | § 97.307(f)(3) |
| Station identification | The station's call sign at least every `10 minutes` during a communication, and at its end | § 97.119(a) |
| Purpose marks sent by radio | `emergency`, `bulletin`, `telemetry` | § 97.111(b)(4), (6), (7) |

- **Occupied frequencies** are computed from the dial frequency plus the edges of the audio passband, not from the dial frequency alone. All of the emission must lie inside the segment.
- **Automatic control outside these segments** is allowed only in answer to a station under local or remote control, and with at most `500 Hz` (§ 97.221(c)). HGD-DTN does not use it.
- **Links under local or remote control** may use other frequencies on which data emissions are authorized.
- **Traffic-only discovery** (spec § 3.1) suits the narrowest segments, such as `7.100–7.105 MHz`, with periodic `ROUTE_ADV` frames only on 30 m, 20 m, 17 m, or 6 m and shorter.

## 2. Routing advertisements

`ROUTE_ADV` frames are treated as brief transmissions necessary to establish two-way communications (§ 97.111(b)(2)). They are not treated as transmissions of a beacon, which is a station transmitting to observe propagation and reception or for related experiments (§ 97.3(a)(9)). The difference matters because § 97.221 does not apply to beacon stations.

## 3. Area transmissions

An amateur station may transmit one-way communications only where the rules provide for them (§ 97.113(b)). The three purpose marks correspond to provisions that fit: emergency communications, information bulletins and telemetry. A bulletin must be directed only to amateurs and concern the amateur service (§ 97.3(a)(26)).

## 4. Accountability for relayed messages

- **Originator:** The control operator of the originating station is primarily accountable for rule violations in a message (§ 97.219(b)).
- **First forwarding station:** Its control operator must either authenticate the identity of the station it accepts messages from, or accept accountability for violations in the messages it retransmits (§ 97.219(d)). The spec's two settings (spec § 8 item 6) correspond to these:
  - **Relay for all (default):** For originators whose keys are not verified, the operator accepts accountability under (d)(2).
  - **Require verified keys:** The operator relies on authentication under (d)(1). Approving an unverified bundle or originator by hand means accepting accountability for it.
- **Which station is first:** Part 97 governs radio transmissions, so a gateway that is the first to send a bundle by RF is treated as a first forwarding station, even if the bundle reached it over several IP hops.
- **Later forwarding stations** are not accountable for violations they retransmit inadvertently, but must stop once they become aware of them (§ 97.219(c)).

## 5. Third-party traffic

Whether a message is on behalf of a third party, and whether it may be sent to its destination, is for the originating operator to decide (§ 97.115, § 97.219(b)). Relays cannot tell third-party messages from others, and the protocol does not mark them. Routing takes no account of national borders, so a message may pass through a station in another country.

## 6. Encryption

Messages may not be encoded to obscure their meaning (§ 97.113(a)(4)). HGD-DTN encrypts nothing on the RF plane, nor on `TCPCL` connections of the back-net, which may run over amateur radio links. Signatures hide nothing.
