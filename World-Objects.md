For Information on the Scene Transformation system, see [[Scenery Management|Scenery-Management]].
For Information on level objects that do not derive from WorldObject, see [[Level Objects|Level-Objects]].

**Root Class:**
- [WorldObject.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/WorldObject.cs)

**Classes:**
- [InspectBody.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/InspectBody.cs)
- [Item.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/Item.cs)
- [ItemInfo.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/ItemInfo.cs)
- [StaticWorldObject.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/StaticWorldObject.cs)
- [UseableWorldObject.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/UseableWorldObject.cs)
- [PhysicalWorldObject.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/World%20Object%20Functionality/UseableWorldObject.cs)

## Inspect Body

An interactive world object which loads text from a script, and displays it via the [[GUI Text|Camera-System-&-UI-Elements]] component on an interaction event.

## Item/ItemInfo
Item represents the physical manifestation of an instance of an object which may be picked up, and/or added to the inventory.  ItemInfo holds a reference to the particular item type's action methods, such as a use function, a pickup function, and a collision from throw function.  Item behaviour should be configured in editor.

## Physical World Object

Objects which are variably affected by physical forces and damage.  These objects can serve as dynamic scenery, which can shift locations but lock in place once forces have been applied.  They can also function as breakable barriers, and breakable support objects.  Upon landing on an object designated 'physical,' (bool:WorldObject.cs) the PhysicalWorldObject will initiate a check which will repeat a few times per second until the object's velocity drops below a certain cutoff point.  At this time, the object locks position and ceases to be affected by the physics engine.  This allows dynamic scenery to function smoothly as platforms according to their landing position, as their physics state relies solely on nearby support structures.  This allows for highly accurate and fairly complex environmental scripting that can be defined purely through variables and object positioning.