[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmJumpPacket

_Packet type:_ ``0x0351a5ac``, _subtype:_ ``0x04``, direction: out

Initiates a jump.

# Payload
## Action type (int)
Always ``0x04``.

## Bearing (float)
The direction to jump, expressed as a value between 0.0 and 1.0. (Compute this by taking the desired bearing in degrees and dividing by 360.)

## Distance (float)
The distance to jump, expressed as a value between 0.0 and 1.0. (Compute this by taking the desired distance in kilometers and dividing by 50.)