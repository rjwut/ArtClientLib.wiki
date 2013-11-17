[[Home]] > [[Artemis Packet Protocol]] > Packet Types

The known packet types are listed below. The type names derived from API project class names. The value used to identify the packet type is given in hex after its name, followed by the direction the packet travels (in = server to client, out = client to server).

* [[AudioCommandPacket|Artemis Packet Protocol: AudioCommandPacket]] (``0x6aadc57f``) [out]
* [[CommsIncomingPacket|Artemis Packet Protocol: CommsIncomingPacket]] (``0xd672c35f``) [in]
* [[CommsOutgoingPacket|Artemis Packet Protocol: CommsOutgoingPacket]] (``0x574c4c4b``) [out]
* [[DestroyObjectPacket|Artemis Packet Protocol: DestroyObjectPacket]] (``0xcc5a3e30``) [in]
* [[EngGridUpdatePacket|Artemis Packet Protocol: EngGridUpdatePacket]] (``0x077e9f3c``) [in]
* [[IncomingAudioPacket|Artemis Packet Protocol: IncomingAudioPacket]] (``0xae88e058``) [in]
* Game message packet (``0xf754c8fe``) [in]
* ... [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]] (subtype ``0x0f``)
* ... [[GameMessagePacket|Artemis Packet Protocol: GameMessagePacket]] (subtypes ``0x06`` and ``0x0a``)
* ... [[GameStartPacket|Artemis Packet Protocol: GameStartPacket]] (subtype ``0x00``)
* ... [[JumpStatusPacket|Artemis Packet Protocol: JumpStatusPacket]] (subtypes ``0x0c`` and ``0x0d``)
* Object status update packet (``0x80803df9``) [in]
* ... [[EnemyUpdatePacket|Artemis Packet Protocol: EnemyUpdatePacket]] (subtype ``0x04``)
* ... [[EngPlayerUpdatePacket|Artemis Packet Protocol: EngPlayerUpdatePacket]] (subtype ``0x03``)
* ... [[GenericMeshPacket|Artemis Packet Protocol: GenericMeshPacket]] (subtype ``0x0e``?)
* ... [[GenericUpdatePacket|Artemis Packet Protocol: GenericUpdatePacket]] (subtypes ``0x07``, ``0x08``, ``0x0a``-``0x0d``, ``0x0f``)
* ... [[MainPlayerUpdatePacket|Artemis Packet Protocol: MainPlayerUpdatePacket]] (subtype ``0x01``)
* ... [[OtherShipUpdatePacket|Artemis Packet Protocol: OtherShipUpdatePacket]] (subtype ``0x06``?)
* ... [[StationPacket|Artemis Packet Protocol: StationPacket]] (subtype ``0x05``?)
* ... [[WeapPlayerUpdatePacket|Artemis Packet Protocol: WeapPlayerUpdatePacket]] (subtype ``0x02``)
* ... [[WhaleUpdatePacket|Artemis Packet Protocol: WhaleUpdatePacket]] (subtype ``0x10``?)
* Ship action packet (``0x4c821d3c``) [out]
* ... [[CaptainSelectPacket|Artemis Packet Protocol: CaptainSelectPacket]] (subtype ``0x11``)
* ... [[DiveRisePacket|Artemis Packet Protocol: RiseDivePacket]] (subtype ``0x1b``)
* ... [[EngSetAutoDamconPacket|Artemis Packet Protocol: EngSetAutoDamconPacket]] (subtype ``0x0c``)
* ... [[FireTubePacket|Artemis Packet Protocol: FireTubePacket]] (subtype ``0x08``)
* ... [[HelmRequestDockPacket|Artemis Packet Protocol: HelmRequestDockPacket]] (subtype ``0x07``)
* ... [[HelmSetWarpPacket|Artemis Packet Protocol: HelmSetWarpPacket]] (subtype ``0x00``)
* ... [[HelmToggleReversePacket|Artemis Packet Protocol: HelmToggleReversePacket]] (subtype ``0x18``)
* ... [[ReadyPacket|Artemis Packet Protocol: ReadyPacket]] (subtype ``0x0f``)
* ... [[ReadyPacket2|Artemis Packet Protocol: ReadyPacket2]] (subtype ``0x19``)
* ... [[SciScanPacket|Artemis Packet Protocol: SciScanPacket]] (subtype ``0x13``)
* ... [[SciSelectPacket|Artemis Packet Protocol: SciSelectPacket]] (subtype ``0x10``)
* ... [[SetBeamFreqPacket|Artemis Packet Protocol: SetBeamFreqPacket]] (subtype ``0x0b``)
* ... [[SetMainScreenPacket|Artemis Packet Protocol: SetMainScreenPacket]] (subtype ``0x01``)
* ... [[SetShipPacket|Artemis Packet Protocol: SetShipPacket]] (subtype ``0x0d``)
* ... [[SetShipSettingsPacket|Artemis Packet Protocol: SetShipSettingsPacket]] (subtype ``0x16``)
* ... [[SetStationPacket|Artemis Packet Protocol: SetStationPacket]] (subtype ``0x0e``)
* ... [[SetWeaponsTargetPacket|Artemis Packet Protocol: SetWeaponsTargetPacket]] (subtype ``0x02``)
* ... [[ToggleAutoBeamsPacket|Artemis Packet Protocol: ToggleAutoBeamsPacket]] (subtype ``0x03``)
* ... [[TogglePerspectivePacket|Artemis Packet Protocol: TogglePerspectivePacket]] (subtype ``0x1a``)
* ... [[ToggleRedAlertPacket|Artemis Packet Protocol: ToggleRedAlertPacket]] (subtype ``0x0a``)
* ... [[ToggleShieldsPacket|Artemis Packet Protocol: ToggleShieldsPacket]] (subtype ``0x04``)
* ... [[UnloadTubePacket|Artemis Packet Protocol: UnloadTubePacket]] (subtype ``0x09``)
* Ship action packet 2 (``0x69cc01d9``) [out]
* ... [[ConvertTorpedoPacket|Artemis Packet Protocol: ConvertTorpedoPacket]] (subtype ``0x03``)
* ... [[EngSendDamconPacket|Artemis Packet Protocol: EngSendDamconPacket]] (subtype ``0x04``)
* ... [[EngSetCoolantPacket|Artemis Packet Protocol: EngSetCoolantPacket]] (subtype ``0x00``)
* ... [[LoadTubePacket|Artemis Packet Protocol: LoadTubePacket]] (subtype ``0x02``)
* Ship action packet 3 (``0x0351a5ac``) [out]
* ... [[EngSetEnergyPacket|Artemis Packet Protocol: EngSetEnergyPacket]] (subtype ``0x03``; maybe ``0x04`` in 2.0)
* ... [[HelmJumpPacket|Artemis Packet Protocol: HelmJumpPacket]] (subtype ``0x04``, maybe something else in 2.0)
* ... [[HelmSetImpulsePacket|Artemis Packet Protocol: HelmSetImpulsePacket]] (subtype ``0x00``)
* ... [[HelmSetSteeringPacket|Artemis Packet Protocol: HelmSetSteeringPacket]] (subtype ``0x01``)
* [[StationStatusPacket|Artemis Packet Protocol: StationStatusPacket]] (``0x19c6e2d4``) [in]
* [[VersionPacket|Artemis Packet Protocol: VersionPacket]] (``0xe548e74a``) [in]
* [[WelcomePacket|Artemis Packet Protocol: WelcomePacket]] (``0x6d04b3da``) [in]

The following packet types are known to exist, but their function is unknown. They are all given around the time that a player marks themselves ready and the game starts, so it may be related to that. The old ones listed above might no longer be used, but further testing is required to confirm.

* ``0x3de66711``
* ``0xf754c8fe`` subtypes ``0x08`` and ``0x09``