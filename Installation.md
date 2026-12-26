<p>qaac is a console application for MS Windows (Vista or later) and macOS. The following is about Windows. For macOS, and for Linux where only refalac is available, there are no prebuilt binaries: see <a href="https://github.com/nu774/qaac#how-to-build">How to build</a>.</p>
<p>On Windows, qaac depends on Apple Application Support, which cannot be downloaded directly from Apple. It is bundled with Apple software such as iTunes, QuickTime, and iCloud. If you are using 64bit Windows, the most recent iTunes or iCloud installer is recommended. These installers include both 32bit and 64bit Apple Application Support, so you can run either qaac.exe or qaac64.exe. Note that it is not necessary to actually install the full Apple application. Decompression software like 7-Zip can extract the Apple installer and the AppleApplicationSupport MSI installers are easy to find and install independently.</p>
<p>To install qaac, extract archive qaac_x.xx.zip. The x86 folder contains 32bit binaries and the x64 folder contains 64bit binaries. If you are running a 32bit OS, you can use only the 32bit binaries. Otherwise, you can use either the 32bit or 64bit binaries. Depending on your OS, copy the binaries (exe and DLL) where you like.</p>
<p>If you want qaac to directly read FLAC, WavPack, TAK, Opus, Vorbis, or other formats supported via libsndfile, you need to additionally obtain the following libraries.</p>
<dl>
<dt>iTunes
</dt>
<dd>Download iTunes64Setup.exe or iTunesSetup.exe from <a href="http://www.apple.com/itunes/download/">http://www.apple.com/itunes/download/</a>. <br>NOTE: do not download the Microsoft Store versions as they will not work with qaac. Use 'other versions' linked on that page.
</dd>
<dt>FLAC
</dt>
<dd>libFLAC binaries can be downloaded from <a href="https://github.com/xiph/flac/releases">https://github.com/xiph/flac/releases</a>. libFLAC version 1.2.1 and greater are compatible with qaac; the win64 bundle should be used with qaac64 and the win32 bundle should be used with qaac. Extract libFLAC.dll from the archive into the same directory as qaac. qaac will look for libFLAC with any of the following names: libFLAC_dynamic.dll, libFLAC.dll, or libFLAC-8.dll.
</dd>
<dt>WavPack
</dt>
<dd>Download wavpack-x.x.x-dll.zip from <a href="https://github.com/dbry/WavPack/releases">https://github.com/dbry/WavPack/releases</a>. Extract wavpackdll.dll from the archive into the same directory as qaac (use the DLL within the x64 folder for qaac64.exe). In addition to wavpackdll.dll, qaac also recognizes libwavpack-1.dll.
</dd>
<dt>TAK
</dt>
<dd>Download TAK_x.x.x.zip from <a href="http://www.thbeck.de/Tak/Tak.html">www.thbeck.de/Tak/Tak.html</a>. Extract tak_deco_lib.dll from the archive (look in folder Deco_Lib) into the same directory as qaac. Use the 64bit version of the DLL for qaac64.exe.
</dd>
<dt>libsndfile
</dt>
<dd>Download libsndfile-x.x.xx-win32.zip or libsndfile-x.x.xx-win64.zip from <a href="https://github.com/libsndfile/libsndfile/releases">https://github.com/libsndfile/libsndfile/releases</a>. Extract sndfile.dll from the archive into the same directory as qaac. In addition to sndfile.dll, qaac also recognizes libsndfile.dll and libsndfile-1.dll.
</dd>
<dt>Opus, Vorbis
</dt>
<dd>Used for Ogg files (and for Opus in MP4). qaac looks for opus.dll or libopus-0.dll for Opus, and libvorbis.dll, libvorbis-0.dll or vorbis.dll for Vorbis.
</dd>
</dl>