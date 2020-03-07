To make a custom IControl, you just need to make a class that inherits IControl, and overrides some methods.

Here is an example of a simple custom IControl, which just fills a red rectangle, that is the size of the control;

```
#include "IControl.h"

class MyControl : public IControl
{
public:
  MyControl(const IRECT& bounds)
    : IControl(bounds) {
  }

  void Draw(IGraphics& g) {
    g.FillRect(COLOR_RED, mRECT);
  }
};
```

In order to attach the control to the graphics context, you need to call pGraphics->AttachControl() in the layout function.

`pGraphics->AttachControl(new MyControl(b.GetCentredInside(100)));`