[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > AudioCommandPacket

_Packet type:_ ``0x6aadc57f``, _direction:_ out

Instructs the server to play or dismiss an audio message.

# Payload
## Audio ID (int)
The ID for the audio message. This is given by the [[IncomingAudioPacket|Artemis Packet Protocol: IncomingAudioPacket]].

## Command (int)
A value indicating the desired action: ``0x00`` (play) or ``0x01`` (dismiss).