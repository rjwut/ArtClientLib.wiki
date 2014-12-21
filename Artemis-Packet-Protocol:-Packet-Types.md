[[Home]] > [[Artemis Packet Protocol]] > Packet Types

The known packet types are listed below. The type names are derived from API project class names. The value used to identify the packet type is given in hex after its name.

# Server to Client
* [[BeamFiredPacket|Artemis Packet Protocol: BeamFiredPacket]] (`0xb83fd2c4`)
* [[CommsIncomingPacket|Artemis Packet Protocol: CommsIncomingPacket]] (`0xd672c35f`)
* [[DestroyObjectPacket|Artemis Packet Protocol: DestroyObjectPacket]] (`0xcc5a3e30`)
* [[DifficultyPacket|Artemis Packet Protocol: DifficultyPacket]] (`0x3de66711`)
* [[EngGridUpdatePacket|Artemis Packet Protocol: EngGridUpdatePacket]] (`0x077e9f3c`)
* Game message packet (`0xf754c8fe`)
* ... [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]] (subtype `0x0f`)
* ... [[AutonomousDamconPacket|Artemis Packet Protocol: AutonomousDamconPacket]] (subtype `0x0b`)
* ... [[DmxMessagePacket|Artemis Packet Protocol: DmxMessagePacket]] (subtype `0x10`)
* ... [[GameMessagePacket|Artemis Packet Protocol: GameMessagePacket]] (subtype `0x0a`)
* ... [[GameOverPacket|Artemis Packet Protocol: GameOverPacket]] (subtype `0x06`)
* ... [[GameOverReasonPacket|Artemis Packet Protocol: GameOverReasonPacket]] (subtype `0x14`)
* ... [[GameOverStatsPacket|Artemis Packet Protocol: GameOverStatsPacket]] (subtype `0x15`)
* ... [[GameStartPacket|Artemis Packet Protocol: GameStartPacket]] (subtype `0x00`)
* ... [[JumpStatusPacket|Artemis Packet Protocol: JumpStatusPacket]] (subtypes `0x0c` and `0x0d`)
* ... [[KeyCaptureTogglePacket|Artemis Packet Protocol: KeyCaptureTogglePacket]] (subtype `0x11`)
* ... [[PlayerShipDamagePacket|Artemis Packet Protocol: PlayerShipDamagePacket]] (subtype `0x05`)
* ... [[SkyboxPacket|Artemis Packet Protocol: SkyboxPacket]] (subtype `0x09`)
* ... [[SoundEffectPacket|Artemis Packet Protocol: SoundEffectPacket]] (subtype `0x03`)
* [[IncomingAudioPacket|Artemis Packet Protocol: IncomingAudioPacket]] (`0xae88e058`)
* [[IntelPacket|Artemis Packet Protocol: IntelPacket]] (`0xee665279`)
* Object status update packet (`0x80803df9`):
* ... [[DroneUpdatePacket|Artemis Packet Protocol: DroneUpdatePacket]] (subtype `0x10`)
* ... [[EngPlayerUpdatePacket|Artemis Packet Protocol: EngPlayerUpdatePacket]] (subtype `0x03`)
* ... [[GenericMeshPacket|Artemis Packet Protocol: GenericMeshPacket]] (subtype `0x0d`)
* ... [[GenericUpdatePacket|Artemis Packet Protocol: GenericUpdatePacket]] (subtypes `0x06`, `0x07`, `0x0a`-`0x0c`, `0x0e`)
* ... [[MainPlayerUpdatePacket|Artemis Packet Protocol: MainPlayerUpdatePacket]] (subtype `0x01`)
* ... [[NebulaUpdatePacket|Artemis Packet Protocol: NebulaUpdatePacket]] (subtype `0x09`)
* ... [[NpcUpdatePacket|Artemis Packet Protocol: NpcUpdatePacket]] (subtype `0x04`)
* ... [[BasePacket|Artemis Packet Protocol: BasePacket]] (subtype `0x05`)
* ... [[WeapPlayerUpdatePacket|Artemis Packet Protocol: WeapPlayerUpdatePacket]] (subtype `0x02`)
* ... [[WhaleUpdatePacket|Artemis Packet Protocol: WhaleUpdatePacket]] (subtype `0x0f`)
* [[ConsoleStatusPacket|Artemis Packet Protocol: ConsoleStatusPacket]] (`0x19c6e2d4`)
* [[VersionPacket|Artemis Packet Protocol: VersionPacket]] (`0xe548e74a`)
* [[WelcomePacket|Artemis Packet Protocol: WelcomePacket]] (`0x6d04b3da`)

