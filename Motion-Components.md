Classes:
- [DirectlyControlledMover.cs](https://github.com/kgrav/Nite-Basik-Code-samples/blob/master/Actor%20Gameplay%20Components/DirectlyControlledMover.cs)
- [AILegs.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/AILegs.cs)
- [PodMover.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/PodMover.cs)

Root Class:
- [BaseMover.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Actor%20Gameplay%20Components/BaseMover.cs)

## Directly Controlled Mover
This class includes several interrupt methods for scripted events and quick movements, as well as a two-stage jump mechanic, freeform flight, and targeted flight.  Setting a target produces alterations to movement commonly referred to as "Z-Targeting" or "Auto-Facing".  The integer codes used to describe the state machines that compute the logic are described in detail in the comments.  Includes a more accurate ground-check than Unity usually allows, as well as a function for smoothly handling world collisions.

## AI Legs
This class provides similar functions to the Directly Controlled Mover, but they are fully automated for use with non-player characters.  This class takes either a goal point or a goal direction as input, and computes the shortest rotation required to reach that direction.  This allows for smooth, accurate motion that does not appear quite as jerky or excessive as just re-setting the transform rotation, and gives the illusion of physics-based motion in a purely kinetic character.  Additionally, this class handles combat forces, and collisions with world objects and actors.

## Pod Mover
This mover uses Physics-Based movement to locomote non-player characters which bounce or slide along the ground.  This implementation allows for a 'natural' feel, synchronizing animations and sounds and handling external forces all in one place.  Incrementally rotates towards goal direction once before each force is applied.  If about to move off of a ledge, it will automatically correct to avoid falling.  If it collides with a World Object, it will rotate 100 degrees either left or right, depending on which direction is more free.