[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngPlayerUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x03``, _direction:_ in

Engineering-related player status updates.

This packet is received only at the Engineering console. Any other stations do *not* get updates about the engineering status.

# Payload
## Object type (byte)
Always ``0x03`` (engineering bridge station).

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (4 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. Each byte represents a particular category, and each bit represents a system within that category:

Bytes:

1. Heat (float values, 0 = no heat, 1 = max heat)
2. Energy allocation (float values, 0 = no energy, 1 = max energy)
3. Coolant (byte values)
4. unused?

Bits (little-endian order):

1. Beams
2. Torpedoes
3. Sensors
4. Maneuvering
5. Impulse drive
6. Warp/jump drive
7. Fore shields
8. Aft shields

## Values (two-dimensional array)
The protocol iterates over the categories, then the systems in each category from least to most significant bit (i.e., starting with beams and ending with aft shields). If the corresponding bit in the bit field for the category/system combination is set to 1, the value for that system is read off the packet. Otherwise, it is skipped.