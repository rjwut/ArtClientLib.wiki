[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmSetImpulsePacket

_Packet type:_ ``0x0351a5ac``, _subtype:_ ``0x00``, direction: out

Sets impulse velocity.

# Payload
## Action type (int)
Always ``0x00``.

## Velocity (float)
A value indicating how fast to go (0.0 to 1.0 inclusive).