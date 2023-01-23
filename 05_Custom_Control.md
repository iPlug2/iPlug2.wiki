To make a custom IControl, you just need to make a class that inherits IControl, and override some methods.

Here is an example of a simple custom IControl, which just fills a red rectangle, that is the size of the control.

```cpp
#include "IControl.h"

class MyControl : public IControl
{
public:
  MyControl(const IRECT& bounds)
  : IControl(bounds) {
  }

  void Draw(IGraphics& g) override {
    g.FillRect(COLOR_RED, mRECT);
  }
};
```

In order to attach the control to the graphics context, you need to call pGraphics->AttachControl() in the layout function. The instance of the control is created with the **new** keyword. The IGraphics context takes ownership of the control, so you don't need to call **delete** to free the memory when the GUI is closed (that is done for you).

```cpp
pGraphics->AttachControl(new MyControl(b.GetCentredInside(100)));
```

To make it respond to mouse clicks, you can override [IControl::OnMouseDown()](https://iplug2.github.io/iPlug2/class_i_control.html#a4bf75d9b7be5d293b801b65c8834295e). In this example I have made the color a member variable, that gets randomized each time the control is clicked. In order to make the control get redrawn we need to call [IControl::SetDirty()](https://iplug2.github.io/iPlug2/class_i_control.html#af8c805c09b1a89f44aec43026fcb1fe7) after we have updated mColor.

```cpp
class MyControl : public IControl
{
public:
  MyControl(const IRECT& bounds)
  : IControl(bounds){}

  void Draw(IGraphics& g) override {
    g.FillRect(mColor, mRECT);
  }

  void OnMouseDown(float x, float y, const IMouseMod& mod) override {
    mColor = IColor::GetRandomColor();
    SetDirty(false); // passing false as the argument here means "don't update associated parameter or trigger action function"
  }

private:
  IColor mColor = COLOR_RED;
};
```