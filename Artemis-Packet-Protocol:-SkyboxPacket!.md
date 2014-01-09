[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SkyboxPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x09``, _direction:_ in

Sent to change the displayed skybox image on the client.

# Payload
## Message type (int)
Always ``0x09`` for this packet class.

## Skybox ID (int)
The number of the skybox image to load on the client.
