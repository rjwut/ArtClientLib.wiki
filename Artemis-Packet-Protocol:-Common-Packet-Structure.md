[[Home]] > [[Artemis Packet Protocol]] > Common Packet Structure

Artemis packets have two parts: the preamble and the payload.

# Preamble
The preamble consists of metadata that describes what kind packet it is. The information in the preamble is needed in order to interpret the payload. The preamble consists of the following parts:

## Header (int)
The first four bytes constitute a header which identifies the packet as an Artemis packet. This value should always be ``0xdeadbeef``.

## Packet length (int)
Gives the total length of the packet in bytes, including both the preamble and the payload.

## Origin (int)
Indicates whether this packet originates from the server (``0x01``) or the client (``0x02``).

## Unknown (int)
The Artemis 1.7 API asserts that this int is always ``0x00``. It is unknown at this time what it's for.

## Flags (int)
This is supposedly a bit field, although it's not certain what exactly is stored here. It seems that this field can be safely ignored for all incoming packets. Most outgoing packets set this to ``0x0c``, but there are some exceptions:

* ``0x10``: [[EngSetEnergyPacket|Artemis Packet Protocol: EngSetEnergyPacket]], [[HelmJumpPacket|Artemis Packet Protocol: HelmJumpPacket]], [[SetStationPacket|Artemis Packet Protocol: SetStationPacket]]
* ``0x18``: [[CommsOutgoingPacket|Artemis Packet Protocol: CommsOutgoingPacket]], [[ConvertTorpedoPacket|Artemis Packet Protocol: ConvertTorpedoPacket]], [[EngSendDamconPacket|Artemis Packet Protocol: EngSendDamconPacket]], [[EngSetCoolantPacket|Artemis Packet Protocol: EngSetCoolantPacket]], [[LoadTubePacket|Artemis Packet Protocol: LoadTubePacket]]
* ``0x26``: [[SetShipSettingsPacket|Artemis Packet Protocol: SetShipSettingsPacket]]

## Packet type (int)
This value identifies the type of this packet. Different packet types communicate different information in their payloads. See: [[Packet Types|Artemis Packet Protocol: Packet Types]]

# Payload
The remaining bytes in the packet after the preamble constitute the payload. Its format will vary depending on the [[packet type|Artemis Packet Protocol: Packet Types]].