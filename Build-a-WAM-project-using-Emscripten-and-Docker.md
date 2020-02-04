[emscripten](https://emscripten.org/) is the magic compiler tool-chain that we can use to compile a C++ iPlug project to Web Assembly (WASM), and to spit out a folder with an HTML page that can run on the Web. You can install emscripten from source directly on your computer. Another way to do it, which makes things easier on windows is to run it via a [ready-made docker container](https://hub.docker.com/r/trzeci/emscripten/), which is encapsulated from the rest of your system [1].

iPlug 2's example projects come with a bash shell script to build a WAM that requires a unix shell environment, like linux or macOS or git bash on windows (it's not set up to work with the windows command prompt or powershell). If you want to build WAMs on Windows, Docker is a good way to do it. Another option is to install the windows subsystem for linux. This tutorial is about using Docker.

Assuming you already have iPlug2 installed on your machine, the following instructions should be enough to compile an example:

* After installing iPlug2 (cloning from github), you need to install some dependencies - the WAM SDK and an extra "audioworklet polyfill", which are required in order to build a WAM. You can get these things by running the script in iPlug2/Dependencies/IPlug. 

* Install Docker Desktop. Find the instructions and download here: [https://www.docker.com/get-started](https://www.docker.com/get-started). You may need to restart your machine.

* Next you need to get the emscripten Docker container. Open a terminal (linux/macOS) or Windows PowerShell and type ```docker pull trzeci/emscripten```

* Now you can run the WAM build script for your project. This involves mapping the whole iPlug2 folder to a path in the docker container. You need to have permissions for that folder. On Windows you may need to give the "Users" group permissions for the iPlug2 folder [See here for instructions.](https://github.com/docker/for-win/issues/3385#issuecomment-501931980)

An example of how to run the script on windows in Powershell: 

```docker run --rm -v C:\iPlug2\:/z trzeci/emscripten /bin/bash -c "cd Examples/IPlugEffect/scripts;./makedist-web.sh off"```

If it builds successfully you can then serve the contents of the build-web directory. There are several lightweight server tools you can use for this. We will use python's SimpleHTTPServer. You need to make sure your server can serve the WASM mime type. We can do that with a small python script to configure SimpleHTTPServer:

save this as run_server.py (inside build-web folder)

```
import BaseHTTPServer, SimpleHTTPServer
SimpleHTTPServer.SimpleHTTPRequestHandler.extensions_map['.wasm'] = 'application/wasm'
port = 8000
httpd = BaseHTTPServer.HTTPServer(('localhost', 8000), SimpleHTTPServer.SimpleHTTPRequestHandler)
httpd.serve_forever()
```

then run it like so...

```C:\iPlug2\Examples\IPlugEffect\build-web> python run_server.py```

And then visit the site in the browser at localhost 

```http://127.0.0.1:8000/```

[1] The only downside to this, is that certain tools such as emrun, (which is a utility to launch different browsers and serve the compiled HTML/WASM content) do not work well in the docker container.