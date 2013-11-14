[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > WhaleUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x10``?, _direction:_ in

Provides status updates for space whales. Note that currently this class does not exist; the API uses the GenericUpdatePacket class to parse this data. However, whales are different enough from other generic objects that they should really have their own class.

# Payload
## Object type (byte)

Always ``0x10`` (whale).

## Object ID (int)

A unique identifier assigned to this whale.

## Bit field (2 bytes)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. unused?
2. unused?
3. unused?
4. unknown
5. unknown
6. unknown
7. unknown
8. Bearing

Byte 2:

1. unknown
2. unknown
3. Z position
4. Y position
5. X position
6. unknown
7. unknown
8. Name

## Name (bit 2.8, string)

## Unknown (bit 2.7, int)

## Unknown (bit 2.6, int)

## X position (bit 2.5, float)

## Y position (bit 2.4, float)

## Z position (bit 2.3, float)

## Unknown (bit 2.2, int)

## Unknown (bit 2.1, int)

## Bearing (bit 1.8, float)

## Unknown (bit 1.7, int)

## Unknown (bit 1.6, int)

## Unknown (bit 1.5, int)

## Unknown (bit 1.4, int)