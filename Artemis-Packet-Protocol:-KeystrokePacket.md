[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > KeystrokePacket

_Packet type:_ ``0x4c821d3c``, _subtype:_ ``0x14``, direction: out

Informs the server that the player at this station pressed a particular key. This is used for custom mission scripts to allow keystrokes to trigger events. This packet should only be sent when keystroke capture is enabled for the station in question. Keystroke capture is always enabled for the game master station; other stations require the script to [[activate keystroke capture|Artemis Packet Protocol: KeyCaptureTogglePacket]] first.

# Payload
## Action Type (int)
Always ``0x14`` for this packet.

## Key code (int)
The code identifying the key that was pressed. Microsoft has [a good reference page](http://msdn.microsoft.com/en-us/library/aa243025.aspx) that documents the key codes. Many languages have constants for these values; in Java, they are defined in the [KeyEvent class](http://docs.oracle.com/javase/6/docs/api/java/awt/event/KeyEvent.html).