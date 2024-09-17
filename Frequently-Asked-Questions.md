Below is a list of questions that are frequently asked. This is a living document, so check back often.

### Q. Why does it say #HEYJELLYBEAN on the back of the main PCB?

A. [This is why](https://www.gofundme.com/f/hopeforhealing-support-joe-ruotos-battle-a). Joey (a.k.a. Jellybean) and I met at Berklee College of Music in Boston, MA in the early 1990s and we were roommates during and after college. He's been my best friend ever since and he even married my cousin to make us officially relatives. #HEYJELLYBEAN is an inside joke that will be printed *somewhere* on all Cleveland Music Co. products going forward.

### Q. Where can I find the Hothouse schematic(s)?

A. Right here.

**The mono version:**

![main](https://github.com/user-attachments/assets/e188c8e9-03ed-448f-8c50-e51338edc8d3)  
*The Main PCB (right-click and open in a new window or tab)*

![sw_led](https://github.com/user-attachments/assets/632efdb6-b7bc-4f02-90d9-d861cda98834)  
*The Footswitch & LED PCB*

> [!NOTE]
> Yes, there's a seemingly unnecessary ribbon cable in the mono version of the Hothouse (the long ribbon cable from the I/O PCB could just go straight to the main PCB instead of routing through the footswitch PCB). This is simply because the extra space on the footswitch PCB may be used for true bypass switching in a future version. The extra ribbon cable makes the main PCB forward-compatible. But none of this matters if you only need to see the schematic to help you better understand how your code interacts with the hardware.

**The stereo version:**

![image](https://github.com/user-attachments/assets/3b81dbbf-c805-4ad1-b7f0-682b274ea586)  
*The Main PCB (right-click and open in a new window or tab)*

![image](https://github.com/user-attachments/assets/2f508bec-98a4-4cea-8b90-7e27fb3d4e01)  
*The Switching & LED Daughterboard*

![image](https://github.com/user-attachments/assets/fdcf3800-e20c-4987-839c-d6614ebb30d5)  
*The DC Power & Audio I/O Daughterboard*

### Q. DaisySP-LGPL classes like ReverbSc aren't recognized by VS Code IntelliSense. Why?

A. The short answer is, "It's hard to say."

Multiple users have reported this but we haven't been able to reproduce it in our development environments (which run Ubuntu Linux 24.04). Apparently, in some VS Code configurations, the projects will compile just fine whether from the command line or using the tasks in `tasks.json`, but IntelliSense simply doesn't resolve the LGPL classes at development time.

Currently, the best fix seems to be to explicitly include the DaisySP LGPL header file. This line is added for you by the `create_new_proj.py` script, but it is commented out:

```cpp
[...]
// Needed for some VS Code configs; uncomment if ReverbSc
// and other LGPL stuff is not recognized by Intellisense ¯\_(ツ)_/¯
// #include "daisysp-lgpl.h"
#include "daisysp.h"
#include "hothouse.h"

using clevelandmusicco::Hothouse;
using daisy::AudioHandle;
[...]
```

So, if you run into this problem, try adding or uncommenting that line.

Another option might be to add it to the defines in the `c_cpp_properties.json` file:
```json
"defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "USE_DAISYSP_LGPL"
            ],
```

This works because you're forcing the IntelliSense engine to use the same `-D` flag as is defined in the Makefile at compile time. (See the [schema reference](https://code.visualstudio.com/docs/cpp/c-cpp-properties-schema-reference); the defines is "a list of preprocessor definitions for the IntelliSense engine to use while parsing files".)

Still another option (to be used as a last resort) is to add a macro to the top of your `.cpp` file: `#define USE_DAISYSP_LGPL=1`. However, this is not recommended for [various reasons](https://google.github.io/styleguide/cppguide.html#Preprocessor_Macros).

### Q. `uint32_t` is not recognized as a valid type by VS Code IntelliSense. Why?

A. In some development setups, code with variables of type `uint32_t` will compile without issue, but IntelliSense annoyingly does this:

![image](https://github.com/user-attachments/assets/7478248b-91af-4891-8638-02e8abeb9fdc)  
*variable "uint32_t" is not a type name*

A more detailed explanation is available [here](https://stackoverflow.com/questions/53713543/uint32-t-does-not-name-a-type-vscode-with-stm32-in-windows), but to fix it, we need to add the Daisy Seed micro controller to the defines in the `c_cpp_properties.json` file.

```json
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE",
                "STM32H750xx"
            ],
```

This is essentially the same situation as the LGPL question above, in that we need to define the preprocessor that matches the `-D` flag used by our Makefile, which is `-DSTM32H750xx`.

This has been added to the blank template project and is included in projects that were created with the `create_new_proj.py` helper script, as seen in [this commit](https://github.com/clevelandmusicco/HothouseExamples/commit/94102b381de2c7a182a20b44de46b10ecd1e01eb).

