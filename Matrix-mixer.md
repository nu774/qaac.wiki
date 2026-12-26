<p>You can play with fully customizable matrix mixer either by --matrix-preset or --matrix-file option. In both cases, you have to prepare a text file containing matrix spec.</p>
<p>You can directly pass path name of the matrix file with --matrix-file. On the other hand, --matrix-preset searches the file from pre-defined directories. As the option name implies, this is designed so that you can create your own preset files, and specify with their names.</p>
<p><tt>--matrix-preset=foo</tt> searches the following files, in the following order.</p>
<ol>
<li><tt>%HOME%\.qaac\matrix\foo.txt</tt>  (%HOME% is environment variable. Be careful a dot before qaac)
</li>
<li><tt>%APPDATA%\qaac\matrix\foo.txt</tt> (%APPDATA% is Application Data directory for the login user. Be careful a dot is not here)
</li>
<li><tt>(path to qaac directory)\matrix\foo.txt</tt>
</li>
</ol>
<p>On Linux and macOS, they are <tt>~/.qaac/matrix/foo.txt</tt>, <tt>$XDG_CONFIG_HOME/qaac/matrix/foo.txt</tt> (<tt>~/.config/qaac/matrix/foo.txt</tt> if it is not set), and <tt>matrix/foo.txt</tt> in the directory of the executable.</p>
<p>The file format is very simple, and is like the following:</p>
<pre>1 0 0.7071
0 1 0.7071
</pre>
<p>This a 2x3 matrix, and can be used for 3ch to 2ch downmix. Each row corresponds to output channels (L and R). Similarly, each column corresponds to input channels (L, R, and C). You have to separate each column by one or more space/tabs.</p>
<p>With this matrix, each output channel will be calculated from input as following:</p>
<pre>L = 1 * L + 0 * R + 0.7071 * C
R = 0 * L + 1 * R + 0.7071 * C
</pre>
<p>Actually, each coefficient in the matrix will be automatically "normalized" to prevent clipping. That is, they are scaled so that sum of coefficients corresponding to each output channel will be 1. This can be formulated as the following:</p>
<pre>M_ij = M_ij / (abs(M_i1) + abs(M_i2) + .... + abs(M_in))</pre>
<p>where M_ij is matrix coefficient.</p>
<p>You can disable this automatic scaling with --no-matrix-normalize option.</p>
<p>The following is one more example.</p>
<pre>1 0 0.7071 0 -0.87178j -0.4899j
0 1 0.7071 0 0.4899j 0.87189j
</pre>
<p>This is 2x6 matrix, therefore can be used for downmixing 6ch to 2ch.</p>
<p>Here, imaginary value with "j" is used. You can use real value, or pure imaginary value like this(with j), for each matrix element. Imaginary value means 90 degree phase shifting, and it's real coefficient means gain of the channel.</p>
<p>If you want to achieve the pure effect of phase shift, try something like this:</p>
<pre>1j
</pre>
<p>This 1x1 matrix transforms mono input to mono output, applying 90 degree phase shift, known as Hilbert transform.</p>
<p>Please note that qaac will always use default channel layout for the remixed result. If you want other than default channel layout for the output number of channels, use --chanmask to let qaac know the desired channel layout.</p>
<h4>Restriction</h4>
<p>You cannot write imaginary unit as j. Instead, use 1j or 1.0j. This is a restriction by current lexer implementation.</p>
<p>You cannot specify both non-zero real and imaginary value for the same input channel (that is, on the same column).</p>
<pre>0.5j
0.5j
</pre>
<pre>0.5j
0
</pre>
<p>The two matrix above is fine. However,</p>
<pre>0.5j
0.5
</pre>
<p>This is not allowed. This restriction is by implementation reason. You won't need this for practical use case anyway.</p>
