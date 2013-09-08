<p>First of all, qaac is a 32bit Windows console application, and depends on Apple Application Support. Apple Application Support is not shipped as an independent package, but included in Apple products such as iTunes, QuickTime, or Safari. You need a version at least included in iTunes 10.5  or later. Usually, the latest one is recommended.</p>
<p>To install qaac, just extract the archive qaac_x.xx.zip, and put qaac.exe and other DLLs in x86 directory to where you like. </p>
<p>libsoxrate.dll in the archive is optional, and you can run qaac without it. However, some features of qaac such as resampling or lowpass filter require it. Therefore, I recommend you to copy it to the same place, too.</p>
<p>You can optionally use libsoxr.dll for more optimized (faster) resampling. When it is present in the same directory as qaac (or somewhere in the PATH), qaac will automatically use it. You can download it from cabinet page. Currently, 32bit libsoxr.dll in the archive (in x86 directory) is dependent on libgcc_s_sjlj-1.dll, and you also need to install it with libsoxr.dll.</p>
<p>msvcr100.dll and msvcp100.dll are Visual Studio C++ 2010 runtime, and they are necessary to run qaac. It's likely that you already have them installed in your system. In such case, you won't need them. Alternatively, you can download  <a href="http://www.microsoft.com/download/en/details.aspx?id=26999">Microsoft Visual C++ 2010 Service Pack 1 Redistributable Package</a> from MS site, and install it. You need vcredist_x86.exe for qaac and refalac. If you are running 64bit OS and want to use refalac64, vcredist_x64.exe is also needed.</p>
<p>If you want to directly import FLAC, WavPack, TAK, or other formats supported via libsndfile, you have to obtain the original distribution.</p>
<dl>
<dt>FLAC
</dt>
<dd>Download flac-1.2.1-devel-win.zip from <a href="http://sourceforge.net/projects/flac/files/flac-win/flac-1.2.1-win/">http://sourceforge.net/projects/flac/files/flac-win/flac-1.2.1-win/</a>. Install libFLAC.dll in the archive into the same directory with qaac.exe.
</dd>
<dt>WavPack
</dt>
<dd>Download wavpackdll.zip from <a href="http://www.wavpack.com/downloads.html">http://www.wavpack.com/downloads.html</a>. Install wavpackdll.dll in the archive into the same directory with qaac.exe.
</dd>
<dt>TAK
</dt>
<dd>Download tak-x.x.x.zip from <a href="http://www.thbeck.de/Tak/Tak.html">http://www.thbeck.de/Tak/Tak.html</a>. Install tak_deco_lib.dll in the archive into the same directory with qaac.exe.
</dd>
<dt>libsndfile
</dt>
<dd>Download libsndfile-1.0.xx-w32-setup.exe from <a href="http://www.mega-nerd.com/libsndfile/">http://www.mega-nerd.com/libsndfile/</a>. Run installer, and copy libsndfile-1.dll from Program Files (x86)/Mega-Nerd/libsndfile (default install directory for x64 environment, it may be different with your installation).
</dd>
</dl>