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
<li>Dynamic range compressor (--drc, or --drc-metadata for AAC)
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
<p>--rate uses libsoxr when it is available, and the built-in resampler otherwise. Since 3.00, libsoxconvolver is no longer required for --lowpass, --matrix-preset and --matrix-file.</p>
<p>Channels are internally/automatically reordered. At first, channels are reordered to the Microsoft order (such as L C R to L R C). Before encoding to AAC/ALAC, it is reordered again to AAC order (such as C L R). Of course, this reordering works properly only when the input channel layout is known. If not known, qaac uses the default guess, and it's always Microsoft order. You can use --chanmap and --chanmask to let qaac know the channel layout.</p>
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
<li>Lowpass filter
</li>
<li>Sample rate conversion
</li>
<li>Dynamic range compression
</li>
<li>Normalization
</li>
<li>Gain adjustment
</li>
<li>Limiter
</li>
<li>Computing gain for --drc-metadata (audio is not modified)
</li>
<li>Quantization
</li>
<li>Reordering to AAC order (AAC/ALAC)
</li>
</ol>