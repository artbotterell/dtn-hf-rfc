# Guidance for refining the key-management system

> **Status, 2026-12-27:** Not adopted. Version 0.5 of the [HGD-DTN specification](HGD-DTN.md) (§2.5) uses no DNS and no external registry for keys. It has recovery keys and endorsements instead. This is kept as a record.

Recorded 2026-12-22, for the work on keys in DNS in `GeoNet_Plan.md` (its TLS part was set aside 2026-12-23). Nothing here is
built, and the spec (§2.5) does not contain it. The last section lists points to settle; the rest is
the guidance as given.

Use a structured key-value DNS TXT record under `_geonet.<node>.<callsign>.ampr.org` that pairs a raw
Ed25519 public key with an explicit expiration timestamp and key ID.

This schema keeps records well under DNS's 255-byte single-string limit, supports multiple nodes per
callsign without sharing private keys, and allows offline RF nodes to validate cached keys against DTN
bundle creation timestamps.

## 1. DNS record naming and hierarchy

Publish records under a dedicated `_geonet` service prefix so they never collide with other services or
expose A/AAAA records on the same label:

- **Single-node or operator-level key:** `_geonet.<callsign>.ampr.org` (e.g., `_geonet.w1aw.ampr.org`)
- **Node-specific keys (recommended):** `_geonet.<node-id>.<callsign>.ampr.org` (e.g.,
  `_geonet.home.w1aw.ampr.org`, `_geonet.portable.w1aw.ampr.org`)

When a peer connects or sends a bundle claiming EID `dtn://home.w1aw.ampr.org/...` (or an `ipn:` EID mapped
to `home.w1aw`), verifiers query `_geonet.home.w1aw.ampr.org` first, falling back to
`_geonet.w1aw.ampr.org` if only an operator-level key is published.

## 2. TXT record schema (DKIM-style tag-value)

Format the TXT value as semicolon-separated `tag=value` pairs (no spaces required, keeping the payload
around 85–110 bytes):

```
v=geonet1; kid=2026a; k=ed25519; p=MCowBQYDK2VwAyEA...; exp=1830297600
```

| Tag | Required | Format / example | Purpose |
|---|---|---|---|
| `v` | Yes | `geonet1` | Protocol version; must be the first tag so parsers can ignore unrelated TXT records. |
| `kid` | Yes | `2026a` (1–8 alphanumeric chars) | Key ID carried in BPSec BIBs and transport handshakes so nodes know which key signed a message during rotation. |
| `k` | Yes | `ed25519` (or `p256`) | Cryptographic algorithm (Ed25519 yields a 32-byte public key / 44-char Base64 string and 64-byte signatures). |
| `p` | Yes | Standard Base64 (32 bytes raw) | The raw public key bytes (or `p=` empty string to signal explicit key revocation). |
| `exp` | Yes | Unix epoch seconds (`1830297600`) | Hard expiration timestamp so offline RF nodes can reject expired cached keys using the DTN bundle creation timestamp. |
| `cap` | No | `tx,rx,relay` (default: all) | Optional capability scope limiting a portable or automated node's permissions. |

## 3. Key rotation and revocation workflow

- **Zero-downtime rotation:** Because DNS allows multiple TXT records on the same hostname, an operator
  publishes a second record with a new `kid` (e.g., `kid=2027a`) alongside `kid=2026a` before switching
  their node to sign with the new key. Verifiers match the `kid` header in the handshake or BPSec block to
  select the right key.
- **Emergency revocation:** To revoke a compromised key before its `exp` timestamp, the operator updates
  that `kid`'s TXT record to set an empty public key
  (`v=geonet1; kid=2026a; k=ed25519; p=; exp=1830297600`). Any node that fetches or receives that record via
  DTN gossip immediately marks `kid=2026a` invalid.
- **DNS TTL recommendation:** Set the DNS record TTL to `3600` (1 hour) or `86400` (24 hours) for normal
  operation, lowering it prior to planned rotations.

## 4. Offline RF propagation and verification rules

- **Deterministic canonical serialization:** When a 44Net-connected gateway fetches
  `_geonet.<node>.<callsign>.ampr.org` with valid DNSSEC, it can encapsulate the exact FQDN, TXT string, and
  DNSSEC validation timestamp into a lightweight key-distribution bundle (`dtn://.../keys`) for RF peers.
- **Timestamp check on RF nodes:** Because RF-only nodes lack real-time internet access, they evaluate `exp`
  against the DTN bundle's Primary Block creation timestamp (rather than wall-clock arrival time) so delayed
  store-and-forward bundles signed while a key was still valid are not falsely dropped during long
  propagation delays.
- **Both layers share one key:** The same Ed25519 keypair authenticates the peer during the 44Net
  TCPCL/Noise connection handshake and signs the BPSec Block Integrity Block (BIB), ensuring end-to-end
  cryptographic attribution from socket to final destination.

## Points to settle

Added when this was recorded; not part of the guidance.

1. **The example key is not raw.** `MCowBQYDK2VwAyEA` is the start of a DER-encoded public key (44 bytes),
   while the table asks for the 32 raw bytes. Parsers need one form.
2. **The signer picks the creation timestamp.** Whoever holds a stolen or expired key can date a bundle to
   when the key was valid. Checking `exp` against that timestamp alone does not stop this; revocation does,
   once it arrives.
3. **Creation timestamp 0.** The spec (§2.3) requires it of originators without a synchronized clock, which
   leaves nothing to compare `exp` with. DTN time also counts from 2000, not from the Unix epoch (from memory, to be checked in RFC 9171).
4. **BPSec.** The spec signs with Block 193 because BPSec has no standard Ed25519 context (§2.4). Block 193
   has no key ID, so rotation needs a new field there, or a change to BPSec.
5. **Station names.** The spec's EIDs are `dtn://w6xyz-1/`, not `dtn://home.w1aw.ampr.org/`. Either the
   EIDs change or a rule maps `w6xyz-1` to a DNS name.
6. **TLS or Noise.** The queued item says TLS; the guidance mentions a TCPCL/Noise handshake. TCPCLv4
   defines only TLS (from memory, to be checked in RFC 9174).
7. **What an RF peer can check.** A gateway's statement that DNSSEC validated is only as good as that
   gateway. Including the DNSSEC signatures would let RF peers check for themselves, at a cost in airtime.
8. **Precedence.** §2.5 trusts a key on first use, and a matching DNS record makes it verified. Not said:
   what happens when the DNS record and the pinned key differ.
