# Adding Resources (e.g. bitmap images, fonts, svg files)

These steps use a bitmap as an example, but the same approach applies for fonts and SVG files.

1. Place `png` or `jpg` files in the resources/img sub folder of your iPlug2 project `MyPlugin/resources/img/MyPng.png`
2. Add filename as macro in `config.h`, to reference the file e.g.
```
#define MYPNG_FN "MyPng.png" 
```
3. On macOS/iOS the file will be automatically copied to the "bundle", e.g. the .vst or .component, when you compile.
   When compiling for the web the resource will be automatically packaged.

   On Windows, there is an extra step. You need to use Visual Studio to edit the file `MyPlugin/resources/main.rc`. You can also use a text editor if you know what you are doing.

    * select "View" -> "Resource View"
    * right click main.rc and select "Resource Includes...". If main.rc has a red cross, you need to make sure you don't have main.rc or resource.h open as a text file in Visual Studio.
    * In the "Compile-time directives" box at the bottom add your resource e.g.

   ```
   #include "..\config.h"
   ROBOTO_FN TTF ROBOTO_FN
   MYPNG_FN PNG MYPNG_FN
   ```

4. Load Bitmap in the Layout Func (MyPlugin.cpp constructor)
```
const IBitmap bitmap1 = pGraphics->LoadBitmap(MYPNG_FN, 1/* num frames*/);
```

You can also convert resources to binary files using Scripts/bin2c.py

```bin2c.py roboto.cpp roboto.hpp Roboto-Regular.ttf ROBOTO_REGULAR```