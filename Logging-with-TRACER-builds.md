As well as "Debug" and "Release" build configurations, iPlug2 projects also have a build configuration called "Tracer".

Tracer builds, by default are like Debug builds (they have debug symbols/no optimisation), but they log calls to various class methods, either to the standard output, or to a text file. They can be used to debug plug-in hosts, to see what order methods get called (for instance)
.

## Building a Tracer build

* on macOS, in Xcode, you can edit the scheme for a particular target (e.g. VST3) and change the "Run" step to use the Tracer "Build Configuration" instead of Debug/Release.

* on Windows, in Visual Studio, you can choose "Tracer" from the "Solution Configurations" menu.

## Logging calls

The functions that do the logging are defined in [IPlugLogger.h](https://github.com/iPlug2/iPlug2/blob/master/IPlug/IPlugLogger.h#L87)

To get a generic log entry, you can add the macro [TRACE](https://github.com/iPlug2/iPlug2/blob/627f750fdf2725eae88864873352ade935ae2064/IPlug/IPlugLogger.h#L74) inside your code. If you need to log specific information, you can use the [Trace()](https://github.com/iPlug2/iPlug2/blob/627f750fdf2725eae88864873352ade935ae2064/IPlug/IPlugLogger.h#L87) macro explicitly with a printf style format string, e.g. These are macros, because in non-tracer builds they are #ifdef'd out (the print statement is removed from the compilation completely).

```cpp
Trace("IGraphics::OnKeyUp", __LINE__, "x:%0.2f, y:%0.2f, key:%s",
        x, y, key.utf8);
```

## Viewing Logs

If you define ```TRACETOSTDOUT``` globally, the Trace() calls will be shown in the terminal inside Xcode or Visual Studio, otherwise the logging is done to a text file.

* on macOS, the text file is written to your user folder. You can inspect the latest lines written to the textfile, using the "tail" command in the terminal e.g. ```tail -f ~/IPlugLog.txt```

```bash
oli@mbp iPlug2 % tail -f ~/IPlugLog.txt
[0:VSTDispatcher:312]53(__effIdleDeprecated):0:0
[0:VSTDispatcher:312]19(effEditIdle):0:0
...
```

each line is a call to Trace() and the elements are

[THREAD_ID:FUNCTION_NAME:LINE]EXTRA_INFO, where EXTRA_INFO is what is specified in the fmtStr and subsequent arguments to Trace().

* on Windows, the log will be written to your Desktop, and you can also use the ```tail -f``` command in a git-bash terminal.