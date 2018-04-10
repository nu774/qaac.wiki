<p>Unlike most of other options, you can set --drc multiple times, with different parameters.</p>
<p>If you are unfamiliar with dynamic range compressors and don't know what each parameter means, look at <a href="http://en.wikipedia.org/wiki/Dynamic_range_compression">http://en.wikipedia.org/wiki/Dynamic_range_compression</a>. Or even better, read "Digital Dynamic Range Compressor Design -- A Tutorial and Analysis", JAES2012, on which compressor of qaac is implemented.</p>
<p>In wikipedia term, this compressor does "downward compression". That is, loud sounds over threshold are attenuated. This compressor takes 5 parameters: threshold, ratio, knee width, attack, release.</p>
<p>Since 2.66, attack is also treated as look-ahead length. Larger attack means that compression ratio increases more gently and that compression kicks in more early (before signal actually goes beyond the threshold).</p>
<h2>Example</h2>
<pre>--drc -12:2:0:100:200</pre>
<p>threshold:-12dBFS<br>2:1 compresion<br>knee width 0dB (=hard knee)<br>attack time 100ms<br>release time 200ms</p>
<p>Note that this example is by no means a "recommendation", but just illustrates how to set parameters. As for dynamic range compression, there's no single "best" solution that works for everything.</p>