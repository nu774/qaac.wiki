<ol>
<li><a href="#q1">It doesn't work!</a>
<li><a href="#q2">What are these x86 and x64 folders? How should I install them?</a>
<li><a href="#q3">How should I setup -b (bits per sample) option?</a>
<li><a href="#q4">How should I setup --rate option?</a>
</ol>

<h2><a name="q1">It doesn't work!</a></h2>
<p>It's most likely due to wrong command like you give. Try directly from command prompt and see what qaac says. Note that you need -o to specify output filename. The following is OK:</p>
<pre>qaac input.wav -o output.m4a</pre>
<p>The following is wrong:</p>
<pre>qaac input.wav output.m4a</pre>
<p>Since qaac can handle multiple input files, output.m4a is also taken as input file and it fails (since it doesn't exist).</p>

<h2><a name="q2">What are these x86 and x64 folders? How should I install them?</a></h2>
<p>Binaries (dll and exe) inside of x86 are 32bit binaries, and available on both 32bit / 64bit OS.</p>
<p>Binaries inside of x64 are 64bit binaries, and available only on 64bit only.</p>
<p>Generally speaking, 64bit exe can only load 64bit dll, and vice versa. Be careful MSVC runtime dll(msvcr100.dll and msvcp100.dll) share the same name between 32bit and 64bit version. 32bit version (inside of x86) is required by qaac.exe and refalac.exe. 64bit version is required by refalac64.exe. Therefore, you cannot mix them in the same directory.</p>
<p>In case you have installed MSVC runtime in your system, you don't need these DLLs.</p>

<h2><a name="q3">How should I setup -b (bits per sample) option?</a></h2>
<p>If you are encoding to AAC, there's no such concept of "bits per sample" in the same sense of PCM audio. Therefore, you don't need it (you can use it, but it's simply ignored).</p>
<p>If you are encoding to ALAC losslessly, just don't touch it. Otherwise, use it only when you actually want to <b>change</b> output bit depth. The purpose of this option is to <b>change</b> output bit depth. If you don't touch it (and don't apply any DSP), output bit depth will be the same as input, and this is usually what you want. If you apply some DSP such as sample rate conversion or lowpass filter, internal sample format is converted to float. Therefore, you might want to use -b to get 16 or 24bit result.</p>

<h2><a name="q4">How should I setup --rate option?</a></h2>
<p>Usually you don't need it. This is an option to <b>change</b> sample rate, so use it only when you actually want to do sample rate conversion. If you are encoding to AAC, lower sampling rate (or --rate auto) allows you to use more lower bitrate setting.</p>