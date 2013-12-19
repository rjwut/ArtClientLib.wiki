[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EnemyUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x04``, _direction:_ in

Provides updates on enemy ship status. As of Artemis 2, this packet contains updates for civilian ships, as well, and in the latest development version has been renamed to NpcUpdatePacket.

# Payload
The payload consists of an array of ship entries, followed by four null (``0x00``) bytes. Since the first byte of each ship is always ``0x04``, you'll know you've reached the end when you read the first byte and get ``0x00`` instead. The fields for each ship entry are in the following order:

## Object type (byte)
Always ``0x04`` (other ship).

## Object ID (int)
A unique identifier assigned to the object.

## Bit field (6 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)
Name assigned to the enemy vessel.

## Unknown (bit 1.2, float)

## Unknown (bit 1.3, float)

## Max impulse (bit 1.4, float)

## Max turn rate (bit 1.5, float)

## Friend/Enemy? (bit 1.6, int)
This field appears to be ``0x00`` for friendly ships and ``0x01`` for hostile ships. This only works for solo and co-op games; in PvP and scripted games, this field is always set to ``0x01``, regardless of whether an NPC ship is hostile or not.

## Ship type (bit 1.7, int)
Indicates what type of ship this is. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## X position (bit 1.8, float)

## Y position (bit 2.1, float)

## Z position (bit 2.2, float)

## Unknown (bit 2.3, float)

## Steering? (bit 2.4, float)

## Heading (bit 2.5, float)

## Velocity (bit 2.6, float)

## Unknown (bit 2.7, byte)

## Unknown (bit 2.8, short)

## Fore shields (bit 3.1, float)

## Fore shields max (bit 3.2, float)

## Aft shields (bit 3.3, float)

## Aft shields max (bit 3.4, float)

## Unknown (bit 3.5, short)

## Unknown (bit 3.6, byte)

## Elite? (bit 3.7, int)

## Elite abilities? (bit 3.8, int)

## Scanned? (bit 4.1, int)

## Side? (bit 4.2, int)
This field appears to contain a different value for each side in the conflict. Ships with the same value will be friendly to each other.

## Unknown (bit 4.3, int)

## Unknown (bit 4.4, int)

## Unknown (bit 4.5, int)

## Unknown (bit 4.6, int)

## Unknown (bit 4.7, int)

## Unknown (bit 4.8, int)

## Unknown (bit 5.1, int)

## Unknown (bit 5.2, int)

## Shield frequency A (bit 5.3, float)

## Shield frequency B (bit 5.4, float)

## Shield frequency C (bit 5.5, float)

## Shield frequency D (bit 5.6, float)

## Shield frequency E (bit 5.7, float)

## Unknown (bit 5.8, float)
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.1, float)
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.2, float)
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.3, float)
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.4, float)
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.5, float)
Note: This field may be omitted for the last ship in the packet, even if the corresponding bit is on. Test to make sure that the least significant byte is not ``0x00`` before reading this field.
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.6, float)
Note: This field may be omitted for the last ship in the packet, even if the corresponding bit is on. Test to make sure that the least significant byte is not ``0x00`` before reading this field.
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.
## Unknown (bit 6.7, float)
Note: This field may be omitted for the last ship in the packet, even if the corresponding bit is on. Test to make sure that the least significant byte is not ``0x00`` before reading this field.
Note: field type may be shorter--is presumed float until more is known.  Because of the larger size of these unknown fields, the bytes tend to run out before all properties are defined.