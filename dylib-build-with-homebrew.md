## libjpeg.8.dylib
    brew edit jpeg-turbo

Add

    ENV.append_to_cflags "-fexceptions"

before `./configure` line.

    brew install jpeg-turbo
    cp /usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib macosx/lib/
    install_name_tool -id libjpeg.8.dylib lib/libjpeg.8.dylib

## libtiff.5.dylib
    brew edit libtiff

Replace all `"jpeg"` occurrences with `"jpeg-turbo"`.

    brew install tiff
    cp /usr/local/lib/libtiff5.dylib macosx/lib/
    install_name_tool -id libtiff.5.dylib lib/libtiff.5.dylib
    install_name_tool -change "/usr/local/opt/jpeg-turbo/lib/libjpeg.8.dylib" libjpeg.8.dylib lib/libjpeg.8.dylib

