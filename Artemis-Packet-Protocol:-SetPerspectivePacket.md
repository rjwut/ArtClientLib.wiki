[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > MainPlayerUpdatePacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x12``, _direction:_ in

Sets the perspective of the 3D view on the main screen.

# Payload
## Message type (int)
Always ``0x12`` for this packet class.

## Perspective (int)
The perspective to set the main screen to. `0x01` is third-person, `0x00` is first-person.