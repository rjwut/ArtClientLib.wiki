[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > KeyCaptureTogglePacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x11``, _direction:_ in

This packet is sent out by the server to all stations when key capture is enabled or disabled for any station.

# Protocol
## Message type (int)
Always ``0x11`` for this packet class.

## Capture (byte)
``0x01`` if this station should capture keystrokes, ``0x00`` if it should not. Note that because this packet is sent to all stations when the capture status of any station is changed, a station may get a KeyCaptureTogglePacket telling it to do what it's already doing; this is normal.