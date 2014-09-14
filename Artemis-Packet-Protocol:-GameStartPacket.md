[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameStartPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x00``, _direction:_ in

Sent when the simulation starts.

# Payload
## Message type (int)
Always ``0x00`` for this packet class.

## Unknown (int)
?? observed values of 10 and 4 in one solo game.
?? Observed value of 06 at the conclusion (Artemis Destroyed) of the simulation.

## Unknown (int)
Speculated to be the starting offset value for ship IDs.
?? Observed 0X03F6 at the conclusion (Artemis Destroyed) of the simulation.
