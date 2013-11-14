[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > StationStatusPacket

_Packet type:_ ``0x19c6e2d4``, _direction:_ in

Indicates that a change has occurred in which bridge stations are available. This only applies to HELM, WEAP, and ENG, where only one client may occupy that station. (Artemis permits multiple clients at the other stations.)

# Payload
## Ship number (int)
The number of the ship whose stations are being described. (1 = Artemis, ...)

## Unknown (byte)

## Bridge station status (array)
This array contains three byte elements. Each element indicates the status of a bridge station, in the following order: HELM, WEAP, ENG. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])