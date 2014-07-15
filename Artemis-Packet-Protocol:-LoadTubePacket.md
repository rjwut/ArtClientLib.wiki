[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > LoadTubePacket

_Packet type:_ ``0x69cc01d9``, _subtype:_ ``0x02``, direction: out

Loads a tube with a particular type of ordnance.

# Payload
## Action type (int)
Always ``0x02``.

## Tube index (int)
Indicates which tube is to be loaded.

## Ordnance type (int)
The type of ordnance to load into the tube. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Unknown (int)

## Unknown (int)