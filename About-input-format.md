<p>qaac accepts raw PCM, WAV, ALAC, and other LPCM formats supported by Apple AudioFile service. Also, qaac can read cue sheets.</p>
<p>When libsndfile-1.dll is installed with qaac, qaac accepts some more formats available with libsndfile. Similarly, libFLAC.dll installation allows FLAC, and wavpackdll.dll for WavPack.</p>
<p>Basically speaking, input format is automatically detected by qaac. Therefore, you don't have to care or specify what format you are feeding in. However, when you input raw PCM, you have to specify -R (--raw) option, with some other options to tell qaac it's PCM sample format.</p>
<p>--ignorelength is another option concerning inputs. When --ignorelength is specified, qaac assumes WAV input, and ignore the length described in the WAV header (length of the "data" chunk, which holds actual PCM data).</p>
<p>Ignoring "data" chunk length is safe when "data" is the last chunk of the WAV file. In this case, the end of the data chunk is equal to the end of the WAV file itself. However, I don't recommend you to use this option in usual cases. This option will be only useful for the following two cases:</p>
<ol>
<li>The input source is VERY large, and beyond 32bit integer limit of WAV format (i.e, 2G or 4G limit). This might happen when you are working with sound tracks of video.
</li>
<li>The app which streams to qaac via pipeline cannot predict the length before it finishes, therefore it cannot put correct data chunk length beforehand.
</li>
</ol>
<p>In the latter case, what is written as chunk length varies with  feeder's implementations. For example, foobar2000 puts value 0xffffffff (largest 32bit  unsigned integer).</p>
<p>When reported number is bigger than actual length, qaac just stop reading where the actual data ends, with no error. This is what you want, and therefore, if the reported length is bigger than actual length, it does no harm. However, if it is smaller, it will cause problem... Encoding stops in the middle of the actual data.</p>
<p>For example, for ordinary redbook format, when data chunk length is 0xffffffff, it will be about 405 minutes long. This is long enough for usual case.</p>
<p>However, for 5.1ch 24bit 48k source, it will be only 82 minutes long. In this case, you had better think about using --ignorelength option.</p>
<h2>Handling of multiple input, or cuesheet</h2>
<p>You can feed multiple input to qaac. Standard wildcards are usable (* and ?). However, you have to be careful. Same options such as encoder settings and tagging options are applied to <b>all</b> input files.</p>
<p>Basically each input file is encoded into separated files. Thus, input and ouput relation is 1 to 1. However, this can change if you feed cuesheet, or if you specify --concat.</p>
<p>When --concat is specified, qaac encodes all input into single output file. In this case, chapter is generated indicating each input track position. Album related tags are fetched from first input file.</p>
<p>Say, you have "01 first track.flac", "02 second track.flac", .... in a directory. When you want to encode these files into a "album image" file (with chapter embedded), you can simply say something like the following:</p>
<pre>qaac -V63 --concat *.flac -o output.m4a</pre>
<p>When you feed cuesheet as a inputfile, qaac encodes each track in the cuesheet into separated file (one file per track). Cuesheet can be referring to a single file(image), or multiple files. However, qaac requires filenames in the "FILE" command line refer to acutual file names. If you have "foo.flac", you cannot have "foo.wav" in your cuesheet.</p>
<p>When --concat is specified, cuesheet tracks are encoded into single output file. Chapter entry for each tracks in cuesheet will be created. Alternatively, you can use --concat-cuesheet. --concat and --concat-cuesheet will have the same effect if you feed one cuesheet as input argument. However, when you feed muliple of input, --concat will eat whole of them. while --concat-cuesheet will join only each cuesheet tracks.</p>
