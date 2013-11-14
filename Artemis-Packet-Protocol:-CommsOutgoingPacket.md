[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > CommsOutgoingPacket

_Packet type:_ ``0x574c4c4b``, _direction:_ out

Sends a COMMs message to the server.

# Payload
## Recipient Type (int)
Indicates the type of recipient. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Recipient ID (int)
The recipient's object ID.

## Message (int)
A value that indicates what message is to be transmitted. The interpretation of the value depends on the recipient type. (see [[Enumerations|Artemis Packet Protocol: Enumerations]])

## Target object ID (int)
The ID of the object to be targeted by the message. Currently, the only message that accepts a target is "Other ship: Go defend [target]." Messages which have no target should set this field to ``0x00730078``. (Why?)

## Unknown (int)
Possibly reserved for a second message argument. Currently, all messages should set this field to ``0x004f005e``. (Why?)