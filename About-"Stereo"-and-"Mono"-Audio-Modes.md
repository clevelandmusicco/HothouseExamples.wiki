## Overview

It can be confusing understanding the differences between _mono-to-mono_, _mono-to-dual-mono_, _stereo-to-stereo_, and so on. To make it easier, some simple definitions and code examples are presented on this page.

## Definitions

Let's start with the definitions of each audio mode that stereo devices like the Hothouse are capable of.

### The Workhorses

* **Mono-to-Mono:** A single-channel input signal is processed and output as a single-channel signal, maintaining its mono format throughout. The other channel is not used.
* **Mono-to-Dual-Mono:** A single-channel mono input is (usually) processed, then duplicated and sent to both left and right output channels, each carrying the same signal.
* **Mono-to-Stereo:** A single-channel mono input is processed and split into two output channels (left and right), creating a stereo effect from the mono source. For example, a mono keyboard signal processed through a stereo reverb effect.
* **Stereo-to-Stereo:** A two-channel stereo input signal is processed and output as two stereo channels, preserving the left and right channel information throughout.

### The Outliers

* **Dual-Mono:** Two independent mono signals are processed separately on two channels, where left and right channels each carry distinct mono signals. For example, applying the same (Or different!) processing to two distinct mono guitar parts.

It's probably fair to call **dual-mono** the least common mode in our case, given the Hothouse's pedal form factor. (It's not a piece of rack gear with two separate compressor channels, for example. Of course, you can program and use it this way if you like!)

## Examples

For consistency, all of the examples will use `daisysp::ReverbSc` because it has stereo inputs and outputs. The **mono-to-mono** example is the only complete code example; those that follow only present the code in the `AudioCallback` that makes them different.

#### Mono-to-mono

Since the vast majority of guitar amplifier setups are mono, this is the typical mode for mono effects you find on a guitar pedal board. There are no controls for reverb decay, level, etc. here; we're just focused on how the audio channels and code interact.

> [!IMPORTANT]
> By convention,`in[0]` is wired to the tip of the Hothouse's TRS stereo input jack and is considered the left channel. `in[1]` is wired to the ring and considered the right channel. **So, when you plug a mono (TS) cable in, your code can access the signal at `in[0]`.** The ring of the jack is shorted to ground, so there will be no audio at `in[1]`.
>
> The same is true for the TRS stereo output jack: `out[0]` is the tip, T, or left, and `out[1]` is the ring, R, or right. The ring is shorted to ground when a mono cable is inserted.
>
> :bulb: **TIP** :bulb: Even if you are writing code with solely mono processing on the left channel in mind (for example, a mono guitar delay pedal), it's best practice to mute (write zeroes to) the unused right output channel. This ensures that if someone ever does use a stereo output cable, there won't be any unintended noise on the right channel.

```cpp
#include "daisysp.h"
#include "hothouse.h"

using namespace clevelandmusicco;
using namespace daisy;
using namespace daisysp;

Hothouse hw;
ReverbSc reverb;

void AudioCallback(AudioHandle::InputBuffer in, AudioHandle::OutputBuffer out, size_t size) {
  for (size_t i = 0; i < size; ++i) {
    float dry_sig = in[0][i];  // Only use the left input
    float wet_l, wet_r;

    // Pass mono signal to reverb's left and right input;
    // wet_l and wet_r are the outputs
    reverb.Process(dry_sig, dry_sig, &wet_l, &wet_r);

    out[0][i] = dry_sig + 0.5f * (wet_l + wet_r);  // Sum processed left and right
    out[1][i] = 0.0f;                              // Mute the unused channel
  }
}

int main() {
  hw.Init();
  hw.SetAudioBlockSize(48);
  hw.SetAudioSampleRate(SaiHandle::Config::SampleRate::SAI_48KHZ);
  reverb.Init(hw.AudioSampleRate());
  hw.StartAdc();
  hw.StartAudio(AudioCallback);

  while (true) {
  }
}
```

#### Mono-to-dual-mono

Example coming soon...

#### Mono-to-stereo

This is likely to be one of the most common modes you will work with. An example using `daisysp::Chorus`:

```cpp
  for (size_t i = 0; i < size; ++i) {
    if (!bypass) {
      // Process the mono input with a stereo effect
      auto dry_sig = in[0][i];
      chorus.Process(dry_sig);

      // Send the stereo-processed outputs to left and right out
      out[0][i] = chorus.GetLeft() * 2;
      out[1][i] = chorus.GetRight() * 2;
    }
  }
```

A typical variation if this pattern mixes the dry mono input signal with the stereo-processed output. This is essentially mixing two distinct modes; for example:

1. The mono input sent to both output channels dry (mono-to-dual-mono);
2. The mono input processed through a stereo reverb effect (mono-to-stereo mode).

#### Stereo-to-stereo

Example coming soon...