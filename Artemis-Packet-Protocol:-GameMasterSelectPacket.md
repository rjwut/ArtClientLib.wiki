[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameMasterSelectPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x12``, direction: out

Notifies the server that a new target has been selected on the game master's map.

# Payload
## Action Type (int)
Always ``0x12``.

## Target ID (int)
The object ID for the new target, or 1 if the target has been cleared.