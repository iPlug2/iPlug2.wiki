Often if we work on a project, we want to make the project entirely encapsulated in a folder, possibly using git submodules to keep track of the various dependencies. By default iPlug2's duplicate script does "in source" builds. To do an "out of source" build you can add a path as the fourth argument to duplicate.py.

The following commands show roughly what is necessary to set this up. An example of such a setup, with modifications for putting the VST3 SDK as a submodule, in a different location can be found here: https://github.com/iPlug2/iPlug2OutOfSourceExample . Check the git commit history to see how to modify the Xcode and Visual Studio projects.

```
mkdir MyNewPlugin
cd MyNewPlugin
git init
git submodule add https://github.com/iPlug2/iPlug2.git
cd iPlug2/Examples/
./duplicate.py IPlugEffect MyNewPlugin MyManufacturerName ../..
cd ../..
git add MyNewPlugin
git submodule add https://github.com/steinbergmedia/vst3sdk.git
git submodule update --recursive
git commit -a -m "initial commit"
```