# Client to Server
* [[AudioCommandPacket|Artemis Packet Protocol: AudioCommandPacket]] (`0x6aadc57f`)
* [[CommsOutgoingPacket|Artemis Packet Protocol: CommsOutgoingPacket]] (`0x574c4c4b`)
* [[GameMasterMessagePacket|Artemis Packet Protocol: GameMasterMessagePacket]] (`0x809305a7`)
* Ship action packet (`0x4c821d3c`)
* ... [[CaptainSelectPacket|Artemis Packet Protocol: CaptainSelectPacket]] (subtype `0x11`)
* ... [[ClimbDivePacket|Artemis Packet Protocol: ClimbDivePacket]] (subtype `0x1b`)
* ... [[EngSetAutoDamconPacket|Artemis Packet Protocol: EngSetAutoDamconPacket]] (subtype `0x0c`)
* ... [[FireTubePacket|Artemis Packet Protocol: FireTubePacket]] (subtype `0x08`)
* ... [[GameMasterSelectPacket|Artemis Packet Protocol: GameMasterSelectPacket]] (subtype `0x12`)
* ... [[HelmRequestDockPacket|Artemis Packet Protocol: HelmRequestDockPacket]] (subtype `0x07`)
* ... [[HelmSetWarpPacket|Artemis Packet Protocol: HelmSetWarpPacket]] (subtype `0x00`)
* ... [[HelmToggleReversePacket|Artemis Packet Protocol: HelmToggleReversePacket]] (subtype `0x18`)
* ... [[KeystrokePacket|Artemis Packet Protocol: KeystrokePacket]] (subtype `0x14`)
* ... [[ReadyPacket|Artemis Packet Protocol: ReadyPacket]] (subtype `0x0f`)
* ... [[ReadyPacket2|Artemis Packet Protocol: ReadyPacket2]] (subtype `0x19`)
* ... [[SciScanPacket|Artemis Packet Protocol: SciScanPacket]] (subtype `0x13`)
* ... [[SciSelectPacket|Artemis Packet Protocol: SciSelectPacket]] (subtype `0x10`)
* ... [[SetBeamFreqPacket|Artemis Packet Protocol: SetBeamFreqPacket]] (subtype `0x0b`)
* ... [[SetMainScreenPacket|Artemis Packet Protocol: SetMainScreenPacket]] (subtype `0x01`)
* ... [[SetShipPacket|Artemis Packet Protocol: SetShipPacket]] (subtype `0x0d`)
* ... [[SetShipSettingsPacket|Artemis Packet Protocol: SetShipSettingsPacket]] (subtype `0x16`)
* ... [[SetConsolePacket|Artemis Packet Protocol: SetConsolePacket]] (subtype `0x0e`)
* ... [[SetWeaponsTargetPacket|Artemis Packet Protocol: SetWeaponsTargetPacket]] (subtype `0x02`)
* ... [[ToggleAutoBeamsPacket|Artemis Packet Protocol: ToggleAutoBeamsPacket]] (subtype `0x03`)
* ... [[TogglePerspectivePacket|Artemis Packet Protocol: TogglePerspectivePacket]] (subtype `0x1a`)
* ... [[ToggleRedAlertPacket|Artemis Packet Protocol: ToggleRedAlertPacket]] (subtype `0x0a`)
* ... [[ToggleShieldsPacket|Artemis Packet Protocol: ToggleShieldsPacket]] (subtype `0x04`)
* ... [[UnloadTubePacket|Artemis Packet Protocol: UnloadTubePacket]] (subtype `0x09`)
* Ship action packet 2 (`0x69cc01d9`)
* ... [[ConvertTorpedoPacket|Artemis Packet Protocol: ConvertTorpedoPacket]] (subtype `0x03`)
* ... [[EngSendDamconPacket|Artemis Packet Protocol: EngSendDamconPacket]] (subtype `0x04`)
* ... [[EngSetCoolantPacket|Artemis Packet Protocol: EngSetCoolantPacket]] (subtype `0x00`)
* ... [[LoadTubePacket|Artemis Packet Protocol: LoadTubePacket]] (subtype `0x02`)
* Ship action packet 3 (`0x0351a5ac`)
* ... [[EngSetEnergyPacket|Artemis Packet Protocol: EngSetEnergyPacket]] (subtype `0x04`)
* ... [[HelmJumpPacket|Artemis Packet Protocol: HelmJumpPacket]] (subtype `0x05`)
* ... [[HelmSetImpulsePacket|Artemis Packet Protocol: HelmSetImpulsePacket]] (subtype `0x00`)
* ... [[HelmSetSteeringPacket|Artemis Packet Protocol: HelmSetSteeringPacket]] (subtype `0x01`)
* Unknown

# Unknown Packet Types
## Server to Client
* `0xf754c8fe` subtype `0x07`: Contains three floats: map cordinates of vessels with special abilities. Could relate to cloak/decloak graphical effects.
* `0xf754c8fe` subtype `0x08`: Contains a single float value, typically values of 0, 50 or 100, seems to relate to SoundEffectPackets.
* `0x80803df9` subtype `0x00`
* `0xf5821226`: Emitted frequently, but no apparent purpose (contains no additional data). Heartbeat packet, perhaps?

## Client to Server
* `0xc2bee72e`: Possibly related to weapons console