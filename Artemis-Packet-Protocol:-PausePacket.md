[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > PausePacket

_Packet type:_ `0xf754c8fe`, _message type:_ `0x04`, _direction:_ in

Sent by the server when the simulation is paused or resumed.

# Protocol
## Message type (byte)
Always `0x04` for this packet class.

## Paused (int)
`0x01` if the simulation is paused; `0x00` if it is running.