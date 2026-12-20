# HF DTN messaging network for station operators

### What it is

HF DTN is a store-and-forward network for HF radio. Each station keeps outgoing messages in a queue. It hands each message to another station when that station can be heard and the path is usable. Each station passes messages along toward where they're going. No station needs the internet, and no fixed path has to be open end to end. Internet links are optional shortcuts that speed things up. The network doesn't depend on them.

Operators who have handled traffic in the U.S. National Traffic System (NTS) will recognize the centeral operating principals:

- Stations announce what traffic they hold.
- Other stations offer to accept and forward or deliver the traffic.
- Once a message is passed to another station, that station takes custody of the message going forward.
- Delivery receipts back to the originating station are available as an option.

HF DTN software replaces Net Control and the daily net schedule. Forwarding happens when two stations can hear each other, not at fixed net times.

### What are the benefits

1. **No center to lose.** The DTN has no central server or static routes.  Internet connectivity is optional.  Single points of failure are avoided.
2. **Region addressing.** A message can go to a grid square rather than a callsign, and any station there can deliver it,  forward it, or act on it if appropriate. 
3. **Robust against fades, interference, link failures.** Messages can be transmitted in redundant blocks ("erasure coding") using Mercury's RaptorQ carousel as well as ARQ. A single transmission can be made reliably to every station that hears it, instead of each user retrieving the item over a separate ARQ link.
4. **Authenticated traffic.** Messages and delivery receipts may carry callsign-tied signatures, so a forged receipt can't purge traffic. 
5. **Open stack, more platforms.** The DTN design uses open modems (ARDOP, FreeDV, Mercury) and runs on Linux, macOS and Raspberry Pi. Station operators are free to use the technologies they choose.
6. **No operator organization or account required.** Logins or account administration is not necessary.  Only an open key registry is needed to support authentication.
7. **Unattended operation is designed in.** The automatic-control subband rules, the scan schedules and the station roles are all part of the design. That suits battery-powered portable stations, which wake on a schedule.

### Setting up a station

- An operator needs an HF radio under CAT control, a computer running the modem and message software, and accurate time from GPS or NTP. Accurate time lets stations scan agreed calling frequencies at the same moment.

- Unattended operation is be supported in accordance with local automatic-control regulations. 

- In contrast to Reticulum, message contents are not encrypted. They can, however, be signed for authentication and message integrity with a key tied to the operator's callsign. 

### Sending a message

- The originator composes the message in a browser, file editor, or terminal interface. Radiogram templates, CAP alerts, telemetry and compressed images in standard formats can be supported.
- The originator addresses it to either one or more **stations**, by callsign, or to stations in a **region**, by grid square. Any station in that grid can accept and deliver it.

- Routing and reliabity are automatically managed, not manual.  Messages are forwarded to other nodes based on whether they're geographically closer to the destination, and whether they have stronger connectivity to (or toward) the destination..

- ### Receiving

- Messages addressed to a station arrive whenever another station transmits them. The operator doesn't schedule a session to collect them.
- A delivery receipt back to the sender is optional.

### Station function by station type (#3)

| Station type | How it works                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Hub          | Runs unattended around the clock on a regular frequency scan schedule. Has large storage, multiple connection paths.  Announces its availability schedule through messages it sends to any station it hears from.                                                                                                                                                                                                                                                           |
| Gateway      | A hub with an internet or 44net link. It advertises that link only while that link is available. Losing the internet changes routing capaciity claims, not configuration.                                                                                                                                                                                                                                                                                                   |
| Peer         | Typically intermittent operation, tunes based on received hub schedules or local configuration, calls a hub, or a peer when heard, to request remote station's traffic list, connectivity claims, and channel scan schedule. Sends local traffic list and connectivity claims.  Receives messsages sent by remote station, and sends pending messages based on best available connectivity route.  Displays, delivers received messages or adds them to local traffic list. |

## How this compares with Winlink

Winlink  is controlled by a foundation with strong government ties.  HF-DTN requires no central management structure.

Winlink routing is static and table-driven and thus subject to disruption.  HF-DTN routing is dynamic and automatically adaptive to changing conditions.

Winlink is tied closely to the Windows operating system.  HF-DTN is open-source by design and offers equal support to all major operating systems and technical environments, while preserving flexibility for the future.
