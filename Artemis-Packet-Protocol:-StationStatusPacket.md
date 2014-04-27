[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > StationStatusPacket

_Packet type:_ ``0x19c6e2d4``, _direction:_ in

Indicates that a change has occurred in the availability status of one or more bridge stations.

# Payload
## Ship number (int)
The number of the ship whose stations are being described. (``0x01`` = Artemis, ...)

## Bridge station status (array)
This array contains nine elements of one byte each. Each element indicates the status of a bridge station (see [[Enumerations|Artemis Packet Protocol: Enumerations]]: Bridge station status), in the following order:

1. Main screen
2. Helm
3. Weapons
4. Engineering
5. Science
6. Communications
7. Observer
8. Captain's map
9. Game master

Note that the helm, weapons, engineering, and game master stations permit only one client to claim them. Once they've been claimed, their status will report as unavailable to other clients. All other stations will remain available to other clients when claimed.

## Unknown (int)
Value of 0 observed.
