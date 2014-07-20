[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > BasePacket

_Packet type:_ `0x80803df9`, _subtype:_ `0x05`, _direction:_ in

Provides an update on the status of bases.

# Payload
The payload consists of an array of base entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is `0x00`. The fields for each base entry are in the following order:

## Object type (byte)
Always `0x05` (base).

## Object ID (int)
A unique identifier assigned to the base.

## Bit field (2 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)
The name assigned to this base.

## Shields (bit 1.2, float)
The current strength of the base's shields.

## Aft shields (unused) (bit 1.3, float)
Bases only have one shield, but all shielded objects in Artemis are encoded with fore and aft shields. Therefore, this value is ignored.

## Index (bit 1.4, int)
The index of this base. Each base will have a unique index from 0 to (number of bases - 1). In a standard solo game, DS1 is 0, DS2 is 1, etc.

## Unknown (bit 1.5, 4 bytes)
Believed to be the vessel type ID, as found in `vesselData.xml`.

## X position (bit 1.6, float)

## Y position (bit 1.7, float)

## Z position (bit 1.8, float)

## Unknown (bit 2.1, 4 bytes)

## Unknown (bit 2.2, 4 bytes)

## Unknown (bit 2.3, 4 bytes)

## Unknown (bit 2.4, 4 bytes)

## Unknown (bit 2.5, byte)

## Unknown (bit 2.6, byte)