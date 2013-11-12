_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x0f``, _direction:_ out

Instructs the server to play or dismiss an audio message.

# Payload
## Audio ID (int)
The ID for the audio message. This is given by the [[IncomingAudioPacket|Artemis Packet Protocol: IncomingAudioPacket]].

## Command (int)
A value indicating the desired action: 0 = play, 1 = dismiss.