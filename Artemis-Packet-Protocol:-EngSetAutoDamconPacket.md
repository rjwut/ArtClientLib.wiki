[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngSetAutoDamconPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0c``, direction: out

Notifies the server that DAMCON team autonomy has been togged on/off.

# Payload
## Action Type (int)
Always ``0x0c``.

## Autonomous (int)
Indicates whether DAMCON team autonomy is on (``0x01``) or off (``0x00``).