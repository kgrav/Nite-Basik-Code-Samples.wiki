**Music Functionality:**
- [AudioSwitcher.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/AudioSwitcher.cs)
- [AudioMask.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/AudioMask.cs)
- [AudioAnimatronix.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/AudioAnimatronix.cs)
- [Audiomation.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/Audiomation.cs)
- [MidiTimer.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/MidiTimer.cs)
- [MidiHOTLoader.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/MidiHOTLoader.cs)
- [MidiStereoRegister.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/MidiStereoRegister.cs)

**Sound Effects Functionality:**
- [SoundTable.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/SoundTable.cs)
- [StorySounds.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/StorySounds.cs)
- [WorldAudio.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/WorldAudio.cs)
- [WorldAudioUnit.cs](https://github.com/kgrav/Nite-Basik-Code-Samples/blob/master/Audio%20Code/WorldAudioUnit.cs)

For information on scripting manifests, audio masks, and audiomations, see [[Sound Scripting Guide|Sound-Scripting]].  For information on objects which use these components, see [[Actor Gameplay Components|Actor-Gameplay-Components]] and [[World Objects|World-Objects]].

## Audio Switcher/Audio Mask

The Audio Masks system (controlled by the Audio Switcher) allows for different tracks of a song to be faded out selectively, according to externally pulled triggers.  This requires a standardized multi-track composition for best results, defined by a set of individual tracks sorted by instrument type, and split up by variation on that instrument type.  This can be easily made if you have access to a multi-track version of the song you wish to use.  Certain masks can be tied to certain audio tracks, meaning some of the audio will change, but some will retain the previously loaded track.

## Audio Animatronix/Audiomation

Taking the same multi-track approach as the Audio Masks system, the Audiomations system allows for sequences of samples to be changed out on a regular interval (defined by the Midi Timer).  Tracks can be strung together into different "movements" of the song and changed when appropriate.  While the Audio Masks system is geared towards open-ended gameplay, the Audiomations system lends itself towards linear gameplay.

## MIDI Stereo Register/Timer/Hot Loader
Not a true midi system, but a system which emulates the sound design aspects that were possible on older hardware.  An array of Stereo Registers is maintained by the Audio Admin (either Masks or Audiomations), which represent different 'tracks' of the music (logically separated instrument groups; i.e. "Drums" "Bass"), as declared in the Midi Manifest.  The Stereo Register controls two Hot Loaders, one of which is off, and one of which is on.  When a change is signaled on a track, the stereo register will begin playing the next clip in the off loader, and then fade the off loader to full volume and the on loader to muted volume.  At this point, the "on" and "off" registers will switch.  The Hot Loader holds one audio clip at a time, and ensures that the timing on new clips is absolutely precise.  The Midi Timer holds references to timing information, as well as a reference to the 'null clip,' a track of silence as long as the song's clip length.

## Sound Table
This class creates a static table containing all of the sound effect clips needed for the current scene.  A set of Sound Manifests, sorted by Sound Context.  Objects which make sounds can retrieve a clip from the Sound Table with a sound context (int) and the index of the clip (within the manifest).  

## Story Sounds
This class controls a queue of audio sources that play sounds directly at the center of the Camera's audio listener range.  This is used for UI-related sounds.  The queue of Audio Sources allows for some degree of merging between clips that are played in quick succession.

## World Audio
This class maintains a queue of pre-loaded Audio Source objects (World Audio Units), which can be called from world objects via a static method, which places an Audio Unit at the requested point, and plays the requested audio clip, playing the clip at the proper point in 3D space without having the attach an Audio Source for every world object.  This, along with the Sound Table, allows for an indefinite amount of audio detail to be added to a scene, at virtually no cost.