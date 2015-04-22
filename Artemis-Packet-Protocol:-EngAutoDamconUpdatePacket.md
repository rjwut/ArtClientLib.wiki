[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > EngAutoDamconUpdatePacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x0b``, _direction:_ in

Informs the client of changes to DamCon team autonomy status.  Triggered by the "Autonomous" button in the Engineering console.

### Message type (int)
Always ``0x0b``.

### DamCon autonomy status (int)
``1`` when autonomous, ``0`` otherwise.