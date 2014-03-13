[[Home]] > [[Artemis Packet Protocol]] > [[Packet Types|Artemis Packet Protocol: Packet Types]] > BeamFiredPacket

_Packet type:_ ``0xb83fd2c4``, _direction:_ in

Notifies the client that beam weapon has been fired.
?? - (RJudge) Made notes of observed values in the unknown fields in one game.

# Payload
# ID (int)
  Beam ID. When a beam is "created", it is assigned a numeric ID, just like any other entity such as ships or stations.

# Unknown (int)
  ?? Possibly a boolean type.  Observed 0 when fired from an enemy and 1 when fired from Artemis.

# Unknown (int)
  ?? observed only values of 1200 (from Artemis) and 100 (from enemy).

# Beam port (int)
 For ships with more than one beam port / beam emitter / gun (think "firing arcs"), from which one did the beam originate from.
 These are linked to the order of the `<beam_port>`s in shipData.xml. For example, in a TNS light cruiser, 0 means the starboard firing arc, and 1 the portside firing arc; in a kralien dreadnaught 2 is the aft firing arc.

# Unknown (int)
 ?? observed values only of 1 and 4.

# Unknown (int)
 ?? observed values only of 1 and 4.

# Origin object ID (int)
 The ID of the object which fired the beam.

# Target object ID (int)
 The ID of the object which was struck by the beam.

# Impact point relative X coordinate (float)
 Artemis calculates the impact point relative to the center of the target (e.g. for rendering the explosion and making sure the beam will fly towards exactly the point on the hull that the weapons officer was shooting at. This might mean that beams can curve their trajectory while flying).

 Units seem to be meters (or whatever unit distance is measured in).

 A negative value means an impact on the target's starboard. A positive value means impact on portside.

# Impact point relative Z coordinate (float)
 A positive value means an impact on the target's topside, a negative value means underside (belly or belowdecks).

# Impact point relative Y coordinate (float)
 A positive value means an impact on the target's fore, a negative value means aft.  
 

# Mode (int)
 0 when shooting in auto mode, 1 when shooting in manual mode.