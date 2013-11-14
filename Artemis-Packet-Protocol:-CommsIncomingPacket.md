[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > CommsIncomingPacket

_Packet type:_ ``0xd672c35f``, _direction:_ in

Carries a single incoming message to display at the COMMS station.

# Payload
## Priority (int)
Lower values indicate higher priority. The Artemis 1.7 API comments indicate that the values typically range between 3 and 8 inclusive.

## Sender (string)
The name of the entity (ship or station) that send the message.

## Message (string)
The contents of the incoming message. The carat symbol (``^``) in the message indicates a line break.