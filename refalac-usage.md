<p>refalac is a command line ALAC encoder/decoder based on <a href="http://alac.macosforge.org/">open source reference implementation by Apple</a>. It is available on Windows, Linux and macOS (on Linux and macOS, you have to build it by yourself). On 64bit Windows, you can use refalac64.exe in the zip archive. It's a bit faster than 32bit version.</p>

<p>refalac shares much of codes and functionalities with qaac and works very similar to qaac -A.  Therefore, it is packed in the same archive with qaac, but refalac doesn't require QuickTime or other Apple components. Furthermore, as refalac works on ALAC only, refalac doesn't provide or require codec specifier option such as -A, -V, -v, -c, -a, --he. You can use "-D" for decoding to WAV.</p>

<p>refalac can decode and convert from several other file types, if you copy the appropriate DLL file (libFLAC.dll / wavpackdll.dll / tak_deco_lib.dll / libsndfile-1.dll) into the same folder as refalac.exe; for refalac64 you need the 64bit version of the DLL.  refalac handles embedded cuesheets, or can be fed a .cue file.</p>

<p>While Apple's reference implementation uses CAF format, refalac uses m4a container by default.  Use --caf to output CAF.</p>

<h2>Missing features compared to qaac (other than options for AAC encoding)</h2>
<ul>
<li>--formats option
</li>
<li>--native-resampler option (libsoxr or the built-in resampler is used)
</li>
<li>CoreAudio's AudioFile/ExtAudioFile service importer. If you want to directly encode from AIFF or something, you need libsndfile-1.dll.
</li>
</ul>

<h2>Example</h2>
<pre>refalac foo.wav</pre>
<p>will encode foo.wav into foo.m4a. To specify output filename, you can use "-o" like the following:</p>
<pre>refalac foo.wav -o bar.m4a</pre>
<p>refalac can read cuesheets.</p>
<pre>refalac foo.cue</pre>
<p>will read foo.cue, and generates per-track m4a. foo.cue can refer to single or multiple audio files.</p>
<pre>refalac -D foo.m4a</pre>
<p>will decode foo.m4a into foo.wav.</p>
<pre>refalac -D foo.flac</pre>
<p>In fact, decoding mode accepts all formats that refalac can read. Therefore, refalac -D can be usable as wave encoder like this.</p>
<pre>flac -dc foo.flac | refalac - -o foo.m4a</pre>
<p>In this command line, flac decodes into pipe, then refalac read from pipe.</p>
<p>Alternatively, you can output to pipe on decoding mode like the following:</p>
<pre>refalac -D --rate=32000 --normalize foo.aiff -o - | qaac - -o bar.m4a</pre>