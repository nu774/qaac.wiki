<pre>
qaac 2.14
Usage: qaac [options] infiles....

"-" as infile means stdin.
On ADTS/WAV output mode, "-" as outfile means stdout.

Main options:
--formats&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Show available AAC formats and exit
-a, --abr &lt;bitrate&gt;&nbsp; &nbsp; AAC ABR mode / bitrate
-V, --tvbr &lt;n&gt;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;AAC True VBR mode / quality [0-127]
-v, --cvbr &lt;bitrate&gt;&nbsp; &nbsp;AAC Constrained VBR mode / bitrate
-c, --cbr &lt;bitrate&gt;&nbsp; &nbsp; AAC CBR mode / bitrate
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;For -a, -v, -c, "0" as bitrate means "highest".
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Highest bitrate available is automatically chosen.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;For LC, default is -V90
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;For HE, default is -v0
--he&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;HE AAC mode (TVBR is not available)
-q, --quality &lt;n&gt;&nbsp; &nbsp; &nbsp; AAC encoding Quality [0-2]
--adts&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;ADTS output (AAC only)
-A, --alac&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;ALAC encoding mode
-d &lt;dirname&gt;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Output directory. Default is current working dir.
--check&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Show library versions and exit.
-D, --decode&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Wave output mode.
-r, --rate &lt;keep|auto|n&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;keep: output sampling rate will be same as input
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;if possible.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;auto: output sampling rate will be automatically
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;chosen by encoder.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;n: desired output sampling rate in Hz.
--lowpass &lt;number&gt;&nbsp; &nbsp; &nbsp;Specify lowpass filter cut-off frequency in Hz.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Use this when you want lower cut-off than
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Apple default.
-b, --bits-per-sample &lt;n&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Bits per sample of output (for WAV/ALAC only)
--no-dither&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Turn off dither when quantizing to lower bit depth.
--gain &lt;f&gt;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Adjust gain by f dB.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Use negative value to decrese gain, when you want to
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;avoid clipping introduced by DSP.
-N, --normalize&nbsp; &nbsp; &nbsp; &nbsp; Normalize (works in two pass. generates HUGE tempfile
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;for large input)
--delay &lt;[[hh:]mm:]ss[.ss..]|ns&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Specify delay either by time or number of samples.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;When positive value is given, prepend silence at the
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;begining to achieve delay of specified amount.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;When negative value is given, specified length is
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;dropped from the beginning.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Example:
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--delay -2112s : trim 2112 samples at beginning
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--delay 1.234&nbsp; : prepend 1.234 seconds silence
--no-delay&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Compensate encoder delay by prepending 960 samples 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;of scilence, then trimming 3 AAC frames from 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;the beginning (and also tweak iTunSMPB).
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;This option is mainly intended for resolving
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;resolving A/V sync issue of video. 
--matrix-preset &lt;name&gt; Specify preset remixing matrix name.
--matrix-file &lt;file&gt;&nbsp; &nbsp;Specify file containing remixing matrix.
--no-matrix-normalize&nbsp; Don't automatically normalize(scale) matrix
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;coefficients for the matrix mixer.
--chanmap &lt;n1,n2...&gt;&nbsp; &nbsp;Re-arrange channels to the specified order.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;For N-ch input, you take numbers 1,2..N, and
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;arrange them with comma-seperated, to the order
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;you want.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;For example, "--chanmap 2,1" swaps L and R.
--chanmask &lt;n&gt;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Force specified value as input channel mask(bitmap).
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;If --chanmask 0 is specified, qaac treats it as if
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;no channel mask is present in the source, and pick
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;default layout.
--no-optimize&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Don't optimize MP4 container file after encoding.
--tmpdir &lt;dirname&gt;&nbsp; &nbsp; &nbsp;Temporary directory. Default is %TMP%
-s, --silent&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Suppress console messages.
--verbose&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; More verbose console messages.
-i, --ignorelength&nbsp; &nbsp; &nbsp;Assume WAV input and ignore the data chunk length.
--threading&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Enable multi-threading.
-n, --nice&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Give lower process priority.
--text-codepage &lt;n&gt;&nbsp; &nbsp; Specify text code page of cuesheet/chapter/lyrics.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;1252 for Latin-1, 65001 for UTF-8.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Use this when automatic encoding detection fails.
-S, --stat&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Save bitrate statistics into file.
--log &lt;filename&gt;&nbsp; &nbsp; &nbsp; &nbsp;Output message to file.

