## kilipili options

kilipili defines some options in it's cmake files. Your IDE should allow you to change them without modifying the CMakeLists.txt files.

**VIDEO_MAX_SYSCLOCK_MHz**  
The `Video::start()` function sets the system clock to a frequency based on the passed setting and based on calculated requirements. This setting let's you adjust how high the system clock can be set. From my experiments 290 MHz is the general 'just still safe' value.

**VIDEO_OPTIMISTICAL_A1W8_RGB**  
The scanline render function for colormode `a1w8_rgb` (truecolor attributes 
with 1 bit / pixel in the bitmap and 8 pixel wide attributes) can use a variant
which optimizes based on the screen contents. This allows highest video resolution
up to 1280\*768 to be displayed in this mode. But if the screen contents becomes too 
colorful, then the video display will fail. (rolling screen contents displayed as 
the pixel supply can't catch up.) Because the test, whether a pixel octet can be 
optimized or not takes time, the overall time for the bad cases takes even longer 
than non-optimized. Specifically 1024\*768 is also not guaranteed to display colorful 
contents properly, while 1024\*768 can \*just\* be displayed without optimization 
regardless of the screen contents.  

**VIDEO_RECOVERY_PER_LINE**  
This enables a test for scanline buffer underflow in each scanline. The advantage is,
that the video display recovers fast, just displaying single wrong lines. The 
disadvantage is, that this test takes time and makes even more scanlines fail. 
Specifically with this option enabled, screen resolution 1024\*768 without 
VIDEO_OPTIMISTICAL_A1W8_RGB misses some lines per frame while with this option disabled 
it \*just\* works.		

**VIDEO_SUPPORT_200x150_A1W8_RGB**  
**VIDEO_SUPPORT_400x300_A1W8_RGB**  
The scanline renderers are optimized for word-aligned access where possible. Especially the a1w8_rgb mode (8 pixel wide true color attributes) is optimized to the max to make video resolution of 1024x768 in this mode possible. Unlucky enough, 400x300 is only half-word-aligned and 200x150 even has an odd line width. If you want to use these modes for low-res low-memory colorful content you can enable support for these modes. The major drawback is that this adds code to the very limited scratch x area. Therefore set them to off if you don't need them. They are enabled by default just if someone doesn't read this. **;-)**



**USB_KEY_DELAY1**  
**USB_KEY_DELAY**  
The `USB::getChar()` function auto-repeats keys. These are the settings in ms for you to adjust.

**TEMPMEM_POOL_SIZE_CORE0**  
kilipili contains my cstring library which requires a tempmem pool for storing temporary strings, mostly results of string functions. On a desktop computer the pool grows indefinitely until the program decides to flush it. On a microcontroller this is not an option and a cyclic buffer is used instead and strings are overwritten when the allocation wraps around. If you decide to use the cstring library yourself or make otherwise heavy use of this feature you may want to increase this size. For kilipili itself 2k is already overkill.

**TEMPMEM_POOL_SIZE_CORE1**  
Same for core 1. Core 1 is dedicated for the video engine which currently uses no cstrings. Therefore setting this size to zero is ok. But if you run additional code on core1 or in the future this size may need to be set.

