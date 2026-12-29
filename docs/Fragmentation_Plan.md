# Bundle sizes and fragmentation: design

> **Status, 2026-12-27:** This is a dated record of design and build decisions. It uses the terms of its time: "44net" means what is now the back-net, which can be any IP network. Where it differs from the [HGD-DTN specification](HGD-DTN.md) (version 0.5, draft), the specification counts.

**Status:** design accepted 2026-12-23. Step 1, the radio signature, is built, with its spec text (§2.4, §3.5, §7.1).
Steps 2 to 4, sending in fragments by radio, are built and tested on simulated channels, poor ones included. Step 5,
bundles too large for HF, is built and tested between stations on one computer. Step 6, bundles for an area, was built and
tested on simulated channels on 2026-12-28; the spec has its rules in §7.4. The spec has the rules for fragments (§2.3, §7.3), but not yet those for bundles too large for HF.

A bundle too long for a slow radio link is cut into BPv7 fragments (RFC 9171 §5.8), so that a broken session costs one
fragment and not the whole transfer. The next station acknowledges each fragment and puts the bundle back together.

Statements about code were read in `hgd-routerd`, `hgd-mercury-cla` and the dtn7-rs fork as of this date. Tests are
named as such.

## Why

- **A broken session loses everything.** The adapter discards a partly received bundle, and the sender starts over.
- **Station ID.** The interval for the station ID limits a session to 10 minutes, because Mercury sends no callsign during one. At
  5 bytes a second, a bundle of more than about 3,000 bytes could never get through.
- **The spec's answer is splitting in the application** (§2.3), which each application would have to invent for itself.

## In short

1. **The sending station cuts,** for one radio hop, when it knows how fast the link is. Every station can do this, the
   originator included.
2. **The next station rejoins,** checks the originator's signature as it does now, and passes on a whole bundle.
3. **Each fragment is signed by the sender and acknowledged by the receiver,** like a bundle today.
4. **`dtnd` sees only whole bundles.** The fork needs no change.
5. **44net connections carry no such fragments.** They have no slow links to bridge.
6. **Bundles for an area are the exception:** the originator cuts and signs them (see below).
7. **No bundle over 10,000 bytes goes by HF.** Larger ones travel only over links that accept them, with mandatory reports.

The fragments are standard BPv7 fragments. RFC 9171 §5.9 lets a station other than the destination rejoin them.

## Cutting

A bundle may be cut unless its "must not be fragmented" flag (`0x000004`) is set. The spec now requires that flag on
every bundle. In future originators set it only on status reports, key records and bundles for an area. `hgd-web` no
longer sets it on messages to a single station.

A fragment differs from the bundle as RFC 9171 §5.8 says: "is a fragment" set, the offset and total length added to the
primary block, a new CRC, and its part of the payload. The other blocks are treated like this:

| Block | First fragment (offset 0) | Later fragments |
|---|---|---|
| 192, routing | Yes | No |
| 193, originator's signature | Yes, over the whole bundle | No |
| Previous node, bundle age, hop count | Yes | No |
| Any block marked "replicate in every fragment" | Yes | Yes |

This is the standard's own rule: 192 and 193 have flags `0x00` (§3.3, §3.4), so they go only into the first fragment.
The later ones are small. Measured on a test bundle:

| | Bundle headers | Radio frame and signature | Total |
|---|---|---|---|
| First fragment | 243 bytes | 69 | 312 |
| Later fragments | 94 | 69 | 163 |

### Size

- A bundle of up to 800 bytes, headers included, goes whole.
- Of a longer one, the first fragment carries 500 bytes of payload.
- After each acknowledgment the sender knows how fast the link really is. It makes the next fragment as long as fits
  into 4 minutes, but at least 300 bytes of payload. If fewer than 300 would be left over, they go with it.
- It starts a fragment only if that should be finished before the session's time limit. If less time is left, the
  fragment gets shorter. If not even 300 bytes would fit, the caller hangs up and calls again. The called station only
  stops sending, since the caller may have more. A bundle of which nothing was sent in that session waits for the next
  one; that is not a failure.
- The speed is measured anew in each session, so each one starts with 500 bytes.

