## Overview

It can be confusing understanding the differences between _mono-to-mono_, _mono-to-dual-mono_, _stereo-to-stereo_, and so on. To make it easier, some simple definitions and code examples are presented on this page.

## Definitions

Let's start with the definitions of each audio mode that stereo devices like the Hothouse are capable of:

* **Mono-to-Mono:** A single-channel input signal is processed and output as a single-channel signal, maintaining its mono format throughout. The other channel is not used. 
* **Dual-Mono:** Two independent mono signals are processed separately on two channels, often used when left and right channels each carry distinct mono signals. For example, applying different effects to two distinct mono guitar parts (... for some exceptional reason!)
* **Mono-to-Dual-Mono:** A single-channel mono input is duplicated and sent to both left and right output channels, often with each channel carrying the same signal. However, it's also common for the original and the duplicated signal to be processed separately, such as in "dry/wet" setups.
* **Mono-to-Stereo:** A single-channel mono input is processed and split into two output channels (left and right), creating a stereo effect from the mono source. For example, a mono keyboard signal processed through a stereo reverb effect.
* **Stereo-to-Stereo:** A two-channel stereo input signal is processed and output as two stereo channels, preserving the left and right channel information throughout.

It's hard to say what the most common modes would be, but it's probably fair to call dual-mono the least common given the Hothouse's pedal form factor. (It's not a piece of rack gear with two separate compressor channels, for example. Of course, you can program and use it this way if you like!)

## Examples

#### Mono-to-mono

Example coming soon...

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