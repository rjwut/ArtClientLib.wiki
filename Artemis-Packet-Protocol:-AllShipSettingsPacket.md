[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > AllShipSettingsPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x0f``, _direction:_ in

Communicates the list of available player ships.

# Protocol
## Message type (byte)
Always ``0x0f`` for this packet class.

## Ships (array)
A list of the eight available player ships. Each ship is structured as follows:

1. Drive type (int)
2. Ship type (int)
3. Unknown (int): So far, the only value that has been observed here is 1. This field is new as of Artemis 2.0.
4. Name (string): Name of the ship

See [[Enumerations|Artemis Packet Protocol: Enumerations]] for drive and ship type values.