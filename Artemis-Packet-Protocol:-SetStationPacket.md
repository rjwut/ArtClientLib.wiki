_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x0e``, direction: out

Sets whether or not this client will serve at a particular station.

# Payload
## Action type (int)
Always ``0x0e``.

## Station type (int)
0 = main screen, 1 = helm, 2 = weapons, 3 = engineering, 4 = science, 5 = comms, 6 = observer, 7 = captain's map, 8 = game master

## Selected (int)
Indicates whether or not the station is selected by this client: 0 = no, 1 = yes