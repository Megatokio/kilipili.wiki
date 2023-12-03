# Example Project 

**Files**
- *note: i want to include a `example.zip` in the project.*
- [[kiboard.h]]

I assume that you use cmake for building, as the pico-sdk makes that a requirement. I don't like cmake.

## CMakeFiles.txt

kilipili includes cmake files which will build it as a static library. Add kilipili as a submodule to your project and add at least the following lines at the appropriate place to your project's CMakeLists.txt:

```cmake
set(PICO_CXX_ENABLE_EXCEPTIONS 1)
set(CMAKE_CXX_STANDARD 20)
set(UNIT_TEST OFF)
set(PICO_BOARD_HEADER_DIRS ${CMAKE_CURRENT_LIST_DIR}/kilipili/boards)
add_subdirectory(kilipili)

#in target_link_libraries: 
	kilipili

#in add_executable: (recommended)
	kilipili/utilities/malloc.cpp
```

## Board description file in `/boards`

Board descriptions are taken from folder `/boards` in your project root directory as you can see from the cmake file so you don't need to add custom files to the default place in the pico-sdk to keep it clean. If you have a board with a description in the SDK then it is not neccessary to copy it over to this folder, but it may be needed if you want to make additions to it.

Otherwise create your own board description in `/boards`. You can start off by copying `kiboard.h` or any other. But see [[kiboard.h]] for the required settings.  

## kilipili options

For the options which can be set in the cmake files see [[kilipili options]].

## Minimal program

```cpp
main()
{
// VGA Video 800 x 600 pixel
// with 8x12 pixel true color attributes (character size used in PicoTerm)

#include "kilipili/Graphics/PicoTerm.h"
#include "kilipili/Graphics/Pixmap_wAttr.h"
#include "kilipili/Video/FrameBuffer.h"
#include "kilipili/Video/VideoController.h"
#include "kilipili/utilities/sm_utilities.h"
#include "pico/stdio.h"
#include <tusb.h>

int main()
{
    using namespace kio::Video;
    using namespace kio::USB;

    stdio_init_all();
    tuh_init(BOARD_TUH_RHPORT);

    auto* pixmap          = new Pixmap<colormode_a1w8_rgb>(800, 600, attrheight_12px);
    auto* framebuffer     = new FrameBuffer<colormode_a1w8_rgb>(*pixmap, nullptr);
    auto& videocontroller = VideoController::getRef();
    videocontroller.addPlane(framebuffer);
    videocontroller.startVideo(vga_mode_800x600_60);

    PicoTerm* picoterm = new PicoTerm(*pixmap);
    picoterm->cls();
    picoterm->printf("%s\n", picoterm->identify());

    constexpr char msg[] =
        "Z0123456789abcdefghijklmnopqrstuvwxyz!@$%&/()=?`'+#-.,;:_'*<>|{["
        "]}ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789abcdefghijklmnopqrstuvwxyz";
    while (picoterm->row < picoterm->screen_height - 1)
    {
        picoterm->fgcolor++;
        picoterm->bgcolor--;
        picoterm->printf("%s\n", strchr(msg, 0) - picoterm->screen_width);
    }
    picoterm->fgcolor = black;
    picoterm->bgcolor = white;

    // run state machine loop:
    for (;;) 
    {
        sm_blink_onboard_led();
        tuh_task();
        int c = USB::getChar(); // from attached USB keyboard
        if ( c > 0 ) picoterm->printf("%c", c);
    } 
}
```
