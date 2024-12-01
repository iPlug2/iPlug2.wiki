# How to use a WebView to implement your UI

Using a WebView for your plug-in UI can be an appealing option but it's not without its challenges.

I recommend that you do a lot of research and experimenting before deciding to go down this path.

Here are a few videos to check out:

* https://youtu.be/eVi-OWFPwO4?si=Uz6PNdNLD5Zc82w_&t=2091
* https://youtu.be/XvsCaQd2VFE?si=L-BYm--FEMp8pKVV
* https://youtu.be/nRAQ2a7ghYA?si=Qa6-GsDTyCcFfLwV
* https://youtu.be/xXPT8GAEozs?si=Qf-GWfN5Ify2mNl6

iPlug2's WebView interface is defined in the [IPlug/Extras/IWebView.h](https://iplug2.github.io/docs/class_i_web_view.html) header.

If you are going to use a WebView for your whole UI (not using IGraphics), you will want to use the [IWebViewEditorDelegate](https://iplug2.github.io/docs/class_web_view_editor_delegate.html) which inherits from [IWebView.](https://iplug2.github.io/docs/class_i_web_view.html). This is done by setting the preprocessor macros `NO_IGRAPHICS` and `WEBVIEW_EDITOR_DELEGATE` like [this] and removing any IGraphics code from your project. It might be easier to start by cloning an example. (https://github.com/iPlug2/iPlug2/blob/bdeb81205f2ee3bf9b055a38ebdbc4658b505f0d/Examples/IPlugWebUI/config/IPlugWebUI-mac.xcconfig#L27)

Check out the following examples to see different approaches for doing your WebUI:
* [IPlugWebUI example](https://github.com/iPlug2/iPlug2/tree/master/Examples/IPlugWebUI)
* [IPlugP5js example](https://github.com/iPlug2/iPlug2/tree/master/Examples/IPlugP5js)
* [IPlugSvelteUI example](https://github.com/iPlug2/iPlug2/tree/master/Examples/IPlugSvelteUI)

# How to use a WebView to implement part of your IGraphics UI

To use web content in part of your iPlug2 IGraphics UI, you can use the [IWebViewControl](https://iplug2.github.io/docs/class_i_web_view_control.html) which inherits from [IWebView.](https://iplug2.github.io/docs/class_i_web_view.html)

Check out the [IPlugOSCEditor example](https://github.com/iPlug2/iPlug2/tree/master/Examples/IPlugOSCEditor) to see how that works.

