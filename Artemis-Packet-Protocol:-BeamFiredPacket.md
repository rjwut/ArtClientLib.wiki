[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > BeamFiredPacket

_Packet type:_ ``0xb83fd2c4``, _direction:_ in

Notifies the client that beam weapon has been fired.
?? - (RJudge) Made notes of observed values in the unknown fields in one game.

# Payload
## ID (int)
Beam ID. When a beam is "created", it is assigned a numeric ID, just like any other entity such as ships or stations.

## Unknown (int)
?? Possibly a boolean type.  Observed 0 when fired from an enemy and 1 when fired from Artemis.

## Unknown (int)
?? observed only values of 1200 (from Artemis) and 100 (from enemy).

## Beam port (int)
For ships with more than one beam port / beam emitter / gun (think "firing arcs"), this field indicates the index of the port from which the beamed originated. These are linked to the order of the `<beam_port>` entries in shipData.xml. For example, in a TSN Light Cruiser, `0x00` means the starboard firing arc, and `0x01` the port firing arc; in a Kralien Dreadnaught, `0x02` is the aft firing arc.

## Unknown (int)
?? observed values only of 1 and 4.

## Unknown (int)
?? observed values only of 1 and 4.

## Origin object ID (int)
The ID of the object which fired the beam.

## Target object ID (int)
The ID of the object which was struck by the beam.

## Impact point relative X coordinate (float)
The X-coordinate (relative to the center of the target) of the impact point. This is used to determine the endpoint for the beam. A negative value means an impact on the target's starboard; a positive value means an impact on the target's port.

## Impact point relative Y coordinate (float)
The Y-coordinate (relative to the center of the target) of the impact point. This is used to determine the endpoint for the beam. A negative value means an impact on the target's ventral (bottom) side; a positive value means an impact on the target's dorsal (top) side.

## Impact point relative Z coordinate (float)
The Z-coordinate (relative to the center of the target) of the impact point. This is used to determine the endpoint for the beam. A negative value means an impact on the target's aft; a positive value means an impact on the target's fore.

## Mode (int)
Indicates whether the beam was auto-fired (`0x00`) or manually-fired (`0x01`).