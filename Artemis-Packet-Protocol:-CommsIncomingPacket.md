[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > CommsIncomingPacket

_Packet type:_ ``0xd672c35f``, _direction:_ in

Carries a single incoming message to display at the COMMS station.

# Payload
## Priority (int)
Values appear to range from ``0x00`` (high priority) to ``0x08`` (low priority). In the stock client, this affects the message's background color.

## Sender (string)
The name of the entity (ship or station) that send the message.

## Message (string)
The contents of the incoming message. The carat symbol (``^``) in the message indicates a line break.