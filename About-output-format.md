<p>By default, qaac produces m4a for AAC and ALAC. If you don't specify output filename by -o, output filename is automatically generated from input filename.</p>
<p>When you are encoding into AAC, you can optionally specify --adts to create ADTS file instead of m4a. ADTS is not a convenient format for storing songs since it cannot store tags and seeking is inefficient. However, it is a streamable format, and you can output to stdout in case of ADTS.</p>
<p>When you specify decoding mode with -D, WAV file is created. stdout is also usable for WAV output.</p>
<p>Since 3.00, layout of the MP4 container is always optimized, and <tt>--no-optimize</tt> has no effect (it is still accepted for compatibility).</p>
<p>Finally, for any of AAC, ALAC, and PCM, you can output to CAF (Core Audio Format) by <tt>--caf</tt> switch. This can be sometimes useful when used with <tt>-D</tt>(PCM output), since qaac writes tags to CAF file but does not writes for WAV file. CAF file allows stdout output in case of PCM.</p>
<h2>Piping to an external command</h2>
<p><tt>--exec</tt> decodes the input and pipes it to the given command, instead of writing a file. It has to be the last option, since everything after it is taken as the command and its arguments. <tt>{}</tt> is replaced with the output name without extension.</p>
<pre>qaac *.m4a --exec ffmpeg -i - -c:a libopus {}.opus</pre>
<p>WAV is piped by default. With <tt>--caf</tt> (before <tt>--exec</tt>), CAF is piped instead, which also carries tags.</p>