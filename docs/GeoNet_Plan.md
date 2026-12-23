# Plan: conform HGD-DTN to the GeoNet overview

2026-12-22. Steps 1 to 5 are built, with their spec text (§2.1, §3.3, §3.5, §4.1, §4.2, §6, §7, §8); nothing else is.
Sources: the GeoNet overview, `HGD-DTN-v1.0.1.md`, and the code of `hgd-routerd`,
`hgd-mercury-cla` and the dtn7-rs fork.

The overview adds five things the spec lacks: areas and groups as destinations, "ALL",
"GLOBAL", queries for held bundles, and rules on who may originate. Routing to a single
named station does not change.

## What the code does now

- **Group addresses.** dtnd treats an endpoint whose service name starts with `~` as a
  group. It delivers a group bundle to a matching local endpoint and also forwards it.
  It matches the whole address exactly, and does not delete the bundle on delivery.
- **Several next hops.** dtnd accepts more than one next hop per bundle, and keeps its copy
  if the router says so. `hgd-routerd` always names one hop and gives the copy up.
- **Duplicates.** dtnd ignores a bundle it already holds or has deleted.
- **Grids.** The router reads 4- and 6-character grids. Anything else counts as no location.
- **One-to-many radio.** The CLA sends `ROUTE_ADV` on Mercury's broadcast port, split into at
  most 8 parts, each sent once. That limits a message to 952 bytes with DATAC3, at 3.19 s a
  part. It carries nothing but `ROUTE_ADV`.
- **Block 192** has exactly 6 fields.

## 1. Addresses

| Destination | Endpoint ID |
|---|---|
| Every station in an area | `dtn://area.cm98/~all`, `dtn://area.cm98jp/~all` |
| A group, in an area | `dtn://area.cm98/~w6xyz/skywarn` |
| A group, everywhere | `dtn://area.global/~w6xyz/skywarn` |
| Every station on 44net | `dtn://area.global/~all` |
| One station | `dtn://w6xyz-1/<mailbox>`, as now |

- **The area is in the address, not only in Block 192.** The originator's signature covers
  the address. Relays may change Block 192, so an area held only there could be altered.
- **The `area.` prefix is needed.** Some callsigns are also valid grids: `GB50RS` is both. No
  callsign contains a dot.
- **A purpose mark may end an area or group address:** `/emergency`, `/bulletin` or `/telemetry`,
  as in `dtn://area.cm98/~all/emergency` or `dtn://area.cm98/~w6xyz/skywarn/bulletin`. Only these
  lowercase words count; any other is treated as no mark. Section 3 says what it allows. Being in
  the address, it is signed by the originator and readable without opening the message.
- A station is in an area if its own grid begins with the area's grid.
- The router registers the addresses its station answers to: `~all` for its 4- and
  6-character grid and for `global`, and the same for each group its operator has joined. It
  does this at startup, so a new grid or group needs a restart. Each address is registered four times, bare and with each
  mark, because dtnd matches exactly. dtnd's matching then needs no change.

## 2. Block 192: one new field

`7: final` (bool). A station that receives a bundle marked final keeps it and delivers it,
but neither forwards nor transmits it again. All copies below that must not spread use this
one field. It is left out when false, so blocks without it are unchanged. For an area bundle, `target_grid` is the area and `target_grid_seq` stays 0.

## 3. Routing to an area, and "ALL"

1. **Toward the area:** §6 as now, one copy, except that a station known to be inside the
   area is preferred to any station outside it. Distance to the center alone is not enough:
   a station just outside can be closer to the center than one in a corner.
2. **The first station inside** acknowledges the bundle as now, keeps it until it expires,
   and delivers it locally. It then transmits it once by radio to all who can hear, marked
   final. It also sends final copies over 44net to the other online stations it knows in the
   area, which costs no airtime (decision 1).
3. **Receivers** check the originator's signature, keep the bundle and do not repeat it. They
   send no acknowledgment and no delivery report.

A named group in an area travels the same way. Stations that have not joined the group hold
the bundle but do not deliver it.

