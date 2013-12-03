[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GenericMeshPacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x0d``?, _direction:_ in

This packet appears to contain objects in 3-dimensional space, but what exactly they are used for is unknown at this time. Be warned, the API code for Artemis 1.7 for this packet class was full of comments containing "Huh?", "WTF?" and question marks.

# Payload
The payload consists of an array of generic mesh entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is ``0x00``. The fields for each mesh entry are in the following order:

## Object type (byte)
Always ``0x0d`` (generic mesh?).

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (4 bytes)
This bit field indicates what field values are provided for this mesh. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## X position (bit 1.1, float)

## Y position (bit 1.2, float)

## Z position (bit 1.3, float)

## Unknown (bit 1.4, int)

## Unknown (bit 1.5, int)

## Unknown (bit 1.6, long)

## Unknown (bit 1.7, int)

## Unknown (bit 1.8, int)

## Unknown (bit 2.1, int)

## Unknown (bit 2.2, long)

## Name (bit 2.3, string)

## Mesh name (bit 2.4, string)

## Texture name (bit 2.4, string)
Note that this uses the same bit as mesh name.

## Unknown (bit 2.6, int)

## Unknown (bit 2.7, short)

## Unknown (bit 2.8, byte)

## Red color channel (bit 3.1, float)

## Green color channel (bit 3.2, float)

## Blue color channel (bit 3.3, float)

## Fore shields (bit 3.4, float)

## Aft shields (bit 3.5, float)

## Unknown (bit 3.6, byte)

## Unknown (bit 3.7, int)

## Unknown (bit 3.8, int)

## Unknown (bit 4.1, int)

## Unknown (bit 4.2, int)