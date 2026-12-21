# HF DTN over-the-air protocol: wire formats

Draft, 2026-12-20. Defines the formats listed in `ota-protocol-spec.md` §15.4: QST, claims, traffic list, requests and receipts. Section references (§n) without a document name are to `ota-protocol-spec.md`. Numeric parameters (discovery frequencies, broadcast mode, size threshold, cap margin, timeouts, recency window) are not set here.

## 1. Conventions

- **CBOR**: RFC 8949. Every structure below is a CBOR array; fields are listed in array order.
- **On the air**: every byte a station writes to Mercury is base64 text (RFC 4648 §4, standard alphabet, with padding) (§4).
- **Times**: DTN time, milliseconds since 2000-01-01 00:00:00 UTC, as a CBOR unsigned integer (RFC 9171 §4.2.6).
- **Frequencies**: the centre of the signal in Hz, unsigned integer. Mercury's signal is centred 1500 Hz above the USB dial frequency, so a station tunes its dial to the published frequency minus 1500 Hz. A signal fits a §97.221(b) segment when the centre ± half the bandwidth lies inside it.
- **Short ID (sid)**: the first 8 bytes of SHA-256 over the CBOR array `[source node ID, creation timestamp]` of a bundle. All fragments of one bundle share its sid. Used in session messages to save airtime; full IDs travel in the bundles themselves.

## 2. Endpoint IDs (dtn scheme, RFC 9171 §4.2.5.1.1)

| Endpoint | EID | Kind |
|---|---|---|
| Station (node ID, administrative endpoint) | `dtn://<CALLSIGN>/` | singleton |
| Application at a station | `dtn://<CALLSIGN>/<app>`, e.g. `dtn://KD6O/msg` | singleton |
| Grid-square region | `dtn://grid/~<GRID>`, e.g. `dtn://grid/~CM98` | non-singleton |
| All stations (QSTs) | `dtn://all/~qst` | non-singleton |
| All stations (key bundles) | `dtn://all/~keys` | non-singleton |

- Callsigns are upper case. A `/` in a callsign is percent-encoded as `%2F` (RFC 3986 §2.1), e.g. `dtn://KD6O%2FP/`. A region is every station whose grid locator begins with `<GRID>` (2, 4 or 6 characters).
- A demux beginning with `~` marks a non-singleton endpoint; a zero-length demux may serve as the node ID (RFC 9171 §4.2.5.1.1).
- `grid` and `all` contain no digit, so they cannot be callsigns.

## 3. Bundles

- BPv7 bundles in RFC 9171 CBOR form, base64-encoded for the air.
- **Delivery receipt requested**: the originator sets processing flag bit 17, "Request reporting of bundle delivery" (0x020000), and sets report-to to its own node ID.
- **Fragments**: produced by RFC 9171 fragmentation of the payload block (fragment offset and total ADU length in the primary block), then base64-encoded (§11).
- **Signing**: a BIB (RFC 9172) on the payload block, using the COSE security context (context ID 3, draft-ietf-dtn-bpsec-cose-22), algorithm EdDSA (Ed25519). The result is a COSE_Sign1 (result ID 18) with a `kid` header identifying the signing key. Ed25519 is outside the draft's minimum interoperability set, which the draft permits (its §3.2); it is chosen for its small keys and signatures. The originator signs before fragmenting; BPSec forbids adding a BIB to a fragment (RFC 9172 §5.2). Signatures are checked after reassembly.

## 4. Session messages (Mercury ARQ data port)

Each message is one line: base64 of a CBOR array, terminated by LF. The first element is the message type.

| Type | Name | Fields after the type |
|---|---|---|
| 0 | END-TURN | `turn` (uint), `more` (bool) |
| 1 | TRAFFIC | list of entries `[sid, destination EID, ADU length, expiry DTN time, kind, subject sid or null]` |
| 2 | CLAIMS | `contacts` list of `[callsign, grid, DTN time]`; `backhaul` list of `[kind, up]` |
| 3 | QST | the QST content (§5) |
| 4 | REQUEST | list of `[sid, offset, length]` |
| 5 | BUNDLE | the bundle's CBOR as a byte string |
| 6 | CUSTODY | list of sids now in the sender's custody |

