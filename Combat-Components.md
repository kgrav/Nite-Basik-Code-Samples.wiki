**Damage Receiving**
- [Mortality.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Mortality.cs)
- [HitZone.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/HitZone.cs)
- [NumberCard.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/NumberCard.cs)
- [NumberPanel.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/NumberPanel.cs)

**Damage Causing**
- [CombatInterface.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/CombatInterface.cs)
- [MeleeWeapon.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/MeleeWeapon.cs)
- [Fist.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Fist.cs)
- [ProjectileInterface.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/ProjectileInterface.cs)
- [ProjectileWeapon.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/ProjectileWeapon.cs)

**Root Classes:**
- [AICombatInterface.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/AICombatInterface.cs)
- [Weapon.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/Weapon.cs)

## The -Interface Group
These classes manage the logical status of equipped weapons.  For projectile weapons, it handles the spawning and activation of projectiles.  Includes procedures for cancelling attacks, and the Combat Interface allows for special collision mask states.

## The -Weapon Group
Turned off/on by the Combat Interface, these classes handle collision with and damage to world objects and characters.

## Fist

This is used alternatively by the Projectile Interface and the [[Manipulator|Main-Components]].  The Projectile Interface uses it as a parent point for spawned Projectile Weapons.

## Mortality/HitZone/Number Card/Number Panel
Mortality handles actual damage caused, and can provide physical feedback, an 'invul flash' effect, and floating damage indicators (Number Card/Panel functionality). If attached to an AI Character, it will call the AI Character hit or death methods.  HitZones are placed in the child object (with collider) which represents a discrete area in which a character can be damaged.  They can also be placed in the root of the object, and will use the root object's collider.