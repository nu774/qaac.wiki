<p>By default, qaac produces m4a for AAC and ALAC. If you don't specify output filename by -o, output filename is automatically generated from input filename.</p>
<p>When you are encoding into AAC, you can optionally specify --adts to create ADTS file instead of m4a. ADTS is not a convenient format for storing songs since it cannot store tags and seeking is inefficient. However, it is a streamable format, and you can output to stdout in case of ADTS.</p>
<p>When you specify decoding mode with -D, WAV file is created. stdout is also usable for WAV output.</p>
<p>When encoding to m4a, you can optionally specify <tt>--no-optimize</tt> option. By default (without <tt>--no-optimize</tt>), qaac works like the following:</p>
<pre>foo.wav -----&gt; temporary file ------&gt; foo.m4a<br>        encode             optimize<br></pre>
<p>This "optimization" does the same as "Optimize MP4 layout" of foobar2000 context menu command. It re-layout the MP4 container.</p>
<p>Finally, for any of AAC, ALAC, and PCM, you can output to CAF (Core Audio Format) by --caf switch. This can be sometimes useful along with -D (PCM output), since qaac writes tags to CAF file but does not writes for WAV file. CAF file allows stdout output in case of PCM.</p>
<h3>Output bit depth</h3>
<p>In case of ALAC or WAV, you can optionally use <tt>-b</tt> to specify output bit depth. Usually, output bitdepth remains the same as input. However, when some sort of DSP filter is applied, internal format can be converted into floating point. In this case, 32bit float WAV file is written if you don't specify <tt>-b</tt>.<p>
<p>On the other hand, on ALAC encoding mode, internal format will be automatically re-quantized to integer again before encdoing.</p>
<p>For ALAC encoding, 16bit, 20bit, 24bit, and 32bit is available. For WAV output, you can specify arbitrary value between 2 and 32. On WAV case, <tt>-b 32</tt> means floating point format.</p>
<p>When bit depth gets lowered down with -b, and final bit depth is lower than 18, qaac will apply TPDF dither by default. If you don't want it, use <tt>--no-dither</tt>.</p> 