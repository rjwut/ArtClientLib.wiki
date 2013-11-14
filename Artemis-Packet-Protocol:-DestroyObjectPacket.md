[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > DestroyObjectPacket

_Packet type:_ (``0xcc5a3e30``), _direction:_ in

Notifies the client that an object has been removed from play.

# Payload
## Target type (byte)
Indicates the type of object being destroyed. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Target ID (int)
ID of the object being destroyed.