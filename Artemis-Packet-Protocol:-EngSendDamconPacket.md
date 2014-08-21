[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngSendDamconPacket

_Packet type:_ ``0x69cc01d9``, _subtype:_ ``0x04``, direction: out

Directs a DAMCON team to go to a particular grid location on the ship.

# Payload
## Action type (int)
Always ``0x04``.

## Team number (int)
The number assigned to the team (0 to 2 inclusive).

## Coordinates (3 ints)
The coordinates (X, Y, Z) of the grid location that is the team's destination.