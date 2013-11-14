[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmJumpPacket

_Packet type:_ ``0x0351a5ac``, _subtype:_ ``0x04``, direction: out

Initiates a jump.

# Payload
## Action type (int)
Always ``0x04``.

## Bearing (float)
The direction to jump.

## Distance (float)
The distance to jump.