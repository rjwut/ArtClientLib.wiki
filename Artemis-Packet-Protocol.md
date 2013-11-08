The goal for this page is to completely document the packet protocol used in Artemis 2.0. This document is being built gradually as the protocol is discovered, and thus should not be considered complete or totally accurate. The documentation assumes that anything that we haven't discovered to have changed in Artemis 2.0 will be the same as in Artemis 1.7; thus, later discoveries as we explore the protocol may overturn these assumptions. By convention, hexadecimal numbers are prefixed with ``0x`` to disambiguate them from decimal values. Contributions to this documentation are welcome.

# Data Types
The following is a complete list of the data types currently believed to exist:
* byte
* short (2 bytes)
* char (2 bytes, UTF-16)
* int (4 bytes)
* float (4 bytes)
* long (8 bytes)

All multi-byte data types are little-endian (least-significant byte first).

Strings are transmitted by first sending an int giving the length of the string in characters, then the characters themselves, then a null (``0x00``). The value transmitted for the string length includes the null. Since characters are two bytes each, the number of bytes to read after the string length is the number of characters times two.


# Object types
When a packet needs to refer to a type of object in Artemis, it uses the following codes stored as a byte:
* ``0x00``: unknown
* ``0x01``: player ship
* ``0x02``: weapons bridge station
* ``0x03``: engineering bridge station
* ``0x04``: enemy ship
* ``0x05``: space station? (was civilian ship in Artemis 1.7)
* ``0x06``: civilian ship? (was space station in Artemis 1.7)
* ``0x07``: mine
* ``0x08``: anomaly?
* ``0x09``: unused?
* ``0x0a``: nebula
* ``0x0b``: torpedo
* ``0x0c``: black hole
* ``0x0d``: asteroid
* ``0x0e``: generic mesh? (unsure what this is for)
* ``0x0f``: monster?
* ``0x10``: whale?

# Common Packet Structure
Artemis packets contain the following parts in order:

## Header (int)
The first four bytes constitute a header which identifies the packet as an Artemis packet. These four bytes should always be ``0xDEADBEEF``.

## Packet length (int)
Gives the total length of the packet in bytes.

## Packet mode (int)
Unsure what this is for at this time; referred to as packet mode in Artemis 1.7 API, with the only possible values being 1 and 2.

## Unknown (int)
The Artemis 1.7 API asserts that this int is always 0. It is unknown at this time what it's for.

## Flags (int)
This is supposedly a bit field, although it's not certain what exactly is stored here.

## Packet type (int)
This value identifies the type of this packet. Different packet types communicate different information in their payloads. The known packet types are documented and the details of their payloads are recorded later in this document.

## Payload (compound)
The remaining bytes in the packet contain the payload. Its format will vary depending on the packet type. See the packet type documentation below.


# Packet Types
The known packet types and their payload structures are listed below. The type names derived from API project class names. The value used to identify the packet type is given in hex after its name.

TODO Document outgoing packets

## AllShipSettingsPacket (``0xf754c8fe``, subtype ``0x0f``)
Communicates the list of available player ships.

### Message type (byte)
As documented under GameMessagePacket. Always ``0x0f``.

### Ships (array)
A list of the eight available player ships. Each ship is structured as follows:
* Drive type (int): 0 = warp, 1 = jump
* Ship type (int): 0 = light cruiser, 1 = scout, 2 = battleship, 3 = missile cruiser, 4 = dreadnought
* Unknown (int): So far, the only value that has been observed here is 1. This field is new as of Artemis 2.0.
* Name (string): Name of the ship


## CommsIncomingPacket (``0xd672c35f``)
Carries a single incoming message to display at the COMMS station.

### Priority (int)
Lower values indicate higher priority. The Artemis 1.7 API comments indicate that the values typically range between 3 and 8 inclusive.

### Sender (string)
The name of the entity (ship or station) that send the message.

### Message (string)
The contents of the incoming message. The carat symbol (``^``) in the message indicates a line break.


