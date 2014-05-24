[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > GameOverStatsPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x15``, _direction:_ in

Provides endgame statistics.

# Payload
## Message type (int)
Always ``0x15``.

## Column index (byte)
Stats are presented in vertical columns; each packet contains one column of stats data. This fields is the index for this column of data. In practice, there are only two possible values: ``0x00`` and ``0x01``.

## Stat array
The remaining bytes in the packet is an array, where each element constitutes a row in the stats column. Each contains the following values:

### Delimiter (byte)
If this byte is ``0x00``, then a new row of data follows; if it's ``0xce``, the most recently read row was the last one.

### Value (int)
The numeric value for this statistic.

### Label (string)
The description for this statistic.