<p>qaac supports the following DSP options.</p>
<ul>
<li>Lowpass filter (--lowpass)
</li>
<li>Sample rate conversion (--rate)
</li>
<li>Normalization (--normalize)
</li>
<li>Gain adjustment (--gain)
</li>
<li>Dynamic range compressor (--drc)
</li>
<li>Limiter (--limiter)
</li>
<li>Channel reordering (--chanmap)
</li>
<li>Matrix mixer (--matrix-preset, --matrix-file)
</li>
<li>Delay (--delay)
</li>
<li>Quantization (-b, --bits-per-sample)
</li>
</ul>
<p>--rate depends on libsoxr, and --lowpass, --matrix-preset, --matrix-file depend on libsoxconvolver.</p>
<p>Note that --normalize, --gain, --limiter, --matrix-preset, --matrix-file, --rate, --lowpass, --drc will convert internal sample format to float. In other words, only --chanmap and --delay preserves sample format of input. When you want to force output bit depth of WAV or ALAC, use -b.</p>
<p>Besides, channels are internally/automatically reordered. At first, channels are reordered to the Microsoft order (such as L C R to L R C). Before encoding to AAC/ALAC, it is reordered again to AAC order (such as C L R). Of course, this reordering works properly only when the input channel layout is known. If not known, qaac uses the default guess, and it's always Microsoft order. You can use --chanmap and --chanmask to let qaac know the channel layout.</p>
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
<li>Dynamic range compression
</li>
<li>Normalization
</li>
<li>Gain adjustment
</li>
<li>Limiter
</li>
<li>Quantization
</li>
</ol>