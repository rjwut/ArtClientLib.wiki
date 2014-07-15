[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > DmxMessagePacket

_Packet type:_ `0xf754c8fe`, _message type:_ `0x10`, _direction:_ in

Sends DMX messages. This packet is only sent to main screen consoles for ships other than the first.

# Payload
## Message type (int)
Always `0x10` for this packet class.

## Name (string)
The DMX flag name.

## State (int)
The DMX flag's current state: `0x00` for "off" and `0x01` for "on".