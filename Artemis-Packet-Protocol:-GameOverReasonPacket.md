[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameOverReasonPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x14``, _direction:_ in

Provides the reason why the game ended.

# Payload
## Message type (int)
Always ``0x14``.

## Text (string array)
Text describing why the game ended. Each string is one line.