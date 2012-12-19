<p>By default, AAC-LC encoder is selected. You can specify codec other than AAC-LC with -A or --he option.</p>
<table border="1">
<tbody>
<tr>
<th>codec</th>
<th>option
</th>
</tr>
<tr>
<td>ALAC</td>
<td>-A
</td>
</tr>
<tr>
<td>AAC-HE</td>
<td>--he
</td>
</tr>
<tr>
<td>AAC-LC</td>
<td>(no option)
</td>
</tr>
</tbody>
</table>
<p>As for AAC(LC/HE), you can specify some options concerning quality/size/speed trade off. </p>
<p><img src="https://sites.google.com/site/qaacpage/usage/qa1390_stdaudio.jpg"></p>
<p>This is Apple's AAC encoder setting dialog(not qaac's).</p>
<p>In qaac, you should choose at first the "Encoding Strategy", with target bitrate or quality value. Encoding strategy is one of the following:</p>
<table border="1">
<tbody>
<tr>
<th>strategy</th>
<th>option</th>
<th>argument
</th>
</tr>
<tr>
<td>TVBR</td>
<td>-V, or --tvbr</td>
<td>quaility value(0-127)
</td>
</tr>
<tr>
<td>CVBR</td>
<td>-v, or --cvbr</td>
<td>target bitrate(in kbps)
</td>
</tr>
<tr>
<td>ABR</td>
<td>-a, or --abr</td>
<td>target bitrate(in kbps)
</td>
</tr>
<tr>
<td>CBR</td>
<td>-c, or --cbr</td>
<td>target bitrate(in kbps)
</td>
</tr>
</tbody>
</table>
<p>By default, qaac selects TVBR with quality value 91. However, this doesn't mean it is a recommended setting. TVBR stands for True VBR, and described just as "VBR" by Apple. If you want to know detailed meaning of them, read <a href="http://developer.apple.com/library/mac/#technotes/tn2008/tn2237.html">Apple's description</a>.</p>
<p>For example, "-a 128" means encoding strategy is ABR and target bit rate is 128kbps. "-V 127" means encoding strategy is TVBR and quality is 127. TVBR quality is a value between 0 and 127, and bigger value result in bigger file size, better sound quality.</p>
<p>Although TVBR option allows arbitrary value in 0-127 range, internally AAC codec has only 15 actually functional quality steps, and the value is get round to one of the following:</p>
<table>
<tr><td>0<td>9<td>18<td>27<td>36<td>45<td>54<td>63<td>73<td>82<td>91<td>100<td>109<td>118<td>127
</table>
<p>63 might be a good place to start with. Since it's positioned at mid center, you might consider it as "mid quality". However, it's typical bitrate for redbook format is around 128kbps or so, which is usually considered to be good for AAC (remember iTunes music store has been using 128kbps ABR, before iTunes plus has come out). Of course, noboby but you can decide which setting is appropriate for you. Decide by yourself using your ears.</p>

<p>For CBR, ABR, and CVBR, bitrate 0 means "highest bitrate available". Therefore,</p>
<pre>qaac -c0 foo.wav</pre>
<p>is the same with</p>
<pre>qaac -c320 foo.wav</pre>
<p>for 2ch stereo. Actual bitrate value varies with number of channels, sample rate, and LC/HE. If you choose HE encoding with --he, -v0 (CVBR with highest bitrate) is selected as default. You can see available combinations of channel layout, sample rate, and bitrate by the following command:</p>
<pre>qaac --formats</pre>
<p>--quality is an another option concerning quality, and you might be confused. This is the same with the previous dialog's "Quality". This option controls not file size, but the trade off between encoding speed/quality. Bigger value means higher quality, and slower encoding speed. By default, qaac uses 2 (best quality, slowest speed). Usually, higher -q setting seems to produce smaller file.</p>

<h2>Relation to iTunes encoder setting</h2>
<p>Just for your information, the following is the iTunes import setting, and it's equivalence for qaac (at 2011/10/11, iTunes 10.4.1).</p>
<table border="1">
<tbody>
<tr>
<th>iTunes setting</th>
<th>equivalence for qaac
</th>
</tr>
<tr>
<td>Good Quality(128k)</td>
<td>-a128 -q1
</td>
</tr>
<tr>
<td>iTunes Plus(256k)</td>
<td>-v256 -q2
</td>
</tr>
<tr>
<td>Custom (VBR on)</td>
<td>-v &lt;bitrate&gt; -q2
</td>
</tr>
<tr>
<td>Custom (VBR off)</td>
<td>-a &lt;bitrate&gt; -q2
</td>
</tr>
</tbody>
</table>
<p>As you can see, iTunes is only using either ABR or CVBR. If you want the same result as iTunes Plus, just use -v256 -q2 (-q2 is set by default, so actually -v256 is enough).</p>