[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GenericUpdatePacket

_Packet type:_ ``0x80803df9``, _subtypes:_ ``0x06``, ``0x07``, ``0x09``-``0x0c``, ``0x0e``, _direction:_ in

This packet updates the status of miscellaneous objects (mines, anomalies, nebulae, torpedoes, black holes, asteroids, and monsters). Note that this packet class is also used in the API for space whales, but as they are stored quite differently from other object types and should probably be broken off into a separate packet class, I have documented their packet format separately.

# Payload
## Object type (byte)
Indicates the type of object being updated by this packet (see: [[Enumerations|Artemis Packet Protocol: Enumerations]]). Only mines, anomalies, nebulae, torpedoes, black holes, asteroids, and monsters are handled by this packet class; other object types have their own packet classes.

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (byte)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

1. unknown (torpedo?)
2. unknown (torpedo?)
3. unknown
4. unknown
5. Name
6. Z position
7. Y position
8. X position

## Unknown (byte)

## X position (bit 8, float)

## Y position (bit 7, float)

## Z position (bit 6, float)

## Name (bit 5, string) (anomalies, black holes and monsters only)

## Unknown (bit 5, int) (mines, nebulae, torpedoes, and asteroids only)

## Unknown (bit 4, int)

## Unknown (bit 3, int)

## Unknown (bit 2, int)
Appears to relate to torpedoes.

## Unknown (bit 1, int)
Appears to relate to torpedoes.