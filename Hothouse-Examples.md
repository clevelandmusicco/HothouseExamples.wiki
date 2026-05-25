> [!IMPORTANT]
> We (try to) keep this page up to date, so check back often and don't forget to `git pull` the repo as a habit!

## Getting the example `.bin` files

To flash these examples on your Hothouse, you will need to either:

* Setup a development environment as explained in the [10-Minute Quick Start](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start), after which, you can compile the code and flash using `make` commands

**... OR ...**

* Flash the latest compiled binaries using the [Hothouse Flasher](https://clevelandmusicco.github.io/HothouseFlasher/) also explained in the [10-Minute Quick Start](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start#using-the-hothouse-flasher))

Neither approach is better than the other; it just comes down to your preference.

## Official Cleveland Music Co. examples

### DSP Models Of Classic Analog Pedals

* [**Amnesia Delay**](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/AmnesiaDelay) - A BBD-style delay loosely-modeled on the Electro-Harmonix Deluxe Memory Man.
* [**EchoKing Tape Delay**](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/EchoKing) - A digital model of the Maestro Echoplex family of tape delay units. Three models are selectable: the EP-1 (tube, wonky vintage), the EP-2 (tube, classic warm), and the EP-3 (solid state, tight and focused). Obviously, this one implements a "pre-amp only" mode 🤓
* [**EchoKing MkII Tape Delay**](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/EchoKingMkII) - A re-imagined version of the original EchoKing above, this time with accurate component-level modelling of the the tube and transistor stages in the preamp section, as well as tape saturation, hysteresis, and ageing emulation. This one is strapped to my personal pedalboard for the foreseeable future.
* [**Glowjob Photon Vibe**](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/GlowjobPhotonVibe) - A reasonably accurate model of the original Shin-ei Uni-Vibe -- the photocell phaser/chorus pedal made famous by Jimi Hendrix and Robin Trower. I might be more proud of the name than I am of the effect.
* [**TriPhase Theorem**](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TriPhaseTheorem) - Sorta authentic digital models of three iconic 1970s analog phase shifter pedals in a single effect, switchable in real time: EHX Small Stone, MXR Phase 90 (earlier script version) and the MXR Phase 45.

### Stereo Examples

More coming soon ...

* **[StereoReverbWithTails](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/StereoReverbWithTails)** - A great-sounding reverb with pre-delay, tails, and either true stereo-to-stereo or mono-to-stereo modes
* **[HarmonicTremVerb](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/HarmonicTremVerb)** - Tremolo with rich harmonic and stereo "seasick" modes, and a stereo spring reverb effect
* **[ShimmerVerb](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/ShimmerVerb)** - Shimmer reverb with modulated reverb tails (dual-mono and due for a true stereo update)
* **ModDelay** - Coming soon ... Modulated delay with vibrato or chorus mode, and a 5-minute looper
* **[TriChorus](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TriChorus)** - Chorus effect with three voices; capable of lush 80s tones as well as totally broken sounds (making it a sort of Fuzz Factory of chorus pedals)
* **[StereoTest](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/StereoTest)** - A simple but useful utility project that generates a selectable wave type with variable frequency, amplitude, and panning options
* **[BasicSynth](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicSynth)** - Turns your Hothouse into a USB MIDI monophonic synth with multiple waveforms, Moog filter, resonance, attack and decay controls

#### Ported from [DaisyExamples](https://github.com/electro-smith/DaisyExamples/tree/master)

Most of these are mono-to-stereo for now.

* **[BasicChorus](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicChorus)** - Tweakable chorus effect
* **[BasicFlanger](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicFlanger)** - Simple flanger effect with adjustable delay and feedback
* **[BasicMultiDelay](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicMultiDelay)** - 3 delay lines, each with tweakable time and feedback
* **[BasicPhaser](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicPhaser)** - Flexible phaser with 1-8 stages (poles)
* **[BasicSpringReverb](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicSpringReverb)** - Classic spring reverb effect
* **[BasicTremolo](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/BasicTremolo)** - Tremolo as simple as it gets

## Pure Data (Pd) examples

Just a handful of examples intended to show how to use the Hothouse with Pure Data/[Plugdata](https://github.com/plugdata-team/plugdata) patches and hvcc.

* **[Pure Data (Pd) examples](https://github.com/clevelandmusicco/HothouseExamples/tree/main/pd)**

## Community contributions

> [!TIP]
> Have a great effect you want to add to the repo? **PULL REQUESTS ARE WELCOME!**

* **[Buzzbox Octa Squawker](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/buzzbox_octa_squawker)** - A versatile fuzz pedal with envelope-controlled autowah filter and octave generation. Contributed by [Chris Brandt](https://github.com/cbcbcbd). NOTE: this one provides its own `src` dir, scripts, and documentation; send any questions to Chris. 
* **[Flick](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/Flick)** - A great-sounding reverb, tremolo, and delay pedal inspired by the Strymon Flint. Contributed by [Boyd Timothy](https://github.com/joulupukki). Video demo [here](https://www.youtube.com/watch?v=RR4Hccq0VbE).
* **[Frippertronics](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/Frippertronics)** - A basic simulation of a "Frippertronics"-like effect, also loosely inspired by the Soma Cosmos. Contributed by [Jon Philpott](https://github.com/jonphilpott).
* **[Funbox-to-Hothouse](https://github.com/clevelandmusicco/HothouseExamples/tree/main/Funbox-to-Hothouse-Port)** - Earth, Mars, and Venus effects by [Keith Bloemer of GuitarML](https://github.com/GuitarML/FunBox), ported for Hothouse by [Chris Brandt](https://github.com/cbcbcbd). Again, this pseudo-sub-project goes way off piste and probably should not be included in the repo with its current directory structure; but it's also ***really*** great-sounding stuff, so ...
* **[Mulebox - DIY Reactive Load + IR Loader with Reverb](https://github.com/optilude/MuleBox)** - An awesome open source hardware and software alternative to products like the UAD Ox. In its pure form, the Mulebox uses a Hothouse PCB inside a custom enclosure with a DIY load box. However, I can confirm that you can use a standalone load box and route its output into a stock Hothouse (acting as the IR loader) with very little modification to the code. Brilliant! Demo [video here](https://www.youtube.com/watch?v=RQHTY69k00g).
* **[TapeSimulator](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TapeSimulator)** - A vintage tape emulation effect featuring wow and flutter modulation, tape saturation, noise, and frequency filtering to recreate the character of analog tape machines. Contributed by [David Hilowitz](https://github.com/dhilowitz). This is a partial port of his super-cool, super-nerdy [Equations Plugin](https://www.decentsamples.com/product/equations-synth/).
* **[TremVerb](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TremVerb)** - Tremolo / reverb effect contributed by [tele_player](https://forum.electro-smith.com/u/tele_player/summary) on the [Electrosmith Forums](https://forum.electro-smith.com/t/hothouse-dsp-pedal-kit/5631/14).

## Other

* **[CVCHothouse](https://github.com/charlesvestal/CVCHothouse)** - A collection of Hothouse/Daisy Seed experiments by [charlesvestal](https://github.com/charlesvestal).
* **[Faust-Tutorial](https://github.com/DBraun/Faust-Tutorial/tree/main)** - Holy moly, what a great multi-day course created by [Daniel Braun](https://github.com/DBraun). He takes you through the basics and all the way to flashing Faust programs onto the Hothouse using Faust's `faust2hothouse` script (Day 3). BONUS: some truly fierce effects for the Hothouse, including an adaptation of the Fairfield Circuitry Shallow Water 🔥 
* **[hothouse-effects](https://github.com/joulupukki/hothouse-effects)** - [Boyd Timothy's](https://github.com/joulupukki) personal collection of Hothouse effects.

## What's next?

Ready to move past the examples and create your own effects? Checkout [Creating Your Own Effects](https://github.com/clevelandmusicco/HothouseExamples/wiki/Creating-your-own-effects)!