- **TRAFFIC kind**: 0 bundle in custody, 1 key bundle, 2 region bundle held for the station's own grid (§6). `subject sid` is set only for a receipt and names the bundle it acknowledges. A station holding that bundle requests the receipt (whole, offset 0) and purges only after receiving it and, if the bundle was signed, verifying its signature (§9.3).
- **CLAIMS backhaul kind**: 0 internet, 1 44net. The listening schedule is not repeated; it travels in the QST message of the same turn.
- **REQUEST**: `offset` and `length` are a byte range of the ADU. A whole bundle is requested as offset 0, the full length. A partial holder requests only what it lacks, from any holder (§11). The sender covers the range with fragments sized by §11.
- **BUNDLE**: one bundle or fragment per message. The sender writes the next only after Mercury reports `BUFFER 0` (§11).
- **CUSTODY**: sent for complete bundles only, in the turn after receipt (§8.6).
- **END-TURN** closes each turn (§8.6). `more` false means the sender has no further requests or bundles. The caller sends DISCONNECT after both stations have sent `more` false in consecutive turns, or at the session cap.

## 5. QST

- A bundle from `dtn://<CALLSIGN>/` to `dtn://all/~qst`, without custody, with a short lifetime. A newer QST from the same station replaces the cached one (§6).
- Payload: `[version, callsign, grid, schedule, broadcasts, utc, time-source]`.
  - `version`: 1.
  - `schedule`: list of `[start, duration, frequency]`. `start` is minutes after 00:00 UTC, repeating daily; `duration` in minutes.
  - `broadcasts`: list of `[start, frequency]`, as above.
  - `utc`: DTN time at creation.
  - `time-source`: 0 GPS or NTP; 1 synced from a QST; 2 set by hand; 3 uninitialized (§6).
- Sent on Mercury's broadcast channel at the default discovery frequencies (§7.2), and inside sessions as message type 3 with the same payload.

## 6. Key bundle

- A bundle from `dtn://<CALLSIGN>/` to `dtn://all/~keys`, without custody (§5).
- Payload: `[version, callsign, public key, recovery-key fingerprint, created]`.
  - `public key`: a COSE_Key (Ed25519).
  - `recovery-key fingerprint`: SHA-256 of the recovery key's COSE_Key encoding.
  - `created`: DTN time.
- Signed with its own key (COSE_Sign1). A superseding key bundle carries one COSE_Sign (result ID 98) with two signatures: the new key's, and the old key's or the recovery key's (draft §5.2.1). Both must verify.

## 7. Delivery receipt

- A BPv7 bundle status report (administrative record type 1, RFC 9171 §6.1.1) with "delivered" asserted and reason code 0.
- It identifies the subject bundle by source node ID and creation timestamp; fragment fields are absent, since delivery is of the whole bundle.
- Sent from the delivering station's node ID to the subject's report-to EID, under custody like any bundle (§9.3).
- Signed by the delivering station when the subject bundle was signed.

## 8. Custody receipt

- **In session**: message type 6 (§4).
- **Routed** (§11, last fragment from a non-custodian): an administrative record of type `CUSTODY-TYPE`. Until a permanent value is assigned, each trial chooses a value from the Experimental Use range (64384–64511, RFC 9713) and all its stations use that value. Content: `[source node ID, creation timestamp, new custodian node ID]` of the subject bundle.
  - Addressed to the station that held custody when the first fragment was received.
  - Signed by the new custodian when the subject bundle was signed.

## 9. Broadcast objects

- QSTs (§5) and region bundles (§12) go out on Mercury's broadcast file carousel (port 8100).
- The object is the base64 text of one bundle; the basename is the bundle's sid in lowercase hex, plus `.bndl`.
- Each broadcast is preceded and followed by a callsign ID frame (§4).

## 10. Dependencies

- **draft-ietf-dtn-bpsec-cose-22** (2026-12-10; IESG Evaluation, intended Proposed Standard). Not yet an RFC; IANA lists context ID 3 as temporary. When it is published, check that these still hold:
  - security context ID 3
  - result IDs 18 (COSE_Sign1) and 98 (COSE_Sign)
  - `kid` accepted as an asymmetric key identifier
  - algorithms outside the minimum interoperability set (here EdDSA, Ed25519) still permitted
  - COSE_Sign with several signatures from one source (key supersession, section 6 above)

## 11. Open issues

1. **Custody admin record type**: `CUSTODY-TYPE` has no permanent value. The registry is Specification Required (RFC 8126 §4.6); request a value from IANA once the format settles.
