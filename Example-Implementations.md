This page details two examples from a game which is being constructed with Nite-Basik.  The example game is titled "On The Beach," an action-adventure game.  

# Cast

**Liz**

![Liz](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofme.png)

**Class:** [Liz.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Example%20Implementations/Liz.cs)

The playable character shown in the samples, Liz was designed as an expressive and easy-to-animate character.  The reasoning behind this is if a character is easier to animate, I can quickly and easily add new moves when needed, or make adjustments, and everything will still look probable and intentional.   Liz is set up as a hybrid between the action combat gameplay styles of stylish action games, the exploration and traversal of 3D platformers, and the weighty feel and special abilities of action role-playing games.  Liz.cs processes frame data in four stages:
- Read component input
- Read controller input, and decide which signal "wins"
- Process game logic
- Decide animation state

This multi-stage update loop creates a standard template for housing the immensely complex state logic required for a main character of such mechanical breadth.  This Header Script controls the activities which are executed in fine detail by the [[Actor Components|Actor-Gameplay-Components]], ensuring that any state reached is a correct state.

**Homunculus**

![Homunculus](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofHom.png)

**Class:** [Homunculus.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/armyofHom.png)
