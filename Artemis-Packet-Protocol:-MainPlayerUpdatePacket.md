[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > MainPlayerUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x01``, _direction:_ in

Provides an update on the status of the player ship.

# Payload
## Object type (byte)
Always ``0x01`` (player ship).

## Object ID (int)
A unique identifier assigned to the player object.

## Bit field (5 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Unknown (bit 1.1, int)
This might be the ship targeted by the weapons console.

## Impulse (bit 1.2, float)
Values range from 0 (all stop) to 1 (full speed).

## Rudder (bit 1.3, float)
Values range from 0 (full to port/left), 0.5 (rudder amidships), to 1 (full to starboard/right).

## Top speed (bit 1.4, float)

## Turn rate (bit 1.5, float)

## Auto beams (bit 1.6, byte)

## Warp (bit 1.7, byte)

## Energy (bit 1.8, float)

## Shield state (bit 2.1, short)

## Ship number (bit 2.2, int)

## Ship type? (bit 2.3, int)

## X position (bit 2.4, float)

## Y position (bit 2.5, float)

## Z position (bit 2.6, float)

## Pitch (bit 2.7, float)
Not sure about the values on this yet, but I think a value of -1 makes the bow point straight "up", 1  makes the bow point straight "down", and 0 levels it out.

## Roll (bit 2.8, float)
Not sure about the values on this yet, but I think a value of -1 makes the port side point straight "up", 1 makes the port side point straight "down", and 0 levels it out.

## Heading (bit 3.1, float)
A value from pi to negative pi. A value of pi corresponds to a heading of 0 degrees. The ship turns to port as the value decreases. A value of 0 corresponds to a heading of 180 degrees.

## Velocity (bit 3.2, float)

## Unknown (bit 3.3, short)

## Ship name (bit 3.4, string)

## Fore shields (bit 3.5, float)

## Fore shields max (bit 3.6, float)

## Aft shields (bit 3.7, float)

## Aft shields max (bit 3.8, float)

## Docking station (bit 4.1, int)

## Red alert (bit 4.2, byte)

## Unknown (bit 4.3, float)

## Main screen (bit 4.4, byte)

## Beam frequency (bit 4.5, byte)

## Available coolant (bit 4.6, byte)

## Science target (bit 4.7, int)

## Captain target (bit 4.8, int)

## Drive type (bit 5.1, byte)
What type of drive the ship has. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Scanning ID (bit 5.2, int)

## Scan progress (bit 5.3, float)

## Reverse (bit 5.4, byte)

## Unknown (bit 5.5, float)
Values of 0 and -1 seen (most commonly 0).

## Unknown (bit 5.6, byte)
Value of 2 seen.

## Unknown (bit 5.7, int)
Value of -1 seen.