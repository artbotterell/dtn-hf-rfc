Traffic Leg Control Status & Bandwidth Frequency Segment Legal & Technical Compliance using Assymetric Bandwidth

1. Manual Upload → Automatic Hub

Attended (2800 Hz) → Unattended (≤ 500 Hz reply) Outside or inside § 97.221(b). The hub's ACK/control frames must be ≤ 500 Hz under § 97.221(c), even though the attended user transmits at 2,800 Hz.

2. Automatic Hub ↔ Automatic Hub

Unattended (≤ 500 Hz) ↔ Unattended (≤ 500 Hz) inside § 97.221(b) Requires
operating inside § 97.221(b), and restricting the backbone to 500 Hz to pack 5–10x more concurrent trunk links into the narrow subbands.

3. Manual Download ← Automatic Hub

Attended (≤ 500 Hz request) ← Unattended (2800 Hz burst) inside § 97.221(b) The hub may transmit wideband (up to 2,800 Hz under § 97.307(f)(3)) in response to a manual user's request.

2. Critical Protocol & Modem Engineering Hurdles

• Asymmetric Bandwidth in Leg 1 (Manual Upload Outside § 97.221(b)):

• Standard ARQ modems like ARDOP and VARA HF lock both directions of a session to the same negotiated bandwidth (BW2750 or 2000MAX).

• How to solve it:

1. Asymmetric ARQ / Mercury: Configure the hub's server ceiling to BW500 while allowing the attended client to transmit wide frames—or use a custom framing layer over Mercury where the client sends wide OFDM bursts (DATAC17 / QAM16C2) and the hub replies exclusively with narrowband DATAC4 / DATAC1 (≤ 500 Hz) ACK frames.

2. One-Way FEC + Narrowband ACK (LTP over KISS): Use Licklider Transmission Protocol (LTP) or BPv7 proactive fragmentation where the attended user blasts a 2,800 Hz FEC stream (via Mercury's KISS port 8100) and the hub sends a compact ≤ 500 Hz Selective-ACK report back afterward.

3. Keep Leg 1 inside § 97.221(b): If the hub already listens inside § 97.221(b), both directions can legally run symmetric 2,800 Hz without asymmetric modem customization, though you give up the quiet spectrum outside § 97.221(b).

**Multi-Channel Receiver Architecture at the Hub:**

• Because an automatic hub must simultaneously monitor a 500 Hz backbone channel (Leg 2) and a 2,800 Hz user access channel (Legs 1 & 3) a single traditional hardware transceiver can only serve one at a time via time-slicing.

• SDR advantage: On a direct-sampling SDR transceiver (such as a FlexRadio), you can assign two independent slice receivers—one parked on a dedicated 500 Hz § 97.221(b) DTN trunk frequency and a second parked on a 2.8 kHz user-access frequency—feeding two parallel instances of Mercury or ARDOPCF over separate DAX audio channels, interlocked at the PTT layer so neither slice transmits while the other is keying.

**Minimizing § 97.221(b) Dwell Time on Leg 3:**

• Having the attended user send a brief ≤ 500 Hz pull request (or trigger) followed by a short, high-speed 2,800 Hz burst from the hub minimizes the time the hub occupies a wide swath of § 97.221(b)—typically vacating the channel in 5 to 15 seconds for a standard emergency message or CAP alert bundle.

**How This Topology Mitigates the 97.221(b) Congestion Bottleneck**

• Decouples continuous backbone routing from bursty human traffic: Automated hub-to-hub routing has no human waiting at a keyboard, so running it at 500 Hz inside § 97.221(b) trades speed for spectral density without hurting user experience.

• Offloads heavy inbound uploads out of § 97.221(b): Field stations uploading large bundles (photos, logs, situation reports) use wide 2,800 Hz channels in the much larger general data subbands outside § 97.221(b), preventing large uploads from clogging the automatic subbands.

• Preserves rapid situational awareness downloads: When a field operator needs waiting traffic quickly, a brief wideband download inside § 97.221(b) delivers the payload rapidly and clears the frequency.
