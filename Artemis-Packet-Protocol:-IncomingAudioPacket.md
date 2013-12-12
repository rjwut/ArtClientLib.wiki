[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > IncomingAudioPacket

_Packet type:_ ``0xae88e058``, _direction:_ in

Informs the client of incoming audio messages (used in custom scenarios).

# Payload
## ID (int)
The audio message ID.

## Audio Mode (int)
There are two possible values: ``0x01`` (playing) or ``0x02`` (incoming). "Incoming" means that the communications officer is to be notified that an audio message is available, and offered the option to play it or dismiss it. "Playing" is given in response to the communications officer giving the instruction to play the message, and notifies them that the message is now being played by the server. In the stock client, this results in the "Play" button changing to "REPlay."

## Title (string, only for incoming mode)
Title of the incoming message. This should be displayed to the COMMs officer.

## File (string, only for incoming mode)
The filename for the audio clip. The client doesn't need to do anything with this string; as the audio is played by the server.