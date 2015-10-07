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
1. `cmake -DLENSFUN_INSTALL_PREFIX=/usr/x86_64-w64-mingw32/sys-root/mingw ..`
1. Modify `#define CONF_DATADIR ` in config.h (line 18) to relative path to the location where the cyglensfun-1.dll will be installed, e.g. `share/lensfun`. Note: Setting `cmake -DLENSFUN_WINDOWS_DATADIR=...` doesn't work on mingw64.
1. `make`
1. `make install`
1. Fix paths in the file `/usr/x86_64-w64-mingw32/sys-root/mingw/lib/pkgconfig/lensfun.pc`.
1. Copy `/usr/x86_64-w64-mingw32/sys-root/mingw/share/lensfun/version_1` directory under your `CONF_DATADIR` path.
