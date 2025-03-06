# Generic_level.tscn
The generic_level is a scene with the sole purpose building upon for designing modular levels. Duplicate the generic_level.tscn scene and make all included resources unique. Then build off and edit to your imagination.

### !!WARNING!!:
When duplicating this scene to create your level, be certain that any resources in the scene are "make unique" before editing. Some resources included are the NavigationRegion2D's "NavigationPolygon", "TileSet" of each TileMapLayer, and each CameraBoundry's "CollisionShape2D". If you fail to heed this warning, I will smite you (you will corrupt the resources of the generic_level, making it no longer generic).

# Template Breakdown

## Rooms
This generic_level scene contains a TileMapLayer (BaseLayerVoid), a Marker2D (0), and two Node2D's (RoomA, RoomB). All Rooms contain the following nodes:

### "CameraBoundry":
Contains an Area2D that encompasses the whole room, and 2 Marker2D's that define the camera's limit.

### "Tiles":
A baked NavigationAgentRegion2D containing the TileMapLayers that make up the room's "Floor", "Walls", and "TopLayerVoid" (the top layer void hides the bounding walls beyond the transition zones).

### "Entrances":
Marker2D's that define the point the player enters from each door/hallway. Note that all entrances in the scene must be uniquely named, thus the name of each entrance is the name of the room and the cardinal direction of the entrance (or another distinct way of naming them).

### "Exits":
transition_zones identically named to the entrances at the same door/hallway. By default I have set their entrance reference to the entrance that shares its name (except the AEast <-> BWest transition).

### "Entities":
A list of puzzle objects, shades, NPCs, etc..

## Queries
If you have any questions regarding the methodology or execution of the generic_level or how to implement it for modular level design, contact @PennyS8.