## DestroyObjectPacket (``0xcc5a3e30``)
Notifies the client that an object has been removed from play.

### Target type (byte)
Indicates the type of object being destroyed (see the "Object types" section above).

### Target ID (int)
ID of the object being destroyed.


## EnemyUpdatePacket (``0x80803df9``, subtype ``0x04``)
Provides updates on enemy status.

### Object type (byte)
As documented under Object status update packet. Always ``0x04``.

### Object ID (int)
A unique identifier assigned to the player object.

### Bit field (5 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. X position
2. Hull ID
3. Fleet?
4. unknown
5. unknown
6. unknown
7. unknown
8. Name

Byte 2:

1. unknown
2. unknown
3. Velocity
4. Bearing
5. Steering?
6. unknown
7. Z position
8. Y position

Byte 3:

1. unknown (elite abilities?)
2. unknown (elite?)
3. unknown
4. unknown
5. aft shield max
6. aft shield
7. fore shield max
8. fore shield

Byte 4:

1. unknown
2. unknown
3. unknown
4. unknown
5. unknown
6. unknown
7. unknown
8. scanned?

Byte 5:

1. unknown
2. Shield frequency E
3. Shield frequency D
4. Shield frequency C
5. Shield frequency B
6. Shield frequency A
7. unknown
8. unknown

### Unknown (byte)

The remaining fields are only present if the corresponding bit in the bit field is set to 1.

### Name (bit 1.8, string)
Name assigned to the enemy vessel

### Unknown (bit 1.7, int)

### Unknown (bit 1.6, int)

### Unknown (bit 1.5, float)

### Unknown (bit 1.4, float)

### Fleet? (bit 1.3, int)

### Hull ID (bit 1.2, int)

### X position (bit 1.1, float)

### Y position (bit 2.8, float)

### Z position (bit 2.7, float)

### Unknown (bit 2.6, float)

### Steering? (bit 2.5, float)

### Bearing (bit 2.4, float)

### Velocity (bit 2.3, float)

### Unknown (bit 2.2, byte)

### Unknown (bit 2.1, short)

### Fore shields (bit 3.8, float)

### Fore shields max (bit 3.7, float)

### Aft shields (bit 3.6, float)

### Aft shields max (bit 3.5, float)

### Unknown (bit 3.4, short)

### Unknown (bit 3.3, byte)

### Elite? (bit 3.2, int)

### Elite abilities? (bit 3.1, int)

### Scanned? (bit 4.8, byte)

### Unknown (bit 4.7, short)

### Unknown (bit 4.6, int)

### Unknown (bit 4.5, int)

### Unknown (bit 4.4, int)

### Unknown (bit 4.3, int)

### Unknown (bit 4.2, int)

### Unknown (bit 4.1, int)

### Unknown (bit 5.8, int)

### Unknown (bit 5.7, int)

### Shield frequency A (bit 5.6, float)

### Shield frequency B (bit 5.5, float)

### Shield frequency C (bit 5.4, float)

### Shield frequency D (bit 5.3, float)

### Shield frequency E (bit 5.2, float)

### Unknown (bit 5.1, unknown)


## EngGridUpdatePacket (``0x077e9f3c``)
Updates damage to the various system grids on the ship and DAMCON team locations and status.

### System grid status (array)
This contains a list of system nodes, terminated with ``0xff``. Each system node is formatted as follows:

1. X coordinate (byte)
2. Y coordinate (byte)
3. Z coordinate (byte)
4. Damage (float)

### DAMCON team status (array)
This contains a list of DAMCON teams, terminated with ``0xfe``. Each DAMCON team is formatted as follows:

1. Team number (byte, this value minus ``0x0a``)
2. Goal X coordinate (int)
3. Current X coordinate (int)
4. Goal Y coordinate (int)
5. Current Y coordinate (int)
6. Goal Z coordinate (int)
7. Current Z coordinate (int)
8. Progress (float)
9. Number of team members (int)


## EngPlayerUpdatePacket (``0x80803df9``, subtype ``0x03``)
Engineering-related player status updates.

