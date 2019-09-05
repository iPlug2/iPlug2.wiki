* install WAM SDK in iPlug dependencies folder [instructions](https://github.com/iPlug2/iPlug2/tree/master/Dependencies/IPlug/WAM_SDK).
* install Audio Worklet Polyfill in iPlug dependencies folder [instructions](https://github.com/iPlug2/iPlug2/tree/master/Dependencies/IPlug/WAM_AWP).  
* install emscripten. Only currently working with mac/linux or windows subsystem for linux

```
cd ~
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk  
./emsdk install latest  
./emsdk activate latest  
source ./emsdk_env.sh
```

* after that you can go to, e.g. IPlugEffect/scripts and type

`./makedist-web.sh`