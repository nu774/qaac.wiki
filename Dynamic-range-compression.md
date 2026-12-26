<p>Unlike most of other options, you can set --drc multiple times, with different parameters.</p>
<p>If you are unfamiliar with dynamic range compressors and don't know what each parameter means, look at <a href="http://en.wikipedia.org/wiki/Dynamic_range_compression">http://en.wikipedia.org/wiki/Dynamic_range_compression</a>. Or even better, read "Digital Dynamic Range Compressor Design -- A Tutorial and Analysis", JAES2012, on which compressor of qaac is implemented.</p>
<p>In wikipedia term, this compressor does "downward compression". That is, loud sounds over threshold are attenuated. This compressor takes 5 parameters: threshold, ratio, knee width, attack, release.</p>
<p>Since 2.66, attack is also treated as look-ahead length. Larger attack means that compression ratio increases more gently and that compression kicks in more early (before signal actually goes beyond the threshold).</p>
<h2>Example</h2>
<pre>--drc -12:2:0:100:200</pre>
<p>threshold:-12dBFS<br>2:1 compresion<br>knee width 0dB (=hard knee)<br>attack time 100ms<br>release time 200ms</p>
<p>Note that this example is by no means a "recommendation", but just illustrates how to set parameters. As for dynamic range compression, there's no single "best" solution that works for everything.</p>
<h2>Storing gain as metadata (--drc-metadata)</h2>
<p>Since 3.08, qaac can write the gain as MPEG-4 DRC metadata, instead of applying it to the audio like --drc does. This is only for AAC, and not available on refalac.</p>
<pre>--drc-metadata -12:2:0:5:200:3</pre>
<p>The first 5 parameters are the same as --drc. The last one is makeup gain in dB, which is optional (default 0) and also stored in the metadata. Again, this is just an example and not a "recommendation".</p>
<p>The audio itself is not modified, so the result depends on the player:</p>
<ul>
<li>Players without MPEG-4 DRC support, or with DRC disabled, play the original.</li>
<li>FFmpeg supports it only in recent git versions (not in 9.1), and it is disabled by default. Use <tt>-drc_scale 1</tt> before <tt>-i</tt> to enable it. Values between 0 and 1 apply it partially.
<pre>ffmpeg -drc_scale 1 -i input.m4a output.wav</pre></li>
<li>On Android, players using the AAC decoder of the OS might apply it without any setting. On Pixel 9a (Android 17), the decoder was configured to fully apply both boost and cut when used by GoneMAD Music Player. Players with their own decoder can behave differently.</li>
</ul>
<p>Therefore, you cannot assume that DRC is always off by default. Be careful with large makeup gain, since it might make the output clip.</p>
<p>Some notes:</p>
<ul>
<li>Gain is updated only once per AAC frame (about 23ms for 44.1kHz LC, and twice as long for HE), using the strongest reduction in the frame. Very short attack/release cannot be reproduced. Use --drc for that.</li>
<li>Unlike --drc, it cannot be set multiple times. Only the last one is used.</li>
<li>Gain is computed after all other DSP filters, including --drc, --gain, --normalize and --limiter.</li>
<li>3 or 4 bytes are added to each frame, so CBR is no longer strictly constant.</li>
<li><a href="https://github.com/nu774/qaac/blob/master/scripts/drcdump.py">scripts/drcdump.py</a> prints the gain in a file as CSV (requires Python and ffmpeg).</li>
</ul>
