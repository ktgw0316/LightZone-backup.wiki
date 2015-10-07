1. `apt-cyg install cmake`
1. Install mingw version of gcc, g++, libglib2.0-devel and pkg-config via Cygwin Ports
1. `git clone --depth 1 git://git.code.sf.net/p/lensfun/code lensfun-code`
1. `mkdir cmake_build`
1. `cd cmake_build`
1. `export PKG_CONFIG_PATH=/usr/x86_64-w64-mingw32/sys-root/mingw/lib/pkgconfig/:/usr/x86_64-w64-mingw32/sys-root/mingw/share/pkgconfig/`
1. `export PKG_CONFIG=/usr/bin/x86_64-w64-mingw32-pkg-config`
1. `export GLIB2_GLIB2CONFIG_INCLUDE_PATH=/usr/x86_64-w64-mingw32/sys-root/mingw/lib/glib-2.0/include/`
1. `export CC=/usr/bin/x86_64-w64-mingw32-gcc`
1. `export CXX=/usr/bin/x86_64-w64-mingw32-g++`
1. `cmake -DLENSFUN_INSTALL_PREFIX=/usr/x86_64-w64-mingw32/sys-root/mingw -DLENSFUN_WINDOWS_DATADIR=share/lensfun ..` (Note: The path `LENSFUN_WINDOWS_DATADIR` is relative to the location where the lensfun.dll will be installed.)
1. `make`
1. `make install`
1. Fix paths in the file `/usr/x86_64-w64-mingw32/sys-root/mingw/lib/pkgconfig/lensfun.pc`.