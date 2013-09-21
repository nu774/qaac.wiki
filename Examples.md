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

<h3>Using named pipe</h3>
<p>At first, execute something like the following in one command prompt window.</p>
<pre>qaac --adts -o \\.\pipe\foo.aac foo.wav</pre>
<p>Then, execute something like the following in another command prompt window.</p>
<pre>x264 --audiofile \\.\pipe\foo.aac --acodec copy -o bar.mp4 video.avs </pre>
<p>In this example, qaac will create named pipe <tt>\\.\pipe\foo.aac</tt>, and wait for connection. When second command line is executed, qaac starts encoding and feed to the named pipe. Second command line tells x264 (with audio support built-in) to read audio from <tt>\\.\pipe\foo.aac</tt>, and just mux it without encoding. x264 doesn't even know if it is a named pipe, but it just works.</p>
<p>You can use arbitrary name for named pipe, but it must start with "\\.\pipe\".</p>
<p>Of course x264 here is just an example. It can be anything. However, it depends on the client program if it really works. Basically speaking, if it requires seeking, or is doing some special treatment on the input filename, named pipe will not work.</p>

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
<p>You just only have to know how to specify input and output filename for each front-end. Other things are the same with direct command-line usage.</p>
<h3>foobar2000</h3>
<dl>
<dt>AAC LC, TVBR 72<dd><pre>-V72 -o %d -</pre>
<dt>AAC LC, iTunesPlus<dd><pre>-v256 -o %d -</pre>
<dt><td>HE-AAC, CVBR 64<dd><pre>--he -v64 -o %d -</pre>
<dt><td>ALAC<td><dd><pre>-A -o %d -</pre>
</dl>
<p>%d is foobar2000's placeholder for output file name. Absence of %s (placeholder for input file name) implies that fb2k will feed input to encoder via pipe instead of temporary file, and "-" directs qaac to read from stdin, which is connected to the pipe.</p>
<p>Since qaac accepts high bit depth sample formats like int32/float32/float64, You can set "Highest BPS supported" to 32.</p>
<p>You might want to optionally add --no-optimize option. --no-optimize directs qaac not to optimize the MP4 container file after encoding. Optimizing is a bit time consuming process for very large files, and it's needless because foobar2000 will also touch encoded file after encoding has finished, to write it's own tags or something.
</p>
<p>If you have folder.jpg (or something) in your encoding <strong>destination folder</strong>, and want to embed it to the result, use the setting like following:</p>
<pre>-V 127 --artwork folder.jpg -o %d -</pre>
<h3>Exact Audio Copy</h3>
<p>Eyolv André Øverland has kindly written and sent me a good documentation. You can download the doc as the zip archive (it's in docx format): <a href="https://sites.google.com/site/qaacpage/usage/EACQAAC.zip?attredirects=0">EACQAAC.zip</a> </p>
<p>EAC has changed it's placeholder format in the recent version, and this doc is for the newer version.</p>
<h3>DbPowerAmp</h3>
<pre>-A -o [outfile] -</pre>
<p>This is for ALAC. [outfile] is placeholder for output file name, and "-" is used for pipe input.</p>