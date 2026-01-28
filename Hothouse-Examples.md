> [!IMPORTANT]
> We (try to) keep this page up to date, so check back often and don't forget to `git pull` the repo as a habit!

## Getting the example `.bin` files

To flash these examples on your Hothouse, you will need to either:

* Setup a development environment as explained in the [10-Minute Quick Start](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start), after which, you could compile the code and flash using `make` commands

**... OR ...**

* Download the compiled binaries from the [latest release page](https://github.com/clevelandmusicco/HothouseExamples/releases) and use the [Daisy Web Programmer](https://electro-smith.github.io/Programmer/) to flash them to the Hothouse (also explained in the [10-Minute Quick Start](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start#using-the-daisy-web-programmer))

Neither approach is better than the other; it just comes down to your preference.

## Official Cleveland Music Co. examples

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

* **[Flick](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/Flick)** - A great-sounding reverb, tremolo, and delay pedal inspired by the Strymon Flint. Contributed by [Boyd Timothy](https://github.com/joulupukki)
* **[TapeSimulator](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TapeSimulator)** - A vintage tape emulation effect featuring wow and flutter modulation, tape saturation, noise, and frequency filtering to recreate the character of analog tape machines. Contributed by [David Hilowitz](https://github.com/dhilowitz). 
* **[TremVerb](https://github.com/clevelandmusicco/HothouseExamples/tree/main/src/TremVerb)** - Tremolo / reverb effect contributed by [tele_player](https://forum.electro-smith.com/u/tele_player/summary) on the [Electrosmith Forums](https://forum.electro-smith.com/t/hothouse-dsp-pedal-kit/5631/14).

## What's next?

Ready to move past the examples and create your own effects? Checkout [Creating Your Own Effects](https://github.com/clevelandmusicco/HothouseExamples/wiki/Creating-your-own-effects)!