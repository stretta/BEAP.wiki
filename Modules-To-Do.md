### BEAP
* More flavors of waveshapers and distortion
* Envelope - ASR
* Envelope - decay
* Sequencer - Trigger (mgd)
* Overdrive
* FFB - static 15-ch fixed filter bank with ƒc at moog ffb standard
* use 2D.wave~ with custom wavetable
* Crossfade
* Arbitrary Bi Polar Break Point Envelope (use function~)
* VC Mixer
* Karplus Strong generator (use gen~ karplus strong)
* CV events that get fired at certain long-form metronomic times
* Simulated 258
* Simulate harmonic animation section of AFG

**Morphing preset mixer**
OK, this is not going to work, unfortunately. pattr is fine for remembering presets, but it just absolutely chokes if I ask it to interpolate a modest patch. Not even 100ms intervals. This makes me sad. I guess I could make some interpolating control voltages things, but that isn't hardly the same thing. It means you can't write a patch, explore the parameters to achieve a different feeling, store that and interpolate the presets. It could serve as like a child preset generator. You could pick to parents and the genetic weighting of each parent and then write the child patch. 

***

* Delay Compensation
* Report the timing of two signals
* Morphing Preset manager


### monome subsystem
* device manager (serialosc input)
* router
* fromarc
* toarc
* plane
* polygome

### MIDI
* transpose (semitone offset)
* MIDI note to voltage
* voltage to MIDI note
* gate to bang
* bang to gate
* scale and bias
* sample and hold