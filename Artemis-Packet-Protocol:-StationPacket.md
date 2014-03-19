[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > StationPacket

_Packet type:_ ``0x80803df9``, _subtype:_ ``0x05``?, _direction:_ in

Provides an update on the status of space stations.

# Payload
The payload consists of an array of station entries. Parsing continues in a loop until the end of the packet is reached, or the object type byte is ``0x00``. The fields for each station entry are in the following order:

## Object type (byte)
Always ``0x05`` (station).

## Object ID (int)
A unique identifier assigned to the station.

## Bit field (2 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. (Each subsequent field indicates the bit in this bit field to which it corresponds.)

## Name (bit 1.1, string)
The name assigned to this station.

## Shields (bit 1.2, float)
The current strength of the station's shields.

## Aft shields (unused) (bit 1.3, float)
Stations only have one shield, but all shielded objects in Artemis are encoded with fore and aft shields. Therefore, this value is ignored.

## Index (bit 1.4, int)
The index of this station. Each station will have a unique index from 0 to (number of stations - 1). In a standard solo game, DS1 is 0, DS2 is 1, DS3 is 2, and DS4 is 3.

## Unknown (bit 1.5, int)
Observed value of 1000. This field might be the "Ship Type", because in ShipData.xml, stations are assigned uniqueID 1000. If this is true, we'll see more possible values when Artemis 2.1 is released. 

## X position (bit 1.6, float)

## Y position (bit 1.7, float)

## Z position (bit 1.8, float)

## Unknown (bit 2.1, int)

## Unknown (bit 2.2, int)

## Unknown (bit 2.3, int)

## Unknown (bit 2.4, int)

## Unknown (bit 2.5, byte)

## Unknown (bit 2.6, byte)