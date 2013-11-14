[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmSetWarpPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x00``, direction: out

Sets the ship's warp factor.

# Payload
## Action Type (int)
Always ``0x00``.

## Warp factor (int)
The desired warp factor (1-4). To drop out of warp, set this to 0.