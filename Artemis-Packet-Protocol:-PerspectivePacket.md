[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > PerspectivePacket

_Packet type:_ `0xf754c8fe`, _message type:_ `0x12`, _direction:_ in

Sent by the server when the main viewscreen perspective has changed. 

# Payload
## Message type (int)
Always ``0x12`` for this packet class.

## Perspective (int)
The main screen perspective: `0x00` is first-person, `0x01` is third-person.