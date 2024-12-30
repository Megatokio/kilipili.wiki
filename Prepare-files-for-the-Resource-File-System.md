Lib kilipili provides a resource file system.
In the program it can be accessed by:
```cpp
using kio::Devices;
DirectoryPtr dir = FileSystem::openDir("rsrc:");
// or:
FileSystem::setWorkDir("rsrc:");
DirectoryPtr dir = FileSystem::openDir(".");
FilePtr file = FileSystem::openFile("myfile.txt");
```
The files can be stored compressed or uncompressed into the resource file system. Compressed files are transparently decompressed. Uncompressed files load faster and don't allocate space for the decompressor.

The resource file system is created using the desktop tool RsrcFileWriter.
This can be compiled using kilipili/desktop_tools/CMakeLists.txt. This list creates RsrcFileWriter and UnitTest.
If you want to convert images for optimized display then you must run cmake with the appropriate -D define for your board:
```
cd kilipili/desktop_tools
mkdir build
cd build
cmake -DPICO_BOARD=my_board ..
make
```

Now prepare the files. Your directory may look like this:
```
myrsrcfs/
    +-- infiles/
            +-- info.txt
            +-- large test image 594x396.png
            +-- images/
                    +-- Foo.gif
                    +-- Bar.gif
                    +-- Alpha.png
                    +-- Bravo.png
    +-- outfiles/
            +-- images/
```
The RsrcFileWriter normally takes one argument with a text file telling it what to do:
```
infiles   #1
outfiles  #2
rsrc      #3

*.txt          copy                 #4
images/*.gif   img   hwcolor W12 L8 #5
images/*.png   ham   W12 L8         #6
*594x396*png   ham                  #7
```
- #1: specify input directory, if relative then you must cd to the base directory before calling RsrcFileWriter.
- #2: specify output directory. all required directies in the output folder must already exist, they are not created.
- #3: specify that resource files should be created. this also creates the file `rsrc.cpp` in the output folder which is the file which must be linked to your project. (added to your project's cmake file.)  
      If this line is omitted, then the copied&converted files are not hex-encoded for compiled into your program.  
      This is suitable for **converting files for an SDcard**. 
- #4: a filename match pattern and the instruction what to do: *copy* as-is. If multiple patterns match then the first one is used.
- #5: create an *.img* file: These can be decoded by class Graphics/img/ImageDecoder. Some additional options are set: 
  - hwcolor: create a hardware dependent file which uses the Color model of your hardware. When building RsrcFileWriter you must set -DPICO_BORD properly!.
  - W12 L8: compress the file using a window of 12 bits (2*4k) and a look-ahead window of 8 bits. This amount of memory is required for decompression!! The file is compressed and transparently decompressed by the resource file system.
 - #6: create a `.ham` image file and compress it using the same settings. *ham* image files are a cross-breed between indexed color and hold-and-modify. Basically you load it into a 8-bit indexed color BitMap and display it using a Video::HoldAndModifyVideoPlane. This requires balancing between absolute and relative color codes and within each group selecting the best color points. This is done by desktop_tools/RgbImageCompressor. The result is pretty good but there is room for improvement. Hard contrasts result sometimes in visible artifacts.  
The HoldAndModifyVideoPlane can display PixMaps which are smaller than the video display. The maximum size for display is 600x400 pixels, but you will hardly achieve this. (Though it is possible).  
*ham* files are useful only for display of RGB images on hardware with `sizeof(Color) == 2`!
- #7: create a *.ham* file without compressing it. This not only loads faster but also does not require a decompressor for loading which leaves more memory available while loading the file.







