[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetShipPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0d``, direction: out

Sets which ship the client will be on. This should be sent before [[SetStationPacket|Artemis Packet Protocol: SetStationPacket]].

# Payload
## Action type (int)
Always ``0x0d``.

## Ship index (int)
The index of the desired ship; valid values are 0 through 7 inclusive.