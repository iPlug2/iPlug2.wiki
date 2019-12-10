# IGRAPHICS_NANOVG (default)

## Good things
* Fast (GPU accelerated)
* Very lightweight dependency
* Allows using shaders, integration of GL drawing etc
* Metal and GL backends
* Works on iOS
## Not so good things
* Uses a lot of memory, especially on Windows
* GPU drivers vary a lot (MTL backend doesn't work on macOS < 10.11, GL support on windows is flaky)
* Limited API
  * Gradients limited to two stop only and poor quality
  * No dashed stroke
* Fonts Glyphs wiggle on resize
* Fonts are look blurry on resize on low DPI screens

# IGRAPHICS_CAIRO

## Good things
* Quite fast for a software renderer
* Looks very good
* Full featured API
* Light on memory
* Nice API
## Not so good things
* Hard to build
* Reasonably large dependency
* Not so fast for 60FPS animations on HiDPI screen
* No out of the box iOS support