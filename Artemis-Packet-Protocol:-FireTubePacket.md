[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > FireTubePacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x08``, direction: out

Notifies the server that the WEAP officer wants to fire whatever's loaded in a tube.

# Payload
## Action Type (int)
Always ``0x08``.

## Tube Index (int)
The index number of the tube to fire.