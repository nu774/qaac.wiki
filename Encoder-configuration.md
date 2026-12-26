<h2>Selecting output mode</h2>
<p>You have to pick one of the following output modes, that are mutually exclusive:</p>
<table>
<tr><th>output mode<th>option
<tr><td>AAC TVBR<td>--tvbr, -V (default)
<tr><td>AAC CVBR<td>--cvbr, -v
<tr><td>AAC ABR<td>--abr, -a
<tr><td>AAC CBR<td>--cbr, -c
<tr><td>ALAC<td>--alac, -A
<tr><td>PCM(decode)<td>--decode, -D
<tr><td>Playback<td>--play
<tr><td>Peak scanning<td>--peak
</table>
<p>The last two are exceptional in a sense that they don't output to a file.</p>
<p>Since 3.00, the following keys are available on playback:</p>
<table>
<tr><td>q, Esc<td>quit
<tr><td>p, space<td>pause
<tr><td>left, right<td>seek
<tr><td>Home<td>beginning of the track
<tr><td>End, Page Down<td>next track
<tr><td>Page Up<td>previous track
</table>
<p>AAC output mode options take integer value (option argument) to specify bitrate or quality. <tt>--tvbr</tt> takes quality value between 0 to 127 (bigger result in better quality, larger file size). Others take bitrate in kbps. For example, <tt>-a 128</tt> means ABR 128kbps. When you don't specify output mode at all, <tt>--tvbr 90</tt> (rounded to 91, as described below) is chosen as default configuration.</p>
<p>For CBR, ABR, and CVBR, bitrate less than 8 is taken as <strong>bits per sample</strong>. Bitrate is calculated as the following:</p>
<blockquote>bitrate = bits per sample * number of channels(excluding LFE) * sample rate</blockquote>
<p>For example, --cvbr 1.5 is equivalent for --cvbr 144 in case of 48kHz, 2ch.</p>
<p>For AAC output mode, there exists an another option named ,<tt>--quality</tt> (<tt>-q</tt>), and you might be confused by this. Unlike bitrate or TVBR quality, this option controls not quality/size trade off but quality/speed trade off. Bigger value means higher quality (or smaller file size), and slower encoding speed. By default, qaac chooses <tt>--quality 2</tt>. Probably you don't have to touch this option unless you have a special reason to do so.</p>
<p>As for AAC output mode other than TVBR, you can additionally set <tt>--he</tt> to enable HE encoding mode.</p>

<h2>Selecting output file format</h2>
<p>m4a is the default output file format for AAC and ALAC output mode, and WAV is the dafault output file format for PCM output mode. You can additionally set <tt>--adts</tt>(for AAC) or <tt>--caf</tt>(for everything) to change output file format.</p>

<h2>TVBR quality steps</h2>
<p>Although TVBR option allows arbitrary value in 0-127 range, internally AAC codec has only 15 actually functional quality steps, therefore the value is get rounded to one of the following:</p>
<table>
<tr><td>0<td>9<td>18<td>27<td>36<td>45<td>54<td>63<td>73<td>82<td>91<td>100<td>109<td>118<td>127
</table>
<p>You can see this "actual quality value" written in the tool tag (in case of M4A output).</p>
<p>63 might be a good place to start with. Since it's positioned at mid center, you might take it as "mid quality". However, its typical bitrate for redbook format is around 128kbps or so, which is usually considered to be good for AAC (remember iTunes music store has been using 128kbps ABR, before iTunes plus has come out). Of course, noboby but you can decide which setting is appropriate for you. Decide by yourself using your ears.</p>

<h2>Available bitrate</h2>
<p>Available bitrate value for CVBR/ABR/CBR varies with number of channels, sample rate, and SBR option. You can see available combinations of channel layout, sample rate, and bitrate by the following command:</p>
<pre>qaac --formats</pre>
<p>0 as bitrate means "highest bitrate available". Therefore, <tt>--cvbr 0</tt> is same as <tt>--cvbr 320</tt> for 2ch, 44.1kHz input.</p>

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
<td>High Quality(128k)</td>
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

<h2>Encoder delay</h2>
<p>Like other MDCT based lossy coders such as MP3, Vorbis or Opus, AAC has certain amount of encoder/decoder delay, and also padding at ending due to constantly sized frames. In other words, a certain amount of silence is prepended/appended to the beginning/ending of the output. qaac offers some options concerning the delay.</p>
<dl>
<dt>--num-priming
<dd><p>Specifies number of priming samples (delay) from 0 to 2112, where 2112 is the default amount of delay of Apple AAC codec. This option is only applicable to AAC LC. Smaller value means shorter delay.</p>
<p>1024 or greater should be safe. In many cases, it seems that you can go as low as 576 (=448 + 128, where 448 is the number of borrowed samples from the previous frame for short block case, and 128 is the size of short block) and still be able to achieve perfect gapless playback. However, considering long block case and also the fact that faad (CLI frontend) discards first 1024 samples, setting smaller value than 1024 cannot be said to be always safe.</p>
<p>When number of priming samples is X where X &lt; 576, decoder should not be able to reconstruct first 576 - X samples at least. Therefore, you should avoid it unless that portion of input is known to be silent.</p>
</dd>
<dt>--gapless-mode
<dd><p>Specifies how to describe the amount of delay/padding in the M4A container.</p>
<table>
<tr><td>0(default)<td>iTunSMPB
<tr><td>1<td>ISO standard
<tr><td>2<td>Both
</table>
<p>iTunSMPB is a special tag describing amount of delay and padding, used by iTunes, Nero, and FhG encoders.</p>
<p>ISO standard way instead uses MP4 boxes such as elst(Edit List), sbgp(Sample to Group), and sgpd(Sample Group Description).</p>
<p>Basically, non-standard iTunSMPB is common among <b>music</b> players such as foobar2000 or rockbox. However, since it is written as a file global tag, it is not suited for multiplexing into MP4 files containing multiple tracks.
</dd>
</dl>

<h2>Smart padding</h2>
<p>Even with players capable of gapless playback, sometimes tiny glitches can be audible at the transition when cut-point is not digitally silent. From version 2.33, qaac will apply smarter padding by extrapolating beginning and ending of the input in order to minimize this possibility. The following images show how it works:</p>
<table>
<tr><td>Input<td><img src="https://raw.github.com/nu774/wiki_images/master/original.png">
<tr><td>Without smart padding<td><img src="https://raw.github.com/nu774/wiki_images/master/no-smart-padding.png">
<tr><td>With smart padding<td><img src="https://raw.github.com/nu774/wiki_images/master/smart-padding.png">
</table>
<p>As shown in the image, this example input doesn't start with / end with zero. To the encoder, this looks as very sharp discontinuous transient (cliff), and can be problematic.</p>
<p>Second image (without smart padding) shows how it gets encoded if smart padding is disabled, and iTunes will encode like this. Silence is prepended/appended compared to the input due to encoder delay and padding.<br>
How the result can be smoothly connected to the previous / next song depends on how well encoder could encode the cliffs at the beginning/ending. Generally, you have higher possibility of hearing glitches when you give less bitrate.</p>
<p>Third image shows the encoded result when smart padding is applied. As shown in the image, beginning/ending is extended (to be exact, "extrapolated") by linear prediction.<br>
Amount of delay/padding remains the same, and the extrapolated portion should be trimmed out on the player side.</p>
<p>By default, qaac applies smart padding. As for SBR, as a workaround for a bug of CoreAudio SBR encoder, qaac appends one extra padding frame to the end. You can change this default behavior by setting <tt>--no-smart-padding</tt> to achieve bit-identical result as iTunes.</p>