[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngSetEnergyPacket

_Packet type:_ ``0x0351a5ac``, _subtype:_ ``0x03``, direction: out

Sets the amount of energy to be allocated to a system.

# Payload
## Action type (int)
Always ``0x03``.

## Value (float)
The amount of energy to allocate to the system (0.0 to 1.0 inclusive). Normal energy level is 0.333.

## System (int)
A value indicating which system's energy level is being adjusted. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])