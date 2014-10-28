## libjpeg.8.dylib
    brew edit jpeg-turbo

Add

    ENV.universal_binary if build.universal?
    ENV.append_to_cflags "-fexceptions"

before `./configure` line. (The -fexceptions is here since our JPEG JNI code is C++ and uses exceptions. Since C code doesn't have exceptions on by default, we have to turn it on manually so exceptions can propagate through C functions.)

    brew install jpeg-turbo --universal
    cp /usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib macosx/lib/
    install_name_tool -id libjpeg.8.dylib lib/libjpeg.8.dylib

## libtiff.5.dylib
    brew edit libtiff

Replace all `"jpeg"` occurrences with `"jpeg-turbo"`.

    brew install libtiff --universal
    cp /usr/local/lib/libtiff5.dylib macosx/lib/
    install_name_tool -id libtiff.5.dylib lib/libtiff.5.dylib
    install_name_tool -change "/usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib" libjpeg.8.dylib lib/libjpeg.8.dylib

## liblcms2.2.dylib
    brew install lcms2 --universal
    cp /usr/local/lib/liblcms2.2.dylib macosx/lib/
    install_name_tool -id liblcms2.2.dylib lib/liblcms2.2.dylib