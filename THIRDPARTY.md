# Bibliothèques tierces (DLL)

Toutes les DLL à côté de `eden-cli.exe` viennent des paquets MSYS2 **clang64** listés ci-dessous, sans modification (copiées depuis `C:\msys64\clang64\bin`, dépendances résolues récursivement avec `llvm-objdump -p`). Leurs sources sont publiques sur https://packages.msys2.org (paquet source de même nom et version) et sur le site de chaque projet.

Les textes de licence fournis par MSYS2 sont dans `LICENSES/dll/<paquet>/`. MSYS2 ne fournit pas de texte pour : enet (MIT), ffmpeg (GPL, compilé avec x264/x265/xvid), lame (LGPL), libtheora, libvorbis, libvpx (BSD), libx264 (GPL-2.0), lz4 (BSD-2-Clause/GPL-2.0), opencore-amr (Apache-2.0), x265 (GPL-2.0), xvidcore (GPL-2.0). Les textes génériques de ces licences sont dans `LICENSES/` ; le texte exact de chaque projet est dans son paquet source.

Comme ffmpeg est compilé avec des composants GPL, l'ensemble est distribué sous GPL-3.0-or-later, comme Eglantine.

| Paquet MSYS2 (clang64) | Version | Licence | Projet |
|---|---|---|---|
| mingw-w64-clang-x86_64-aom | 3.15.3-1 | spdx:BSD-2-Clause | https://aomedia.org/ |
| mingw-w64-clang-x86_64-brotli | 1.2.1-1 | spdx:MIT | https://github.com/google/brotli |
| mingw-w64-clang-x86_64-bzip2 | 1.0.8-4 | custom | https://sourceware.org/bzip2/ |
| mingw-w64-clang-x86_64-cairo | 1.18.6-2 | spdx:LGPL-2.1-or-later OR MPL-1.1 | https://cairographics.org/ |
| mingw-w64-clang-x86_64-dav1d | 1.5.5-1 | spdx:BSD-2-Clause | https://code.videolan.org/videolan/dav1d |
| mingw-w64-clang-x86_64-enet | 1.3.18-1 | custom | http://enet.bespin.org/ |
| mingw-w64-clang-x86_64-expat | 2.11.0-1 | spdx:MIT | https://libexpat.github.io/ |
| mingw-w64-clang-x86_64-ffmpeg | 9.1-2 | spdx:GPL-3.0-or-later | https://ffmpeg.org/ |
| mingw-w64-clang-x86_64-fontconfig | 2.18.4-1 | custom | https://wiki.freedesktop.org/www/Software/fontconfig/ |
| mingw-w64-clang-x86_64-freetype | 2.15.0-1 | spdx:GPL-2.0-or-later OR FTL | https://www.freetype.org/ |
| mingw-w64-clang-x86_64-fribidi | 1.0.18-1 | spdx:LGPL-2.1-or-later | https://github.com/fribidi/fribidi |
| mingw-w64-clang-x86_64-gdk-pixbuf2 | 2.44.8-1 | spdx:LGPL-2.1-or-later | https://gitlab.gnome.org/GNOME/gdk-pixbuf |
| mingw-w64-clang-x86_64-gettext-runtime | 1.0-1 | spdx:GPL-3.0-or-later AND LGPL-2.1-or-later | https://www.gnu.org/software/gettext/ |
| mingw-w64-clang-x86_64-glib2 | 2.90.2-1 | spdx:LGPL-2.1-or-later | https://gitlab.gnome.org/GNOME/glib |
| mingw-w64-clang-x86_64-graphite2 | 1.3.15-1 | spdx:LGPL-2.1-or-later | https://github.com/silnrsi/graphite |
| mingw-w64-clang-x86_64-gsm | 1.0.24-1 | custom | https://www.quut.com/gsm/ |
| mingw-w64-clang-x86_64-harfbuzz | 15.2.0-1 | spdx:MIT | https://harfbuzz.github.io/ |
| mingw-w64-clang-x86_64-highway | 1.4.0-3 | spdx:Apache-2.0 | https://github.com/google/highway |
| mingw-w64-clang-x86_64-jbigkit | 2.2-1 | spdx:GPL-2.0 | https://www.cl.cam.ac.uk/~mgk25/jbigkit/ |
| mingw-w64-clang-x86_64-lame | 4.0-1 | LGPL | https://lame.sourceforge.io/ |
| mingw-w64-clang-x86_64-lcms2 | 2.20-1 | spdx:MIT AND GPL-3.0-or-later | https://www.littlecms.com/color-engine/ |
| mingw-w64-clang-x86_64-lerc | 4.3.0-1 | spdx:Apache-2.0 | https://github.com/Esri/lerc |
| mingw-w64-clang-x86_64-libc++-runtime | 23.1.7-1 | spdx:Apache-2.0 WITH LLVM-exception | https://libcxx.llvm.org/ |
| mingw-w64-clang-x86_64-libdatrie | 0.2.14-1 | LGPL | https://linux.thai.net/projects/datrie |
| mingw-w64-clang-x86_64-libdeflate | 1.27-1 | spdx:MIT | https://github.com/ebiggers/libdeflate |
| mingw-w64-clang-x86_64-libffi | 3.8.3-1 | spdx:MIT | https://sourceware.org/libffi |
| mingw-w64-clang-x86_64-libiconv | 1.19.1-1 | spdx:LGPL-2.1-or-later  documentation:spdx:GPL-3.0-or-later | https://www.gnu.org/software/libiconv/ |
| mingw-w64-clang-x86_64-libjpeg-turbo | 3.2.1-1 | custom:BSD-like | https://libjpeg-turbo.virtualgl.org/ |
| mingw-w64-clang-x86_64-libjxl | 0.13.0-1 | spdx:BSD-3-Clause | https://jpeg.org/jpegxl/ |
| mingw-w64-clang-x86_64-liblc3 | 1.1.3-1 | spdx:Apache-2.0 | https://github.com/google/liblc3 |
| mingw-w64-clang-x86_64-libogg | 1.3.6-1 | spdx:BSD-3-Clause | https://xiph.org/ |
| mingw-w64-clang-x86_64-libpng | 1.6.59-2 | custom | http://www.libpng.org/pub/png/libpng.html |
| mingw-w64-clang-x86_64-librsvg | 2.63.4-1 | spdx:LGPL-2.1-or-later | https://wiki.gnome.org/Projects/LibRsvg |
| mingw-w64-clang-x86_64-libsoxr | 0.1.3-6 | spdx:LGPL-2.1-or-later | https://sourceforge.net/p/soxr/wiki/Home/ |
| mingw-w64-clang-x86_64-libthai | 0.1.30-1 | spdx:LGPL-2.1-or-later | https://linux.thai.net/projects/libthai |
| mingw-w64-clang-x86_64-libtheora | 1.2.0-2 | spdx:BSD-3-Clause | https://www.theora.org |
| mingw-w64-clang-x86_64-libtiff | 4.7.2-2 | spdx:MIT | https://libtiff.gitlab.io/libtiff/ |
| mingw-w64-clang-x86_64-libunwind | 23.1.7-1 | spdx:Apache-2.0 WITH LLVM-exception | https://llvm.org/ |
| mingw-w64-clang-x86_64-libva | 2.24.1-1 | spdx:MIT | https://intel.github.io/libva/ |
| mingw-w64-clang-x86_64-libvorbis | 1.3.7-3 | custom | https://xiph.org/ |
| mingw-w64-clang-x86_64-libvpl | 2.17.0-1 | spdx:MIT | https://intel.github.io/libvpl |
| mingw-w64-clang-x86_64-libvpx | 1.17.0-1 | spdx:BSD-3-Clause | https://www.webmproject.org/ |
| mingw-w64-clang-x86_64-libwebp | 1.6.0-1 | spdx:BSD-3-Clause | https://developers.google.com/speed/webp/ |
| mingw-w64-clang-x86_64-libwinpthread | 14.0.0.r777.g38da246f8-2 | spdx:MIT AND BSD-3-Clause | https://www.mingw-w64.org/ |
| mingw-w64-clang-x86_64-libx264 | 0.165.r3222.b35605a-3 | custom | https://www.videolan.org/developers/x264.html |
| mingw-w64-clang-x86_64-libxml2 | 2.15.4-3 | spdx:MIT | https://gitlab.gnome.org/GNOME/libxml2/-/wikis/home |
| mingw-w64-clang-x86_64-llvm-openmp | 23.1.7-1 | spdx:Apache-2.0 WITH LLVM-exception | https://openmp.llvm.org/ |
| mingw-w64-clang-x86_64-lz4 | 1.11.1-2 | spdx:BSD-2-Clause AND GPL-2.0-or-later | https://lz4.github.io/lz4/ |
| mingw-w64-clang-x86_64-mpg123 | 1.34.1-1 | spdx:LGPL-2.1-or-later | https://www.mpg123.com/ |
| mingw-w64-clang-x86_64-opencore-amr | 0.1.6-1 | Apache | https://opencore-amr.sourceforge.io/ |
| mingw-w64-clang-x86_64-openjpeg2 | 2.5.4-2 | spdx:BSD-2-Clause | https://www.openjpeg.org/ |
| mingw-w64-clang-x86_64-openssl | 4.1.1-2 | spdx:Apache-2.0 | https://openssl-library.org |
| mingw-w64-clang-x86_64-opus | 1.6.1-2 | spdx:BSD-3-Clause | https://www.opus-codec.org/ |
| mingw-w64-clang-x86_64-pango | 1.59.0-1 | spdx:LGPL-2.1 | https://www.pango.org/ |
| mingw-w64-clang-x86_64-pcre2 | 10.49-2 | spdx:BSD-3-Clause | https://pcre.org/ |
| mingw-w64-clang-x86_64-pixman | 0.46.4-3 | spdx:MIT | https://gitlab.freedesktop.org/pixman/pixman |
| mingw-w64-clang-x86_64-rav1e | 0.8.1-1 | spdx:BSD-2-Clause | https://github.com/xiph/rav1e/ |
| mingw-w64-clang-x86_64-sdl3 | 3.4.22-1 | spdx:Zlib | https://libsdl.org/ |
| mingw-w64-clang-x86_64-speex | 1.2.1-1 | BSD | https://speex.org/ |
| mingw-w64-clang-x86_64-svt-av1 | 4.3.1-1 | spdx:BSD-3-Clause-Clear | https://github.com/AOMediaCodec/SVT-AV1 |
| mingw-w64-clang-x86_64-x265 | 4.3-1 | GPL | https://www.x265.org |
| mingw-w64-clang-x86_64-xvidcore | 1.3.7-5 | GPL | https://www.xvid.com/ |
| mingw-w64-clang-x86_64-xz | 5.8.5-1 | spdx:0BSD AND LGPL-2.1-or-later AND GPL-2.0-or-later | https://tukaani.org/xz |
| mingw-w64-clang-x86_64-zlib | 1.4-2 | spdx:Zlib | https://www.zlib.net/ |
| mingw-w64-clang-x86_64-zstd | 1.6.0-1 | spdx:BSD-3-Clause OR GPL-2.0-or-later | https://facebook.github.io/zstd/ |
| mingw-w64-clang-x86_64-zvbi | 0.2.46-1 | spdx:GPL-2.0-or-later AND BSD-2-Clause AND LGPL-2.1-or-later AND MIT | http://zapping.sourceforge.net/cgi-bin/view/ZVBI/WebHome |