**The radio message** is the sending station's signature and the bundle, as in the signed
transfer frame, sent as `ROUTE_ADV` is: only on a clear channel with no session up. After the
65 bytes of framing and signature, a bundle may have at most 887 bytes. One of 267 bytes takes
3 parts, about 10 s. One lost part loses the whole message for that receiver, who can ask for
it (section 5). Mercury also has a file broadcast with loss correction, which could replace
this if losses prove high.

**Part 97 limits what may be sent this way.** §97.113(b) forbids one-way transmissions except
those the rules list. The ones that fit are emergency communications, information bulletins
and telemetry (§97.111(b)(4), (6), (7)). A bulletin must be directed only to amateurs and
concern the amateur service (§97.3(a)(26)). General messages to "ALL" or to a group are not covered. The rules
also define "broadcasting" as transmission to the general public and forbid it, so the spec
should say "area transmission".

**So a station makes an area transmission only if all of these hold** (decision 2):

- the address has a purpose mark;
- the originator's key is known and the signature checks out;
- the originator is not on the operator's list of blocked callsigns.

Software cannot tell whether a mark is true. The mark is the originator's signed statement, and the
block list lets operators stop repeating someone who misuses it. §97.219 makes the originating
station primarily accountable for messages in a forwarding system, and requires the first forwarding
station to authenticate the originator or accept accountability itself. Whether an area transmission
counts as part of such a system is not settled; it is a question for the RFC discussion.

## 4. "GLOBAL"

- **On 44net:** each station keeps its copy until it expires. When it gets a new one it sends it
  to 3 online peers chosen at random. Every few minutes it also compares lists with a peer
  (section 5) and asks for what it lacks, so a station that was offline catches up.
- **From a radio-only station:** one copy, by radio, to a station it hears that reports 44net
  connectivity. With none in range it waits. The sender then gives up its copy, as for any bundle.
- **Never from 44net to radio,** except to a station that asks. The router applies this when it
  chooses a hop, and also refuses a `GLOBAL` bundle arriving by radio if this station
  has no 44net connectivity.

## 5. Lists and requests

One small protocol serves both the HF query in the overview and the 44net list comparison.
Its messages are ordinary signed bundles to `dtn://<callsign>/hgd-list`, as gossip's are. The 44net
comparison uses gossip's own address instead, so that it never goes by radio:

| Message | Contents |
|---|---|
| Query | area, originator's callsign or group (each optional), last hash of the page before |
| List | the query, and up to 20 entries in order of hash: bundle hash, destination, source, size, expiry |
| Get | bundle hashes |

The answer to Get is the stored bundle itself, sent to the asking station and marked final.
Only bundles still held can be listed. dtnd deletes a bundle for one station once an application
there has fetched it; area, group and `GLOBAL` bundles stay until they expire, and only those are listed.

## 5a. Key rules

From the overview as revised 2026-12-22. The rules are in the spec, §2.5; this is what they change in the code.

- **First relay:** a node that gets a bundle straight from its originator refuses it unless the signature
  verifies under the originator's pinned key. Before, it forwarded a bundle whose signer had no key on record.
- **Any station handing over a bundle by radio** must be known too (decided 2026-12-22). Over 44net a
  station can still claim to relay what it wrote itself (see "TLS on 44net connections").
- **Two errors, "wrong key" and "key needed",** are new on both kinds of link. After "key needed" the
  originator sends its advert or gossip record, then the bundle again.
- **Later relays** no longer refuse bundles over a bad signature. The cost: garbage from a
  faulty or dishonest relay travels on until the recipient flags it.
- **Recipient:** delivers every bundle with a flag: verified, unverified or wrong key. The router
  keeps what the check needs on disk, and a small program (`bundle_flag`) reads it. The interface of step 7
  is to show it, along with refusals of the station's own bundles.
- **Key changes and endorsements** use one signed record, sent by gossip or in a bundle to `hgd-key`
  (spec §2.5, Key Records). Left out: the key IDs and expiry dates that `Key_Management_Guidance.md` asks
  for, and cancelling a key without replacing it.
