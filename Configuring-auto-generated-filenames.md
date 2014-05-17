<p>qaac automatically generates output filename based on input filenames, or tags. In case of cuesheet input without --concat, tags are always used. Otherwise, input filename is used by default. You can use --fname-from-tag option to force tag based filename generation.</p>
<p>Using additional --fname-format option, you can customize filename generation.</p>
<p>By default (if you don't specify --fname-format option), format <tt>"${tracknumber}${title&amp; }${title}"</tt> is applied, and this results in a file named like "01 A Hard Day's Night.m4a". You must feed file name part(before extension) only. ".m4a" is automatically added by qaac, according to other options.</p>
<p>Syntax of format string for --fname-format is as follows.</p>
<ol>
<li>Basically, characters in the format string evaluates to itself. That is, if you specify <tt>--fname-format foo</tt>, every file will be named like "foo.m4a" (though this would not what you want).
</li>
<li><tt>${tag}</tt> evaluates to <i>tag</i>'s value. For example, <tt>${artist}</tt> becomes "The Beatles".
</li>
<li><tt>${tag&amp;word}</tt> has a special meaning. If <i>tag</i> is present and it's value is not empty, it evaluates to <i>word</i>. Otherwise, it evaluates to <i>tag</i>'s value (i.e. empty string).
You can think of this as operator &amp;&amp; (and) in programming languages. You can nest <tt>${}</tt> inside of <i>word</i>.
</li>
<li><tt>${tag|word}</tt> has a special meaning, too. If <i>tag</i> is present and it's value is non-empty, it evaluates to tag's value. Otherwise, it evaluates to <i>word</i>. You can think of this as operator || (or) in programming languages. You can nest <tt>${}</tt> inside of <i>word</i>. For example, <tt>${albumartist|${artist}}</tt> evaluates to album artist if it is non empty, otherwise it evaluates to artist.
</li>
</ol>
<p>Now I can explain the meaning of the default.</p>
<ol>
<li><tt>"${tracknumber}"</tt> evaluates to track number.
</li>
<li><tt>"${title&amp; }"</tt> evaluates to <tt>" "</tt> (a white space) if title tag is present, else it evaluates to empty string.
</li>
<li><tt>"${title}"</tt> evaluates to title tag's value.
</li>
</ol>
<p>That is, if title is present, the file will be named like "01 A Hard Day's Night.m4a" as I have said. Otherwise, it will be like "01.m4a".<br>
You want a delimiter between track number and song title, but when title tag is not present or empty, you don't want to get <tt>"01 .m4a"</tt> (a white space before ".m4a").<br>
<tt>${title&amp; }</tt> is necessary for this reason, instead of just using <tt>"${tracknumber} ${title}"</tt> (a literal white space between two tags).</p>
<p>Of course, when you are certain of having non empty entries in your cue sheet, you won't need this kind of tricky craps.</p>
<p>You can use the following tag names. Only "tracknumber" will be always present in case of cuesheet, and formatted in two digit, zero padded. Others depend on your cuesheet. Names are different from cue sheet element name. However, the meaning should be self explanatory.</p>
<table>
<tbody>
<tr>
<td>title
</td>
</tr>
<tr>
<td>artist
</td>
</tr>
<tr>
<td>albumartist
</td>
</tr>
<tr>
<td>album
</td>
</tr>
<tr>
<td>composer
</td>
</tr>
<tr>
<td>genre
</td>
</tr>
<tr>
<td>date
</td>
</tr>
<tr>
<td>tracknumber
</td>
</tr>
</tbody>
</table>