This section details the setup of Sound Manifests, Audiomations, and Audio Masks.  For more information on the Audio systems, see [[Audio Components|Audio-Components]].

# Audio System Setup

To set up an Audio System, In Unity, add a child object to your Main Camera.  You can do this by right-clicking on the Camera in the Hierarchy and right-clicking "Create Empty" from the drop down list:

![Add An Empty Child To Camera](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/SoundSetuo1.png)

Add the root component of the Audio System you wish to use (AudioSwitcher or AudioAnimatronix) in this object, and create a number of child objects equal to the amount of members used in the desired manifest plus one.  The extra object is used for the Midi Timer.  At this point, the hierarchy should look something like this:

![Example Music Heirarchy](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/SoundSetuo2.png)

For each "INST" object, add a Midi Stereo Register component, and set "Member Num" to the instrument index from the manifest which will act as the source of this register. Add two child objects to each Stereo Register and add a Midi HOT Loader to both of them, setting the "index" of one to '0' and the other to '1' (mirroring the on and off values of the stereo register).  An example configuration:

![Stereo Register Configuration](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Resources/WIKI_IMAGES/SoundSetuo3.png)

Once you have these components successfully set up, you are ready to implement dynamic music.  Integers can be sent to the Audio System, and the system will play the mask or audiomation represented by that integer (from the manifest).

To set up GUI Audio, simply create a child object to the Main Camera as before, and add a "Story Sounds" Component.  Next, add an amount of child objects equal to the number of GUI Audio Sources you wish to have (at least 1).  Only an Audio Source needs to be added to each of these children.

To set up the Sound Table, add a Sound Table component to a Game Object.  It doesn't really matter which object, you add it to, but try to keep it to one per scene.  "Manifests By Context" represents the global sound table, created at scene-startup. Manifests can be accessed with their index number within this array, and tracks from that manifest can be loaded by index.  For example, using the example sound manifest below at array index 0, any object could get a reference to the Audio Clip stored at index 2 by calling `SoundTable.GetSound(0, 2)`.

To set up the World Audio, create an empty game object, then attach an Audio Source and a World Audio Unit.  Save this object as a prefab (drag from heirarchy to project window), and delete the currently existing instance from the scene.  Next, create another game object, and add a World Audio component.  Set the previously created prefab
as the World Audio's prefab to spawn, and set the count variable to the maximum number of sounds you wish to be played by the World Objects at any one time.  World Objects can call on this with an integer code, referring to the sound clip (within the World Sounds manifest), and a Vector position, referring to the point in 3D space at which to play the sound.

# Sound Manifests

There are two types of Sound Manifests used by the Nite-Basik API.  These are Midi Manifests and Sound Effects Manifest.  This file type is used to load and index lists of Audio Clips from disc, which can be accessed by the audio manager and the world's objects and characters (respectively) instantly via a numeric key.

### 'Midi' Manifests

These are used by both Audio Masks Systems and Audiomation systems.  These manifests include three major sections:
- A single line declaring the number of instruments, and the number of masks or audiomations used by the system (depending on the system used).
- Lines declaring each instrument by index and number of clips.
- Lines declaring the names and indexes of masks/audiomations.

This file is a standard text document ".txt" which includes the prefix "MIDIMANIFEST"-. An example of a valid filename would be "MIDIMANIFESTcobwebs.txt" (the example in the Resources folder), referred to as "cobwebs" in editor.

