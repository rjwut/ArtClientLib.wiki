[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > FireBeamPacket

_Packet type:_ ``0xc2bee72e``, direction: out

Notifies the server that the WEAP officer wants to manually fire the beam weapons.

# Payload
## Object ID (int)
The ID of the ship or entity at which to fire.

## X position (float)
The X position on the target to fire at.

## Y position (float)
The Y position on the target to fire at.

## Z position (float)
The Z position on the target to fire at.