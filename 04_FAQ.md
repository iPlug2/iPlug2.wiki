### What are the dependencies/licenses

iPlug 2 makes use of the following 3rd party libraries, some of which are opt-in:

* Cockos WDL https://www.cockos.com/wdl (zlib-style)
* NanoVG https://github.com/memononen/nanovg (zlib)
* MetalNanoVG https://github.com/ollix/MetalNanoVG (MIT)
* NanoSVG https://github.com/memononen/nanosvg (zlib)
* RTAudio https://www.music.mcgill.ca/~gary/rtaudio (MIT)
* RTMidi https://www.music.mcgill.ca/~gary/rtmidi (MIT)
* Yoga https://github.com/facebook/yoga (MIT)
* Skia https://skia.org (BSD 2)
* Dear ImGui https://github.com/ocornut/imgui (MIT)
* Faust https://github.com/grame-cncm/faust (GPL2)
* nlohmann/json https://github.com/nlohmann/json (MIT)

### Why is iPlug2 not "production ready"?

@olilarkin did not have time to focus/release his own projects with iPlug2 yet. Once he has done that and got some good feedback from a product out in the wild he'll be happy to say it's ready! @alexharker on the other [has](https://www.surrealmachines.com/transient-machines-vstau/). YMMV.

### Does that mean I shouldn't use it?

No. The more developers trying to make things work with iPlug2, the more testing we have and the quicker we can become "production ready". Let's face it - good plug-ins take a long time to make. If you start a project now with iPlug2, by the time you are at a point when you can think about releasing something, things should have moved along.

### Where are the main issues?

- State serialization may change a bit - this can be problematic if you start making presets, and then we change something it will cause you pain.
- Multi-bus (side-chain etc) and multi-channel plug-ins are not heavily tested, and need work 
- Build scripts need updating for iPlug2 project changes
- Check the issues, branches and PRs, and Projects page for an overview of the work

### How can I help?

You can help us by reporting issues, fixing bugs, making pull requests, adding missing documentation. You can also really help by sponsoring the project (even just a small amount per month).

