[[Home]] > [[Artemis Packet Protocol]] > Game Events

Certain in-game events cause the transmission specific patterns of packets. This page documents some of these observed patterns:

# Connected to server, no simulation running
* [[WelcomePacket|Artemis Packet Protocol: WelcomePacket]]
* [[VersionPacket|Artemis Packet Protocol: VersionPacket]]
* [[ConsoleStatusPacket|Artemis Packet Protocol: ConsoleStatusPacket]]
* [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]]

# Simulation starts while client is connected
* [[SkyboxPacket|Artemis Packet Protocol: SkyboxPacket]]
* Unknown packet: type=`0xf754c8fe`, subtype=`0x08` payload=`00 00 00 00`
* [[DifficultyPacket|Artemis Packet Protocol: DifficultyPacket]]
* [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]]

# Client clicks "Ready" while simulation is already running
* [[PausePacket|Artemis Packet Protocol: PausePacket]]
* [[SkyboxPacket|Artemis Packet Protocol: SkyboxPacket]]
* [[DifficultyPacket|Artemis Packet Protocol: DifficultyPacket]]
* [[AllShipSettingsPacket|Artemis Packet Protocol: AllShipSettingsPacket]]
* [[KeyCaptureTogglePacket|Artemis Packet Protocol: KeyCaptureTogglePacket]]
