[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > ConsoleStatusPacket

_Packet type:_ `0x19c6e2d4`, _direction:_ in

Indicates that a change has occurred in the availability status of one or more bridge consoles.

# Payload
## Ship number (int)
The number of the ship whose consoles are being described. (`0x01` = Artemis, ...)

## Console status (array)
This array contains ten single-byte elements. Each element indicates the [[status|Artemis Packet Protocol: Enumerations#console-status]]. The order of the elements corresponds to the order of the [[console type enumeration|Artemis Packet Protocol: Enumerations#console-type]]. Note that the helm, weapons, engineering, and game master stations permit only one client to claim them. Once they've been claimed, their status will report as unavailable to other clients. All other stations will remain available to other clients when claimed. _Note: Before Artemis 2.1, there were only nine consoles, as the data console did not exist._

## Unknown (int)
Value of 0 observed.