- **First use proves no license.** It shows only that the same signer is back. A stranger can claim a
  callsign the first relay has never heard, by gossip or otherwise; the recipient's flag is the remedy.

## 6. Group definitions

An ordinary bundle to `dtn://area.global/~hgd-group` holding name, version number, and description or
word that the group is withdrawn. The licensee of the bundle's source is the proponent, and Block 193 proves the source.

- Any station of the licensee may change the group: `w6xyz/skywarn` is W6XYZ's, W6XYZ-1's and so on (decided
  2026-12-22). Anyone could invent such a station, and its key would be trusted on first use, so operators see
  which station a definition came from and whether its key is confirmed.

- A node keeps the newest version. It accepts a change only from the proponent, under the
  station's pinned key or one that replaced it by the rules of section 5a.
- A definition from a station whose key is unknown is not used until the key is.
- Definitions only inform operators. Routing and delivery work without them.

## 7. Who may originate and read

- **Origination:** the station's own operator, locally or over 44net. What admits a bundle to the
  network is its signature (section 5a), not the address it came from or its arrival by radio.
- **Reading:** anyone, Internet users included, may read area, group and `GLOBAL` bundles for now (decided
  2026-12-22). Access control may be put in front of the interface later. Bundles for a single station stay
  with that station (decision 4).
- The interface is a separate small program, `hgd-web`, in front of dtnd. It has a port for the operator
  on the station's own computer, one for the operator from elsewhere, and one that can only read.
- **The operator from elsewhere** logs in with a password, over HTTPS only (decided 2026-12-22). HTTPS encrypts, so
  this is not for 44net links on amateur frequencies (§97.113(a)(4)); the reading port is not encrypted.
- **dtnd's own web port** answers only programs on the same machine, since 2026-12-22 in the dtn7-rs fork.
  Before that, and still in dtn7-rs 0.22, anyone who reached the port could download any bundle, and any website
  that the operator opened on that computer could send in the station's name. dtnd's option
  `--unsafe-httpd` brings both back and must not be used. A station needs the fork.
- Further control functions belong in `hgd-web`, not in dtnd. It passes on what dtnd has commands for; the router
  has no command port yet.

## Spec changes

| Section | Change |
|---|---|
| §2.1 | Area and group addresses; the `area.` prefix; purpose marks |
| §2.5 | Where signatures are checked; key changes; no replacement after 24 hours of silence |
| §3.3 | Field 7, `final`; `target_grid` for an area |
| §3.5 (new) | Area transmission frame, and when one may be sent |
| §4.1 (new) | `GLOBAL` distribution |
| §4.2 (new) | Query, List and Get |
| §4.3 (new) | Group definitions |
| §6 | Stations inside the area come first; `ALL`; `GLOBAL` hops |
| §7 | No acknowledgment or report for area transmissions |
| §8 | Limits on one-way transmissions; origination; other countries' rules apply outside the US |

RFC-001 and the narrative describe callsign addressing only and need a matching paragraph.
The spec text for each step is written with that step, so that the spec does not get ahead of
what has been shown to work.

## Build order

All tests use the channel simulator. Nothing goes on the air.

1. **Addresses** (router): parse and register them; the `final` field.
   → verify: unit tests, including `GB50RS` as a callsign and as an area; dtnd delivers to a
   registered area and not to another.
   **Built 2026-12-22.** `area.sh` in the harness passes, and dtnd needed no change.
2. **Routing to an area** (router).
   → verify: a unit test with a corner station; a three-node run in which only the station
   inside the area delivers.
   **Built 2026-12-22.** `toward.sh ip` and `toward.sh rf` in the harness pass. A `final` copy is
   never passed on.
