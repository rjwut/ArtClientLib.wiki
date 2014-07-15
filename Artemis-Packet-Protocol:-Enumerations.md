[[Home]] > [[Artemis Packet Protocol]] > Enumerations

When the protocol needs to refer to an item from a static list (enumeration), it will use a predefined value to represent it. This page documents these enumerations.

# Beam frequency
* ``0x00``: A
* ``0x01``: B
* ``0x02``: C
* ``0x03``: D
* ``0x04``: E

# Bridge station status
* ``0x00``: available
* ``0x01``: yours
* ``0x02``: unavailable

# Bridge station type
* ``0x00``: main screen
* ``0x01``: helm
* ``0x02``: weapons
* ``0x03``: engineering
* ``0x04``: science
* ``0x05``: communications
* ``0x06``: observer
* ``0x07``: captain's map
* ``0x08``: game master

# COMM messages
To players:
* ``0x00``: Yes.
* ``0x01``: No.
* ``0x02``: Help!
* ``0x03``: Greetings.
* ``0x04``: Die!
* ``0x05``: We're leaving the sector. Bye.
* ``0x06``: Ready to go.
* ``0x07``: Please follow us.
* ``0x08``: We'll follow you.
* ``0x09``: We're badly damaged.
* ``0x0a``: We're headed back to the station.
* ``0x0b``: Sorry, please disregard.

To enemies:
* ``0x00``: Will you surrender?
* ``0x01``: Taunt #1 (varies by race)
* ``0x02``: Taunt #2 (varies by race)
* ``0x03``: Taunt #3 (varies by race)

To stations:
* ``0x00``: Stand by for docking.
* ``0x01``: Please report status.
* ``0x02``: Build homing missiles
* ``0x03``: Build nukes
* ``0x04``: Build mines
* ``0x05``: Build EMPs

To other ships:
* ``0x00``: Report status
* ``0x01``: Turn to heading 0
* ``0x02``: Turn to heading 90
* ``0x03``: Turn to heading 180
* ``0x04``: Turn to heading 270
* ``0x05``: Turn 10 degrees to port
* ``0x06``: Turn 10 degrees to starboard
* ``0x07``: Attack nearest enemy
* ``0x08``: Proceed to your destination
* ``0x09``: Go defend [target]
* ``0x0f``: Turn 25 degrees to port
* ``0x10``: Turn 25 degrees to starboard

# COMM target type
* ``0x00``: player
* ``0x01``: enemy
* ``0x02``: station
* ``0x03``: other

# Connection type
* ``0x01``: server
* ``0x02``: client

# Drive type
* ``0x00``: warp
* ``0x01``: jump

# Elite abilities
_Note: Elite abilities can stack, in which case the values are ORed together. For example, cloak and warp would be ``0x14``._

* ``0x0001``: Stealth
* ``0x0002``: LowVis
* ``0x0004``: Cloak
* ``0x0008``: HET
* ``0x0010``: Warp
* ``0x0020``: Teleport
* ``0x0040``: Tractor
* ``0x0080``: Drones
* ``0x0100``: Anti-Mine
* ``0x0200``: Anti-Torp
* ``0x0400``: Shield Drain

# Game type
* ``0x00``: Seige
* ``0x01``: Single Front
* ``0x02``: Double Front
* ``0x03``: Deep Strike _(since version 2.1)_
* ``0x04``: Peacetime _(since version 2.1)_
* ``0x05``: Border War _(since version 2.1)_

# Main screen view
* ``0x00``: fore
* ``0x01``: port
* ``0x02``: starboard
* ``0x03``: aft
* ``0x04``: tactical
* ``0x05``: long range
* ``0x06``: status

# Object type
* ``0x01``: player ship
* ``0x02``: weapons bridge station
* ``0x03``: engineering bridge station
* ``0x04``: other ship (enemy or civilian)
* ``0x05``: space station
* ``0x06``: mine
* ``0x07``: anomaly
* ``0x09``: nebula
* ``0x0a``: torpedo
* ``0x0b``: black hole
* ``0x0c``: asteroid
* ``0x0d``: generic mesh
* ``0x0e``: monster
* ``0x0f``: whale
* ``0x10``: drone

# Ordnance type
* ``0x00``: homing missile
* ``0x01``: nuke
* ``0x02``: mine
* ``0x03``: EMP

# Ship systems
* ``0x00``: beams
* ``0x01``: torpedoes
* ``0x02``: sensors
* ``0x03``: maneuvering
* ``0x04``: impulse
* ``0x05``: warp/jump drive
* ``0x06``: fore shields
* ``0x07``: aft shields

# Ship type
_Modifications to the vesselData.xml file may result in changes to this list: ship types can be added, removed or modified. This list reflects the ship types available in a stock Artemis install. Values are presented in big-endian order, as they would be written in Java source code. In the packets themselves, they are little-endian._
* ``0x0000``: TSN Light Cruiser
* ``0x0001``: TSN Scout
* ``0x0002``: TSN Battleship
* ``0x0003``: TSN Missile Cruiser
* ``0x0004``: TSN Dreadnought
* ``0x03e8``: Deep Space Base
* ``0x03e9``: Civilian Base
* ``0x03ea``: Command Base
* ``0x03eb``: Industrial Base
* ``0x03ec``: Science Base
* ``0x03ed``: Kralien Base
* ``0x03ee``: Arvonian Base
* ``0x03ef``: Torgoth Base
* ``0x03f0``: Skaraan Base
* ``0x05dc``: Civilian Escort
* ``0x05dd``: Civilian Destroyer
* ``0x05de``: Civilian Science Vessel
* ``0x05df``: Civilian Bulk Cargo
* ``0x05e0``: Civilian Luxury Liner
* ``0x05e1``: Civilian Transport
* ``0x07d0``: Kralien Cruiser
* ``0x07d1``: Kralien Battleship
* ``0x07d2``: Kralien Dreadnought
* ``0x0bb8``: Arvonian Fighter
* ``0x0bb9``: Arvonian Light Carrier
* ``0x0bba``: Arvonian Carrier
* ``0x0fa0``: Torgoth Goliath
* ``0x0fa1``: Torgoth Leviathan
* ``0x0fa2``: Torgoth Behemoth
* ``0x1388``: Skaraan Defiler
* ``0x1389``: Skaraan Enforcer
* ``0x138a``: Skaraan Executor
* ``0x1770``: Biomech (Infant)
* ``0x1771``: Biomech (Child)
* ``0x1772``: Biomech (Adolescent)
* ``0x1773``: Biomech (Adult)

# Tube status
* ``0x00``: Unloaded
* ``0x01``: Loaded
* ``0x02``: Loading
* ``0x03``: Unloading