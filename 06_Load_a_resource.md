# Adding Resources (e.g. bitmap images, fonts, svg files)

These steps use a bitmap as an example, but the same approach applies for fonts and SVG files.

1. Place `png` or `jpg` files in the resources/img sub folder of your iPlug2 project `MyPlugin/resources/img/MyPng.png`
2. Add filename as macro in `config.h`, to reference the file e.g.

```cpp
#define MYPNG_FN "MyPng.png" 
```
3. On macOS/iOS the file will be automatically copied to the "bundle", e.g. the .vst or .component, when you compile.
   When compiling for the web the resource will be automatically packaged.

   On Windows, there is an extra step. You need to use Visual Studio to edit the file `MyPlugin/resources/main.rc`. You can also use a text editor if you know what you are doing.

    * select "View" -> "Resource View"
    * right click main.rc and select "Resource Includes...". If main.rc has a red cross, you need to make sure you don't have main.rc or resource.h open as a text file in Visual Studio.
    * In the "Compile-time directives" box at the bottom add your resource e.g.

   ```cpp
   #include "..\config.h"
   ROBOTO_FN TTF ROBOTO_FN
   MYPNG_FN PNG MYPNG_FN
   ```

4. Load Bitmap in the Layout Func (MyPlugin.cpp constructor)
```cpp
const IBitmap bitmap1 = pGraphics->LoadBitmap(MYPNG_FN, 1/* num frames*/);
```

# Baked-in Binary Resources

You can also convert resources to binary files using `Scripts/bin2c.py`. This has the advantage of making the resource instantly portable (you don't need to add it manually to your windows rc file etc, and also hiding the resource from the macOS bundle.

```bash
bin2c.py roboto.cpp roboto.hpp Roboto-Regular.ttf ROBOTO_REGULAR
```

This gives you a header file and a .cpp file, which you need to add to your iPlug2 project/targets. The header looks something like this...

```c++
#pragma once

#include <stdint.h>

#ifndef RESOURCE_T_DEFINED
#define RESOURCE_T_DEFINED
struct resource_t {
  resource_t(const char* name, const uint8_t* data, uint32_t size) : name(name), data(data), size(size) {}
  const char* name; const uint8_t* data; const uint32_t size;
};
#endif

extern const uint8_t ROBOTO_REGULAR[145348];
extern const int ROBOTO_REGULAR_length;
```

You can then load the font like this:

```c++
  pGraphics->LoadFont("Roboto-Regular", (void*) ROBOTO_REGULAR, ROBOTO_REGULAR_length);
```

# Inlining SVGs

Lastly for SVGs you can inline the SVG code in your C++ code. You need to make sure the svg code doesn't use double quotes.

```c++
    static const char* mySVG = R"(<?xml version='1.0' encoding='UTF-8' standalone='no'?>
    <!DOCTYPE svg PUBLIC '-//W3C//DTD SVG 1.1//EN' 'http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd'>
    <svg width='100px' height='100px' viewBox='0 0 1024 1024' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' xml:space='preserve' xmlns:serif='http://www.serif.com/' style='fill-rule:evenodd;clip-rule:evenodd;stroke-linejoin:round;stroke-miterlimit:2;'>
    // YOUR SVG
    </svg>
    )";
    
    auto svg = pGraphics->LoadSVG("MySVG", (const void*) mySVG, strlen(mySVG), "px", 72.f);
    pGraphics->AttachControl(new ISVGControl(b, svg));
  };
```