### BEAP
* More flavors of waveshapers and distortion (use macro osc model to load in wave shaper models)
* FFB - static 15-ch fixed filter bank with ƒc at moog ffb standard
* VC Mixer
* CV events that get fired at certain long-form metronomic times
* Simulated 258
* Simulate harmonic animation section of AFG
* Frequency shifter with VC for shift (and +/- outputs)

**Morphing preset mixer**
OK, this is not going to work, unfortunately. pattr is fine for remembering presets, but it just absolutely chokes if I ask it to interpolate a modest patch. Not even 100ms intervals. This makes me sad. I guess I could make some interpolating control voltages things, but that isn't hardly the same thing. It means you can't write a patch, explore the parameters to achieve a different feeling, store that and interpolate the presets. It could serve as like a child preset generator. You could pick to parents and the genetic weighting of each parent and then write the child patch. 

***

* Delay Compensation
* Report the timing of two signals

### monome subsystem