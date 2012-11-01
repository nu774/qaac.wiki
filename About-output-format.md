<p>By default, qaac produces ISO media(MP4) outputs for AAC and ALAC. Output filename is automatically chosen with file extension "m4a", but you can specify the filename with -o option, when you encode single file at a time.</p>
<p>When you encode with AAC(LC/HE), you can optionally use --adts, to produce ADTS AAC file instead of m4a. You should keep in mind that qaac doesn't write tags at all for ADTS, therefore gap-less playback is impossible. Therefore, you should choose default m4a output for ordinary purpose. However, ADTS can be streamed. That is, you can specify "-" as output filename (meaning stdout), and chain to pipeline.</p>
<p>As for WAV output/decoding mode (-D), WAV file is created. stdout streaming is also usable here.</p>
<p>For streaming supported formats (ADTS and WAV), You can specify named pipe as output filename. If a filename starting with "\\.\pipe\" is specified, qaac creates a named pipe, and wait for connection (encoding doesn't start until then).</p>
<p>When encoding to m4a, you can optionally specify "--no-optimize" option. Without --no-optimize, qaac works like the following:</p>
<pre>foo.wav -----&gt; temporary file ------&gt; foo.m4a<br>        encode             optimize<br></pre>
<p>With --no-optimize specified, qaac directly writes to foo.m4a, and skips the "optimize" phase. So, it should be faster.</p>
<p>Then, what is "optimize"?</p>
<p>With --no-optimize, the output will be arranged in order like ftyp -&gt; mdat -&gt; moov.</p>
<p>"mdat" is the box containing actual audio data, and "moov" contains various metadata about contents(You can think of this as "header"). Therefore, moov is preferable to be arranged before mdat. Some hardware player might refuse moov after mdat.</p>
<p>Therefore, qaac rearrange the order to ftyp -&gt; moov -&gt; mdat by default. This is what is done in optimize phase above.</p>
<p>When you run qaac from some front-end like foobar2000, or always edit metadata or something after encoding, they will also touch MP4 container, so you might not need this optimization by qaac.</p>
<p>If you are curious about this, you can see the MP4 structure with tools like mp4box. You can use the following command line:</p>
<pre>mp4box -std -diso foo.m4a &gt; result.txt</pre>
