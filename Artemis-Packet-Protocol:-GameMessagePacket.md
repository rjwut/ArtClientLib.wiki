[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameMessagePacket

_Packet type:_ ``0xf754c8fe``, _message types:_ ``0x0a``, _direction:_ in

A packet which carries a message to be displayed on the screen.

### Message type (int)
Always ``0x0a``.

### Message text
The message to display. Stock clients will display it in a "popup" box in the lower-right corner.