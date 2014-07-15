[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GenericUpdatePacket

_Packet type:_ ``0x80803df9``, _subtypes:_ ``0x06``, ``0x07``, ``0x09``-``0x0c``, ``0x0e``, _direction:_ in

This packet updates the status of miscellaneous objects (mines, anomalies, nebulae, torpedoes, black holes, asteroids, and monsters). Note that this packet class is also used in the API for space whales and drones, but as they are stored quite differently from other object types and should probably be broken off into a separate packet class, their packet format has been documented separately.

# Payload
The payload consists of an array of object entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is ``0x00``. The fields for each object entry are in the following order:

## Object type (byte)
Indicates the type of object being updated by this entry (see: [[Enumerations|Artemis Packet Protocol: Enumerations]]). Only mines, anomalies, nebulae, torpedoes, black holes, asteroids, and monsters are handled by this packet class; other object types have their own packet classes.

## Object ID (int)
A unique identifier assigned to this object.

## Bit field (byte)
This bit field indicates what field values are in this entry. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Unknown (byte)
This field always appears to be present for torpedoes.

## X position (bit 1, float)

## Y position (bit 2, float)

## Z position (bit 3, float)

## Name (bit 4, string) (anomalies and monsters only)

## Unknown (bit 4, 4 bytes) (black holes, mines, nebulae, torpedoes, and asteroids only)
Might be a float, ranging from -1 to 1 for torpedoes.

## Unknown (bit 5, float)
Appears to relate to torpedoes. Value ranges from -1 to 1.

## Unknown (bit 6, float)
Appears to relate to torpedoes. Value ranges from -1 to 1.

## Unknown (bit 7, int)
Appears to relate to torpedoes.

## Unknown (bit 8, int)
Appears to relate to torpedoes.