[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SciSelectPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x10``, direction: out

Notifies the server that a new target has been selected on the science map.

# Payload
## Action Type (int)
Always ``0x10``.

## Target ID (int)
The object ID for the new target, or 1 if the target has been cleared.