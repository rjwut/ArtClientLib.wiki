[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > ReadyPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0f``, direction: out

Indicates that this client is ready to join the game. The client must select at least one station before sending this packet. When a game ends, the client typically sends this packet again immediately, on the assumption that they will play again with the same station(s).

# Payload
## Action Type (int)
Always ``0x0f``.

## Unused (int)
Set to 0.