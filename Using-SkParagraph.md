# Using SKIA's SkParagraph for advanced text rendering

If you want to draw text in iPlug2 with IGraphics, the default graphics backend NanoVG is quite limited, and by default, so is SKIA. This is because we currently use [SkCanvas::DrawSimpleText()](https://github.com/iPlug2/iPlug2/blob/master/IGraphics/Drawing/IGraphicsSkia.cpp#L660) when drawing text with IGraphics. If you need to draw with proper unicode support, for e.g. colour emojis, or internationalised text, you can do so using SKIA's [skparagraph](https://github.com/google/skia/tree/main/modules/skparagraph).

An example is provided here: [ISkParagraphControl.h](https://github.com/iPlug2/iPlug2/blob/master/IGraphics/Controls/Test/Skia/ISkParagraphControl.h)

