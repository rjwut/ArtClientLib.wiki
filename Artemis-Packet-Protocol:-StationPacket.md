[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > StationPacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x05``?, _direction:_ in

Provides an update on the status of space stations. Note: Currently, the Artemis 1.7 API code indicates that this packet can contain updates for multiple stations, yet provides only one object ID. This cannot be right; either the object ID is actually encoded in one of the unknown fields for each station, or this packet can only contain data for one station.

# Payload

## Object type (byte)
Always ``0x05`` (station).

## Object ID (int)
A unique identifier assigned to the station.

## Bit field (2 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. Z position
2. Y position
3. X position
4. unknown
5. unknown
6. Aft shields
7. Fore shields
8. Name

Byte 2:
1. unused
2. unused
3. unknown
4. unknown
5. unknown
6. unknown
7. unknown
8. unknown

## Station data (array)
Station data is read until a null is encountered when reading in a new station or the end of the packet is reached. For each station, data is read in the following order, including only those fields whose corresponding bit flags are set to 1:

1. Name (bit 1.8, string)
2. Fore shields (bit 1.7, float)
3. Aft shields (bit 1.6, float): Note that stations only have one shield, so the fore shields field is used for this and the aft shields are always 0.
4. Unknown (bit 1.5, int)
5. Unknown (bit 1.4, int)
6. X position (bit 1.3, float)
7. Y position (bit 1.2, float)
8. Z position (bit 1.1, float)
9. Unknown (bit 2.8, int)
10. Unknown (bit 2.7, int)
11. Unknown (bit 2.6, int)
12. Unknown (bit 2.5, int)
13. Unknown (bit 2.4, byte)
14. Unknown (bit 2.3, byte)