3. **`ALL`** (router, CLA): the area transmission.
   → verify: one sender and two receivers on one simulated channel; exactly one transmission,
   both deliver, neither repeats. A receiver that loses a part does not deliver.
   Nothing is transmitted for an unmarked bundle, an unknown mark, an unknown key or a blocked
   callsign.
   **Built 2026-12-22**, with the 44net copies (decision 1) and the 60 min hold (decision 3).
   `area_tx.sh all`, `area_tx.sh lost` and `area_copies.sh` in the harness pass; the hold has unit
   tests only. dtnd needed no change. Two things were added: a bundle that asks for status reports
   is not transmitted, since every receiver would answer, and stations refuse to take from the air
   a copy not marked final. One gap: if the first station inside has no radio, it sends only the
   44net copies, and nobody transmits the bundle. One risk:
   stations waiting for a clear channel can still key together. After the channel clears each waits a
   random 0–20 s, and another's transmission shows only after about 0.7 s, so two waiting stations collide
   about 7% of the time (calculated). An area transmission is not repeated, so a collision loses it until
   step 5.
4. **`GLOBAL`** (router), first with sending to peers only.
   → verify: four 44net nodes all get it; a radio-only origin reaches them through a gateway;
   no copy is offered to a radio from 44net.
   **Built 2026-12-22.** `global.sh ip` and `global.sh rf` in the harness pass, and dtnd needed no
   change. Only the originator sends a `GLOBAL` bundle by radio; otherwise a station that lost 44net would
   transmit every one it holds. In a simulated network of 200 stations a bundle reached 94% of them on
   average, so until step 5 some stations of a large network miss some bundles. A router restart sends
   the 3 copies again, and duplicates are ignored.
5. **Lists and requests** (router).
   → verify: the receiver from step 3 asks for and gets the bundle it missed; a 44net node
   started late catches up on `GLOBAL`.
   **Built 2026-12-22.** `catch_up.sh ip` and `catch_up.sh rf` in the harness pass, and dtnd needed no
   change. By radio a station asks only when its operator does; it then requests the listed bundles meant
   for it. Only a station whose key is on record is answered, and a bundle is given out only inside its
   area. Requests are answered in one hop: a station neither on 44net nor heard directly gets the list
   but not the bundles. Until step 7 the operator's query is made with a command-line tool.
5a. **Key rules** (router, CLA, dtn7-rs fork if needed). Comes before step 6, which depends on it.
   → verify: a new originator's bundle is refused with "key needed", then accepted once its key has
   arrived; a wrong key is refused at the first relay and causes no further traffic; a bad signature met
   later reaches the recipient flagged; a key change signed by the old key is accepted, and another is
   refused, including after 24 hours of silence; two endorsements by different licensees are accepted, and
   two by one licensee are refused; a replayed record changes nothing.
   **Built 2026-12-22.** `keys.sh ip` and `keys.sh rf` in the harness pass; replay, stolen keys and the
   spread of endorsements have unit tests. Age plays no part in accepting a key, so 24 hours of silence needs
   no test of its own. The fork had to change: dtnd now tells the router why a 44net transfer was refused.
   A key change announced by radio was left for step 7 and is built.
6. **Group definitions** (router).
   → verify: a change by anyone but the proponent is refused; one after a valid key change is accepted.
   **Built 2026-12-22.** `groups.sh` in the harness passes; the rest has unit tests. A small program
   (`group_def`) makes and lists definitions until step 7.
7. **Operator and reader interface** (new program).
   → verify: only the station's operator can originate; anyone can read area, group and `GLOBAL` bundles,
   and nobody else a bundle for a single station.
   **Built 2026-12-22** as `hgd-web`, in the router's repository. `web.sh` in the harness passes: mail, writing to
   stations, areas and groups, refusals, asking another station for its list, and group definitions. Also built:
   the key change by radio, `keys.sh rf_change`. `web_remote.sh` covers the login over HTTPS. dtnd's own port is
   closed in the fork (section 7). Key changes and endorsements themselves are still made with command-line tools.
