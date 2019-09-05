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