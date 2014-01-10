[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > IntelPacket

_Packet type:_ ``0xee665279``, _direction:_ in

Contains intel about another ship. Intel on allied ships and biomechs is sent right away. Intel for enemy ships is sent after undergoing a level 2 scan. Theoretically, the intel should only need to be sent once, but the game re-transmits known intel periodically.

# Payload
## Object ID (int)
The ID of the ship to which this intel pertains.

## Unknown (byte)
??Solo game, only value 3 was here.

## Intel (string)
The intel message about the ship.