| Measured speed | Payload that fits into 4 minutes |
|---|---|
| 5 bytes/s | 1,037 bytes |
| 21 bytes/s | 4,877 bytes |
| 100 bytes/s | 23,837 bytes |

**Too large for the link:** a station does not go on with a radio transfer if the rest could not arrive before the
bundle's lifetime ends. The bundle stays stored, and may go by another station or over 44net. It does not go to the same
station again for 45 minutes, and this does not count as a failed call. The adapter works out the time, and the router
compares it with the lifetime. As long as the speed is unknown, the first fragment is sent and decides it. Every hop
works this out for itself; it does not know how many follow.

The link gets the benefit of the doubt, because the first fragment of a session was up to five times slower than later
ones while the modem looked for its mode. So the station stops only if the rest would be too late even at five times the
first fragment's speed, or at twice the speed of a later one.

### Measurements

Two complete stations with Mercury, on a simulated channel that turns poor after 25 seconds (CCIR Poor, 2 ms and 1 Hz,
`--No -14`), in 2,300 Hz, 4,000 bytes, three fading patterns (`dtn-hf-harness`, `slow.sh`, 2026-12-23). Seconds from the connection to
the last acknowledgment:

| Fragments of | Pattern 1 | Pattern 2 | Pattern 3 | Mean |
|---|---|---|---|---|
| 1 minute | 278 | 364 | 376 | 339 |
| 2 minutes | 330 | 287 | 259 | 292 |
| 4 minutes | 255 | 212 | 181 | 216 |
| none, sent whole | 219 | 232 | 201 | 217 |

Each additional fragment cost about 30 seconds. Longer ones mean fewer of them, but a break loses more. At that cost,
4 minutes are better than 2 if sessions break less often than about every 8 minutes. How often they break on the air is
not known. Three patterns show the trend, not exact values.

The 800, 500 and 300 bytes have not been compared with others. All of these are settings.

**Weak signals:** the router calls only stations it hears with at least +3 dB on average (§6). On this channel
adverts arrived with 0 to 2 dB. So a transfer this slow happens only if the link gets worse after the call. If the
session then ends before the bundle is through, the rest waits until the signal is back above +3 dB.

## Size limits

"Size" here means the payload: the message without headers.

| Payload | Where it may go |
|---|---|
| Up to 887 bytes, headers included | Everywhere, area transmissions too |
| Up to 10,000 bytes | Every link |
| 10,001 bytes to 1 MiB | Only over links that accept large bundles, and only to a single station |

10,000 bytes is about what one session of just under 10 minutes carries on a poor channel. Measured on the one above, at
about 20 bytes a second: 561 seconds. With 3 dB less noise: 166 seconds. One run each, in 2,300 Hz; 500 Hz has not been
measured. On weaker links 2,000 bytes is the better target; at 5 bytes a second, 10,000 bytes need four or five sessions.

### Which links accept large bundles

- **Radio through Mercury: never.**
- **TCPCL: if the link passes a speed probe,** next section.
- **Other links,** such as VHF/UHF through an adapter of their own: as the operator declares.

Every station applies this when it chooses the next hop, since the originator cannot know the route. The rule that a
transfer must be able to finish within the bundle's lifetime applies to large bundles on TCPCL links as well, by the time
that the probe took.

### Speed probe on TCPCL links

TCPCL does not say how fast a connection is. Before the router sends a large bundle to a station that it has not measured
within the last hour, it sends a probe: a gossip frame of a new kind, filled up to 1,000 bytes. If `dtnd` reports the
transfer complete within 1 second, the link accepts large bundles. With headers, that takes about 10 kbit/s.
Measured through a limited link: 168 ms at 100 kbit/s, and 3.5 to 4.8 seconds at 5 kbit/s, with gossip on the same link.

If the probe takes longer, it is repeated once, since the connection may have had to be opened first, or other traffic was
in the way. While the router itself has a bundle under way to that station, it waits with the probe. If it is slow again, the link takes no large bundles for an hour, and the router looks for another route.

The time includes the network's delay. Delay can make a fast link look slow, but not a slow link fast. So a connection
with a delay of nearly a second, such as some satellite links, is refused.

