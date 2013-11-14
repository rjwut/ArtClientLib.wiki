[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > HelmSetSteeringPacket

_Packet type:_ ``0x0351a5ac``, _subtype:_ ``0x01``, direction: out

Sets the rate of turn for the ship.

# Payload
## Action type (int)
Always ``0x01``.

## Turn value (float)
Corresponds to the position of the turn slider: 0.0 = hard to port, 0.5 = rudder amidships, 1.0 = hard to starboard.