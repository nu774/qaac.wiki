<p>qaac supports the following DSP options.</p>
<ul>
<li>Lowpass filter (--lowpass)
</li>
<li>Sample rate conversion (--rate)
</li>
<li>Normalizing (-N)
</li>
<li>Gain adjustment (--gain)
</li>
<li>Channel reordering (--chanmap)
</li>
<li>Matrix mixer (--matrix-preset, --matrix-file)
</li>
<li>Delay (--delay)
</li>
<li>Bits per sample conversion (--bits-per-sample)
</li>
</ul>
<p>--rate, --lowpass, --matrix-preset, --matrix-file require libsoxrate.</p>
<p>Note that -N, --gain, --matrix-preset, --matrix-file, --rate, --lowpass will convert internal sample format to 32bit float. Although this will be transparent for AAC encoding, you will need to specify -b 16 or -b 24 when you are encoding to ALAC, since ALAC doesn't support float format. Of course -b will be also useful for WAV output.</p>
<p>Besides, channels are internally/automatically reordered. At first, channels are reordered to the Microsoft order (such as L C R to L R C), and before encoding to AAC/ALAC, reordered aagin to AAC order (such as C L R). Of course, this reordering works properly only when the input channel layout is known. If not known, qaac uses the default guess, and it's always Microsoft order. You can use --chanmap and --chanmask to let qaac know the channel layout.</p>
<p>DSP chain is processed in the following order. As you can see, when matrix mixer and --chanmap is processed, channels are in Microsoft WAV order. You have to take it into account when you use these options.</p>
<ol>
<li>Delay
</li>
<li>Reordering to Microsoft order
</li>
<li>Matrix mixer
</li>
<li>Channel reordering with --chanmap
</li>
<li>Reordering to AAC order (AAC/ALAC)
</li>
<li>Sample rate conversion
</li>
<li>Lowpass filter
</li>
<li>Normalizing
</li>
<li>Gain adjustment
</li>
<li>Bits per sample conversion
</li>
</ol>