There are no probes for smaller bundles, and none by radio: Mercury reports its mode, and the first fragment measures the
real speed.

**Known gap:** `dtnd` sends segments of up to 64,000 bytes, and can end a connection on which nothing complete has arrived
for 30 seconds (read in `cla/tcp/mod.rs`, not tested). That takes 17 kbit/s. A link between 10 and 17 kbit/s passes the
probe, but a bundle of more than 64,000 bytes could fail on it every time. Such links should be rare, and the failure is
reported to the originator like any other.

The probe also keeps large bundles off TCP/IP links that run over HF, without the operator having to declare them:
Mercury's fastest mode carries 5.75 kbit/s.

### Reports for large bundles

The originator accepts that the bundle does not go by HF, and must ask for two standard BPv7 reports: on delivery
(`0x020000`) and on deletion (`0x040000`). Block 193 covers both flags. The first station refuses a large bundle without
them, and so does every later one. `hgd-web` explains this when the operator writes such a message, and sends it only if they accept.

| What happens | What the originator learns |
|---|---|
| Delivered | Report from the destination |
| Lifetime ends on the way | Report from the station that held it |
| A station finds no link that accepts it | Report from there, reason "no known route" (6), after 6 hours or half of the remaining lifetime, whichever is shorter. That station then deletes the bundle |
| A station fails, or the report is lost | Nothing. `hgd-web` shows "no confirmation" once the lifetime has ended |

The reports are small and may go by HF. The wait is there because links come back.

**Only to a single station:** a large bundle for an area, a group or `GLOBAL` would bring one report from every station
that receives it. Those bundles stay limited to 10,000 bytes, and to
887 where they are sent as an area transmission.

**Exempt** from all of this are the routers' own gossip frames. They never go by radio, and one that lists some 700
stations passes 10,000 bytes.

`dtnd` reports a delivery, but only if `generate-status-reports` is set, which it is not by default. Every station has to
set it. When a lifetime ends in the store, or the router has a bundle deleted, `dtnd` drops it without a report (tested
and read in the code). So the router reports those: it makes the standard report, signs it like any bundle of its own,
and gives it to `dtnd` to send. It does so for every bundle to a single station that asks for a report on deletion, large
or not, and also when a bundle has made too many hops. If the bundle is the station's own, the operator is told directly.

**Known gap:** the router keeps the list of bundles to report on in memory. If a lifetime ends while the router is not
running, there is no report, and the originator reads "no confirmation".

No report is sent on a refusal or on a probe. An originator takes reports only on bundles that it asked them for.

The originator's router checks a report's signature. A report whose key is unknown is shown as "unverified", and a
verified one replaces it. A delivery replaces a report of a deletion, since another copy may have arrived.

## Sending and acknowledging

The sender sends one fragment, waits for its acknowledgment, and sends the next, always in order from offset 0.

**Receiver,** for each fragment:

1. Checks the sender's signature (next section). A missing or wrong key is therefore reported on the first fragment.
2. If the fragment begins where the stored part ends, or before: adds what is new, writes it to disk, and acknowledges
   with status `1`. Repeats are acknowledged again.
3. If the fragment begins later than that, the receiver has lost its part: status `3`, and the sender starts at 0.
   A fragment from offset 0 replaces the stored blocks, since the sender's are newer. If sending goes on from a later
   offset, the bundle is rejoined with the blocks of its first fragment, even if the sender's Block 192 has changed.
4. The last fragment is acknowledged only once the rejoined bundle has been checked and stored by `dtnd`. Its
   acknowledgment is the one for the whole bundle, with today's status values.

The identifier in an acknowledgment tells which of the two it is. With the fragment's own, status `1` means "go on" and
`3` means "start at 0". With the whole bundle's, the status decides on the bundle, as in the table below. A refusal
always names the whole bundle, also on the first fragment.

| Answer to the last fragment | Then |
|---|---|
| `1` stored | The sender reports success to `dtnd` and gives up its copy. The receiver drops its parts, but remembers the bundle until its lifetime ends: if this acknowledgment is lost, it repeats it |
| `3` not now | The receiver keeps its parts. The sender repeats the last fragment later |
| `2`, `4` or `5` | The receiver drops its parts. The sender treats it as a refusal of the whole bundle |

