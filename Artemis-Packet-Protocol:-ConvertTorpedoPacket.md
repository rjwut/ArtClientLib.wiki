[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > ConvertTorpedoPacket

_Packet type:_ ``0x69cc01d9``, _subtype:_ ``0x03``, direction: out

Converts a homing torpedo to energy or vice versa.

# Payload
## Action type (int)
Always ``0x03``.

## Direction (float; why?)
Indicates whether we are converting a torpedo to energy (0.0) or energy to a torpedo (1.0).

## Unknown (12 bytes)