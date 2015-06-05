**Camera Classes:**
- [FASTACTIONCAMERA.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/FASTACTIONCAMERA.cs)
- [TargetArrow.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/TargetArrow.cs)
- [TargetHelper.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/TargetHelper.cs)

**UI Classes**
- [GUICharLoader.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/GUICharLoader.cs)
- [GUIText.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/GUIText.cs)
- [UIHealthProbe.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/UIHealthProbe.cs)
- [UISoulProbe.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/UISoulProbe.cs)
- [UIAbilityProbe.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/UIAbilityProbe.cs)
- [WorldInteractButton.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Camera%20and%20UI/WorldInteractButton.cs)

##Fast Action Camera
A camera script suited for fast-paced action platforming gameplay in an indoor environment.  The focal point, which the camera looks at, and the motion tracker, which the camera moves with, can be assigned separately.  The camera automatically moves to avoid scenery that occludes the look point.  The camera positions itself automatically, but puts the player in control of the viewing angle relative to the motion hook.  Usually, it is useful to create an object which smooths out the motion of the target, and set that object as the look point.  Additionally, the desired camera distance can be toggled, from a pre-defined set of distances.

##Target Helper
An implementation of the aforementioned look point component.  This component helps adjust the focus of the camera.  It mirrors the motion of the set target, but moves independently.  This object accelerates at a slow rate towards the target's move direction, ultimately placing itself slightly in front of the target (if the target is moving), or directly on the target (if the target is not moving).  If the target is targeting another object, the look probe will place itself at the midpoint between the two objects (but slightly closer to the motion hook object), giving the camera a wide angle view of the battle.  If this object intersects with the scenery, set the camera to move with the motion hook target, to avoid having the camera spaz out trying to avoid scenery in front of something that is within a piece of scenery.  It is not a good idea to enable physics or collision on this object, as this can cause noticeable camera glitches.  It is better to accurately position the Target Helper manually, and have it check a trigger zone for collisions, so it can tell the camera when it's in a wall.

##Target Arrow
This class is a mix between a UI element and a Camera element.  The Target Arrow serves two functions.  If the player is targeting (auto-facing) an object or character, this class will signal the Target Helper to shift to the targeting position, and this will also provide a targeting reticule (displayed in the demos as a downward-facing arrow), indicating which object or character the player is targeting.

##GUI Char Loader
Creates a static table of character sprites which may be referenced by scene objects.  Currently, I have numbers added to this.  An example of an implementation of this method can is the [[Number Card|Combat-Components]].  In that example, the Char Loader is set up to load sprites from the numbers 0-9, into an array where the indexes match the number.

##GUI Text

Component for displaying message boxes onscreen.  Messages are sent from [[World Objects|World-Objects]] to the message window, which pauses the game and creates a text crawl effect from an array of strings received from the World Object.

##UI Health/Soul/Ability Probe

Components which query certain values from the player character, and visually represent them.  Pretty lean components- will add more visual effects.

## World Interaction Button

Part of the UI which controls a sprite representing the "Use/Interact" Button.  It hovers above the item that the player character would interact with if the Use/Interact button were pressed.  It will not be displayed if not interactive object is in range.