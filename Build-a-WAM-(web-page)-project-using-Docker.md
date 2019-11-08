# Instructions to build a Web Audio Module (WAM) using Docker

[emscripten](https://emscripten.org/) is the magic compiler tool-chain that we can use to compile a C++ iPlug project to Web Assembly (WASM), and to spit out an HTML page that can run on the Web. You can install emscripten directly on your computer, but it's quite a big and complicated tool-chain. An easier way to use it is to run it via a [ready-made docker container](https://hub.docker.com/r/trzeci/emscripten/), which is encapsulated from the rest of your system. 

iPlug 2's example projects come with a bash shell script to build a WAM that requires a *nix shell environment, like linux or macOS (it's not set up to work with the windows command line). If you want to build WAMs on Windows, Docker is a good way to do it. You can also install the windows subsystem for linux.

Assuming you already have iPlug2 installed on your machine, the following instructions should be enough to compile an example:

* After installing iPlug2 (cloning from github), you need to install some dependencies - the WAM SDK and an extra "audioworklet polyfill", which are required in order to build a WAM. You can get these things by running the script in iPlug2/Dependencies/IPlug. 

* Install Docker Desktop. Find the instructions and download here: [https://www.docker.com/get-started](https://www.docker.com/get-started). You may need to restart your machine.

* Next you need to get the emscripten Docker container. Open a terminal (linux/macOS) or Windows PowerShell and type ```docker pull trzeci/emscripten```

* Now you can run the WAM build script for your project. This involves mapping the whole iPlug2 folder to a path in the docker container. You need to have permissions for that folder. On Windows you may need to give the "Users" group permissions for the iPlug2 folder [See here for instructions.](https://github.com/docker/for-win/issues/3385#issuecomment-501931980).

An example of how to run the script on windows in Powershell: ```docker run --rm -v C:\iPlug2\:/z trzeci/emscripten /bin/bash -c "cd Examples/IPlugEffect/scripts;./makedist-web.sh off" ```

If it builds successfully you can then serve the contents of the build-web directory, e.g. using python's SimpleHTTPServer:

```C:\iPlug2\Examples\IPlugEffect\build-web> python -m SimpleHTTPServer```

And then visit the site in the browser at localhost ```http://127.0.0.1:8000/```