We currently are on way of developing a AODV protocol for the Locha Mesh network.

# Before starting.

You need first to learn the concepts of the IPv6 and 6LoWPAN protocol as AODV and Locha Mesh make intensive use of them. Here are some documents you can use to learn:

- [RFC 6775 - Neighbor Discovery Optimization for IPv6 over Low-Power Wireless Personal Area Networks (6LoWPANs)](https://tools.ietf.org/html/rfc6775).
- [RFC 4861 - Neighbor Discovery for IP version 6 (IPv6)](https://tools.ietf.org/html/rfc4861).
- [Ad hoc On-Demand Distance Vector (AODV) Routing][rfc3561].

# Introduction.

To find routes we use the AODV routing protocol, this is an RFC standard ([RFC 3561][rfc3561]), however we made some changes to make it work with IPv6.

[rfc3561]: https://tools.ietf.org/html/rfc3561