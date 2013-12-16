[[Home]] > Known Issues

This is a list of known issues with ArtClientLib:

* Many of the fields in the Artemis protocol are still unknown. Any data encoded in those fields will be unavailable to consumers of ArtClientLib.
* Friendly and enemy NPCs can only be distinguished in solo mode.
* Cannot determine when a station's tractor beam has finished pulling the ship in for docking. (You can fake this by looking for a COMMs message starting with the words "Docking complete, ".)
* No information on NPC systems damage, elite abilities, captain personality or ship modifiers.
* No 3D support. In particular, toggling between automatic and manual beams is supported, but firing manual beams is not.
* In multi-bridge scenarios, at least one player ship appears to be missing.