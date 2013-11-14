[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetMainScreenPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x01``, direction: out

Sets the view to display on the main screen.

# Payload
## Action Type (int)
Always ``0x01``.

## View (int)
Indicates which view to display. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])