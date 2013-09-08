<p>Sample rate conversion is done on the following cases:</p>
<ul>
<li>You specified --rate with explicit sampling rate (in Hz). (--rate 44100 or something)
<li>You are encoding to AAC and source rate is not allowed by spec, or encoder has decided to downsampling.
</ul>
<p>By default, qaac works as if <tt>--rate=keep</tt> specified. <tt>--rate keep</tt> tries to keep the same sampling rate as source.</p>
<p>On the other hand, <tt>--rate auto</tt> lets encoder choose the optimal sampling rate. This changes the behavior when the target bitrate is low, and <tt>--rate auto</tt> also allows you to specify lower bitrate than for <tt>--rate keep</tt>.</p>
<p>qaac chooses SoX rate converter of libsoxrate by default. When libsoxr is present, it is preferred than libsoxrate. If both of two are not present, or if you specify <tt>--native-resampler</tt>, qaac uses CoreAudio sample rate converter.</p>
<p>Both of libsoxrate and libsoxr are based on rate converter of SoX, which is considered to be very efficient (fast) and has high quality. Compared to libsoxrate, libsoxr is more optimized and maintained by developer of SoX. Single precision mode of libsoxr can make use of SIMD when it is available. qaac will  usually pick single precision mode(high quality mode). When incoming format is int32 or float64, qaac picks more precise but slower double precision mode(very high quality mode). On the other hand, original SoX and libsoxr offers only double precision more resampling.</p>
<p><tt>--native-resampler</tt> can take optional arguments to control sample rate converter complexity and quality. Without optional arguments, codec default sample rate converter is used. If arguments specified, qaac will use dedicated, configurable AudioConverter for sample rate conversion. Unlike other options, <tt>--native-resampler</tt> and arguments are delimed by a '=', and you cannot use a whitespace here. Complexity is one of line,norm,bats. Quality is an integer between 0 and 127. Complexity and  quality must be delimited by a ',' (comma).</p>
<h3>Sample rate converter complexity</h3>
<table>
<tr><td>line<td>linear (Worst, and included only for the completeness. Don't use this)
<tr><td>norm<td>normal
<tr><td>bats<td>mastering (Best, but quite slow)
</table>
<h3>Example</h3>
<table>
<tr><td>--native-resampler<td>Use codec default converter
<tr><td>--native-resampler=bats,127<td>Complexity:bats(mastering) and Quality:127(highest)
<tr><td>--native-resampler=bats<td>Complexity:bats. Default quality is chosen.
<tr><td>--native-resampler=96<td>Quality:96. Default complexity is chosen.
</table>