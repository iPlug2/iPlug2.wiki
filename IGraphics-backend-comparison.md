# IGRAPHICS_NANOVG (default)

## Good things
* Fast (GPU accelerated)
* Very lightweight dependency
* Allows using shaders, integration of GL drawing etc
* Metal and GL/GLES backends
* Works on iOS
* Metal back end can be used on iOS with e.g. MTKTextureLoader and compressed textures
## Not so good things
* Uses a lot of memory, especially on Windows
* GPU drivers vary a lot (MTL backend doesn't work on macOS < 10.11, GL support on windows is flaky)
* Limited API
  * Gradients limited to two stop only and poor quality
  * No dashed stroke
  * Only clips to rectangles
* Fonts Glyphs wiggle on resize
* Fonts are look blurry on resize on low DPI screens
* SVG drawing can look bad at small sizes (see e.g. tiger)
* no longer maintained

# IGRAPHICS_SKIA (recommended)
## Good things
* Fast software back-end but also GL & METAL backends
* Software back-end is light on memory
* Continually being updated by Google (used in chromium, android, flutter)
* Comprehensive APIs
* Good looking text and text layout utilities
* Has its own SVG loader
* Nice API
* Very flexible path rendering (SkPath)
## Not so good things
* Complicated to build (uses GN/ninja)
* Large dependency
* Plug-in binaries end up being much bigger
* GPU backends use a lot of memory
* Limited support for compressed textures
* Doesn't officially support 32 bit 

# IGRAPHICS_CAIRO

## Good things
* Quite fast for a software renderer
* Looks very good
* Full featured API
* Light on memory
* Nice API
* Fonts look good
## Not so good things
* Hard to build, especially on windows
* Reasonably large dependency
* Not so fast for 60FPS animations on HiDPI screen
* No out of the box iOS support