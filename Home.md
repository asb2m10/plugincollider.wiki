# PluginCollider

PluginCollider is an implementation of [scsynth](https://doc.sccode.org/Guides/ClientVsServer.html) (the SuperCollider server part) to be run into a DAW plugin directly. While PluginCollider can listen to sclang OSC messages, the intended workflow is to build precompiled [SynthDefs](https://doc.sccode.org/Classes/SynthDef.html) and include them into the DAW plugin instance so sclang is not needed once you load your DAW project.

## PluginCollider project

A PluginCollider project is a "snapshot" of a SuperCollider session where SynthDefs and buffers (panned to be supported from project in future version) are saved into one entity so they can be restored to be played musically.

Within a project you can have a SynthDef hierarchy where midi note nodes (Synthdefs that a triggered by midi notes) and FX nodes (SynthDefs nodes that are always running as effects). You can group them as node Group just like into SuperCollider.

* Midi Note nodes: they are triggered by midi notes; You can set the note range and only the note in that note range will be triggered
* FX nodes: they are always running and acting as effects. 

It is possible with the UI to drag nodes to change the order within the group. You can use the context menu to add or remove a node.

## SuperCollider plugins

If PluginCollider was only distributed as source (and the user builds it) this wouldn't be a problem. Because of macOS strict binary notarization dependencies, Windows binaries that requires .DLLs on the path; user experience was bad for first try. For now, everything is compiled with `SC_DYNAMIC_PLUGINS` set to false so everything works out of the box.

