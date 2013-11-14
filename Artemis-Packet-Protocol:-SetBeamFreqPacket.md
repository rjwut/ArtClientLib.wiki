[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetBeamFreqPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0b``, direction: out

Sets the beam frequency.

# Payload
## Action Type (int)
Always ``0x0b``.

## Frequency index (int)
Indicates the frequency to set. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])