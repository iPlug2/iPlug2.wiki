* clone an example as normal
* delete the IGraphics folders from the Visual Studio Projects and Xcode Solutions, so no IGraphics files are compiled
* in the project's .props property sheet (Windows) or .xconfig file (mac), change IGRAPHICS_NANOVG etc to NO_IGRAPHICS
* Override [IEditorDelegate::OpenWindow()](https://github.com/iPlug2/iPlug2/blob/97acd83afbb0e50f647327342fccdef10c9cc24d/IPlug/IPlugEditorDelegate.h#L89)
* Override [IEditorDelegate::CloseWindow()](https://github.com/iPlug2/iPlug2/blob/97acd83afbb0e50f647327342fccdef10c9cc24d/IPlug/IPlugEditorDelegate.h#L92)