Here's an example of a Midi Manifest, used with "Cobwebs," the example song included in the [Resources](https://github.com/kgrav/Nite-Basik-Code-Samples/tree/master/Resources/Sound/BGM/MIDIFADES/D)  Folder:

    5:7:   //Five instruments, seven modifiers.
    .       //Periods indicate the end of a section
    INS:0:4:   //Instrument declaration ("INS"), Instrument 0 has 4 clips.
    0:0:Sound/BGM/MIDIFADES/D/DIST-D-BEATA:  //Declare the name of the clip (within Assets/Resources)
    0:1:Sound/BGM/MIDIFADES/D/DIST-D-BEATB:  //Do not include file suffixes (i.e. .wav) in paths.
    0:2:Sound/BGM/MIDIFADES/D/DIST-D-BEATC:
    0:3:Sound/BGM/MIDIFADES/D/DIST-D-BEATD:  //"Instrument 0 track 3 is Sound/BGM/MIDIFADES/D/DIST-D-BEATD.wav"
    INS:1:5:
    1:0:Sound/BGM/MIDIFADES/D/DIST-D-M1-BASSA:
    1:1:Sound/BGM/MIDIFADES/D/DIST-D-M1BASSB:
    1:2:Sound/BGM/MIDIFADES/D/DIST-D-M1BASSC:
    1:3:Sound/BGM/MIDIFADES/D/DIST-D-M1-BASSD:
    1:4:Sound/BGM/MIDIFADES/D/DIST-D-M1-BASSE:
    INS:2:4:
    2:0:Sound/BGM/MIDIFADES/D/DIST-D-M1-CHOR1:
    2:1:Sound/BGM/MIDIFADES/D/DIST-D-M1-CHOR2:
    2:2:Sound/BGM/MIDIFADES/D/DIST-D-M1-CHOR3:
    2:3:Sound/BGM/MIDIFADES/D/DIST-D-M1-CHOR4:
    INS:3:5:
    3:0:Sound/BGM/MIDIFADES/D/DIST-D-M1-LEAD1:
    3:1:Sound/BGM/MIDIFADES/D/DIST-D-M1-LEAD2:
    3:2:Sound/BGM/MIDIFADES/D/DIST-D-M1-LEAD3:
    3:3:Sound/BGM/MIDIFADES/D/DIST-D-M1-LEAD4:
    3:4:Sound/BGM/MIDIFADES/D/DIST-D-M1-LEAD5:
    INS:4:4:  //There must be as many instruments as indicated in Line 1.  The maximum index will be n-1,
    4:0:Sound/BGM/MIDIFADES/D/DIST-D-M1-TRUMP1: //Where n is the number of instruments.
    4:1:Sound/BGM/MIDIFADES/D/DIST-D-M1-TRUMP2:
    4:2:Sound/BGM/MIDIFADES/D/DIST-D-M1-TRUMP3:
    4:3:Sound/BGM/MIDIFADES/D/DIST-D-M1-TRUMP4:
    .    //Next Section
    0:COBWEBSD: //Names of the modifiers used by this audio system, in this case, they refer to Audio Masks.
    1:COBWEBS1:
    2:COBWEBS2:
    3:COBWEBS3:
    4:COBWEBS4:
    5:COBWEBS5:
    6:COBWEBS6:
    .  //End file.

### Sound Effects Manifests

Similar to the MIDI manifests, but instead of declaring music clips and modifiers, it declares sound effects to be read in and indexed by the Sound Table.

The Sound Manifest has two sections:
- Line 1 is an integer which declares the number of sound effects declared in the manifest (for precise allocation).
- A series of lines, each declaring an index, and the path of the sound to be stored at that index.

Sound manifest files are normal text files (".txt") accompanied by the prefix "SNDmanifest."  An example of a sound manifest file name would be "SNDmanifestWORLD.txt," and referred to as "WORLD" in editor.

An example Sound Effects Manifest would look like:

    4:  //number of sound effect clips
    . //section break
    0:Sound/FX/Misc/Wham/metalfalling: //Index the sound can be called by, followed by the path of the clip
    1:Sound/FX/Misc/Crunch/CRUNCH_BOUNCE: //CRUNCH_BOUNCH.wav can be accessed at index '1'
    2:Sound/FX/Bumps/BASH:
    3:Sound/FX/Bumps/BUBBLE: //There must be exactly as many sound effects as declared in line 1.

# Audio Masks

Audio Masks are used by the Audio Switcher system to selectively fade in new music arrangements.  An Audio Mask declares the instruments which it will affect, and the tracks which will be played by the mask.

Audio Masks contain two sections:
- Line 1 contains two integer declarations, the first is the count of instruments affected by the mask, and the second is the count of 'frames' (if > 1, will change tracks at an interval representing the master clip time).
- Section 2 contains sets of two integers each: the Instrument number, and the Track number.

Audio Masks can be named anything, but use a special file type: ".ak"
An example Audio Mask filename would be "CUSTOMMASK.ak"

An example Audio Mask looks like this (operates on the aforementioned song, "Cobwebs"):
    
     3:1: //This mask affects three tracks, and contains one frame of data.
     .
     0: //Frame 0:
     2:0: //Play track 0 in instrument 2
     3:3: //Play track 3 in instrument 3
     4:1: //Play track 1 in instrument 4
     < // '<' ends the file, '>' would signify a transition to another frame

# Audiomations
Audiomations are a bit more in-depth than masks.  These require three sections:
- Line 1 contains three integer codes: the count of instruments, the count of frames, and the count of constants.  Constants will not change clips through the animation (saves memory, loader skips these instruments)
- Section 2 declares the Constant instruments and which clip they are assigned in this audiomation.
- Section 3 declares, by frame, the tracks to be played by the non-constant instruments while this audiomation is loaded.

Audiomations can be named anything, but must use the ".am" file type suffix.  An example of an Audiomation filename would be "TESTANIM.am".  An example Audiomation file (deriving from "Cobwebs") would look like:

     5:2:1: //Five instruments, two frames, one constant
     . //Next segment
     0:1: //Treat instrument 0 as constant, play track 1
     . //Next Segment
     0: //Frame 0
     1:0: //Play track 0 in instrument 1
     2:1: //...and so on
     3:1:
     4:2:
     > //next frame
     1: //frame 1
     1:1:
     2:2:
     3:2:
     4:1:
     < //End of file.

The audiomation will cycle through the frames in sequence.