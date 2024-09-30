## Prerequisites

* **[A Daisy Seed with 65MB of memory](https://electro-smith.com/products/daisy-seed?variant=45234245108004)** - While the 65MB is not critical, it is highly recommended. Several of the examples in this repo will not compile on the 1MB version of the Daisy Seed. Just spend the extra few dollars for the additional capacity.
* **[A Daisy development environment](https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment)** - Nothing that comes after this will work until you have the Daisy toolchain installed, configured, and functioning properly. **IF YOU CAN'T COMPILE CODE FROM [DAISYEXAMPLES](https://github.com/electro-smith/DaisyExamples), YOU WON'T BE ABLE TO COMPILE THE HOTHOUSE EXAMPLES.** So, be sure to get things working as per the Electrosmith documentation.
* **[A Cleveland Music Co. Hothouse](https://clevelandmusicco.com/hothouse-diy-digital-signal-processing-platform-kit/) (with a Daisy Seed installed)** - Whether you acquired it as a kit or fully-assembled, either will work fine.
* **Python 3.x** - The commands on this page were tested with `Python 3.10.14` aliased to the local `python` command. The python scripts in this repo have not been tested with any other version.

## Getting and initializing the code

Clone the repo:

```console
git clone https://github.com/clevelandmusicco/HothouseExamples
```

Init and build the [libDaisy](https://github.com/electro-smith/libDaisy.git) and [DaisySP](https://github.com/electro-smith/DaisySP.git) libraries; these are included as submodules:

```console
cd HothouseExamples
git submodule update --init --recursive

make -C libDaisy
make -C DaisySP
```

This will take a moment or two even on a powerful computer with a fast internet connection. There will be a lot of output from the build scripts and they'll end unceremoniously with something like:

```console
[stuff omitted...]
arm-none-eabi-ar rcs build/libdaisysp-lgpl.a  build/line.o build/balance.o build/compressor.o build/bitcrush.o [stuff omitted...] 
make[1]: Leaving directory '/some_file_path/HothouseExamples/DaisySP/DaisySP-LGPL'
Building DaisySP-LGPL
make: Leaving directory '/some_file_path/HothouseExamples/DaisySP'
```

If the build fails, the Daisy toolchain is not setup properly on your computer. Go through the [toolchain setup](https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment) again and ensure you can build the [DaisyExamples](https://github.com/electro-smith/DaisyExamples) code examples before coming back here.

## Build an example

In this quick start, we'll build the `BasicTremolo` example:

```console
cd src/BasicTremolo
make clean; make
```

This should only take a few seconds and end with output that looks like this:

```console
[stuff omitted...]
Memory region         Used Size  Region Size  %age Used
           FLASH:       81524 B       128 KB     62.20%
         DTCMRAM:          0 GB       128 KB      0.00%
            SRAM:       15736 B       512 KB      3.00%
          RAM_D2:       16704 B       288 KB      5.66%
          RAM_D3:          0 GB        64 KB      0.00%
     BACKUP_SRAM:          12 B         4 KB      0.29%
         ITCMRAM:          0 GB        64 KB      0.00%
           SDRAM:          0 GB        64 MB      0.00%
       QSPIFLASH:          0 GB         8 MB      0.00%
arm-none-eabi-objcopy -O ihex build/basic_tremolo.elf build/basic_tremolo.hex
arm-none-eabi-objcopy -O binary -S build/basic_tremolo.elf build/basic_tremolo.bin
```

The resulting `basic_tremolo.bin` will be in `src/BasicTremolo/build`.

## Flashing the Hothouse

To load an effect to your Hothouse, you will flash a compiled binary on to the Daisy Seed. There are two ways to do this: via a USB cable (using DFU), or with a JTAG/SWD debugger. In either case, you'll need to take the back of the Hothouse off the first time you flash an effect, so you can reach the Daisy Seed's buttons.

### USB (DFU)

Now that you've compiled the `BasicTremolo` code, connect the Daisy Seed (accessible via the cutout on the side of the Hothouse) to your computer with a USB cable. Then, enter flashable mode on your Daisy Seed (see pic [here](https://github.com/electro-smith/DaisyWiki/wiki/1.-Setting-Up-Your-Development-Environment#4a-flashing-the-daisy-via-usb)). Finally, flash with the following command (from the `src/BasicTremolo` directory):

```console
make program-dfu
```

It will take a few seconds to write the effect to the Daisy Seed, and the output should look something like this:

```console
[stuff omitted...]
Downloading element to address = 0x08000000, size = 81524
Erase   	[=========================] 100%        81524 bytes
Erase    done.
Download	[=========================] 100%        81524 bytes
Download done.
File downloaded successfully
Submitting leave request...
dfu-util: Error during download get_status
make: *** [../../libDaisy/core/Makefile:345: program-dfu] Error 74
```

Don't worry about `Error 74` ... it's normal 🤷🏼 

> [!TIP]
> Once you've flashed one of the examples in this repository, there is a way to put the Daisy Seed into flashable mode *without pressing the RESET and BOOT buttons on the Daisy Seed:* **HOLD DOWN THE LEFT FOOTSWITCH FOR 2 SECONDS**. The LEDs will alternately flash and the Daisy Seed will be ready to program with a new effect.
>
> ![reset-gif](https://github.com/user-attachments/assets/ecc2f62b-7adb-42c4-8da9-a02bfdb50be0)  
> *Don't be jealous of my limited edition knobbage* :wink:
>
> Read more about this in the [FAQ section of the wiki](https://github.com/clevelandmusicco/HothouseExamples/wiki/Frequently-Asked-Questions#q-how-can-i-put-the-daisy-seed-into-flashable-dfu-mode-without-pressing-the-buttons-inside-the-hothouse).

### Daisy Web Programmer

Alternatively, you can flash the Daisy Seed with a USB cable using the [Daisy Web Programmer](https://electro-smith.github.io/Programmer/).

### JTAG/SWD Debugger

If you're using a [JTAG/SWD debugger](https://electro-smith.com/products/st-link-v3-mini-debugger) (**AND WE HIGHLY RECOMMEND YOU DO** if you're doing development work!) there's no need to enter flashable mode on the Daisy Seed. Make sure the Daisy Seed has power either via the USB cable **OR** plug a 9V center-negative power supply into the Hothouse's DC jack. Now, simply run this command with your debugger attached (again, from the `src/BasicTremolo` directory):

```console
make program
```

You should see something similar to this:

```console
[stuff omitted...]
** Programming Started **
Info : Device: STM32H74x/75x
Info : flash size probed value 128k
Info : STM32H7 flash has a single bank
Info : Bank (0) size is 128 kb, base address is 0x08000000
Info : Padding image section 1 at 0x08013e74 with 12 bytes (bank write end alignment)
Warn : Adding extra erase range, 0x08013e80 .. 0x0801ffff
** Programming Finished **
** Verify Started **
** Verified OK **
** Resetting Target **
shutdown command invoked
```

Flashing the Daisy Seed with the JTAG/SWD debugger takes a fraction of the time compared to the DFU USB method, and you get the added benefit of being able to debug your code while it runs on the Daisy Seed. There are a few limitations that you may eventually discover, but we're focused on the basics of using your Hothouse here!

### VS Code

You can also do everything we just did above from within VS Code. Any of the effect projects in the `src` directory can be opened in VS Code. Use the `File -> Open Folder...` option and select the `src/BasicTremolo` directory (**NOT** the `HothouseExamples` or `src` directory):

![image](https://github.com/user-attachments/assets/9100cd52-a839-427b-9a40-7f3c8a4286f6)

> [!IMPORTANT]
> Be sure to open the effect sub-directory of `src` like the `src/BasicTremolo` example above. This ensures that the tasks in `tasks.json` and the debug executable in `launch.json` work properly.