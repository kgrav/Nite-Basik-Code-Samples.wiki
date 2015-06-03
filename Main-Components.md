**Classes:**
- [Ability.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Ability.cs)
- [AbilityManager.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/AbilityManager.cs)
- [DirectlyControlledMover.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/DirectlyControlledMover.cs)
- [Inventory.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Inventory.cs)
- [InventorySlot.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/InventorySlot.cs)
- [StaticInventorySlot.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/StaticInventorySlot.cs)
- [Manipulator.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Manipulator.cs)
- [Fist.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Fist.cs)
- [ParticleChild.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/ParticleChild.cs)
- [TrailChild.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/TrailChild.cs)
- [ParticleManager.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/ParticleManager.cs)
- [VitalBody.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/VitalBody.cs)
- [VitalStat.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/VitalStat.cs)

**Base Class:**
- [MAIN_CHARACTER.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/MAIN_CHARACTER.cs)

## Ability/Ability Manager/Vital Body/Vital Stat

Classes which coordinate the 'Special Abilities' (or, Action Skills, Magic) of the main character.  AbilityManager holds references to the Abilities, and keeps track of whether or not they can be unlocked, whether or not they are activated, and whether or not they can be activated.  The Abilities feature a 3-5 stage functional envelope.  They have a function which calls once when they are started up, a function which calls once for every frame the ability is active, and a function that calls when the ability deactivates.  Additionally, they may contain an 'Attack Modification' and a 'Jump Modification' - additional effects that take place when a button is pressed during activation, and should be resolved in update loop.  The VitalBody and the VitalStat keep track of values such as MP for the ability manager.

## Directly Controlled Mover

See [[Motion Components|Motion-Components]].

## Inventory/Inventory Slot/Static Inventory Slot

Components which keep track of the Items held by the player character.  Inventory Slot is for consumable and otherwise temporary objects.  Static Inventory Slot is for objects which are part of a global collection.

See Also: [[World Objects|World-Objects]]

## Fist/Manipulator

The Manipulator enables interaction with Items and Usable Objects.  Every time a pre-defined period of time elapses, the Manipulator will check a sphere around the player.  The closest Interactive Object (if any) and the closest Item (if any) will be stored, and the [[Interact Probe|HUD-Components]] will appear above the closest item.  This represents the receiver of the next interact button press (if any).  Found items will take precedence over found interactive objects, as the former can be moved to a different location by the player, and the latter usually cannot. In this case, the Fist is the transform which an item picked up by the Manipulator will be parented to.

See Also: [[World Objects|World-Objects]]

## Particle Manager/Particle Child/Trail Child

Particle Manager allows for particle systems within the character's Game Object hierarchy to be turned off and on on command.  This is useful for special moves.  The Particle Child displays a particle effect while active, and can also be set to play a sound.  The Trail Child creates a Trail, which is parented to one or more pre-determined Transform (preferably within the parent Game Object's hierarchy).