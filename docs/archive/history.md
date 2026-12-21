# From the Interplanetary Internet to the Ionosphere

## The dream of a network between worlds

In 1998, a small group at NASA's Jet Propulsion Laboratory began asking a question that sounded like science fiction: what would the Internet look like if it reached Mars? Vint Cerf, co-designer of TCP/IP, joined Adrian Hooke, Scott Burleigh and colleagues at JPL to sketch an Interplanetary Network (IPN). It was to be a solar-system-scale extension of the network Cerf had helped build on Earth, with DARPA and NASA supporting the research.

Their obstacle was physics. Depending on where the planets sit in their orbits, light takes roughly three to twenty-two minutes to cross between Earth and Mars. A TCP handshake that finishes in milliseconds across a continent would take most of an hour between planets. It would fail anyway, because the planets themselves cut conversations off. A rover turns away from Earth as Mars rotates. An orbiter slips behind its planet. The Sun moves between sender and receiver. The Internet assumes a continuous path from end to end. Deep space offers only brief windows of contact, set by orbital mechanics and separated by long silences.

## The letter instead of the conversation

The IPN answer was to give up the live conversation in favor of the letter. A node would not hold a session open between two endpoints. It would accept a complete, self-describing message, keep it safe, and pass it on when the next link opened. Mail once crossed oceans the same way, waiting in port for the next sailing. The network no longer needed every link up at once. It needed only that each hop eventually come up.

## From the planets back to Earth

Kevin Fall, then at Intel Research Berkeley, saw that the interplanetary problem was not unique to space. Many places shared the traits of deep space:

- soldiers in the field
- sensors in remote wilderness
- buses carrying data between rural villages
- underwater acoustic links
- disaster zones with broken infrastructure

All of them had intermittent connectivity, long or unpredictable delays, lopsided data rates and high error rates. Fall's 2003 paper, "A Delay-Tolerant Network Architecture for Challenged Internets," recast the IPN as a general architecture, and DARPA's Disruption Tolerant Networking program funded its development on Earth. The Interplanetary Network became Delay-Tolerant Networking.

## The bundle

The IETF published the DTN architecture as RFC 4838 and the Bundle Protocol as RFC 5050, both in 2007. The current version, BPv7, was standardized as RFC 9171 in 2022. A bundle carries everything it needs to find its way. Intermediate nodes hold it in persistent storage across outages, and it crosses whatever transports lie in its path through "convergence layers" that adapt it to each one. RFC 5050 let a node formally take custody, accepting responsibility for onward delivery. BPv7 moved custody transfer out of the core protocol into a separate extension.

## Back to space, and onto the air

In 2008, NASA's Deep Impact spacecraft, millions of miles from Earth on its EPOXI extended mission, served as a DTN router in the Deep Impact Network Experiment. That was an early deep-space test of the protocol. DTN has since operated aboard the International Space Station, and NASA treats it as a foundation for lunar and Mars communications.

The ionosphere stages its own version of that planetary drama. HF paths open and close with the Sun, the gray line and the solar cycle, so an HF station lives a small version of what the IPN designers faced: contacts that come and go on schedules set by nature. Bringing DTN to amateur HF closes a circle. An architecture conceived for interplanetary distances returns to the radio art from which long-distance networking first grew.
