# Usage - SuperCollider server
Plugincollider can be used as a standard SuperCollider server (scsynth) by using the SC IDE (or any other sclang client). You can test the plugin by using this SC code (where Plugincollider is running at 127.0.0.1:8898) :

    o = ServerOptions.new;
    s = Server.remote(\Plugincollider, NetAddr("127.0.0.1", 8898), o);
    { [SinOsc.ar(439, 0, 0.2), SinOsc.ar(444, 0, 0.2)] }.play(s);

# Interacting with SuperCollider server (scsynth) from DAW

Plugin parameters are now linked to the first 32 control buses. The SC code must normalize the values from 0.0 to 1.0; if you are not using the `Control Bus` panel that can specify a specific range

    var mkMappedBus = {|sym, defaultRange=([0, 1]), type=\linlin|
        var v = NamedControl.kr(sym);
        var range = NamedControl.kr(sym ++ 'Range', defaultRange);
        v.perform(type, 0, 1, *range)
    };

    x = SynthDef("freqtest", {
            var freq = mkMappedBus.(\freq, [20, 20000], \linexp);
            var sig = SinOsc.ar(freq);
            Out.ar(sig, sig!2 * 1);
        }).play(s);

    b = Bus.control(s, 1);
    x.map(\freq, b)

Please note that control buses are not yet read from server to DAW.