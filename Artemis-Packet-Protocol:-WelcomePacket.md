[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > WelcomePacket

_Packet type:_ ``0x6d04b3da``, _direction:_ in

Indicates a successful connection to the Artemis server. This is the first packet sent upon connection.

# Payload
## Welcome message (string)
Unlike all other strings in Artemis packets, this one is encoded in plain ASCII, so each character is one byte, not two. Also, the given length for the string does not include a terminating null. Currently, it says, "You have connected to Thom Robertson's Artemis Bridge Simulator.  Please connect with an authorized game client."