* check out imgui to Dependencies/IGraphics/imgui
```cd Dependencies/IGraphics; git clone https://github.com/ocornut/imgui.git```
* define IGRAPHICS_IMGUI as a preprocessor macro in your MyPlugin.props / MyPlugin.xcconfig file (e.g. next to IGRAPHICS_NANOVG)
* add [IGraphicsImGui.cpp](https://github.com/iPlug2/iPlug2/blob/master/IGraphics/Extras/IGraphicsImGui.cpp) or [IGraphicsImGui_src.mm](https://github.com/iPlug2/iPlug2/blob/master/IGraphics/Extras/IGraphicsImGui_src.mm) to the project/target you want to compile in visual studio/xcode
* Define your ImGui using ```IGraphics::AttachImGui(std::function<void(IGraphics*)> drawFunc, std::function<void()> setupFunc = nullptr)```[link](https://github.com/iPlug2/iPlug2/blob/master/IGraphics/IGraphics.h#L1065)