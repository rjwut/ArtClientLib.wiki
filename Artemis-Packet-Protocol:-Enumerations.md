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

# COMMS messages
To players:

* ``0x00``: Yes
* ``0x01``: No
* ``0x02``: Help
* ``0x03``: Greetings
* ``0x04``: Die!
* ``0x05``: We're leaving the sector
* ``0x06``: Ready to go
* ``0x07``: Please follow us
* ``0x08``: We'll follow you
* ``0x09``: We're badly damaged
* ``0x0a``: We're headed back to the station
* ``0x0b``: Sorry, please disregard

To enemies:
* ``0x00``: Will you surrender?
* ``0x01``: Taunt #1 (varies by race)
* ``0x02``: Taunt #2 (varies by race)
* ``0x03``: Taunt #3 (varies by race)

To stations:
* ``0x00``: Request docking
* ``0x01``: Request status
* ``0x02``: Build homing missiles
* ``0x03``: Build nukes
* ``0x04``: Build mines
* ``0x05``: Build ECMs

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

# Drive type
* ``0x00``: warp
* ``0x01``: jump

# Main screen view
* ``0x00``: fore
* ``0x01``: port
* ``0x02``: starboard
* ``0x03``: aft
* ``0x04``: tactical
* ``0x05``: long range
* ``0x06``: status

# Object type
Note: This enumeration has changed significantly in Artemis 2.0 and is still being evaluated. It has not yet been confirmed that these values are accurate.
* ``0x00``: unknown
* ``0x01``: player ship
* ``0x02``: weapons bridge station
* ``0x03``: engineering bridge station
* ``0x04``: other ship (enemy or civilian)
* ``0x05``: space station
* ``0x06``: mine?
* ``0x07``: anomaly?
* ``0x08``: unused?
* ``0x09``: nebula?
* ``0x0a``: torpedo?
* ``0x0b``: black hole?
* ``0x0c``: asteroid?
* ``0x0d``: generic mesh? (unsure what this is for)
* ``0x0e``: monster?
* ``0x0f``: whale?

# Ordinance type
* ``0x00``: homing missile
* ``0x01``: nuke
* ``0x02``: mine
* ``0x03``: ECM

# Player ship type
* ``0x00``: light cruiser
* ``0x01``: scout
* ``0x02``: battleship
* ``0x03``: missile cruiser
* ``0x04``: dreadnought

# Ship systems
* ``0x00``: beams
* ``0x01``: torpedoes
* ``0x02``: sensors
* ``0x03``: maneuvering
* ``0x04``: impulse
* ``0x05``: warp/jump drive
* ``0x06``: fore shields
* ``0x07``: aft shields

# Station type
* ``0x00``: main screen
* ``0x01``: helm
* ``0x02``: weapons
* ``0x03``: engineering
* ``0x04``: science
* ``0x05``: comms
* ``0x06``: observer
* ``0x07``: captain's map
* ``0x08``: game master