8. **Several stations, or several grids** (design first; requested 2026-12-22). A bundle has one
   destination address, so neither case below is covered. Decide whether and how to cover each, then
   build what is chosen.
   - **Several stations in one grid.** One bundle per station repeats the whole route for each, HF
     hops included. A group address needs only one copy, but every station must have joined beforehand.
     Option: one bundle to the area, with a list of callsigns signed by the originator. To settle:
     where the list goes, since Block 193 signs only the primary block and the payload; whether
     stations not listed keep the bundle; whether each listed station reports delivery; and whether
     the area transmission still needs a purpose mark.
   - **One station that may be in any of several grids.** The router uses the station's newest location
     report, or else the one grid in Block 192. Options: try the grids in turn, with one copy; send a
     copy to each, which costs more airtime; or hold the bundle where the station can ask for it
     (step 5). To settle: when to give up on a grid, what happens to the other copies once one is
     delivered, and how a new location report overrides the list.
   → verify: for what is built, count the copies on each radio hop against one bundle per station or grid.
9. **Permanent record of what the station originated** (requested 2026-12-23). An originating station keeps every
   bundle it originated for good. dtnd deletes its copy once another station has taken the bundle.
   - The router writes the bundle, with its signature, to its own disk before the first transfer, and
     never deletes it. If it cannot write, it holds the bundle.
   - Messages, group definitions and key records are kept. Gossip, lists and requests, which the router sends by
     itself and often, are not (decided 2026-12-23).
   - Sending a recorded bundle again is left out of the first version (decided 2026-12-23).
   → verify: after the bundle is delivered, and after a restart, the record holds it and its signature
   checks out; when the record cannot be written, nothing leaves the station.
   **Built 2026-12-23** in the router (its plan, decision 41). `originated.sh` in the harness passes.
10. **Signed transfers on 44net** (router). See the section of that name.

One gap in dtnd is known: after a restart it hands stored bundles to applications again only for
single-station addresses, so a group bundle not yet fetched would be missed. Fixing that means
recording which group bundles were fetched, in the dtn7-rs fork. Otherwise steps 1–6 appear to
need no change to dtnd; step 1 did not. Steps 1–3 make "ALL"
usable; 4 and 5 make "GLOBAL" reliable; 6 to 8 can wait.

## Signed transfers on 44net (built 2026-12-23)

Drafted 2026-12-23, as step 10. It closes the three gaps listed under "TLS on 44net connections" below, and
encrypts nothing, so it may run over any link.

**The spec already asked for this.** §2.4 item 2 had the sending station sign each transfer "over RF or IP", and §7.1 has
the receiver answer either with a signed `CLA_PERSIST_ACK`. Before step 10 only the radio side was built. On 44net the router
gives up its copy when dtnd reports success, and that rests on TCPCL's unsigned acknowledgment.

### Design

It needs no change to dtnd or the CLA. dtnd already puts blocks that the router chooses into each copy it
sends, and shows the router every received bundle whole.

1. **The sender signs each copy** in a new extension block, 194: its callsign and an Ed25519 signature over the receiver's
   callsign, the primary block, the payload, and the contents of Blocks 192 and 193. That is more than by radio,
   where the signature covers the primary block's hash and Block 192: on an IP path somebody could change the
   payload or pass the copy on to another station. Each hop replaces the block.
2. **The receiver checks it** when dtnd asks whether to accept the bundle:

   | Block 194 | Answer |
   |---|---|
   | Good under the pinned key of the station in the Previous Node block | checked further as now |
   | That station has no pinned key | refused, key needed |
   | Bad under the pinned key | refused, wrong key |
   | Missing, or naming another station than the Previous Node block | refused for good |

   Two kinds of bundle need none: those to the station's own `hgd-gossip`, whose records are signed by
   themselves, and those that came by radio, whose transfer was checked already. The router knows the latter by a
   digest it keeps when it accepts a transfer by radio.
