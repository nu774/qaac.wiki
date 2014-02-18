<p>In addition to mono/stereo, following channel layouts are supported for AAC and ALAC with slight variations. When channel layout is unknown, one of the layouts indicated by asterisk is assumed as default.</p>
<table border="1">
<tbody>
<tr>
<td>#</td>
<td>input layout</td>
<td>output layout</td>
<td>supported codec</td>
</tr>
<tr bgcolor="pink">
<td>3ch*</td>
<td>FL FR FC</td>
<td>C L R</td>
<td>LC, ALAC</td>
</tr>
<tr>
<td>4ch</td>
<td>FL FR FC BC</td>
<td>C L R Cs</td>
<td>LC, ALAC</td>
</tr>
<tr bgcolor="pink">
<td>4ch *</td>
<td>FL FR BL BR</td>
<td>L R Ls Rs</td>
<td>LC, HE</td>
</tr>
<tr>
<td>4ch</td>
<td>FL FR SL SR</td>
<td>L R Ls Rs</td>
<td>LC, HE</td>
</tr>
<tr bgcolor="pink">
<td>5ch *</td>
<td>FL FR FC BL BR</td>
<td>C L R Ls Rs</td>
<td>LC, ALAC</td>
</tr>
<tr>
<td>5ch</td>
<td>FL FR FC SL SR</td>
<td>C L R Ls Rs</td>
<td>LC, ALAC</td>
</tr>
<tr bgcolor="pink">
<td>5.1ch *</td>
<td>FL FR FC LF BL BR</td>
<td>C L R Ls Rs LFE</td>
<td>LC, HE, ALAC</td>
</tr>
<tr>
<td>5.1ch</td>
<td>FL FR FC LF SL SR</td>
<td>C L R Ls Rs LFE</td>
<td>LC, HE, ALAC</td>
</tr>
<tr>
<td>6ch</td>
<td>FL FR FC BL BR BC</td>
<td>C L R Ls Rs Cs</td>
<td>LC</td>
</tr>
<tr>
<td>6ch</td>
<td>FL FR FC BC SL SR</td>
<td>C L R Ls Rs Cs</td>
<td>LC</td>
</tr>
<tr bgcolor="pink">
<td>6.1ch *</td>
<td>FL FR FC LF BL BR BC</td>
<td>C L R Ls Rs Cs LFE</td>
<td>LC, ALAC</td>
</tr>
<tr>
<td>6.1ch</td>
<td>FL FR FC LF BC SL SR</td>
<td>C L R Ls Rs Cs LFE</td>
<td>LC, ALAC</td>
</tr>
<tr>
<td>7ch</td>
<td>FL FR FC BL BR SL SR</td>
<td>C L R Ls Rs Rls Rrs</td>
<td>LC</td>
</tr>
<tr>
<td>7.1ch front</td>
<td>FL FR FC LF BL BR FLC FRC</td>
<td>C Lc Rc L R Ls Rs LFE</td>
<td>LC, HE, ALAC</td>
</tr>
<tr>
<td>7.1ch front</td>
<td>FL FR FC LF FLC FRC SL SR</td>
<td>C Lc Rc L R Ls Rs LFE</td>
<td>LC, HE, ALAC</td>
</tr>
<tr bgcolor="pink">
<td>7.1ch rear*</td>
<td>FL FR FC LF BL BR SL SR</td>
<td>C L R Ls Rs Rls Rrs LFE</td>
<td>LC, HE</td>
</tr>
<tr>
<td>8ch</td>
<td>FL FR FC BL BR BC SL SR</td>
<td>C L R Ls Rs Rls Rrs Cs</td>
<td>LC</td>
</tr>
</tbody>
</table>

<p>Some notes:</p>
<ul>
<li>3ch AAC is supported since CoreAudioToolbox.dll version 7.9.8.1.
<li>Many more channel layout such as 1.1ch are supported as input, but they are not available for AAC/ALAC encoding. WAV output is OK. Maximum channel number is 8.
</li>
<li>Difference in input channel order is accepted as long as channel layout is the same. For example, "C L R" (used by ALAC) is not present in the table above as an input, but it differs from "FL FR FC" only in channel order, hence available. In Microsoft WAV format, channel order is always fixed for the same layout. AIFF and CAF allows many order variations. qaac automatically normalizes channel order to Microsoft order before processing, and finally reorder to AAC/ALAC order before encoding.
<li>When channel layout is not declared in the input file, you can force layout by --chanmask option. If channels are not ordered in the Microsoft WAV order, you will also need --chanmap option.
<li>QuickTime (and Adobe Audition) maps SL/SR to Lsd/Rsd, BL/BR to Ls/Rs. However, Ls/Rs and Rls/Rrs are more preferably used by Dolby (and QuickTime), and in their mapping Rls/Rrs have no corresponding in WAV. qaac tries to take care of these mapping issue.
</ul>
<p>Meaning of abbreviation:</p>
<ol>
<li>Front Left - FL, L
</li>
<li>Front Right - FR, R
</li>
<li>Front Center - FC, C
</li>
<li>Low Frequency - LF, LFE
</li>
<li>Back Left - BL
</li>
<li>Back Right - BR
</li>
<li>Front Left of Center - FLC, Lc
</li>
<li>Front Right of Center - FRC, Rc
</li>
<li>Back Center - BC
</li>
<li>Side Left - SL
</li>
<li>Side Right - SR
</li>
<li>Left Surround Direct - Lsd
</li>
<li>Right Surround Direct - Rsd
</li>
<li>Left Surround - Ls
</li>
<li>Right Surround - Rs
</li>
<li>Rear Left Surround - Rls
</li>
<li>Rear Right Surround - Rrs
</li>
<li>Center Surround - Cs
</li>
</ol>
