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
set(PICO_BOARD_HEADER_DIRS ${CMAKE_CURRENT_LIST_DIR}/boards)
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