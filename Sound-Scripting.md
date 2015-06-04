This section details the setup of Sound Manifests, Audiomations, and Audio Masks.  For more information on the Audio systems, see [[Audio Components|Audio-Components]].

# Sound Manifests

There are two types of Sound Manifests used by the Nite-Basik API.  These are Midi Manifests and Sound Effects Manifest.  This file type is used to load and index lists of sound effects from disc, which can be accessed by the audio manager and the world's objects and characters (respectively) instantly via a numeric key.

### 'Midi' Manifests

These are used by both Audio Masks Systems and Audiomation systems.  These manifests include three major sections:
- A single line declaring the number of instruments, and the number of masks or audiomations used by the system (depending on the system used).
- Lines declaring each instrument by index and number of clips.
- Lines declaring the names and indexes of masks/audiomations.

This file is a standard text document ".txt" which includes the prefix "MIDIMANIFEST"-. An example of a valid filename would be "MIDIMANIFESTcobwebs.txt" (the example in the Resources folder), referred to as "cobwebs" in editor.

Here's an example of a Midi Manifest, used with "Cobwebs," the example song included in the [Resources] Folder (https://github.com/kgrav/Nite-Basik-Code-Samples/tree/master/Resources):

    `5:7:   //Five instruments, seven modifiers.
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
    .  //End file.`

### Sound Effects Manifests

Similar to the MIDI manifests, but instead of declaring music clips and modifiers, it declares sound effects to be read in and indexed by the Sound Table.

The Sound Manifest has two sections:
- Line 1 is an integer which declares the number of sound effects declared in the manifest (for precise allocation).
- A series of lines, each declaring an index, and the path of the sound to be stored at that index.

Sound manifest files are normal text files (".txt") accompanied by the prefix "SNDmanifest."  An example of a sound manifest file name would be "SNDmanifestWORLD.txt," and referred to as "WORLD" in editor.

An example Sound Effects Manifest would look like:

    `4:  //number of sound effect clips
    . //section break
    0:Sound/FX/Misc/Wham/metalfalling: //Index the sound can be called by, followed by the path of the clip
    1:Sound/FX/Misc/Crunch/CRUNCH_BOUNCE: //CRUNCH_BOUNCH.wav can be accessed at index '1'
    2:Sound/FX/Bumps/BASH:
    3:Sound/FX/Bumps/BUBBLE: //There must be exactly as many sound effects as declared in line 1.`