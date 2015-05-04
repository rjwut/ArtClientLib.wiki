[[Home]] > Artemis Packet Protocol

The goal for this section is to completely document the packet protocol used in Artemis. This documentation is being built gradually as the protocol is discovered, and thus should not be considered complete or totally accurate. Contributions to this documentation are welcome.

Because ArtClientLib is written in Java, hexadecimal values in this documentation are written using the same convention as the Java language (big-endian, prefixed with `0x`). However, multi-byte values in Artemis packets are little-endian. Hence, the byte sequence `ef be ad de` corresponds to the Java value `0xdeadbeef`.

* [[Data types|Artemis Packet Protocol: Data Types]]
* [[Enumerations|Artemis Packet Protocol: Enumerations]]
* [[Common packet structure|Artemis Packet Protocol: Common Packet Structure]]
* [[Packet types|Artemis Packet Protocol: Packet Types]]
* [[Game events|Artemis Packet Protocol: Game Events]]