<p>qaac doesn't support channel layout not in the following (when channel mask is not present or specified, one of the layouts indicated by asterisk is assumed):</p>
<table border="1">
<tbody>
<tr>
<td>#</td>
<td>input layout</td>
<td>output layout
</td>
</tr>
<tr bgcolor="pink">
<td>3ch (ALAC only) *</td>
<td>FL FR FC</td>
<td>C L R
</td>
</tr>
<tr>
<td>4ch</td>
<td>FL FR FC BC</td>
<td>C L R Cs
</td>
</tr>
<tr>
<td>4ch</td>
<td>FC FLC FRC BC</td>
<td>C L R Cs
</td>
</tr>
<tr bgcolor="pink">
<td>4ch *</td>
<td>FL FR BL BR</td>
<td>L R Ls Rs
</td>
</tr>
<tr>
<td>4ch</td>
<td>FL FR SL SR</td>
<td>L R Ls Rs
</td>
</tr>
<tr bgcolor="pink">
<td>5ch *</td>
<td>FL FR FC BL BR</td>
<td>C L R Ls Rs
</td>
</tr>
<tr>
<td>5ch</td>
<td>FL FR FC SL SR</td>
<td>C L R Ls Rs
</td>
</tr>
<tr bgcolor="pink">
<td>5.1ch *</td>
<td>FL FR FC LFE BL BR</td>
<td>C L R Ls Rs Lfe
</td>
</tr>
<tr>
<td>5.1ch</td>
<td>FL FR FC LFE SL SR</td>
<td>C L R Ls Rs Lfe
</td>
</tr>
<tr>
<td>6ch</td>
<td>FL FR FC BL BR BC</td>
<td>C L R Ls Rs Cs
</td>
</tr>
<tr>
<td>6ch</td>
<td>FL FR FC BC SL SR</td>
<td>C L R Ls Rs Cs
</td>
</tr>
<tr bgcolor="pink">
<td>6.1ch *</td>
<td>FL FR FC LFE BL BR BC</td>
<td>C L R Ls Rs Cs Lfe
</td>
</tr>
<tr>
<td>6.1ch</td>
<td>FL FR FC LFE BC SL SR</td>
<td>C L R Ls Rs Cs Lfe
</td>
</tr>
<tr>
<td>7ch</td>
<td>FL FR FC BL BR SL SR</td>
<td>C L R Ls Rs Rls Rrs<br>
</td>
</tr>
<tr>
<td>7.1ch</td>
<td>FL FR FC LFE BL BR FLC FRC</td>
<td>C Lc Rc L R Ls Rs Lfe
</td>
</tr>
<tr>
<td>7.1ch</td>
<td>FL FR FC LFE FLC FRC SL SR</td>
<td>C Lc Rc L R Ls Rs Lfe
</td>
</tr>
<tr bgcolor="pink">
<td>7.1ch *</td>
<td>FL FR FC LFE BL BR SL SR</td>
<td>C Lc Rc L R Ls Rs Lfe<br>
</td>
</tr>
<tr>
<td>8ch</td>
<td>FL FR FC BL BR BC SL SR</td>
<td>C L R Ls Rs Rls Rrs Cs<br>
</td>
</tr>
</tbody>
</table>

<p>Some notes:</p>
<ul>
<li>3ch AAC was supported from CoreAudioToolbox.dll version 7.9.8.1.
<li>4ch(C L R Cs), 5ch, 6ch, 6.1ch, 7ch, 8ch are not supported by HE encoder. In other words, only 4ch(quad), 5.1ch, 7.1ch are supported.
</li>
<li>ALAC supports 3ch, 4ch(C L R Cs), 5ch, 5.1ch, 6.1ch, 7.1ch. However, more than 2ch is not recommended for compatibility.</li>
<li>Layouts used by QuickTime and Microsoft WAV have some impedance mismatch. If you open MS WAV file with QuickTime player, you will find the mapping is like SL/SR -&gt; Lsd/Rsd, and BL/BR -&gt; Ls/Rs.<br>
However, by QuickTime Lsd/Rsd are completely ignored and muted. Probably this is QuickTime's bug... possibly correct mapping will be SL/SL-&gt;Ls/Rs and BL/BR-&gt;Rls/Rrs.
<p>As for qaac, when both of side/back channels are in use, this mapping is adopted. Otherwise, side/back are not distinguished and just mapped into Ls/Rs (surround).
</p>
</li></ul>
<p>Meaning of abbreviation:</p>
<ol>
<li>Front Left - FL, L
</li>
<li>Front Right - FR, R
</li>
<li>Front Center - FC, C
</li>
<li>Low Frequency - LF, Lfe
</li>
<li>Back Left - BL, Ls/Rls
</li>
<li>Back Right - BR, Rs/Rrs
</li>
<li>Front Left of Center - FLC, Lc
</li>
<li>Front Right of Center - FRC, Rc
</li>
<li>Back Center - BC, Cs
</li>
<li>Side Left - SL, Lsd/Ls
</li>
<li>Side Right - SR, Rsd/Rs
</li>
</ol>
