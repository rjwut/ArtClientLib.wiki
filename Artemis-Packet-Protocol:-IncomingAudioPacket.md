[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > IncomingAudioPacket

_Packet type:_ ``0xae88e058``, _direction:_ in

Informs the client of incoming audio messages (used in custom scenarios).

# Payload
## ID (int)
The audio message ID.

## Audio Mode (int)
There are two possible values: 1 = playing, 2 = incoming. "Incoming" means that COMMS is to be notified that an audio message is available. "Playing" is given in response to COMMS giving the instruction to play the message, and notifies that the message is now being played by the server.

## Title (string, only for incoming mode)
Title of the incoming message

## File (string, only for incoming mode)
The filename for the audio clip.