# Example Project 

*note: i want to include a `example.zip` in the project.*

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

Board descriptions are taken from folder `/boards` in your project root directory as you can see from the cmake file because i don't want to add custom files to the default place in the pico-sdk.



If you have a board with a description in the SDK then it _may_ be neccessary to copy it over to this folder. Otherwise create your own board description in `/boards`. You can start off by copying kiboard.h or any other. But see kiboard.h for the required settings.  
Hint: Add this file to your git's local ignore list in _$YOURPROJECT/.git/modules/kilipili/info/exclude_, not in the standard .ignore file which is part of the project. Your git client may make it easy for you.





