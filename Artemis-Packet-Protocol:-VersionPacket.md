[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > VersionPacket

_Packet type:_ ``0xe548e74a``, _direction:_ in

Gives the server version number. This packet is sent immediately after the [[WelcomePacket|Artemis Packet Protocol: WelcomePacket]].

# Payload
## Unknown (int)
The value of this can vary, even when connecting to the same version of server.

## Version (float)
Server version number. If the client doesn't support the given version number, it should disconnect.