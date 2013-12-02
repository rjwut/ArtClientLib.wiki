[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > StationPacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x05``?, _direction:_ in

Provides an update on the status of space stations.

# Payload
The payload consists of an array of station entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is ``0x00``. The fields for each station entry are in the following order:

## Object type (byte)
Always ``0x05`` (station).

## Object ID (int)
A unique identifier assigned to the station.

## Bit field (2 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)

## Fore shields (bit 1.2, float)

## Aft shields (bit 1.3, float)
Note that stations only have one shield, so the fore shields field is used for this and the aft shields are always 0.

## Unknown (bit 1.4, int)

## Unknown (bit 1.5, int)

## X position (bit 1.6, float)

## Y position (bit 1.7, float)

## Z position (bit 1.8, float)

## Unknown (bit 2.1, int)

## Unknown (bit 2.2, int)

## Unknown (bit 2.3, int)

## Unknown (bit 2.4, int)

## Unknown (bit 2.5, byte)

## Unknown (bit 2.6, byte)