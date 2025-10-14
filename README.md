# Qt-Linux-Static
## Config summary
```
2025-10-14T21:25:06.1957140Z Configure summary:
2025-10-14T21:25:06.1957463Z 
2025-10-14T21:25:06.1958801Z Build type: linux-clang (x86_64, CPU features: mmx sse sse2)
2025-10-14T21:25:06.1959506Z Compiler: clang 18.1.3
2025-10-14T21:25:06.1963677Z Configuration: sse2 aesni sse3 ssse3 sse4_1 sse4_2 avx avx2 avx512f avx512bw avx512cd avx512dq avx512er avx512ifma avx512pf avx512vbmi avx512vl enable_new_dtags f16c largefile precompile_header rdrnd rdseed shani x86SimdAlways release c++11 c++14 c++17 c++1z concurrent reduce_exports reduce_relocations static stl
2025-10-14T21:25:06.1965909Z Build options:
2025-10-14T21:25:06.1966310Z   Mode ................................... release
2025-10-14T21:25:06.1966986Z   Optimize release build for size ........ no
2025-10-14T21:25:06.1967605Z   Building shared libraries .............. no
2025-10-14T21:25:06.1968174Z   Using C standard ....................... C11
2025-10-14T21:25:06.1968776Z   Using C++ standard ..................... C++17
2025-10-14T21:25:06.1969354Z   Using ccache ........................... no
2025-10-14T21:25:06.1970009Z   Using new DTAGS ........................ yes
2025-10-14T21:25:06.1970634Z   Relocatable ............................ no
2025-10-14T21:25:06.1971250Z   Using precompiled headers .............. yes
2025-10-14T21:25:06.1971879Z   Using LTCG ............................. no
2025-10-14T21:25:06.1972532Z   Target compiler supports:
2025-10-14T21:25:06.1973035Z     SSE .................................. SSE2 SSE3 SSSE3 SSE4.1 SSE4.2
2025-10-14T21:25:06.1974266Z     AVX .................................. AVX AVX2
2025-10-14T21:25:06.1974962Z     AVX512 ............................... F ER CD PF DQ BW VL IFMA VBMI
2025-10-14T21:25:06.1975684Z     Other x86 ............................ AES F16C RDRAND SHA
2025-10-14T21:25:06.1976098Z     Intrinsics without -mXXX option ...... yes
2025-10-14T21:25:06.1976482Z   Build parts ............................ libs tools
2025-10-14T21:25:06.1976823Z Qt modules and options:
2025-10-14T21:25:06.1977093Z   Qt Concurrent .......................... yes
2025-10-14T21:25:06.1977430Z   Qt D-Bus ............................... no
2025-10-14T21:25:06.1977757Z   Qt D-Bus directly linked to libdbus .... no
2025-10-14T21:25:06.1978075Z   Qt Gui ................................. yes
2025-10-14T21:25:06.1978387Z   Qt Network ............................. yes
2025-10-14T21:25:06.1978691Z   Qt Sql ................................. yes
2025-10-14T21:25:06.1978991Z   Qt Testlib ............................. yes
2025-10-14T21:25:06.1979266Z   Qt Widgets ............................. yes
2025-10-14T21:25:06.1979500Z   Qt Xml ................................. yes
2025-10-14T21:25:06.1979748Z Support enabled for:
2025-10-14T21:25:06.1979973Z   Using pkg-config ....................... yes
2025-10-14T21:25:06.1980218Z   udev ................................... no
2025-10-14T21:25:06.1980463Z   Using system zlib ...................... yes
2025-10-14T21:25:06.1980717Z   Zstandard support ...................... yes
2025-10-14T21:25:06.1980947Z Qt Core:
2025-10-14T21:25:06.1981128Z   DoubleConversion ....................... yes
2025-10-14T21:25:06.1981583Z     Using system DoubleConversion ........ no
2025-10-14T21:25:06.1981828Z   GLib ................................... no
2025-10-14T21:25:06.1982061Z   iconv .................................. yes
2025-10-14T21:25:06.1982289Z   ICU .................................... no
2025-10-14T21:25:06.1982536Z   Built-in copy of the MIME database ..... yes
2025-10-14T21:25:06.1982794Z   Tracing backend ........................ <none>
2025-10-14T21:25:06.1983043Z   Logging backends:
2025-10-14T21:25:06.1983229Z     journald ............................. no
2025-10-14T21:25:06.1983716Z     syslog ............................... no
2025-10-14T21:25:06.1983948Z     slog2 ................................ no
2025-10-14T21:25:06.1984187Z   PCRE2 .................................. yes
2025-10-14T21:25:06.1984425Z     Using system PCRE2 ................... yes
2025-10-14T21:25:06.1984649Z Qt Network:
2025-10-14T21:25:06.1984820Z   getifaddrs() ........................... yes
2025-10-14T21:25:06.1985068Z   IPv6 ifname ............................ yes
2025-10-14T21:25:06.1985305Z   libproxy ............................... no
2025-10-14T21:25:06.1985539Z   Linux AF_NETLINK ....................... yes
2025-10-14T21:25:06.1985781Z   OpenSSL ................................ yes
2025-10-14T21:25:06.1986023Z     Qt directly linked to OpenSSL ........ yes
2025-10-14T21:25:06.1986288Z   OpenSSL 1.1 ............................ yes
2025-10-14T21:25:06.1986536Z   DTLS ................................... yes
2025-10-14T21:25:06.1986788Z   OCSP-stapling .......................... yes
2025-10-14T21:25:06.1987031Z   SCTP ................................... no
2025-10-14T21:25:06.1987278Z   Use system proxies ..................... yes
2025-10-14T21:25:06.1987513Z   GSSAPI ................................. no
2025-10-14T21:25:06.1987730Z Qt Gui:
2025-10-14T21:25:06.1987895Z   Accessibility .......................... no
2025-10-14T21:25:06.1988139Z   FreeType ............................... yes
2025-10-14T21:25:06.1988389Z     Using system FreeType ................ no
2025-10-14T21:25:06.1988623Z   HarfBuzz ............................... no
2025-10-14T21:25:06.1988870Z     Using system HarfBuzz ................ no
2025-10-14T21:25:06.1989108Z   Fontconfig ............................. no
2025-10-14T21:25:06.1989329Z   Image formats:
2025-10-14T21:25:06.1989512Z     GIF .................................. yes
2025-10-14T21:25:06.1989732Z     ICO .................................. no
2025-10-14T21:25:06.1990095Z     JPEG ................................. yes
2025-10-14T21:25:06.1990337Z       Using system libjpeg ............... no
2025-10-14T21:25:06.1990577Z     PNG .................................. yes
2025-10-14T21:25:06.1990814Z       Using system libpng ................ no
2025-10-14T21:25:06.1991035Z   Text formats:
2025-10-14T21:25:06.1991218Z     HtmlParser ........................... yes
2025-10-14T21:25:06.1991456Z     CssParser ............................ yes
2025-10-14T21:25:06.1991688Z     OdfWriter ............................ no
2025-10-14T21:25:06.1991924Z     MarkdownReader ....................... yes
2025-10-14T21:25:06.1992166Z       Using system libmd4c ............... no
2025-10-14T21:25:06.1992397Z     MarkdownWriter ....................... no
2025-10-14T21:25:06.1992628Z   EGL .................................... no
2025-10-14T21:25:06.1992848Z   OpenVG ................................. no
2025-10-14T21:25:06.1993067Z   OpenGL:
2025-10-14T21:25:06.1993240Z     Desktop OpenGL ....................... no
2025-10-14T21:25:06.1993754Z     OpenGL ES 2.0 ........................ no
2025-10-14T21:25:06.1994001Z     OpenGL ES 3.0 ........................ no
2025-10-14T21:25:06.1994222Z     OpenGL ES 3.1 ........................ no
2025-10-14T21:25:06.1994449Z     OpenGL ES 3.2 ........................ no
2025-10-14T21:25:06.1994678Z   Vulkan ................................. no
2025-10-14T21:25:06.1994911Z   Session Management ..................... yes
2025-10-14T21:25:06.1995164Z Features used by QPA backends:
2025-10-14T21:25:06.1995528Z   evdev .................................. yes
2025-10-14T21:25:06.1995757Z   libinput ............................... no
2025-10-14T21:25:06.1995991Z   INTEGRITY HID .......................... no
2025-10-14T21:25:06.1996220Z   mtdev .................................. no
2025-10-14T21:25:06.1996446Z   tslib .................................. no
2025-10-14T21:25:06.1996674Z   xkbcommon .............................. no
2025-10-14T21:25:06.1996892Z   X11 specific:
2025-10-14T21:25:06.1997071Z     XLib ................................. yes
2025-10-14T21:25:06.1997294Z     XCB Xlib ............................. no
2025-10-14T21:25:06.1997518Z     EGL on X11 ........................... no
2025-10-14T21:25:06.1997754Z     xkbcommon-x11 ........................ no
2025-10-14T21:25:06.1997983Z QPA backends:
2025-10-14T21:25:06.1998158Z   DirectFB ............................... no
2025-10-14T21:25:06.1998393Z   EGLFS .................................. no
2025-10-14T21:25:06.1998636Z   LinuxFB ................................ yes
2025-10-14T21:25:06.1998875Z   VNC .................................... yes
2025-10-14T21:25:06.1999087Z Qt Sql:
2025-10-14T21:25:06.1999257Z   SQL item models ........................ no
2025-10-14T21:25:06.1999478Z Qt Widgets:
2025-10-14T21:25:06.1999639Z   GTK+ ................................... no
2025-10-14T21:25:06.1999900Z   Styles ................................. Fusion Windows
2025-10-14T21:25:06.2000158Z Qt PrintSupport:
2025-10-14T21:25:06.2000349Z   CUPS ................................... no
2025-10-14T21:25:06.2000571Z Qt Sql Drivers:
2025-10-14T21:25:06.2000740Z   DB2 (IBM) .............................. no
2025-10-14T21:25:06.2000974Z   InterBase .............................. no
2025-10-14T21:25:06.2001198Z   MySql .................................. no
2025-10-14T21:25:06.2001429Z   OCI (Oracle) ........................... no
2025-10-14T21:25:06.2001656Z   ODBC ................................... no
2025-10-14T21:25:06.2001887Z   PostgreSQL ............................. no
2025-10-14T21:25:06.2002118Z   SQLite2 ................................ no
2025-10-14T21:25:06.2002347Z   SQLite ................................. no
2025-10-14T21:25:06.2002582Z     Using system provided SQLite ......... no
2025-10-14T21:25:06.2002824Z   TDS (Sybase) ........................... no
2025-10-14T21:25:06.2003038Z Qt Testlib:
2025-10-14T21:25:06.2003237Z   Tester for item models ................. yes
2025-10-14T21:25:06.2003839Z Further Image Formats:
2025-10-14T21:25:06.2004039Z   JasPer ................................. no
2025-10-14T21:25:06.2004269Z   MNG .................................... no
2025-10-14T21:25:06.2004489Z   TIFF ................................... no
2025-10-14T21:25:06.2004721Z     Using system libtiff ................. no
2025-10-14T21:25:06.2004951Z   WEBP ................................... no
2025-10-14T21:25:06.2005179Z     Using system libwebp ................. no
2025-10-14T21:25:06.2005403Z Qt Multimedia:
2025-10-14T21:25:06.2005585Z   ALSA ................................... yes
2025-10-14T21:25:06.2005813Z   GStreamer 1.0 .......................... no
2025-10-14T21:25:06.2006046Z   GStreamer 0.10 ......................... no
2025-10-14T21:25:06.2006280Z   Video for Linux ........................ yes
2025-10-14T21:25:06.2006517Z   OpenAL ................................. no
2025-10-14T21:25:06.2006760Z   PulseAudio ............................. yes
2025-10-14T21:25:06.2007010Z   Resource Policy (libresourceqt5) ....... no
2025-10-14T21:25:06.2007263Z   Windows Audio Services ................. no
2025-10-14T21:25:06.2007504Z   DirectShow ............................. no
2025-10-14T21:25:06.2007750Z   Windows Media Foundation ............... no
2025-10-14T21:25:06.2007916Z 
2025-10-14T21:25:06.2008063Z Note: Using static linking will disable the use of dynamically
2025-10-14T21:25:06.2008429Z loaded plugins. Make sure to import all needed static plugins,
2025-10-14T21:25:06.2008752Z or compile needed modules into the library.
2025-10-14T21:25:06.2009048Z 
2025-10-14T21:25:06.2009199Z Note: When linking against OpenSSL, you can override the default
2025-10-14T21:25:06.2009505Z library names through OPENSSL_LIBS.
2025-10-14T21:25:06.2009729Z For example:
2025-10-14T21:25:06.2010011Z     OPENSSL_LIBS='-L/opt/ssl/lib -lssl -lcrypto' ./configure -openssl-linked
2025-10-14T21:25:06.2010276Z 
2025-10-14T21:25:06.2010461Z WARNING: Accessibility disabled. This configuration of Qt is unsupported.
2025-10-14T21:25:06.2010754Z 
2025-10-14T21:25:06.2010870Z Qt is now configured for building. Just run 'gmake'.
2025-10-14T21:25:06.2011186Z Once everything is built, you must run 'gmake install'.
2025-10-14T21:25:06.2011492Z Qt will be installed into '/usr/local/Qt-5.15.17'.
2025-10-14T21:25:06.2011686Z 
2025-10-14T21:25:06.2011849Z Prior to reconfiguration, make sure you remove any leftovers from
2025-10-14T21:25:06.2012164Z the previous build.
```
## Config command
```
./configure \
-opensource \
-confirm-license \
-release \
-static \
-platform linux-clang \
-nomake examples \
-nomake tests \
-no-compile-examples \
-no-dbus \
-no-accessibility \
-qt-doubleconversion \
-no-glib \
-no-icu \
-openssl-linked \
-I "${{ env.openssl_header_location }}" \
-I "${{ github.workspace }}/include" \
-L "${{ env.openssl_lib_location }}" \
-L "${{ github.workspace }}/lib" \
-no-schannel \
-no-securetransport \
-no-cups \
-no-fontconfig \
-no-harfbuzz \
-no-gtk \
-no-opengl \
-no-egl \
-no-direct2d \
-no-eglfs \
-no-libudev \
-no-xkbcommon \
-gif \
-qt-libpng \
-qt-libjpeg \
-no-ico \
-no-sql-db2 \
-no-sql-ibase \
-no-sql-mysql \
-no-sql-oci \
-no-sql-odbc \
-no-sql-psql \
-no-sql-sqlite \
-no-sql-sqlite2 \
-no-sql-tds \
-no-tiff \
-no-webp \
-no-feature-sqlmodel \
-no-feature-testlib_selfcover \
-no-feature-textmarkdownreader \
-no-feature-textmarkdownwriter \
-no-feature-textodfwriter \
-no-feature-printer \
-skip qt3d \
-skip qtactiveqt \
-skip qtandroidextras \
-skip qtcanvas3d \
-skip qtcharts \
-skip qtconnectivity \
-skip qtdatavis3d \
-skip qtdeclarative \
-skip qtdoc \
-skip qtfeedback \
-skip qtgamepad \
-skip qtgraphicaleffects \
-skip qtlocation \
-skip qtlottie \
-skip qtmacextras \
-skip qtnetworkauth \
-skip qtpim \
-skip qtpurchasing \
-skip qtqa \
-skip qtquick3d \
-skip qtquickcontrols \
-skip qtquickcontrols2 \
-skip qtquicktimeline \
-skip qtremoteobjects \
-skip qtrepotools \
-skip qtscript \
-skip qtscxml \
-skip qtsensors \
-skip qtserialbus \
-skip qtserialport \
-skip qtspeech \
-skip qtsystems \
-skip qttools \
-skip qttranslations \
-skip qtwayland \
-skip qtwebchannel \
-skip qtwebengine \
-skip qtwebglplugin \
-skip qtwebsockets \
-skip qtwebview \
-skip qtwinextras \
-skip qtx11extras \
-skip qtxmlpatterns
```
