This page attempts to clarify the call sequences between host, plug-in and UI

Let's start with what happens with a VST2 plug-in when a parameter is changed from the Host side

* [IPlugVST2::VSTSetParameter()](https://github.com/iPlug2/iPlug2/blob/c9d2d90e77c28d14aeecaefb505ec7b15793d1d4/IPlug/VST2/IPlugVST2.cpp#L1025) called by host (could be on RT thread), with paramIdx and paramValue
  * [IEditorDelegate::mParams[paramIdx] IParam() object updated with paramValue](https://github.com/iPlug2/iPlug2/blob/c9d2d90e77c28d14aeecaefb505ec7b15793d1d4/IPlug/VST2/IPlugVST2.cpp#L1032)
  * [IPlugAPIBase::SendParameterValueFromAPI() called](https://github.com/iPlug2/iPlug2/blob/c9d2d90e77c28d14aeecaefb505ec7b15793d1d4/IPlug/VST2/IPlugVST2.cpp#L1033). Pushes the parameter change into IPlugAPIBase::mParamChangeFromProcessor queue
  * [IEditorDelegate::OnParamChange() called](https://github.com/iPlug2/iPlug2/blob/c9d2d90e77c28d14aeecaefb505ec7b15793d1d4/IPlug/VST2/IPlugVST2.cpp#L1034) (could be on RT thread) **You may have overridden OnParamChange() to do something when a parameter changes**
* IPlugAPIBase::OnTimer() called by timer (on main thread)
  * [Parameter change popped off IPlugAPIBase::mParamChangeFromProcessor queue](https://github.com/iPlug2/iPlug2/blob/c9d2d90e77c28d14aeecaefb505ec7b15793d1d4/IPlug/IPlugAPIBase.cpp#L172).
  * [IGEditorDelegate::SendParameterValueFromDelegate()](https://github.com/iPlug2/iPlug2/blob/41e189321852d4db799aea7609b1484ba190f1d9/IGraphics/IGraphicsEditorDelegate.cpp#L115) called
  * For all controls that are linked to the paramIdx (IControls::mVals includes paramIdx)
    * IControl::SetValueFromDelegate() is called with the corresponding valIdx
  * [IEditorDelegate::SendParameterValueFromDelegate() is called](https://github.com/iPlug2/iPlug2/blob/41e189321852d4db799aea7609b1484ba190f1d9/IGraphics/IGraphicsEditorDelegate.cpp#L123), which in turn called IEditorDelegate::OnParamChangeUI() on main thread. **You may have overridden OnParamChangeUI() to do something when a parameter changes on the main thread.**