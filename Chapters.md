<p>Chapters are automatically created when you specify --concat, or when input file has internal(embedded) cuesheet or chapters in it. qaac will create both of QuickTime style chapter format (which is implemented as a TEXT track), and Nero style chapter format.</p>
<p>You can also create chapters using a text file with --chapter option. Chapter file format is either of the following:</p>
<p>style 1</p>
<pre style="border:1px solid black">00:00:00.000 Prologue
00:00:19.987 Opening
00:01:50.160 Episode Blablabla
00:21:54.530 Ending
00:23:24.453 Preview
</pre>
<p>style 2</p>
<pre style="border:1px solid black">Chapter01=00:00:00.000
Chapter01NAME=Directed by Charles Chaplin
Chapter02=00:01:10.000
Chapter02NAME=Electro Steel Corp.
Chapter03=00:06:05.000
</pre>
<p>Time stamp format is HH:MM:SS.SSSSS..., where HH for hours, MM for minutes, and SS for seconds. Fractional value are allowed for seconds. Arbitrary number of digits are allowed after decimal point. </p>
<p>Internally, QuickTime chapter format can use the same timescale as audio track, therefore is sample accurate. On the other hand, timescale for Nero style chapter is always 100 nanoseconds (which is usually accurate enough).</p>
<p>As a restriction, first chapter entry always has to start with 00:00:00. While Nero style chapter consists of pair of &lt;chapter start time, chapter name> like in the input format, QuickTime style chapter consists of pair of &lt;chapter duration, chapter name>. Since it is duration based, first chapter always starts at the beginning of the file, therefore start time has to be 00:00:00.</p>