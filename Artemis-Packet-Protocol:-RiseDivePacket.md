[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > DiveRisePacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x1b``, direction: out

Causes the ship to dive or rise.

# Payload
## Action Type (int)
Always ``0x1b``.

## Direction (int)
Indicates the change in the ship's direction: ``0x00000001`` (1) for down, ``0xffffffff`` (-1) for up. For example, if the ship is diving when the instruction to go up is received, the ship will level out. If a second up command is received, the ship will start rising.