[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetStationPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0e``, direction: out

Sets whether or not this client will serve at a particular station.

# Payload
## Action type (int)
Always ``0x0e``.

## Station type (int)
The station whose status is being set. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Selected (int)
Indicates whether or not the station is selected by this client: 0 = no, 1 = yes