**Sender:** it keeps the whole bundle until the end. It remembers for each bundle and station how far the
acknowledgments reach. If the session breaks, it reports failure to `dtnd` as now. `dtnd` offers the bundle again, and
if the router picks the same station, sending goes on from there. If it picks another station, sending starts at 0.
If the sending adapter restarts, it also starts at 0, and the receiver acknowledges what it already has.
So no station ever has to pass on an incomplete bundle.

Two present rules do not fit long bundles and have to change:

- **Time limit:** `dtnd` waits 30 minutes for the result of a transfer, across all sessions, and then counts it as failed.
  The adapter reports failure itself before that, at the end of a session. What is acknowledged stays acknowledged.
- **Failed calls:** two failures in a row keep a station from being called for 45 minutes (§7.2). A session in which at
  least one fragment was acknowledged no longer counts as a failure.

**Unfinished parts** are kept per sending station until the bundle's lifetime ends. A receiver refuses fragments of a
bundle whose total length is over 10,000 bytes. It stores about 50,000 bytes for each station; beyond that, the station's
oldest parts go first.

### Identifiers

The spec's `bundle_id_hash` covers only the primary block. That is not enough for fragments: the primary block holds the
offset but not the fragment's own length. Two cuts with the same offset and different lengths get the same identifier
(tested), and the second would be acknowledged as a repeat although it has more in it. For a fragment, therefore:

`bundle_id_hash = SHA-256(Primary_Block_0 || cbor(payload length))[0..16]`

The identifier of the whole bundle does not change. The receiver can work it out from any fragment, since the original
primary block can be rebuilt from it.

## Signatures

**The sender's signature must cover the content.** By radio it covered only the primary block and Block 192. The
content of a whole bundle is protected by Block 193, but a single fragment has no such protection. The radio signature
is now the same as the one in Block 194 for 44net (§2.4 item 2):

`SHA-256(cbor(["hgd-hop", receiver_callsign, content]))`

where `content` is made from the primary block, the hash of the payload, and Blocks 192 and 193, each empty if absent.
For an area transmission `receiver_callsign` is empty. Nothing is added on the air: it is still 64 bytes, and the
receiver works out the hash itself.

All stations must change over together. That is simple only as long as nothing is on the air. The change is useful
without fragments too: later stations did not refuse a bundle whose content was altered on the way from a neighbor.

**What it proves:** that the fragment arrived as the neighbor sent it. That the neighbor sent what the originator wrote
is shown only by Block 193, after rejoining.

### Rejoining

Block 193 covers the original primary block byte for byte. The receiver takes the first fragment, clears "is a
fragment", removes offset and total length, computes the CRC again, and puts in the whole payload. This works only if
its encoding is the same as the originator's. **Tested** with the bp7 library that `dtnd` and the router use: a
4,239-byte bundle cut into three and rejoined was identical to the original. Not tested with other BPv7 software.

If the bundle has an age block, the receiver adds the time since the first fragment arrived. Otherwise a bundle that
waited for its last fragment would live too long.

`rf_hop_count` goes up by 1 for the whole bundle, not for each fragment.

## Bundles for an area

These are heard by many stations, sent once, and not acknowledged. Every station must be able to check what it hears.
So the **originator** cuts, and each fragment is a bundle in its own right:

- with both "is a fragment" and "must not be fragmented" set, so that no one cuts it again. RFC 9171 does not forbid the
  combination, and the bp7 library accepts it (tested);
- with its own Blocks 192 and 193, the signature covering that fragment;
- stored, listed, requested and passed on like any bundle, also over 44net;
- rejoined only by the recipient, and shown as a message only when all of it is there and every part verifies.

**As built (2026-12-28):**

- `hgd-web` cuts, since it writes the message, and gives the parts to `dtnd`. The router signs each as it leaves, like
  any bundle of its own.
- Only messages for a grid area with a purpose mark are cut. Without a mark, and to `GLOBAL`, a message is never
  transmitted to all who can hear, and goes whole. Fragments to any other address are refused.
