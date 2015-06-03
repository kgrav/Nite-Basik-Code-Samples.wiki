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