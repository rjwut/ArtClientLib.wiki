[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngGridUpdatePacket

_Packet type:_ ``0x809305a7``, _direction:_ out

A packet sent by the game master console to the server which causes a message to be displayed on a client.

# Payload

## Console (byte)

If this value is `0x00`, the message is received by the communications officer as a normal COMM message. Otherwise, it is sent as a popup message at a particular console type. The console that receives the message is determined by subtracting 1 from the value; the result then matches the values for "Console type" on the [[Enumerations|Artemis Packet Protocol: Enumerations]] page.

## Sender (string)

The name of the message's sender. This can be any arbitrary string; it doesn't have to match the name of an existing object.

## Message (string)
The message to send.