[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngGridUpdatePacket

_Packet type:_ ``0x077e9f3c``, _direction:_ in

Updates damage to the various system grids on the ship and DAMCON team locations and status.

# Payload

## Unknown (byte)

Values of 0 and 1 have been seen for this.

## System grid status (array)
This contains a list of system nodes, terminated with ``0xff``. Each system node is formatted as follows:

1. X coordinate (byte)
2. Y coordinate (byte)
3. Z coordinate (byte)
4. Damage (float)

## DAMCON team status (array)
This contains a list of DAMCON teams, terminated with ``0xff``. Each DAMCON team is formatted as follows:

1. Team number (byte, this value minus ``0x0a``)
2. Goal X coordinate (int)
3. Current X coordinate (int)
4. Goal Y coordinate (int)
5. Current Y coordinate (int)
6. Goal Z coordinate (int)
7. Current Z coordinate (int)
8. Progress (float), values between 0.0 and 1.0. Decreases to 0.0 as the team walks towards the *next* node.
9. Number of team members (int)