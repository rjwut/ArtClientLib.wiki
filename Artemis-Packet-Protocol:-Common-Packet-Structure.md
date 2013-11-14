[[Home]] > [[Artemis Packet Protocol]] > Common Packet Structure

Artemis packets contain the following parts in order:

## Header (int)
The first four bytes constitute a header which identifies the packet as an Artemis packet. These four bytes should always be ``0xdeadbeef``.

## Packet length (int)
Gives the total length of the packet in bytes.

## Packet mode (int)
Unsure what this is for at this time; referred to as packet mode in Artemis 1.7 API, with the only possible values being 1 and 2.

## Unknown (int)
The Artemis 1.7 API asserts that this int is always 0. It is unknown at this time what it's for.

## Flags (int)
This is supposedly a bit field, although it's not certain what exactly is stored here.

## Packet type (int)
This value identifies the type of this packet. Different packet types communicate different information in their payloads. See: [[Packet Types|Artemis Packet Protocol: Packet Types]]

## Payload (compound)
The remaining bytes in the packet contain the payload. Its format will vary depending on the [[packet type|Artemis Packet Protocol: Packet Types]].