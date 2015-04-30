[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmSetClimbDivePacket

_Packet type:_ `0x0351a5ac`, _subtype:_ `0x02`, direction: out

Sets the desired pitch for the player ship.

**TODO: Determine when you get this versus [[ClimbDivePacket|Artemis Packet Protocol: ClimbDivePacket]]**

# Payload
## Action Type (int)
Always `0x02`.

## Pitch (float)
Any value between `-1.0` and `1.0`, where `0.0` is level, `-1.0` is a hard climb, and `1.0` is a hard dive.