### Object type (byte)
As documented under Object status update packet. Always ``0x03``.

### Object ID (byte)
A unique identifier assigned to this object.

### Bit field (4 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. Each byte represents a particular category, and each bit represents a system within that category:

Bytes:

1. Heat (float)
2. Energy allocation (float)
3. Coolant (byte)
4. unknown, probably unused

Bits:

1. Aft shields
2. Fore shields
3. Warp/jump drive
4. Impulse drive
5. Maneuvering
6. Sensors
7. Torpedoes
8. Beams

### Values (two-dimensional array)
The protocol iterates over the categories, then the systems in each category from least to most significant bit (i.e., starting with beams and ending with aft shields). If the corresponding bit in the bit field for the category/system combination is set to 1, the value for that system is read off the packet. Otherwise, it is skipped.


## IncomingAudioPacket (``0xae88e058``)
Informs the client of incoming audio messages (used in custom scenarios).

### ID (int)
The audio message ID.

### Audio Mode (int)
There are two possible values: 1 = playing, 2 = incoming. "Incoming" means that COMMS is to be notified that an audio message is available. "Playing" is given in response to COMMS giving the instruction to play the message, and notifies that the message is now being played by the server.

### Title (string, only for incoming mode)
Title of the incoming message

### File (string, only for incoming mode)
The filename for the audio clip.


## GameMessagePacket (``0xf754c8fe``)
A generic packet containing various types of status messages from the game. The API has several different packet classes for this type of packet; the one produced depends on the message type.

### Message type (byte)
Indicates what type of message this is. Known possible values and the corresponding packet type class in the API are:
* ``0x00``: GameStartPacket
* ``0x06``: GameMessagePacket (game over)
* ``0x0a``: GameMessagePacket (text message)
* ``0x0c``: JumpStatusPacket (jump beginning)
* ``0x0d``: JumpStatusPacket (jump complete)
* ``0x0f``: AllShipSettingsPacket

The rest of the packet is handled depending on the message type. For those which are covered by GameMessagePacket, the format is detailed below. Otherwise, see the corresponding packet type class.

### Message text (string, only for message type ``0x0a``)
The message to display (on the main viewscreen?)


## GameStartPacket (``0xf754c8fe``, subtype ``0x00``)
Sent when the simulation starts.

### Unknown (int)

### Unknown (int)
Speculated to be the starting offset value for ship IDs.


## GenericMeshPacket (``0x80803df9``, subtype ``0x0e``?)
This packet appears to contain an array of objects in 3-dimensional space, but what exactly they are used for is unknown at this time. Be warned, the API code for Artemis 1.7 for this packet class was full of comments containing "Huh?", "WTF?" and question marks.

### Object type (byte)

As documented under Object status update packet. Always ``0x01``.

### Object ID (int)

A unique identifier assigned to this object.

### Bit field (4 bytes)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. unknown
2. unknown
3. unknown
4. unknown
5. unknown
6. Z position
7. Y position
8. X position

Byte 2:

1. unknown
2. unknown
3. unknown
4. Mesh
5. unused?
6. Name
7. unknown
8. unknown

Byte 3:

1. unknown
2. unknown
3. unknown
4. Aft shields
5. Fore shields
6. unused?
7. unused?
8. Color

Byte 4:

1. unused?
2. unused?
3. unused?
4. unused?
5. unused?
6. unused?
7. unknown
8. unknown

### Mesh array
This array is terminated by a null (``0x00``) or the end of the packet. For each iteration, the following fields are read in order if their corresponding bit in the bit field is 1:

