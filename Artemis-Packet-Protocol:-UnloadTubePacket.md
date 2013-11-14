[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > UnloadTubePacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x09``, direction: out

Removes whatever ordinance is loaded in a tube.

# Payload
## Action type (int)
Always ``0x09``.

## Tube index (int)
Index of the tube to unload.