3. **Acknowledgments only on request** (decided 2026-12-23), to limit traffic. The originator marks the bundle, with the
   flag "acknowledgment by application requested" of RFC 9171 in the primary block, which it signs, so no relay can
   change it. dtnd does not use that flag. For a marked bundle the receiver sends the signed `CLA_PERSIST_ACK` used by radio,
   in a new gossip frame `ACKS` to the sender's `hgd-gossip`; also for a bundle it already has. It goes back one hop,
   over 44net only. Delivery reports, which go all the way back, are a separate request and stay as they are. By
   radio every transfer is acknowledged, as now.
4. **For a marked bundle the sender keeps its copy** until it has both dtnd's report of success and the signed acknowledgment. If that is not there
   after 60 s, the transfer counts as failed, and the router chooses again. A second copy that arrives does no harm:
   dtnd ignores a bundle it already knows. After a restart of the router the bundle is sent again.
5. **No acknowledgment is needed** where the sender keeps its copy anyway: `GLOBAL` bundles, and the copies
   that the first station in an area sends to the others.
6. **Key errors also for relayed bundles.** After "key needed" the sender sends its gossip record, and after "wrong
   key" its key change if it has made one, and then the bundle again. Now it does this only for its own bundles.
   If a relayed bundle is still refused, it goes to another station.
7. **By radio** nothing changes, except that a Block 194 left from a 44net hop is emptied first. It would cost
   about 90 bytes, or 2.4 s with DATAC3.

### What stays open

- An unmarked bundle can still be lost to an impostor at a station's address, or on the path: the sender gives up
  its copy on TCPCL's unsigned acknowledgment. The originator has its permanent copy, but does not learn of the loss.
- Anyone on the path can read bundles, as by radio.
- Refusals are not signed. Someone on the path can fake one, and a faked "wrong key" stops the station from sending
  that bundle for 6 h. Someone in that place can also simply cut the connection.
- A station that does not acknowledge is treated like one that cannot be reached: nothing goes to its address over 44net
  for 15 min, marked or not. If it does take bundles but cannot connect back, and is the only way, it gets each
  marked bundle again about every 15 min until that expires.
- The acknowledgment needs a connection back to the sender. If its address is unknown or it cannot be
  reached, the bundle goes out again after 60 s, perhaps to another station.
- The Bundle Age block is not covered. It matters only for originators without a clock.

### Cost

For a marked bundle, one more small bundle for each hop on 44net, and about a second before the sender gives up its copy,
since the router looks for gossip twice a second. Every station must have this at the same time: one without
it would be refused for good. Nothing is deployed yet.

### Build order

