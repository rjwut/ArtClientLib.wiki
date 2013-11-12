_Packet type:_ ``0x574c4c4b``, _direction:_ out

Sends a COMMs message to the server.

# Payload
## Recipient Type (int)
Indicates the type of recipient. Values are: 0 = player, 1 = enemy, 2 = station, 3 = other

## Recipient ID (int)
The recipient's object ID.

## Message (int)
A value that indicates what message is to be transmitted. The interpretation of the value depends on the recipient type:

Players:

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

Enemies:
* ``0x00``: Will you surrender?
* ``0x01``: Taunt #1 (varies by race)
* ``0x02``: Taunt #2 (varies by race)
* ``0x03``: Taunt #3 (varies by race)

Stations:
* ``0x00``: Request docking
* ``0x01``: Request status
* ``0x02``: Build homing missiles
* ``0x03``: Build nukes
* ``0x04``: Build mines
* ``0x05``: Build ECMs

Other ships:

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

## Target object ID (int)
The ID of the object to be targeted by the message. Currently, the only message that accepts a target is "Other ship: Go defend [target]." Messages which have no target should set this field to ``0x00730078``. (Why?)

## Unknown (int)
Possibly reserved for a second message argument. Currently, all messages should set this field to ``0x004f005e``. (Why?)