<p>If you are unfamiliar with dynamic range compressors and don't know what each parameter means, look at <a href="http://en.wikipedia.org/wiki/Dynamic_range_compression">http://en.wikipedia.org/wiki/Dynamic_range_compression</a>. Or even better, read "Digital Dynamic Range Compressor Design -- A Tutorial and Analysis", JAES2012, on which compressor of qaac is implemented.</p>
<p>In wikipedia term, this compressor does "downward compression". That is, loud sounds over threshold are attenuated. This compressor takes 5 parameters: threshold, ratio, knee width, attack, release.</p>
<p>This compressor basically is "peak sensing". When both of attack/release time are set zero, resulting gain is computed directly sample by sample, using threshold, ratio, and knee width. This yields very tight peak control and much distortion. Therefore, setting zero attack/release is generally not recommended.</p>
<p>When attack/release is set non-zero, computed control gain (adjustment to the volume) is lowpassed. This allows smooth transition to final stage through attack/release time, and also eliminates issues of straightforward peak sensing, where gain changes too quickly. Shape of transition is exponential in the log(dB) domain.</p>
<p>Note that in this implementation, actual release time will be approximately equal to attack + release given by parameter. This is by nature of "smooth, decoupling peak detector" in the paper, used by this compressor.<p>
<h2>Example</h2>
<table>
<tr><td>--drc -9.5:2.25:0:0.1:40<td>threshold:-9.5dBFS, 2.25:1 compresion, knee width 0dB (=hard knee), attack time 0.1ms, release time 40ms<td>
</table>
<p>Note that this is example is not a "recommendation", but just illustrates how to set each parameters. There's no single solution that works everywhere.</p>