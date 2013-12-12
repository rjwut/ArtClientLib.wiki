[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > CommsIncomingPacket

_Packet type:_ ``0xd672c35f``, _direction:_ in

Carries a single incoming message to display at the COMMS station.

# Payload
## Priority (int)
Values appear to range from ``0x00`` (high priority) to ``0x08`` (low priority). In the stock client, this affects the message's background color.

## Sender (string)
The name of the entity that sent the message. Note that this does not necessarily correspond to the exact name of that entity. This field appears to always at least start with the name of the originating ship or station in non-scripted missions, but may have additional text afterward (e.g. "DS3 TSN Base"). Custom missions could have any string in this field.

## Message (string)
The contents of the incoming message. The carat symbol (``^``) in the message indicates a line break.