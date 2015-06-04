This page details two examples from a game which is being constructed with Nite-Basik.  The example game is titled "On The Beach," an action-adventure game.  

# Cast (The Header Scripts)

**Liz**

![Liz](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofme.png)

**Class:** [Liz.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Example%20Implementations/Liz.cs)

The playable character shown in the samples, Liz was designed as an expressive and easy-to-animate character.  The reasoning behind this is if a character is easier to animate, I can quickly and easily add new moves when needed, or make adjustments, and everything will still look probable and intentional.   Liz is set up as a hybrid between the action combat gameplay styles of stylish action games, the exploration and traversal of 3D platformers, and the weighty feel and special abilities of action role-playing games.  Liz.cs processes frame data in four stages:
- Read component input
- Read controller input, and decide which signal "wins"
- Process game logic
- Decide animation state

This multi-stage update loop creates a standard template for housing the immensely complex state logic required for a main character of such mechanical breadth.  This Header Script controls the activities which are executed in fine detail by the [[Actor Components|Actor-Gameplay-Components]], ensuring that any state reached is a correct state.

To check out a couple of Liz's special Abilities, see:
- [LIZLeafSpin.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Example%20Implementations/LIZLeafSpin.cs)
- [LIZDrillDash.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Example%20Implementations/LIZDrillDash.cs)

**Homunculus**

![Homunculus](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofHom.png)

**Class:** [Homunculus.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofHom.png)

The Homunculus is a fairly simple melee attacker.  Every frame, it checks data from the AI Vision component, and decides current state based on the context of the seen object (if any).
-  If it sees the World Object context, it will rotate its movement direction in order to avoid the barrier.
-  If it sees the player character context, it will switch to its attack state if not already in it
-  If it sees another Homunculus, it will rotate its movement direction to avoid the seen friend.
-  Otherwise, it is idle, and will wander randomly

The Homunculus uses a finite-state machine inspired design, and uses a major signal, and a minor signal.
The major signal is used to determine total state, defaulting to -1 for no state, and 0 for idle state.  The minor state is set to '0' when a state has been chosen, and sets to '1' once state logic has been executed.  This is useful for avoid states, as we can send a single rotation signal to the mover.  The logic will only execute when the minor state is 0, if the major state is an avoid state.

To avoid getting stuck in improper states, the Homunculus uses a Random Signal.  This signal executes on a random timed interval, and checks to see whether or not state logic has been executed and can be considered finished.  The state will change here if so.

More detailed information on the Homunculus can be found within the comments in the code.

**William:**

![William](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/William.png)

**Class:** [William.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Example%20Implementations/William.cs

William is a highly specialized AI Character which moves around using the [[Pod Mover|Motion-Components]], and throws [[Poisonous|Level-Objects]] Bombs from a [[Projectile Interface|Combat-Components]].  William uses physics-based motion, which enables him to naturally bounce off of obstacles in his path and receive weapon damage without adding too much extra logic.  Instead of highly complex motion procedures, William uses a multi-stage combat function in order to properly sync the sound effects, weapon spawning, and throwing effects with the animation.  William features a sort of experiment in programming a "personality" into rigidly gameplay-oriented AI.  If he successfully hits a target with a bomb, he'll pause for a moment to laugh at his target.  This leaves him open to an attack.

William also uses a random signal, serving the same function as the Homunculus's, even though William's logic works quite differently.  If an instance is stuck in an improper state, the random signal will force the instance back into a proper state.