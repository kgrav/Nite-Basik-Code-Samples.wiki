**Classes:**
- [ContextBody.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/ContextBody.cs)
- [Door.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/Door.cs)
- [Droogs.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/Droogs.cs)
- [LoaderTransitionConstruct.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/LoaderTransitionConstruct.cs)
- [LoaderTransitionZone.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/LoaderTransitionZone.cs)
- [LoaderZone.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/LoaderZone.cs)
- [ZoneStruct.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/ZoneStruct.cs)
- [AudioZone.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Data%20and%20Utilities/AudioZone.cs)

## Context Body

This useful class lies at the heart of many of Nite-Basik's systems.  A Context Body is assigned to each actor in a scene.  Each different type of actor is assigned a type-wide Group Context ID, and each actor loaded is assigned a unique Local Context Index.  The "GroupOf" and "IndexOf" methods allow for the type of a found object to be quickly and cheaply identified and represented as an integer.  The "Same" function allows for an efficient, consistent method of checking whether or not an object is colliding with itself.  Regardless of type, [[World Objects|World-Objects]] will always return a constant value, meaning that in processing and decision making, all scenery can be treated similarly.

## Door/Loader Transition Construct/Zone

These classes represent transitions between discrete Loading zones.  When the player crosses the threshold (occluded by the door, which may be opened), the previous zone is deactivated, and the next scene is set as the new active zone.

## Droogs

Zone which displays information to be read by AI enemies within the zone, and also spawns all AI enemies at scene load.  Rather than turning non-player characters off and on in a loop, the AI characters deactivate themselves based on the status of the zone they are a member of.

## Zone Struct

This portion of the zone controls the special rendering and force components in a zone.  Particle effects, zone lighting, and expensive effects can be turned on and off through this class.

## Audio Zone

This portion of the zone sends a signal to the [[Audio Switcher|Audio-Components]], adding an audio mask to the currently playing set.

## Loader Zone

The top-level component which turns on and off functionality in a portion of the scene.  Think of it as a room.  When you're in a room, that room will be the only one containing actively rendering and updating components.
Call 'Load' to activate a scene, 'Display' to turn on rendering, and 'LockInZone' to confirm a new Zone as the current active zone, as well as activate the Audio Zone.