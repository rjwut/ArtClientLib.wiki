_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x16``, direction: out

Sets the name, ship type and drive type for the currently-selected ship.

# Payload
## Action type (int)
Always ``0x16``.

## Drive type (int)
0 = warp, 1 = jump

## Hull ID (int)
0 = light cruiser, 1 = scout, 2 = battleship, 3 = missile cruiser, 4 = dreadnought

## Name (string)
The ship's name.