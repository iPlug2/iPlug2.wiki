This page attempts to clarify the call sequences between host, plug-in and UI

Let's start with what happens with a VST2 plug-in when a parameter is changed from the Host side

* IPlugVST2::VSTSetParameter() called by host (could be on RT thread), with paramIdx and paramValue
  * IEditorDelegate::mParams[paramIdx] IParam() object updated with paramValue
  * IPlugAPIBase::SendParameterValueFromAPI() called. Pushes the parameter change into IPlugAPIBase::mParamChangeFromProcessor queue
  * IEditorDelegate::OnParamChange() called (could be on RT thread)
* IPlugAPIBase::OnTimer() called by timer (on main thread)
  * Parameter change popped off IPlugAPIBase::mParamChangeFromProcessor queue.
  * IGEditorDelegate::SendParameterValueFromDelegate() called
  * For all controls that are linked to the paramIdx (IControls::mVals includes paramIdx)
    * IControl::SetValueFromDelegate() is called with the corresponding valIdx