* X position (bit 1.8, float)
* Y position (bit 1.7, float)
* Z position (bit 1.6, float)
* Unknown (bit 1.5, int)
* Unknown (bit 1.4, int)
* Unknown (bit 1.3, long)
* Unknown (bit 1.2, int)
* Unknown (bit 1.1, int)
* Unknown (bit 2.8, int)
* Unknown (bit 2.7, long)
* Name (bit 2.6, string)
* Mesh name (bit 2.4, string)
* Texture name (bit 2.4, string, note that this uses the same bit as mesh name)
* Unknown (bit 2.3, int)
* Unknown (bit 2.2, short)
* Unknown (bit 2.1, byte)
* Red color channel (bit 3.8, float)
* Green color channel (bit 3.8, float)
* Blue color channel (bit 3.8, float)
* Fore shields (bit 3.5, float)
* Aft shields (bit 3.4, float)
* Unknown (bit 3.3, byte)
* Unknown (bit 3.2, int)
* Unknown (bit 3.1, int)
* Unknown (bit 4.8, int)
* Unknown (bit 4.7, int)


## GenericUpdatePacket (``0x80803df9``, subtypes ``0x07``, ``0x08``, ``0x0a``-``0x0d``, ``0x0f``)
This packet updates the status of miscellaneous objects (mines, anomalies, nebulae, torpedoes, black holes, asteroids, and monsters). Note that this packet class is also used in the API for space whales, but as they are stored quite differently from other object types and should probably be broken off into a separate packet class, I have documented their packet format separately.

### Object type (byte)

As documented under Object status update packet. (See the list of object type values in the "Object types" section above.)

### Object ID (int)

A unique identifier assigned to this object.

### Bit field (byte)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

1. unknown (torpedo?)
2. unknown (torpedo?)
3. unknown
4. unknown
5. Name
6. Z position
7. Y position
8. X position

### Unknown (byte)

### X position (bit 8, float)

### Y position (bit 7, float)

### Z position (bit 6, float)

### Name (bit 5, string) (anomalies, black holes and monsters only)

### Unknown (bit 5, int) (mines, nebulae, torpedoes, and asteroids only)

### Unknown (bit 4, int)

### Unknown (bit 3, int)

### Unknown (bit 2, int)
Appears to relate to torpedoes.

### Unknown (bit 1, int)
Appears to relate to torpedoes.


## JumpStatusPacket (``0xf754c8fe``, subtypes ``0x0c`` and ``0x0d``)
Notifies the client that a jump has started or completed.

### Jump event type (byte)
Indicates whether this is the start (``0x0c``) or end (``0x0d``) of the jump.


## MainPlayerUpdatePacket (``0x80803df9``, subtype ``0x01``)
Provides an update on the status of the player ship.

### Object type (byte)
As documented under Object status update packet. Always ``0x01``.

### Object ID (int)
A unique identifier assigned to the player object.

### Bit field (5 bytes)
This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. energy
2. unknown (warp speed?)
3. unknown
4. turn rate
5. top speed
6. steering slider
7. impulse slider
8. unknown

Byte 2:

1. unused?
2. unused?
3. unused?
4. unused?
5. reverse
6. scan progress
7. scan object ID
8. drive type

Byte 3:

1. captain target
2. science target
3. available coolant
4. unknown
5. main screen
6. unknown
7. red alert
8. docking station

Byte 4:

1. aft shield max
2. aft shield
3. fore shield max
4. fore shield
5. ship name
6. unknown
7. velocity
8. bearing

Byte 5:

1. unknown
2. unknown
3. Z position
4. Y position
5. X position
6. hull ID?
7. ship number
8. shield state

The remaining fields are only present if the corresponding bit in the bit field is set to 1.

### Unknown (bit 1.8, int)

### Impulse slider (bit 1.7, float)

### Steering slider (bit 1.6, float)

### Top speed (bit 1.5, float)

### Turn rate (bit 1.4, float)

### Unknown (bit 1.3, byte)

### Unknown (warp speed?) (bit 1.2, byte)

### Energy (bit 1.1, float)

### Shield state (bit 5.8, short)

### Ship number (bit 5.7, int)

### Hull ID? (bit 5.6, int)

### X position (bit 5.5, float)

### Y position (bit 5.4, float)

### Z position (bit 5.3, float)

### Unknown (bit 5.2, int)

### Unknown (bit 5.1, int)

### Bearing (bit 4.8, float)

### Velocity (bit 4.7, float)

