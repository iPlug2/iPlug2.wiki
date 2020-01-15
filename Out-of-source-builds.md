Often if we work on a project, we want to make the project entirely encapsulated in a folder, possibly using git submodules to keep track of the various dependencies. By default iPlug2's duplicate script does "in source" builds. To do an "out of source" build you can add a path as the fourth argument to duplicate.py, like so...

```git init
git submodule add https://github.com/iPlug2/iPlug2.git
cd iPlug2/Examples/
./duplicate.py IPlugEffect MyNewPlugin MyManufacturerName ../..
cd ../..
git add MyNewPlugin
git commit -a -m "initial commit"
```

TODO: adding VST3_SDK etc as submodules
