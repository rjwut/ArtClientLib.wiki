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

# Horizontal manual bearing (float)
  Horizontal bearing (or azimuth) of the beam, in degrees. Most probably relative to the relative bearing of the enemy vessel: it's positive when shooting manually to the right of the center of the enemy, and negative if shooted to the left.

# Vertical manual bearing (float)
  Vertical bearing (or astronomical altitude) of the beam, in degrees. Positive when shooting up from the enemy vessel, negative if shooting below. Probably relative to the horizontal plane between shooter and target, but need to test by diving/rising the player's vessel.

# Manual relative distance (float)
 Only for manual beams. Difference between the distance from the shooter to the target, and from the target to the point of impact.
 If less than zero, the beam flew past the centerpoint of the target before impacting. If more than zero, the beam impacted before reaching the centerpoint of the target.

# Mode (int)
 0 when shooting in auto mode, 1 when shooting in manual mode.