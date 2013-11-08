_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x0f``

Communicates the list of available player ships.

# Protocol
## Message type (byte)
Always ``0x0f`` for this packet class.

## Ships (array)
A list of the eight available player ships. Each ship is structured as follows:

1. Drive type (int): 0 = warp, 1 = jump
2. Ship type (int): 0 = light cruiser, 1 = scout, 2 = battleship, 3 = missile cruiser, 4 = dreadnought
3. Unknown (int): So far, the only value that has been observed here is 1. This field is new as of Artemis 2.0.
4. Name (string): Name of the ship