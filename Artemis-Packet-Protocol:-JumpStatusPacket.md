[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > JumpStatusPacket

_Packet type:_ ``0xf754c8fe``, _message types:_ ``0x0c`` and ``0x0d``, _direction:_ in

Notifies the client that a jump has started or completed.

# Payload
## Message type (byte)
Indicates whether this is the start (``0x0c``) or end (``0x0d``) of the jump. Other message types are handled by different packet classes.