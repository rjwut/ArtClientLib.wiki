[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > NebulaUpdatePacket

_Packet type:_ `0x80803df9`, _subtype:_ `0x09`, _direction:_ in

This packet updates the status of nebulae.

# Payload
The payload consists of an array of object entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is ``0x00``. The fields for each object entry are in the following order:

## Object type (byte)
Always `0x09` (nebula).

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (byte)
This bit field indicates what field values are in this entry. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## X position (bit 1, float)

## Y position (bit 2, float)

## Z position (bit 3, float)

## Red (bit 4, float)
The red component for the color of the nebula.

## Green (bit 5, float)
The green component for the color of the nebula.

## Blue (bit 6, float)
The blue component for the color of the nebula.

## Unused? (bit 7, int)

## Unused? (bit 8, int)