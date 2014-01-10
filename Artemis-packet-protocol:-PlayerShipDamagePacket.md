[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > PlayerShipDamagePacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x05``, _direction:_ in

Sent when the player ship receives damage. (Not sure of all circumstances, but seems to be sent when being shot by beams, at the very least)

# Payload
## Message type (int)
Always ``0x05`` for this packet class.

## Unknown (int)
Only seen a value of 1 for this field.

## Unknown (float)
Seen values of 1.0 and 2.0 for this field. Values of 1.0 seem to correspond to taking hits to the shields, and 2.0 seem to be when the hull is hit instead.
?? in a separate solo game, observed 1.0 and 0.998004.  game had no hull hits.
