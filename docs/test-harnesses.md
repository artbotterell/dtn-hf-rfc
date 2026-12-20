# Test harnesses for DTN evaluation

Mercury's own test backends (`-x fifo`, `sock`, `shm`, `null`) and its channel simulator (codec2 `ch`, in-tree Watterson, or external `pathsim`) cover the modem transport layer. The harnesses below are needed beyond that layer to produce the evaluation metrics in §6 of the RFC.

## 1. Traffic generator and delivery recorder

Injects bundles into dtn7-rs on a schedule (IDs, sizes, priorities) and records their arrival at the far end.

- **Measures:** delivery ratio and end-to-end latency distribution.
- **Note:** cross-node latency in Phases 2–3 requires synchronized clocks (NTP or GPS).

## 2. Airtime and overhead accounting

Instrumentation in the adapter: payload bytes versus bytes handed to Mercury, and key-down time from the PTT ON / PTT OFF events on port 8300.

- **Measures:** airtime per delivered payload byte; overhead fraction by message size.
- **Baseline runner:** pushes the same message set through Reticulum-over-Mercury and Winlink, logged the same way. Whether Winlink can run over Mercury, or needs VARA or ARDOP for a fair comparison, is not yet established.

## 3. Mock Mercury and mock rig (fault injection)

- A fake Mercury control/data server on ports 8300, 8301 and 8100 that can inject BUSY, connection drops, and stuck PTT without a modem.
- A fake CAT endpoint (rigctld dummy rig or a scripted stub) that can report an out-of-segment VFO or the wrong mode.
- An observer that records whether PTT was actually asserted.

- **Measures:** interlock behavior under each fault listed in §6, including adapter termination mid-transmission.

## 4. Outage and contact-plan scheduler

Opens and closes links over hours to days (stopping the channel bridge, or setting its gain to zero), and restarts dtnd and the adapter mid-run to confirm that stored bundles survive.

- **Measures:** behavior across propagation outages.
- **Note:** bundle lifetimes run on wall-clock time, so these runs cannot be accelerated.

## 5. Multi-node topology (Phase 3)

- IP and VHF segments can run under the CORE network emulator, which dtn7-rs has been tested with.
- Mercury's channel simulator, as documented, bridges two instances. A shared HF channel with three or more stations, where collisions and hidden stations matter for broadcast mode, needs a mixing channel that does not appear to exist in the Mercury tree.

## 6. Log collection and analysis

Merges timestamped event logs from dtnd, the adapter and Mercury, together with channel seeds and settings, into the reproducible test data and analysis report listed under Deliverables in §6.

## Phase mapping

| Harness | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| 1. Traffic generator / recorder | ✓ | ✓ | ✓ |
| 2. Airtime and overhead accounting | ✓ | ✓ | ✓ |
| 3. Mock Mercury / mock rig | ✓ | | |
| 4. Outage scheduler | ✓ | ✓ | ✓ |
| 5. Multi-node topology | | | ✓ |
| 6. Log collection and analysis | ✓ | ✓ | ✓ |
