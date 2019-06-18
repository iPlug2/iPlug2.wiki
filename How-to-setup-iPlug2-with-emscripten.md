* install emscripten 1.38.28-64bit. Only currently working with mac/linux or windows subsystem for linux

`cd ~`

`git clone https://github.com/emscripten-core/emsdk.git`

`cd emsdk`

`./emsdk install sdk-1.38.28-64bit`

`./emsdk activate sdk-1.38.28-64bit`

`source ./emsdk_env.sh`

* after that you can go to, e.g. IPlugEffect/scripts and type

`./makedist-web.sh`