- The sizes are fixed: each part leaves 240 bytes for the blocks that are added on the way. For
  `area.dm79/~all/bulletin` that makes 523 bytes of payload, less for a longer address.
- "Verifies" means the key on record. Parts signed under an unknown or another key are not put together. The operator
  sees which messages are incomplete; the public page does not list them.
- Nothing is requested by itself. The operator asks a station what it holds, and the router requests what is missing (§4.2).

The two flags together also tell the kinds apart. A fragment **without** "must not be fragmented" is for one radio hop
and is refused anywhere else.

An area transmission can hold 887 bytes, which leaves about 500 for payload. Every fragment must be heard or requested
later, so this suits messages of a few fragments.

`dtnd` cannot rejoin fragments; it has names for it but no code, so `hgd-web` does it. An application that fetches
area messages from `dtnd` itself gets the parts, but not all of them from `/endpoint`: that drops a bundle with the same
source and creation time as one that waits there (read in `application_agent.rs`, not tested). It has to read them from the store, as `hgd-web` does.

## What changes

| Where | Change |
|---|---|
| Spec §2.2, §2.3 | The ban and the "must not be fragmented" rule are replaced by the rules above; no splitting in applications |
| Spec §4, §6, §7.2, §8 | Size limits, the probe frame, next hops for large bundles, reports |
| Spec §2.4 item 2, §3.5 | Radio signature as in Block 194 (done) |
| Spec §7.1, §7.2 | Fragment identifier; receiver's rules; the last acknowledgment; what counts as a failed call |
| Narrative | One table row that names the flag |
| `hgd-routerd` | Signature (done); cuts and signs on request; stores and rejoins parts (done); progress is not a failure (done); stops what would come too late (done); size limits, probe, reports on deletion (done) |
| `hgd-mercury-cla` | Asks for a fragment once the link is up; one at a time; remembers how far it got; session limit (done) |
| `hgd-web` | No longer sets the flag for messages to a station (done); size limits; consent and result for large bundles (done); cuts messages for an area and puts them together (done) |
| Spec §2.3, §7.4 | Fragments for an area (done) |
| dtn7-rs fork | None. The router makes the reports on deletion itself |

The router does the cutting because the adapter does not read bundles. Today the adapter has a bundle signed as soon as
`dtnd` hands it over, before the call. For a long bundle it would ask after connecting, when the size is known:
`sign_transfer` gets `peer`, `offset` and `size`, and the answer includes the fragment. The exact messages are at the top
of `hgd-routerd/src/rf.rs`.

## Decisions (2026-12-23)

1. **Every station rejoins, and incomplete bundles are never passed on.** The sender still has the whole bundle and can
   choose another station.
2. **The radio signature changes now,** before fragments are built.
3. **Fragments for area bundles come later** (built 2026-12-28). An area transmission itself stays limited to 887 bytes.
4. **One fragment at a time.** It costs one turnaround per fragment, but the sender always knows how fast the link is and
   what has arrived.
5. **Bundles over 10,000 bytes do not go by HF.** The originator can send them over other links by accepting that, with
   mandatory reports.
6. **The speed probe is only for TCPCL links,** and there is one: 1,000 bytes within 1 second.

## Steps

| Step | Check |
|---|---|
| 1. Radio signature covers the content | A bundle with one changed payload byte is refused; an area transmission still verifies; all multi-node scenarios pass |
| 2. Router: cut, store, rejoin | Rejoined bundle identical, Block 193 verifies; same offset with another length; a repeat; a gap; restart of the router halfway; age block; total length over the limit |
| 3. Adapter: send in fragments | A 4,000-byte message between two simulated stations; session broken after the second fragment, then only the rest is sent; adapter restarted halfway; every key and refusal case on the first and last fragment |
| 4. Slow link | The same message on a poor simulated channel, no session over 10 minutes. A bundle that cannot arrive in time is stopped after its first fragment. The result sets the sizes |
| 5. Large bundles | 10,000 bytes go by HF, 10,001 do not. A large bundle without report flags is refused. A TCPCL link slowed to 5 kbit/s fails the probe, one at 100 kbit/s passes; no probe goes by radio. Every row of the report table |
| 6. Bundles for an area | A message of three fragments with one lost, requested later, then shown as one message |
