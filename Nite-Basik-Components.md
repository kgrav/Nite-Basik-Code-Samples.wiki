This section of the wiki gives a general overview of the basic components of the Nite-Basic framework.  For information about specific implementations of these components, refer to [[Example Implementations|Example-Implementations]].

The major functionality displayed in these samples can be broken up into five parts.
# Actor Gameplay Components

These code samples are automated components meant to consolidate common player and non-player character actions, such as those relating to combat, statistics, special abilities, motion, and artificial intelligence.  Discrete design elements are separated categorically into components which may then be coordinated within a Header Script (see [[Example Implementations|Example-Implementations]]).

# Audio Code

This section contains information about the Audio Code components, including the GUI Sound implementation, the Sound Table implementation for actors and world objects, and the Audio Mask Dynamic Music System.

# Camera and UI

This section discusses the Camera and UI elements provided by the system.  This includes an adaptive camera motion system, which smoothly follows the player character while avoiding barriers.

# Data and Utilities

Documentation of the Loading Zones, which allow for the streaming of large, detailed indoor maps split up into discrete rooms.  Also, various data structures and primitives used throughout the project.

# World Object Functionality

World Objects are perceived as possibly-interactive barriers in code.  A WorldObject-deriving component would be attached to every piece of static geometry in a scene, and every item, ideally.  Deriving from one class allows objects to interact and be interacted with across standardized protocols, and allows for real-time adjustment of object physics.  This section also contains documentation on the experimental whole room transformation system. 