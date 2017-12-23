<p>In the following examples, qaac install directory is assumed to be in the PATH environment variable. If not, you have to say like "C:\path\to\your\qaac.exe" instead of just saying "qaac".</p>

<h3>AAC encoding</h3>
<pre>qaac foo.wav</pre>
<p>will generate foo.m4a in the current directory. AAC encoder is selected by default, and TVBR 90, quality 2(highest) is chosen.</p>
<p>If you want to change TVBR quality, specify -V 127 or something.</p>
<p>When --adts option is given, qaac generates an ADTS (so-called "raw") output with .aac extension, instead of m4a. You can feed ADTS output to stdout like the following:</p>
<pre>qaac --adts -V63 -o- foo.flac | whatever_program</pre>

<h3>ALAC encoding</h3>
<pre>qaac -A foo.wav</pre>
<p>will generate foo.m4a, encoded with ALAC.</p>

<h3>Encoding multiple files</h3>
<pre>qaac *.flac -d some_directory</pre>
<p>will be handy. Each track is encoded into some_directory.</p>
<pre>qaac --concat *.flac -o out.m4a</pre>
<p>will encodes whole input into out.m4a. Chapter is inserted for each input track.</p>

<h3>Encoding from pipeline</h3>
<pre>flac -dc foo.flac | qaac -V 100 --ignorelength - -o foo.m4a</pre>
<p>Here, - is used instead of input filename, and let qaac read from stdin, instread of ordinary file.</p>
<p>Of course, this example is nonsense -- qaac is capable of reading FLAC files directly.</p>

<h3>Encoding Raw PCM</h3>
<pre>qaac -R --raw-channels=6 --raw-rate=48000 --raw-format=S16B foo.pcm</pre>
<p>You must specify sample spec like this.</p>
<dl>
<dt>--raw-channels
</dt>
<dd>the number of channels
</dd>
<dt>--raw-rate
</dt>
<dd>sample rate, in Hz.
</dd>
<dt>--raw-format
</dt>
<dd>[S]igned/[U]nsigned, sample bit width, [L]ittle/[B]ig endian
</dd>
</dl>
<p>By default, without options, qaac assumes 2ch, 44100Hz, Signed, 16bit, Little endian.</p>


<h2>GUI front-end examples</h2>

<p>You only have to know how to specify input and output filename for each front-end. Other things are the same with direct command-line usage.</p>

<h3>foobar2000</h3>
<dl>
	<dt>AAC LC, TVBR 72</dt>
		<dd><pre>-V72 -o %d -</pre></dd>
	<dt>AAC LC, iTunesPlus</dt>
		<dd><pre>-v256 -o %d -</pre></dd>
	<dt><td>HE-AAC, CVBR 64</dt>
		<dd><pre>--he -v64 -o %d -</pre></dd>
	<dt><td>ALAC<td></dt>
		<dd><pre>-A -o %d -</pre></dd>
</dl>

<p>%d is foobar2000's placeholder for output file name. Absence of %s (placeholder for input file name) implies that fb2k will feed input to encoder via pipe instead of temporary file, and "-" directs qaac to read from stdin, which is connected to the pipe.</p>
<p>Since qaac accepts high bit depth sample formats like int32/float32/float64, You can set "Highest BPS supported" to 32.</p>
<p>You might want to optionally add --no-optimize option. --no-optimize directs qaac not to optimize the MP4 container file after encoding. Optimizing is a bit time consuming process for very large files, and it's needless because foobar2000 will also touch encoded file after encoding has finished, to write it's own tags or something.</p>

<p>If you have folder.jpg (or something) in your encoding <strong>destination folder</strong>, and want to embed it to the result, use the setting like following:</p>
<pre>-V 127 --artwork folder.jpg -o %d -</pre>

<h3>MusicBee</h3>
<p>Replace the default neroaac encoder options with qaac options that mimic iTunes encoding. (<i>Edit Preferences->File Converters</i>)</p>
<p><i>Encoder location</i> should point to qaac.exe or qaac64.exe for both AAC and ALAC.</p>

<h4><u>AAC</u></h4>
<dl>
	<dt>Small file size:</dt>
		<dd><pre>-a 96 -q 1 -o [outputfile] -</pre><dd>
	<dt>Standard quality: (iTunes High Quality)</dt>
		<dd><pre>-a 128 -q 1 -o [outputfile] -</pre></dd>
	<dt>High quality: (iTunes Plus)</dt>
		<dd><pre>-v 256 -q 2 -o [outputfile] -</pre></dd>
	<dt>Maximum Quality:</dt>
		<dd><pre>-v 0 -q 2 -o [outputfile] -</pre></dt>
</dl>

<h4><u>ALAC</u></h4>
<dl>
	<dt>Max compression:</dt>
		<dd><pre>-A -o [outputfile] -</pre></dd>
	<dt>Std. compression:</dt>
		<dd><pre>-A -o [outputfile] -</pre></dd>
</dl>

<p>Similar to foobar2000's %d, MusicBee denotes its output file with [outputfile].  


<h3>Exact Audio Copy</h3>
<p>Guide on HA wiki: <a href="http://wiki.hydrogenaudio.org/index.php?title=EAC_and_QAAC#General_Configuration_for_Encode_ALAC">http://wiki.hydrogenaudio.org/index.php?title=EAC_and_QAAC#General_Configuration_for_Encode_ALAC</a> (Note that you need additional <tt>-A</tt> in the command line option for qaac + ALAC).</p>

