[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > SkyboxPacket

_Packet type:_ ``0xf754c8fe``, _message type:_ ``0x09``, _direction:_ in

Sent to change the displayed skybox image on the client. The server will send this packet at the start of a mission. The server will also send it any time a custom script instructs it to do so, but instead of sending the skybox index specified by the script, it will always send ``0x0a`` instead. This may be a bug in the Artemis server.

# Payload
## Message type (int)
Always ``0x09`` for this packet class.

## Skybox ID (int)
The number of the skybox image to load on the client. Under the Artemis install directory is an "art" folder; this folder contains a bunch of subfolders whose names start with "sb" followed by a two-digit decimal value. This value is the skybox ID, and each folder contains image files for a single skybox. The stock install of Artemis has skybox images for IDs 00 (``0x00``) through 05 (``0x05``) and 10 (``0x0a``) through 29 (``0x1d``). It is presumed but not yet confirmed that other skybox IDs will work if a corresponding folder is created and contains the appropriate files.