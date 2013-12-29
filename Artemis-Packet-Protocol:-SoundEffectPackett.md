[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SoundEffectPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x03``, _direction:_ in

Causes the client to play a sound effect file.

# Protocol
## Message type (int)
Always ``0x03`` for this packet class.

## Filename (string)
Path to the file to play the sound effect from, e.g "dat/enemy-explode.wav".