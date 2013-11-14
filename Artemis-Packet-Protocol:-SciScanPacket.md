[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SciScanPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x13``, direction: out

Starts a science scan of the given target.

# Payload
## Action Type (int)
Always ``0x13``.

## Target ID (int)
The object ID for the target to be scanned.