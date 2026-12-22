<style>
</style>

# Amateur Radio "GeoNet" Project Overview

Its objective is a global amateur radio infrastructure for automatically delivering text and binary files (“bundles”) from originators to destinations defined as individual amateur radio stations or to any or all stations in specified geographic areas.  The underlying architecture is delay tolerant networking (DTN) as implemented in Bundle Protocol v7.  GeoNet is the network; HGD-DTN is its routing protocol. 

The purpose of GeoNet is to provide an open world-wide infrastructure for bundle transmission and exchange for use in emergency communications, data acquisition and telemetry, and general amateur radio communication.  The design goals are to mitigate against Internet failure while minimizing radio spectrum congestion, and to avoid single points of failure or external control.

The infrastructure utilizes two transport planes: an over-the-air (OTA) relay network of amateur radio links on high frequency (HF), VHF/UHF, and microwave (AREDN) links, and a backplane of TCPCL connections using the 44Net internet address space.  Bundles will be transferred over 44net when possible, but when 44net connectivity is not available, forwarding will be done over HF using a modern open-source modem such as Mercury.

Routing is geographic, with bundles forwarded at each stage to the available recipient geographically closest to the target area’s center.  Endpoints within the target area may be specified by amateur radio callsigns or group names.  Geographic routing will be based on Maidenhead grid designators.  A target area is specified as a four- or six-character designator, or as “GLOBAL” for global distribution.  Individual nodes will publish their location as a six-character Maidenhead designator.

The group name “ALL” addresses every station in the target area.  A single copy of the bundle is forwarded to the area, where the first station to receive it transmits it once by radio to all stations in range and sends copies over 44net to other stations in the area.  Stations that receive a copy keep it but do not repeat it.  Because these radio transmissions are not acknowledged, delivery to every station is not guaranteed; a station that missed one may request the bundle later.  To comply with amateur radio rules on one-way transmissions, only emergency communications, telemetry and information bulletins for amateurs are sent to “ALL” or to other groups by radio; other bundles to them travel over 44net only.

Other group names may be proposed by any originator in a signed bundle that defines the group.  A group is identified by its proponent’s callsign and its name together, as in “W6XYZ/SKYWARN”, so groups with the same name but different proponents are separate.  Nodes accept changes to a group’s definition only from its proponent.

Bundles with a location of “GLOBAL” are distributed only over 44net, where each station passes them to its peers and ignores duplicates.  A station without 44net connectivity may send a “GLOBAL” bundle over radio, as a single copy, only toward a station that has 44net connectivity.  “GLOBAL” bundles are never sent from 44net out to radio, except to a station that requests one.

Endpoints will expose a user interface locally to the operator and on 44net that allows the manual origination of outbound bundles, along with a listing and retrieval mechanism for messages or files received.  HF-capable endpoints will also respond to a query including a callsign and / or location designator with a list of bundles received that match those constraints, and to requests for such bundles.

Bundles may be originated only by licensed amateurs.  Implementations may enforce this by accepting originations over IP only from 44net addresses.  Bundles that arrive by radio are presumed to come from a licensed operator.  Read access over IP may be open to any Internet user. 

In compliance with amateur radio regulations, bundles will not be encrypted to obscure their contents, but may be encoded per published standards such as Base64 and CBOR. Bundles will be digitally signed by the originating station to assure accountability for regulatory compliance for all information transmitted over amateur radio links.

Although there is to be no central authority controlling use, reference documents providing directory information such as locations for individual callsigns, public keys for callsigns, and descriptions of recipient groups associated with group names may be published and updated over the system as signed bundles for aggregation and reference by nodes.  Node operators will have discretion over which sources are treated as authoritative for such directory information, except that changes to a group’s definition are accepted only from its proponent.