1. **Block 194** made and checked (router), with points 6 and 7. The harness scripts that hand bundles straight to
   dtnd sign them with a small program, `hand_over`.
   → verify: refused are a changed payload, a changed Block 192, a copy meant for another station, one without the block, and a
   station's own bundle that it claims to relay under an unknown callsign; bundles still pass from 44net to radio and back.
   **Built 2026-12-23** (the router's plan, decision 42). `transfers.sh` in the harness passes.
2. **Acknowledgments on request** (router), with a checkbox in `hgd-web`.
   → verify: an impostor at a station's address accepts a marked bundle, and the sender keeps it and sends it
   elsewhere; a lost acknowledgment leads to one delivery, not two; a kill on either side loses nothing; an
   unmarked bundle causes no acknowledgment.
   **Built 2026-12-23** (the router's plan, decision 43). `acks.sh plain`, `acks.sh lost` and `acks.sh impostor` pass.
3. **All scenarios** again, and the spec text (§2.4, §3, §4, §6, §7.1).

## TLS on 44net connections (set aside; nothing built)

**Set aside 2026-12-23,** at least until there is a rule that identifies wireline IP links. TLS is to be used only
on wireline Internet links that the user has identified, since it encrypts and dtnd cannot see whether an IP path
crosses an amateur radio link. TCPCL on 44net stays without TLS. What follows is kept for that time.

Every bundle carries its originator's signature (Block 193), so its source and content stay protected. Without TLS,
these stay open on 44net:

- An unknown station can claim to relay a bundle it wrote itself, and so avoid the check at the first relay. The
  recipient still sees it flagged as unverified.
- Someone who controls the path or a station's address can accept a bundle in that station's place, and the
  sender gives up its copy. The record of step 9 keeps the originator's.
- Block 192 can be changed on the way, since Block 193 does not cover it.

By radio, signed transfers and acknowledgments close all three (spec §7.1). The section above plans the same for 44net.

Requested 2026-12-22, to follow step 3: TCPCLv4 with TLS for all connections over 44net. Drafted
2026-12-23.

**What it is for.** Over 44net a station can still claim to relay a bundle that it wrote itself, because
the Previous Node block is believed as it stands (spec §2.5). TLS lets each end prove which station it
is. It also hides traffic from others on the path, though area, group and `GLOBAL` bundles are public anyway.
Publishing public keys in DNS does not depend on it.

### What the code does now

- dtnd speaks TCPCLv4 (RFC 9174), but its contact header never sets `CAN_TLS`, and it ignores the peer's.
- dtnd takes the peer's node ID from `SESS_INIT` unchecked. It does not compare it with the station it meant
  to reach, so an impostor at a known address can accept a bundle, and the sender gives up its copy.
- When dtnd asks the router whether to accept a bundle (`RequestBundleCheck`), it sends the bundle only,
  not which link or neighbor it came from. The router reads the Previous Node block.
- There is no time limit on the contact header and `SESS_INIT`. RFC 9174 §4.1 recommends at most a minute
  for the contact header.

So TLS in dtnd alone would prove nothing to the router. The two must exchange more.

### Design

1. **Certificates come from the station key.** The router makes a separate TLS key and a certificate for it,
   signed with the station's Ed25519 key (`node.key`) and naming the station (`dtn://w6xyz-1/`) as RFC 9174
   §4.4.2 asks. It is valid for 30 days and renewed after 15. The station key never leaves the router. The station also
   sends a certificate for the station key itself, so that a peer that lacks the key can read it.
2. **dtnd checks the proof, the router judges the key.** dtnd requires TLS 1.3 and a certificate from both ends,
   and checks that the chain holds and that the node ID in `SESS_INIT` is the one in the certificate. It
   keeps no list of trusted stations. With each `RequestBundleCheck` it sends the link's name (`tcp`, or the
   radio adapter), the proven node ID and the station key.
3. **Receiving over 44net,** the router compares that key with the one it has pinned:

   | Key of the neighbor | Bundles to `hgd-gossip` at this station | All others |
   |---|---|---|
   | Same as the pinned one | accepted | checked as now, if the Previous Node block names the neighbor; else refused for good |
   | None pinned | accepted | refused, key needed |
   | Different | accepted | refused, wrong key |

   Gossip gets through because it carries the keys and key changes, each with its own signature.
   A key is pinned only by a gossip record or `ROUTE_ADV`, as now, not by a TLS connection.
4. **Sending over 44net,** the router names the pinned key of the next station along with its address. dtnd
   compares it before it sends, and reports a mismatch as a failed transfer. The sender keeps the bundle.
5. **After "key needed"** the sender sends its gossip record and then the bundle again. It does this now only for
   bundles of its own; it must do so for those it relays too, rather than count the link as failed.
6. **Time limits:** 60 s for the contact header, and the same for the handshake with `SESS_INIT`.

New in the fork: `rustls`, which `hgd-routerd` already uses, with `tokio-rustls` and a certificate parser.
New in the router: a certificate generator. Upstream dtn7-rs could use the TLS part, which RFC 9174 §7.11 makes
mandatory to implement, but probably with ordinary certificate authorities rather than point 2.

**Compared with RFC 9174.** It has each end check certificates up to a trusted authority (§4.4.4.1). Here each
station is its own authority, trusted once its key is pinned. Before that the connection is encrypted but
the peer is unproven, which the RFC permits though it puts such use out of its scope (§7.12.1). A station with a certificate
from an ordinary authority only could not connect.

### To decide if this is taken up again

1. **Trust in pinned keys, or a certificate authority?** Recommended: pinned keys, as above. An authority for
   callsigns would have to be run by somebody, and the keys already have rules (section 5a).
2. **Require TLS, or use it when both ends can?** Recommended: require it, with a setting to turn it off for tests.
   If it is optional, someone on the path can turn it off unnoticed (RFC 9174 §7.4). Nothing is deployed, so no
   older station would be cut off.
3. **44net carried on amateur frequencies.** §97.113(a)(4) forbids "messages encoded for the purpose of
   obscuring their meaning". Whether TLS used to prove identity falls under that is a legal question,
   not settled here. dtnd cannot tell whether a path includes such a link; at best the operator knows of their own.
   - **a. Leave such links out for now** (recommended). The operator must not route TLS connections over them.
     No station has such a link in the code yet: 44net is the only non-HF link.
   - **b. Sign each transfer instead,** as is done by radio (spec §7.1), without TLS. It proves the
     previous node and hides nothing. This is now planned (see above).
   - **c. TLS that signs but does not encrypt** (RFC 9150). Its text says that it lacks IETF consensus.
     `rustls` cannot do it: the suite needs a 32-byte IV, and `rustls` fixes 12. OpenSSL can, from version
     3.4, so dtnd would need OpenSSL instead.

### Build order

1. **dtnd:** TLS, the node ID check and the time limits.
   → verify: two dtnds exchange a bundle, and its text is not in a packet capture; refused are a peer without
   TLS, one whose `CAN_TLS` flag is cleared on the way, one without a certificate, and one whose node ID differs.
2. **Router and dtnd:** certificates, the longer `RequestBundleCheck`, and the table in point 3.
   → verify: a station that claims to relay its own bundle is refused, and so is one under a false
   callsign; two stations new to each other exchange gossip and then bundles; a key change still gets through.
3. **Sending:** the expected key of the next hop, and point 5.
   → verify: an impostor at a station's address gets no bundle, and the sender still holds it.
4. **All scenarios** again with TLS required, and the spec text (§2.5, §4, §6).

### Keys in DNS

The request made TLS a prerequisite to using 44net DNS as an escrow for callsign-associated private BPSec keys.
The overview now has public keys there, only to corroborate a key, which does not need TLS.

Provisos for the keys in DNS:

- **DNSSEC validation is critical.** Because DNS is the trust anchor proving ARDC verified the callsign,
  receiving nodes should validate DNSSEC signatures on `ampr.org` responses (or query a local
  DNSSEC-validating resolver) so an attacker cannot spoof DNS replies.
- **Caching for intermittent RF/44Net operation.** Cache verified `(callsign, public_key, TTL)` tuples
  locally on each GeoNet node so connections still succeed if DNS is temporarily unreachable, honoring
  DNS TTLs for key rotation.
- **Handling multi-node operators.** An amateur often runs more than one node (for example, a home gateway
  and a portable field node). Allow operators to publish multiple keys or host-prefixed records (such as
  `node1.<callsign>.ampr.org` and `node2.<callsign>.ampr.org`) so they do not have to copy a single
  private key across multiple machines.

`Key_Management_Guidance.md` has guidance on the record format, rotation, revocation and offline rules,
with a list of points to settle.

## Decisions (2026-12-22)

1. **The first station in an area also sends copies over 44net** to other online stations there.
   It costs no airtime and reaches stations that cannot hear the first one. The overview mentions
   only the radio transmission.
2. **The originator marks a message to "ALL" or a group as emergency, bulletin or telemetry,** at the
   end of its address. Stations transmit it by radio only if it is marked, its signature checks out
   under a known key, and its originator is not blocked. Others go by 44net only. This is a
   reading of the rule text, not legal advice.
3. **If no station inside the area is known,** the bundle is held for 60 minutes. Then the closest
   station transmits it if it is within 400 km, the spec's existing limit for direct contact.
4. **Only the station a bundle is addressed to may list and get it.** Area, group and `GLOBAL`
   bundles are open to anyone.
5. **Only a station's own operator originates through it** in the first version. The station signs
   what it sends, so its licensee answers for it.
