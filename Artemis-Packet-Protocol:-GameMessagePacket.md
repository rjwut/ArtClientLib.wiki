[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameMessagePacket

_Packet type:_ ``0xf754c8fe``, _message types:_ ``0x06``, ``0x0a``, _direction:_ in

A packet which carries a message from the game, either to inform the client that the game is over, or to transmit a text message.

### Message type (int)
Indicates what type of message this is. This packet class only handles ``0x06`` (game over) or ``0x0a`` (text message). Other message types are handled by different packet classes.

### Message text (string, only for message type ``0x0a``)
The message to display. Stock clients will display it in a "popup" box in the lower-right corner.