Option for output filename generation:
--fname-from-tag&nbsp; &nbsp; &nbsp; &nbsp;Generate filename based on metadata of input.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;By default (without this option), output filename is
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;same as input (except for file extension).
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Name generation can be tweaked by --fname-format.
--fname-format &lt;string&gt;&nbsp; &nbsp;Format string for output filename.

Option for single output:
-o &lt;filename&gt;&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Output filename
--concat&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Encode whole inputs into single file. 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Requires output filename (with -o)

Option for cuesheet input only:
--cue-tracks &lt;n[-n][,n[-n]]*&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Limit extraction to specified tracks.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Tracks can be specified with comma separated numbers.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Hyphen can be used to denote range of numbers.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Tracks non-existent in the cue are just ignored.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Numbers must be in the range 0-99.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Example:
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--cue-tracks 1-3,6-9,11
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;-&gt; equivalent to --cue-tracks 1,2,3,6,7,8,9,11
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--cue-tracks 2-99
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;-&gt; can be used to skip first track (and HTOA)

Options for Raw PCM input only:
-R, --raw&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Raw PCM input.
--raw-channels &lt;n&gt;&nbsp; &nbsp; &nbsp;Number of channels, default 2.
--raw-rate&nbsp; &nbsp; &nbsp;&lt;n&gt;&nbsp; &nbsp; &nbsp;Sample rate, default 44100.
--raw-format&nbsp; &nbsp;&lt;str&gt;&nbsp; &nbsp;Sample format, default S16L.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Sample format spec:
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;1st char: S(igned) | U(nsigned) | F(loat)
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;2nd part: Bitwidth
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Last part: L(ittle Endian) | B(ig Endian)
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Last part can be omitted, L is assumed by default.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Cases are ignored. u16b is OK.

Options for CoreAudio sample rate converter:
--native-resampler[=line|norm|bats,n]
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Arguments are optional.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Without argument, codec default SRC is used.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;With argument, dedicated AudioConverter is used for
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;sample rate conversion.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;'--native-resampler' and arguments must be delimited
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;by a '=' (space is not usable here).
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Arguments must be delimited by a ','(comma).
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;First argument is sample rate converter complexity,
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;and one of line, norm, bats.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;line: linear (worst, don't use this)
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;norm: normal
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;bats: mastering (best, but quite sloooow)
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Second argument is sample rate converter quality,
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;which is an integer between 0-127.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;Example:
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--native-resampler
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;--native-resampler=norm,96

Tagging options:
&nbsp;(same value is set to all files, so use with care for multiple files)
--title &lt;string&gt;
--subtitle &lt;string&gt;
--artist &lt;string&gt;
--band &lt;string&gt;&nbsp; &nbsp; &nbsp; &nbsp;This means "Album Artist".
--album &lt;string&gt;
--grouping &lt;string&gt;
--composer &lt;string&gt;
--comment &lt;string&gt;
--genre &lt;string&gt;
--date &lt;string&gt;
--track &lt;number[/total]&gt;
--disk &lt;number[/total]&gt;
--compilation[=0|1]
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; By default, iTunes compilation flag is not set.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; --compilation or --compilation=1 sets flag on.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; --compilation=0 is same as default.
--lyrics &lt;filename&gt;
--artwork &lt;filename&gt;
--artwork-size &lt;n&gt;&nbsp; &nbsp; Specify maximum width or height of artwork in pixels.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; If specified artwork (with --artwork) is larger than
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; this, artwork is automatically resized.
--chapter &lt;filename&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Set chapter from file.
--tag &lt;fcc&gt;:&lt;value&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Set iTunes pre-defined tag with four-char-code key
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; and value.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 1) For some fcc starting with U+00A9 (copyright sign),
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;you can enter 3 chars starting from the second char
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;instead.
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2) Some known tags using type-code other than UTF-8
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;are taken care of. Rest are just written as UTF-8
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;string.
--long-tag &lt;name&gt;:&lt;value&gt;
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Set long tag (iTunes custom metadata) with 
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; arbitrary name/value pair. Value is always stored as
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; UTF8 string.
</pre>