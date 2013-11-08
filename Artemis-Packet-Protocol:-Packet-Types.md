The known packet types and their payload structures are listed below. The type names derived from API project class names. The value used to identify the packet type is given in hex after its name.

TODO Document outgoing packets

* [[CommsIncomingPacket|Artemis Packet Protocol: CommsIncomingPacket]] (``0xd672c35f``)
* [[DestroyObjectPacket|Artemis Packet Protocol: DestroyObjectPacket]] (``0xcc5a3e30``)
* [[EngGridUpdatePacket|Artemis Packet Protocol: EngGridUpdatePacket]] (``0x077e9f3c``)
* [[IncomingAudioPacket|Artemis Packet Protocol: IncomingAudioPacket]] (``0xae88e058``)
* Game message packet (``0xf754c8fe``)
* ... [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]] (subtype ``0x0f``)
* ... [[GameMessagePacket|Artemis Packet Protocol: GameMessagePacket]] (subtypes ``0x06`` and ``0x0a``)
* ... [[GameStartPacket|Artemis Packet Protocol: GameStartPacket]] (subtype ``0x00``)
* ... [[JumpStatusPacket|Artemis Packet Protocol: JumpStatusPacket]] (subtypes ``0x0c`` and ``0x0d``)
* Object status update packet (``0x80803df9``)
* ... [[EnemyUpdatePacket|Artemis Packet Protocol: EnemyUpdatePacket]] (subtype ``0x04``)
* ... [[EngPlayerUpdatePacket|Artemis Packet Protocol: EngPlayerUpdatePacket]] (subtype ``0x03``)
* ... [[GenericMeshPacket|Artemis Packet Protocol: GenericMeshPacket]] (subtype ``0x0e``?)
* ... [[GenericUpdatePacket|Artemis Packet Protocol: GenericUpdatePacket]] (subtypes ``0x07``, ``0x08``, ``0x0a``-``0x0d``, ``0x0f``)
* ... [[MainPlayerUpdatePacket|Artemis Packet Protocol: MainPlayerUpdatePacket]] (subtype ``0x01``)
* ... [[OtherShipUpdatePacket|Artemis Packet Protocol: OtherShipUpdatePacket]] (subtype ``0x06``?)
* ... [[StationPacket|Artemis Packet Protocol: StationPacket]] (subtype ``0x05``?)
* ... [[WeapPlayerUpdatePacket|Artemis Packet Protocol: WeapPlayerUpdatePacket]] (subtype ``0x02``)
* ... [[WhaleUpdatePacket|Artemis Packet Protocol: WhaleUpdatePacket]] (subtype ``0x10``?)
* [[StationStatusPacket|Artemis Packet Protocol: StationStatusPacket]] (``0x19c6e2d4``)