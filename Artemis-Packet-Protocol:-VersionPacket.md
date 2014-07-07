[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > VersionPacket

_Packet type:_ ``0xe548e74a``, _direction:_ in

Gives the server version number. This packet is sent immediately after the [[WelcomePacket|Artemis Packet Protocol: WelcomePacket]].

# Payload
## Unknown (int)
The value of this can vary, even when connecting to the same version of the server.

## Version (legacy) (float)
_**DEPRECATED** since version 2.1_

The version of Artemis running on the server. If the client doesn't support the given version, it should disconnect. This field is deprecated as of Artemis 2.1; it is still sent by the server, but client should ignore its value unless there are no more bytes after it in the packet.

## Version (3 ints)
_Since version 2.1_

These three int values constitute the major, minor and patch version numbers. For example, Artemis 2.1.1 will transmit `02000000` `01000000` `01000000` (interpreted as ints: `0x02` `0x01` `0x01`) for this field. If the client doesn't support the given version, it should disconnect. The version specified in this field supersedes any specified in the legacy version field.