### Unknown (bit 4.6, short)

### Ship name (bit 4.5, string)

### Fore shields (bit 4.4, float)

### Fore shields max (bit 4.3, float)

### Aft shields (bit 4.2, float)

### Aft shields max (bit 4.1, float)

### Docking station (bit 3.8, int)

### Red alert (bit 3.7, byte)

### Unknown (bit 3.6, int)

### Main screen (bit 3.5, byte)

### Unknown (bit 3.4, byte)

### Available coolant (bit 3.3, byte)

### Science target (bit 3.2, int)

### Captain target (bit 3.1, int)

### Drive type (bit 2.8, byte)

### Scanning ID (bit 2.7, int)

### Scan progress (bit 2.6, float)

### Reverse (bit 2.5, byte)


## Object status update packet (``0x80803df9``)
Provides an update on the status of some object in the game world. Note that there is no generic class for this packet; there are instead multiple packet classes for its various subtypes.

### Object type (byte)
Indicates type of object is being reported on by this packet (see "Object types" section above). The list below gives the corresponding packet type class in the API for each type; refer to that class to find out what data is stored in the rest of the packet:

* ``0x00``: none
* ``0x01``: MainPlayerUpdatePacket
* ``0x02``: WeapPlayerUpdatePacket
* ``0x03``: EngPlayerUpdatePacket
* ``0x04``: EnemyUpdatePacket
* ``0x05``: StationPacket? (was OtherShipUpdatePacket in Artemis 1.7)
* ``0x06``: OtherShipUpdatePacket? (was StationPacket in Artemis 1.7)
* ``0x07``: GenericUpdatePacket
* ``0x08``: GenericUpdatePacket
* ``0x09``: unused?
* ``0x0a``: GenericUpdatePacket
* ``0x0b``: GenericUpdatePacket
* ``0x0c``: GenericUpdatePacket
* ``0x0d``: GenericUpdatePacket
* ``0x0e``: GenericMeshPacket?
* ``0x0f``: GenericUpdatePacket
* ``0x10``: GenericUpdatePacket


## OtherShipUpdatePacket (``0x80803df9``, subtype ``0x06``?)


## StationPacket (``0x80803df9``, subtype ``0x05``?)


## StationStatusPacket (``0x19c6e2d4``)
Indicates that a change has occurred in which bridge stations are available. This only applies to HELM, SCI, and ENG, where only one client may occupy that station. (Artemis permits multiple clients at the other stations.)

TODO Document payload structure


## WeapPlayerUpdatePacket (``0x80803df9``, subtype ``0x02``)

### Object type (byte)
As documented under Object status update packet. Always ``0x02``.

TODO Document remaining packet structure


## Whale update packet (``0x80803df9``, subtype ``0x10``?)
Provides status updates for space whales. Note that currently, the API uses the GenericUpdatePacket class to parse this data, but whales are different enough from other generic objects that they should really have their own class.

### Object type (byte)

As documented under Object status update packet. Always ``0x10``.

Object ID (int)

A unique identifier assigned to this whale.

Bit field (2 bytes)

This bit field indicates what field values are in this packet. This allows packets to be shorter by only including the values to be updated rather than all of them every time. If a bit is set to 1, that data value is included. The bits are (from most to least significant):

Byte 1:

1. unused?
2. unused?
3. unused?
4. unknown
5. unknown
6. unknown
7. unknown
8. Bearing

Byte 2:

1. unknown
2. unknown
3. Z position
4. Y position
5. X position
6. unknown
7. unknown
8. Name

### Name (bit 2.8, string)

### Unknown (bit 2.7, int)

### Unknown (bit 2.6, int)

### X position (bit 2.5, float)

### Y position (bit 2.4, float)

### Z position (bit 2.3, float)

### Unknown (bit 2.2, int)

### Unknown (bit 2.1, int)

### Bearing (bit 1.8, float)

### Unknown (bit 1.7, int)

### Unknown (bit 1.6, int)

### Unknown (bit 1.5, int)

### Unknown (bit 1.4, int)