<p>DSP options such as <tt>--normalize</tt>, <tt>--gain</tt>, <tt>--limiter</tt>, <tt>--matrix-preset</tt>, <tt>--matrix-file</tt>, <tt>--rate</tt>, <tt>--lowpass</tt>, <tt>--drc</tt> will convert internal sample format to float. This can be seen by turning <tt>--verbose</tt> on. Note that qaac doesn't automatically back convert sample format to integer.</p>
<p>When you want to convert sample format to integer, use <tt>-b</tt> with desired bit depth. This is mandatory for ALAC encoding that accepts only integer format. For ALAC encoding, 16 20, 24, and 32 bits are allowed.</p>
<p>For PCM output, arbitrary bit depth between 2 and 32 is allowed for <tt>-b</tt>. <tt>-b 32</tt> means 32 bit float in case of PCM.</p>
<p>When bit depth is decreased (re-quantized) and target bit depth ≦ 18, qaac will apply TPDF dither by default. You can disable it by <tt>--no-dither</tt>.</p>
<h2>About limiter</h2>
<p>Since float format can hold sample values greater than 0dBFS and integer format cannot, float -> int conversion has a possibility of clipping. If you want to avoid hard clips, use <tt>--limiter</tt>. When limiter is on, qaac will apply smart limiter that only affects portions surrounding peaks beyond (near) 0dBFS. It will search peaks, then applies non linear filter to half cycle (zero-crossing point to next zero-crossing point) surrounding each peak. The result falls within 0dBFS range and still is smoothly connected to other parts, and has much less audible distortions than simple dumb hard clip.</p>
<p>This works like the following images:</p>
<table>
<tr><td>original<td><img src="https://raw.github.com/nu774/wiki_images/master/clipping/original.png">
<tr><td>limitter on<td><img src="https://raw.github.com/nu774/wiki_images/master/clipping/limiter.png">
</table>