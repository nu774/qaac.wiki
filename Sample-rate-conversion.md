<p>Sample rate conversion is done on the following cases:</p>
<ul>
<li>You specified --rate with explicit sampling rate (in Hz). (--rate 44100 or something)
<li>You are encoding to AAC and source rate is not allowed by spec, or encoder has decided downsampling.
</ul>
<p>By default, qaac works as if <tt>--rate=keep</tt> specified. <tt>--rate keep</tt> tries to keep the same sampling rate as source.</p>
<p>On the other hand, <tt>--rate auto</tt> lets encoder choose the optimal sampling rate depending on the bitrate given. This changes the behavior when the target bitrate is low, and <tt>--rate auto</tt> also allows you to specify lower bitrate than for <tt>--rate keep</tt>.</p>
<p>qaac chooses SoX rate converter of libsoxr by default. Quality/performance-wise, it's the best sample rate converter available for qaac (known to be efficient and flawless). Since 3.06, when libsoxr DLL is not present, or if you specify <tt>--builtin-resampler</tt>, the built-in sample rate converter is used. If you specify <tt>--native-resampler</tt>, qaac uses CoreAudio sample rate converter (not available on refalac).</p>
<h3>CoreAudio resampler (--native-resampler)</h3>
<p><tt>--native-resampler</tt> can take optional arguments to control sample rate converter complexity and quality. Without optional arguments, complexity is bats and quality is 0. Unlike other options, <tt>--native-resampler</tt> and it's arguments are delimed by a '=', and you cannot use a whitespace here. Complexity is one of line,norm,bats. Quality is an integer between 0 and 127. Complexity and  quality must be delimited by a ',' (comma).</p>
<h3>Sample rate converter complexity</h3>
<table>
<tr><td>line<td>linear (Worst, and included only for the completeness. Don't use this)
<tr><td>norm<td>normal
<tr><td>bats<td>mastering (Best, but quite slow)
</table>
<h3>Example</h3>
<table>
<tr><td>--native-resampler<td>Complexity:bats and Quality:0 (default)
<tr><td>--native-resampler=bats,127<td>Complexity:bats(mastering) and Quality:127(highest)
<tr><td>--native-resampler=bats<td>Complexity:bats. Default quality (0) is chosen.
<tr><td>--native-resampler=96<td>Quality:96. Default complexity (bats) is chosen.
</table>