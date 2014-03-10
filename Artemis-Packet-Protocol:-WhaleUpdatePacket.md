[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > WhaleUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x0f``, _direction:_ in

Provides status updates for space whales. Note that this class only exists in the latest development version; ArtClientLib 2.0.0 beta and earlier uses the GenericUpdatePacket class to parse this data. The change was made due to the whale packet format being very different from other generic objects.

# Payload
## Object type (byte)

Always ``0x0f`` (whale).

## Object ID (int)

A unique identifier assigned to this whale.

## Bit field (2 bytes)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)
Always "WHALE" in non-custom missions.

## Unknown (bit 1.2, int)

## Unknown (bit 1.3, int)

## X position (bit 1.4, float)

## Y position (bit 1.5, float)

## Z position (bit 1.6, float)

## Pitch (bit 1.7, float)

## Roll (bit 1.8, float)

## Heading (bit 2.1, float)

## Unknown (bit 2.2, int)

## Unknown (bit 2.3, float)
Values range from 0 to 1.

## Unknown (bit 2.4, float)
Values range up to 1 (lowest value seen so far is approx 0.855, minimum _might_ be 0).

## Unknown (bit 2.5, float)
Values range unknown, minimum seen is approx 0.5, maximum seen is approx 1.36.