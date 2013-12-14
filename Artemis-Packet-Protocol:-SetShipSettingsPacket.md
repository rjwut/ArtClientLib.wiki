[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetShipSettingsPacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x16``, direction: out

Sets the name, ship type and drive type for the currently-selected ship.

# Payload
## Action type (int)
Always ``0x16``.

## Drive type (int)
The desired drive type. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Ship type (int)
The desired ship type. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Unknown (int)
Always seems to be ``0x01``.

## Name (string)
The ship's name.