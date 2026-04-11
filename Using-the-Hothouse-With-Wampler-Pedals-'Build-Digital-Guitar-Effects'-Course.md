<img width="400" alt="image" src="https://github.com/user-attachments/assets/edfcda72-ff3f-48a2-9e67-56199ea74d7d" /> 

## Overview

Wampler Pedals offers a course named [Build Digital Guitar Effects](https://www.guitarpedalcourse.com/courses/beginner-digital-guitar-effects). In the course, students build several basic DSP effects using AI and Faust ([vibe coding](https://www.google.com/search?q=vibe+coding)). It's a great course for beginners who don't know how to write code.

This article is for people who have at least **watched all of the course content!** If you haven't done that yet, much of this page will seem like an information fire hose. If that's the case, go through the course and get familiar with the ecosystems before coming back here.

### So Why Is This Article Necessary?

In *Section 5 - Hardware Setup - Making It a Pedal*, students are presented with a BOM (Bill of materials), audio buffer schematics, breadboard wiring diagrams, and instructions for drilling and constructing an enclosure for a simple three-potentiometer pedal housing for the Daisy Seed. This is a useful exercise for the newbies because it engages the learner in the down-and-dirty details of how a digital pedal interfaces with the analogue signal world where it will live: your pedalboard.

But if we're honest, many of us are allergic to breadboards and morasses of hookup wire :wink: This is why the Hothouse was created in the first place. If you're an experienced builder and understand how DSP interfaces with analogue signals, or you just want to jump right into learning the DSP development workflow, the Hothouse might be more to your liking than the three-knob test harness built in the course.

Having said that, following along with the breadboard exercises and the test harness construction is a valuable educational experience for anyone who thinks digital pedals are some sort of voodoo magick. Both approaches get you to the same place: running your own DSP effects in a pedal form factor.

### Enter The Hothouse

As mentioned, building the three-potentiometer test harness is useful from a learning standpoint, but when you want to create more complex effects requiring more potentiometers or the addition of programmable switches, the Hothouse is a natural next step.

## How To Make The Course Examples Work On The Hothouse

The course examples are implemented with [Faust](https://github.com/grame-cncm/faust). So, the examples are provided as simple `<EffectName>.dsp` files, like `3-knob-test.dsp`:

```dsp
import("stdfaust.lib");

freq = hslider("K1[knob:1]", 220, 100, 1000, 0.01) : si.smooth(0.99);
gain = hslider("K2[knob:2]", 0.2, 0, 1, 0.01) : si.smooth(0.99);
dist = hslider("K3[knob:3]", 0, 0, 1, 0.01) : si.smooth(0.99);

// If Knob 3 works, the sound will get "sharper" or more "square" as you turn it
process = os.sawtooth(freq) : ef.cubicnl(dist, 0) : *(gain) <: _, _;
```

The course instructs students to prepare and flash the example Faust programs for the Daisy Seed (and the three-knob pedal you've built) with these commands:

```
faust2daisy -sdram 3-knob-test.dsp
make 
make program-dfu
```

So, what do we have to change to make this run on the Hothouse?

### The Secret Sauce

[`faust2hothouse`](https://github.com/grame-cncm/faust/blob/master-dev/architecture/hothouse/README.md). **The Faust team created the `faust2hothouse` tool for this very purpose!** If you followed along with the course and installed Faust on your computer, you already have this tool. 🔥 

Before using `faust2hothouse`, you need to clone the [HothouseExamples repo](https://github.com/clevelandmusicco/HothouseExamples/) ([instructions](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start#getting-and-initializing-the-code)):

```
cd ~/GitHub # where we'll keep HothouseExamples
git clone https://github.com/clevelandmusicco/HothouseExamples
cd HothouseExamples
git submodule update --init --recursive
make -C libDaisy
make -C DaisySP
```

Then proceed with the other [instructions](https://github.com/clevelandmusicco/HothouseExamples/wiki/10%E2%80%90Minute-Quick-Start#build-a-hothouse-example) for a Hothouse example. Once you've successfully deployed a Hothouse example such as the `BasicTremolo`, you can compile and flash Faust code with `faust2hothouse`.

Now, anywhere the `faust2daisy` command is used in the course, it can be replaced with `faust2hothouse` (omitting the `-sdram` switch). For example:

```
faust2hothouse 3-knob-test.dsp
```

That's it. Seriously. The tool will create the appropriate C++ and Makefile, compile it, and then prompt you to put the Hothouse in DFU mode (flash mode), before flashing your program. It even handles the `-sdram` option behind the scenes for you.

For more information, see the [`faust2hothouse` README](https://github.com/grame-cncm/faust/blob/master-dev/architecture/hothouse/README.md). Actually, this is a **MUST READ** ... highly-recommended.

> [!CAUTION]
> As of mid-March 2026, there is a typo in the Makefile the `faust2hothouse` tool creates by default. See the end of this article for a [workaround](#faust2hothouse-bug-workaround) until it is fixed.

### Why This Works

In a word: _metadata_.

In the `3-knob-test.dsp` code, you see references like `[knob:1]`. This is metadata that tells `faust2hothouse` which Hothouse knob to connect to a Faust UI controller. In the case of knobs, values 1-6 are supported. To see all the supported options and how to map to the Hothouse's other controls (toggle switches and foot switches), see [this section](https://github.com/grame-cncm/faust/blob/master-dev/architecture/hothouse/README.md#hothouse-pedal) of the `faust2hothouse` README.

The examples provided in the Wampler course map the UI controllers to knobs 1, 2, and 3, which corresponds directly to the top row of knobs on the Hothouse. If you want to change that mapping, simply change the metadata values of the UI controllers. If you want to include the other controls in your effect, just declare the relevant metadata.

## `faust2hothouse` 'Bug' Workaround

As of this writing, `faust2hothouse` uses an incorrect default path value for `libDaisy` in the Makefiles it generates. Here is an example:

```make
TARGET = ex_faust

USE_DAISYSP_LGPL=1

# Library Locations
HOTHOUSE_DIR ?= ../../HothouseExamples
LIBDAISY_DIR ?= $(HOTHOUSE_DIR)/libdaisy
DAISYSP_DIR ?= $(HOTHOUSE_DIR)/DaisySP

[stuff omitted...]
```

The problem is the value of `LIBDAISY_DIR`: '`libdaisy`' *should* be '`libDaisy`' (camelCase rather than lowercase). So, that line *should* read:

`LIBDAISY_DIR ?= $(HOTHOUSE_DIR)/libDaisy`

This bug will likely be fixed. I've already submitted a pull request to the Faust project.

### Temporary Solution

Override the value of `LIBDAISY_DIR` by setting an environment variable. Just to be thorough, consider overriding all of the default values, adjusting for where you cloned the HothouseExamples repo.

#### macOS/Linux

```cmd
export LIBDAISY_DIR=~/GitHub/HothouseExamples/libDaisy
export DAISYSP_DIR=~/GitHub/HothouseExamples/DaisySP
export HOTHOUSE_DIR=~/GitHub/HothouseExamples
```
#### Windows

```cmd
set LIBDAISY_DIR=%USERPROFILE%/GitHub/HothouseExamples/libDaisy
set DAISYSP_DIR=%USERPROFILE%/GitHub/HothouseExamples/DaisySP
set HOTHOUSE_DIR=%USERPROFILE%/GitHub/HothouseExamples
```

Once the environment variables are set, you can run `faust2hothouse <filename>.dsp` as usual. This approach also gives you the flexibility to store your Faust code in a completely separate directory from HothouseExamples, as documented in the [`faust2hothouse` README](https://github.com/grame-cncm/faust/blob/master-dev/architecture/hothouse/README.md).

This will (hopefully) be unnecessary in the near future!



