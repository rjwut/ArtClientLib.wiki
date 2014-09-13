[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngSetCoolantPacket

_Packet type:_ ``0x69cc01d9``, _subtype:_ ``0x00``, direction: out

Sets the amount of coolant to be allocated to a system.

# Payload
## Action type (int)
Always ``0x00``.

## System (int)
A value indicating which system's coolant level is being adjusted. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Value (int)
The number of coolant units to allocate to the system (0 to 8 inclusive).

## Unused (int)
Value 0

## Unused (int)
Value 0