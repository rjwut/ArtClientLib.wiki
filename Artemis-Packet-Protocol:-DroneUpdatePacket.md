[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > DroneUpdatePacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x10``, _direction:_ in

Provides status updates for drones. Note that this class only exists in the latest development version; ArtClientLib 2.0.0 beta and earlier uses the GenericUpdatePacket class to parse this data. The change was made due to the drone packet format being very different from other generic objects.

# Payload
## Object type (byte)
Always ``0x10`` (drone).

## Object ID (int)
A unique identifier assigned to this drone.

## Bit field (2 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Unknown (bit 1.1, int)

## X position (bit 1.2, float)

## Unknown (bit 1.3, float)
Values seen to range from approx -0.01 to approx 53.7.
Might be related to pitch/yaw.

## Z position (bit 1.4, float)

## Unknown (bit 1.5, int)
Might be a float related to pitch/yaw.

## Y position (bit 1.6, float)

## Heading (bit 1.7, float)

## Unknown (bit 1.8, int)

## Unknown (bit 2.1, float?)

New in Artemis 2.1.5

## Unused? (bit 2.2)

## Unused? (bit 2.3)

## Unused? (bit 2.4)

## Unused? (bit 2.5)

## Unused? (bit 2.6)

## Unused? (bit 2.7)

## Unused? (bit 2.8)