[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SetConsolePacket

_Packet type:_ `0x4c821d3c`, _subtype:_ `0x0e`, direction: out

Sets whether or not this client will serve at a particular bridge console.

# Payload
## Action type (int)
Always `0x0e`.

## Console type (int)
The [[console|Artemis Packet Protocol: Enumerations#console-type]] whose status is being set.

## Selected (int)
Indicates whether or not the console is selected by this client: `0x00` = no, `0x01` = yes.