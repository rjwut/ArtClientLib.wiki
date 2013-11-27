[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EnemyUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x04``, _direction:_ in

Provides updates on enemy status.

# Protocol
## Object type (byte)
Always ``0x04`` (enemy ship).

## Object ID (int)
A unique identifier assigned to the player object.

## Bit field (6 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. X position
2. Hull ID
3. Fleet?
4. unknown
5. unknown
6. unknown
7. unknown
8. Name

Byte 2:

1. unknown
2. unknown
3. Velocity
4. Heading
5. Steering?
6. unknown
7. Z position
8. Y position

Byte 3:

1. unknown (elite abilities?)
2. unknown (elite?)
3. unknown
4. unknown
5. aft shield max
6. aft shield
7. fore shield max
8. fore shield

Byte 4:

1. unknown
2. unknown
3. unknown
4. unknown
5. unknown
6. unknown
7. unknown
8. scanned?

Byte 5:

1. unknown
2. Shield frequency E
3. Shield frequency D
4. Shield frequency C
5. Shield frequency B
6. Shield frequency A
7. unknown
8. unknown

Byte 6:

1. unknown
2. unknown
3. unknown
4. unknown
5. unknown
6. unknown
7. unknown
8. unknown

_The remaining fields are only present if the corresponding bit in the bit field is set to 1._

## Name (bit 1.8, string)
Name assigned to the enemy vessel

## Unknown (bit 1.7, int)

## Unknown (bit 1.6, int)

## Unknown (bit 1.5, float)

## Unknown (bit 1.4, float)

## Fleet? (bit 1.3, int)

## Hull ID (bit 1.2, int)

## X position (bit 1.1, float)

## Y position (bit 2.8, float)

## Z position (bit 2.7, float)

## Unknown (bit 2.6, float)

## Steering? (bit 2.5, float)

## Bearing (bit 2.4, float)

## Velocity (bit 2.3, float)

## Unknown (bit 2.2, byte)

## Unknown (bit 2.1, short)

## Fore shields (bit 3.8, float)

## Fore shields max (bit 3.7, float)

## Aft shields (bit 3.6, float)

## Aft shields max (bit 3.5, float)

## Unknown (bit 3.4, short)

## Unknown (bit 3.3, byte)

## Elite? (bit 3.2, int)

## Elite abilities? (bit 3.1, int)

## Scanned? (bit 4.8, byte)

## Unknown (bit 4.7, short)

## Unknown (bit 4.6, int)

## Unknown (bit 4.5, int)

## Unknown (bit 4.4, int)

## Unknown (bit 4.3, int)

## Unknown (bit 4.2, int)

## Unknown (bit 4.1, int)

## Unknown (bit 5.8, int)

## Unknown (bit 5.7, int)

## Shield frequency A (bit 5.6, float)

## Shield frequency B (bit 5.5, float)

## Shield frequency C (bit 5.4, float)

## Shield frequency D (bit 5.3, float)

## Shield frequency E (bit 5.2, float)

## Unknown (bit 5.1, unknown)

## Unknown (bit 6.8)

## Unknown (bit 6.7)

## Unknown (bit 6.6)

## Unknown (bit 6.5)

## Unknown (bit 6.4)

## Unknown (bit 6.3)

## Unknown (bit 6.2)

## Unknown (bit 6.1)