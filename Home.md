# PluginCollider

PluginCollider is an implementation of [scsynth](https://doc.sccode.org/Guides/ClientVsServer.html) (the SuperCollider server part) to be run into a DAW plugin directly. While PluginCollider can listen to sclang OSC messages, the intended workflow is to build precompiled [SynthDefs](https://doc.sccode.org/Classes/SynthDef.html) and include them into the DAW plugin instance so sclang is not needed once you load your DAW project.

## PluginCollider project

A PluginCollider project is a "snapshot" of a SuperCollider session where SynthDefs and buffers (panned to be supported from project in future version) are saved into one entity so they can be restored to be played musically.

Within a project you can have a SynthDef hierarchy where midi note nodes (Synthdefs that a triggered by midi notes) and FX nodes (SynthDefs nodes that are always running as effects). You can group them as node Group just like into SuperCollider.

* Midi Note nodes: they are triggered by midi notes; You can set the note range and only the note in that note range will be triggered
* FX nodes: they are always running and acting as effects. 

It is possible with the UI to drag nodes to change the order within the group. You can use the context menu to add or remove a node.

### SCSynthDef format

The quickest way to generate a SCSynthDef file from scalng is to use the `.writeDefFile(".");` method so a file will be created in the current directory with the SCSynthDef name.

Also, if you want your DAW input signal, use the SoundIn UGen.

```sclang
SynthDef("testfx2b",{|out = 0, vol = 1|
	var sig;
	sig = SoundIn.ar([0,1]);     /* <==== READ INPUT FROM DAW */
 	ReplaceOut.ar(out, sig*vol);
}).writeDefFile(".");
```

When processing midi note nodes, PluginCollider will use these parameters to control the midi message. If they are omitted, the node will still be triggered, but with the default value of the SynthDef.

* `freq` this parameter will be set as the midi note that triggered the event in hertz
* `amp` this parameter will be set as the midi velocity converted from 0 to 127 to 0.0 to 1.0
* `gate` this parameter will be set to 0 when the midi note off event is received

## ControlBus and parameteres

SynthDef parameters are read from the scsynthdef file. Since we don't have any metadata about those parameteres (especially for the range), PluginCollider will try to guess it from the name and value.

SuperCollider controlbus are linked to DAW plugin parameters. In the ControlBus project tree, you can set the name and the range of 32 different controlbus. The name and range should be visible from the DAW.

It is possible to link a SynthDef parameter to a controlbus by clicking on assign. PluginCollider will also ask if you want to reconfigure the controlbus with the same range value of the SynthDef. By assigning a controlbus, the parameter becomes "grey out" in the SynthDef panel since is it now controlled by the controlbus. 

## SuperCollider plugins

If PluginCollider was only distributed as source (and the user builds it) this wouldn't be a problem. Because of macOS strict binary notarization dependencies, Windows binaries that requires .DLLs on the path; user experience was bad for first try. For now, everything is compiled with `SC_DYNAMIC_PLUGINS` set to false so everything works out of the box.

