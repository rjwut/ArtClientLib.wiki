[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > MainPlayerUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x01``, _direction:_ in

Provides an update on the status of the player ship.

# Payload
## Object type (byte)
Always ``0x01`` (player ship).

## Object ID (int)
A unique identifier assigned to the player object.

## Bit field (5 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. energy
2. unknown (warp speed?)
3. unknown
4. turn rate
5. top speed
6. steering slider
7. impulse slider
8. unknown

Byte 2:

1. unused?
2. unused?
3. unused?
4. unused?
5. reverse
6. scan progress
7. scan object ID
8. drive type

Byte 3:

1. captain target
2. science target
3. available coolant
4. unknown
5. main screen
6. unknown
7. red alert
8. docking station

Byte 4:

1. aft shield max
2. aft shield
3. fore shield max
4. fore shield
5. ship name
6. unknown
7. velocity
8. heading

Byte 5:

1. unknown
2. unknown
3. Z position
4. Y position
5. X position
6. hull ID?
7. ship number
8. shield state

The remaining fields are only present if the corresponding bit in the bit field is set to 1.

## Unknown (bit 1.8, int)

## Impulse slider (bit 1.7, float)

## Steering slider (bit 1.6, float)

## Top speed (bit 1.5, float)

## Turn rate (bit 1.4, float)

## Unknown (bit 1.3, byte)

## Unknown (warp speed?) (bit 1.2, byte)

## Energy (bit 1.1, float)

## Shield state (bit 5.8, short)

## Ship number (bit 5.7, int)

## Hull ID? (bit 5.6, int)

## X position (bit 5.5, float)

## Y position (bit 5.4, float)

## Z position (bit 5.3, float)

## Unknown (bit 5.2, int)

## Unknown (bit 5.1, int)

## Heading (bit 4.8, float)
A value from pi to negative pi. A value of pi corresponds to a heading of 0 degrees. The ship turns to port as the value decreases. A value of 0 corresponds to a heading of 180 degrees.

## Velocity (bit 4.7, float)

## Unknown (bit 4.6, short)

## Ship name (bit 4.5, string)

## Fore shields (bit 4.4, float)

## Fore shields max (bit 4.3, float)

## Aft shields (bit 4.2, float)

## Aft shields max (bit 4.1, float)

## Docking station (bit 3.8, int)

## Red alert (bit 3.7, byte)

## Unknown (bit 3.6, int)

## Main screen (bit 3.5, byte)

## Unknown (bit 3.4, byte)

## Available coolant (bit 3.3, byte)

## Science target (bit 3.2, int)

## Captain target (bit 3.1, int)

## Drive type (bit 2.8, byte)
What type of drive the ship has. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Scanning ID (bit 2.7, int)

## Scan progress (bit 2.6, float)

## Reverse (bit 2.5, byte)