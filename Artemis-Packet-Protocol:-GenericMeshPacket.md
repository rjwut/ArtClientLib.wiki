[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GenericMeshPacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x0e``?, _direction:_ in

This packet appears to contain an array of objects in 3-dimensional space, but what exactly they are used for is unknown at this time. Be warned, the API code for Artemis 1.7 for this packet class was full of comments containing "Huh?", "WTF?" and question marks.

# Payload
## Object type (byte)

Always ``0x0e`` (generic mesh?).

## Object ID (int)

A unique identifier assigned to this object.

## Bit field (4 bytes)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. unknown
2. unknown
3. unknown
4. unknown
5. unknown
6. Z position
7. Y position
8. X position

Byte 2:

1. unknown
2. unknown
3. unknown
4. Mesh
5. unused?
6. Name
7. unknown
8. unknown

Byte 3:

1. unknown
2. unknown
3. unknown
4. Aft shields
5. Fore shields
6. unused?
7. unused?
8. Color

Byte 4:

1. unused?
2. unused?
3. unused?
4. unused?
5. unused?
6. unused?
7. unknown
8. unknown

## Mesh array
This array is terminated by a null (``0x00``) or the end of the packet. For each iteration, the following fields are read in order if their corresponding bit in the bit field is 1:

* X position (bit 1.8, float)
* Y position (bit 1.7, float)
* Z position (bit 1.6, float)
* Unknown (bit 1.5, int)
* Unknown (bit 1.4, int)
* Unknown (bit 1.3, long)
* Unknown (bit 1.2, int)
* Unknown (bit 1.1, int)
* Unknown (bit 2.8, int)
* Unknown (bit 2.7, long)
* Name (bit 2.6, string)
* Mesh name (bit 2.4, string)
* Texture name (bit 2.4, string, note that this uses the same bit as mesh name)
* Unknown (bit 2.3, int)
* Unknown (bit 2.2, short)
* Unknown (bit 2.1, byte)
* Red color channel (bit 3.8, float)
* Green color channel (bit 3.8, float)
* Blue color channel (bit 3.8, float)
* Fore shields (bit 3.5, float)
* Aft shields (bit 3.4, float)
* Unknown (bit 3.3, byte)
* Unknown (bit 3.2, int)
* Unknown (bit 3.1, int)
* Unknown (bit 4.8, int)
* Unknown (bit 4.7, int)