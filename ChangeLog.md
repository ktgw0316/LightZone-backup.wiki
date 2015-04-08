## v4.1.0~rc1
### Bug Fixes
* Region diameter should never be zero (#123)
* Cannot moving through thumnails with arrow keys
* ToolStack dragging needs two click (This is a bug in Java8, not LZ itself)
* Cannot clear cache files
* 'Triangle' shapes on sparse histogram
* Wrong black level for Nikon 12-bit .nef that causes too green output (This is a bug in DCRaw, not LZ itself)

### Improvements
* Update to dcraw 9.23 (1.468)
* New raw tone curves
  * CANON EOS 7D MARK II
  * CANON POWERSHOT G7 X
  * FUJIFILM FINEPIX S1
  * FUJIFILM X100T
  * FUJIFILM X30
  * NIKON 1 V3
  * NIKON D750
  * NIKON D810
  * OLYMPUS E-PL7
  * PANASONIC DMC-FZ1000
  * PANASONIC DMC-LX100
  * SAMSUNG NX MINI
  * SAMSUNG NX1
  * SAMSUNG NX10
  * SONY DSC-RX100M3
  * SONY ILCE-5000
  * SONY ILCE-5100
  * SONY ILCE-6000
  * SONY ILCE-QX1
* l10n
  * Add Danish, Dutch and French Help
  * Adjust UI spacings

## v4.1.0~beta14
### Bug Fixes
* Editor
  * Dysfunction of shortcut keys, especially Ctrl-r for region mode
  * 1:1 cropping makes a non-square result (#135)
  * Remove AutoSave checkbox from Save/SaveAs/Cancel/DoNotSave dialog

### Improvements
* MacOSX
  * Enable HiDPI retina mode
* Linux
  * Move Templates/ folder from ~/LightZone/ to ~/.local/share/ (#134)
* l10n
  * Internationalize help build files
  * Add Japanese and Spanish help (not completed yet)
  * Add Danish, Dutch and French UI

## v4.1.0~beta13
### Improvements
* Browser
  * Ctrl-Shift-Click to select multiple thumbnails
  * Enable horizontal scroll on Info tab to show long lines
* Editor
  * Panning with Ctrl-drag in Editor mode
  * Crop/Rotate mode
    * Click to change rotation grid origin 
    * Rotation with mouse wheel
* MacOSX
  * Enabled full-screen on OS X 10.7 Lion or newer
  * Fix crush on Yosemite
* Windows
  * Updated bundled JRE to 1.7.0_72
  * Workaround for crash opening an image from context menu (#131)

## v4.1.0~beta12
### Improvements
* OpenMP multithreading for Bayer demosicing
* Changed colors of Sampler preview tab
* Translation for some Tools
* Workaround for crash on Arch Linux (Note: This is NOT LightZone's bug)
* Linux - Changed directory structure

## v4.1.0~beta11
### Bug Fixes
* dcraw_lz bugs
  * NullPointerException in four color raws, e.g. some of Olympus .ORF files
  * Green/black boxes on Fuji raws, caused by race conditions in xtrans_interpolate in dcraw_lz
  * Purple/pink edge on Nikon D610 raws
* NoClassDefFoundError in XMLUtils.java on Debian and Ubuntu when libsalan-java or libxalan2-java is installed

### Improvements
* Windows - Updated bundled JRE to 1.7.0_67

## v4.1.0~beta10
### Bug Fixes
* Fixed race condition in parallelized dcraw
* To avoid decoding problems on IPTC metadata tags, check IPTC_CODED_CHARACTER_SET before reading, and use UTF-8 for writing.
* Windows - Use cache folder under %APPDATA% instead of Application Data
* Windows - Fixed WideCharToMultiByte() failure on ParentExe

### Improvements
* Updated dcraw to 9.22 (1.467)
* Renamed the dcraw executable to "dcraw_lz"
* Added two new dev-team members on splash screen

#### Need tests
* If there is a file name in commandline args, lightzone will open it. This means you can drag & drop a file on the LightZone shortcut icon and open it in Edit mode.
* To avoid long boot time on Windows, listFiles function was refactored. However, this change may cause problems on some folders in the folder tree on left pane in Browser. We need tests, especially on Vista.

## v4.1.0~beta9
### Bug Fixes
* libLCTIFF.dll dependency error on 32-bit Windows
* libtiff warning dialogues on Windows
* Tiff save/export failure
* Non-ASCII metadata characters corruption

### Improvements
* Updated DCRaw to v9.21 (1.463)
* Multithreaded Xtrans_interpolate in DCRaw with OpenMP (by @yama1968)
* Added new Raw Tone Curves
  * Canon EOS 1200D / Rabel T5
  * FUJIFILM X-T1 (Updated)
  * Nikon Coolpix P340
  * Nikon D4S
  * Olympus E-M10
  * Sony DSLR-A500
* Windows - Updated bundled JRE to 1.7.0_55

## v4.1.0~beta8
### Bug Fixes
* Wrong cropping on some portrait raw photos
* Duplicated 'RAW Adjustment' tools issue
* Wrong icon for 'RAW Adjustments V2' and 'Black & White'
* Metadata info won't update when opening a file via other apps or via 'recent files' menu

### Improvements
* Multithreaded DCRaw with OpenMP (merged from dcraw_indi.c in UFRaw)
* Supported new platforms
  * FreeBSD: build and install (port files)
  * OpenIndiana: build (ant)
  * Arch Linux: package (PKGBUILD on OBS)
* Added new Raw Tone Curves
  * FUJIFILM X-E2
  * FUJIFILM X20
  * Panasonic DMC-GF6
  * Pentax 645D
  * Pentax K100D Super
  * Sony DSLR-A290
  * Sony DSLR-A580
  * Sony NEX-3
  * Sony NEX-5
  * SAMSUNG NX1000
  * SAMSUNG NX20
  * SAMSUNG NX200
  * SAMSUNG NX300
* Link to prebuild static libs instead of building libjpeg, libtiff and zlib by ourselves

## v4.1.0~beta7
### Bug Fixes
* Wrong scale preview in Tools pane when zoom > 100% (#105)
* Issues in Fuji S5 by removing secondary pixels merge
* Ignore Exif:ColorSpace tag when ColorPerPixel != 3
* Use icc filename instead when its name entry is empty
* Wrong zone scale in DropperPreview (#110)

### Improvements
* Added AdvancedNoiseReductionOperationV4
* Updated DCRaw to v9.20 (1.461)
* Added Info tab in Edit mode
* Added new Raw Tone Curves
  * CANON EOS 70D
  * CANON POWERSHOT G16
  * CANON POWERSHOT S120
  * FUJIFILM X-A1
  * FUJIFILM X-M1
  * FUJIFILM X-T1
  * FUJIFILM XQ1
  * LEICA M9
  * LEICA X VARIO (TYP 107)
  * NIKON 1 AW1
  * NIKON COOLPIX P7800
  * NIKON D3300
  * NIKON D5300
  * NIKON D610
  * NIKON DF
  * OLYMPUS E-M1
  * OLYMPUS E-P5
  * OLYMPUS STYLUS1
  * PANASONIC DMC-FZ70
  * PANASONIC DMC-G6
  * PANASONIC DMC-GM1
  * PANASONIC DMC-GX7
  * PANASONIC DMC-LF1
  * PENTAX K-3
  * PENTAX K-50
  * PENTAX K-500
  * PENTAX Q7
  * PENTAX RICOH IMAGING GR
  * SAMSUNG EK-GN120
  * SONY DSC-RX10
  * SONY DSC-RX100M2
  * SONY DSC-RX1R
  * SONY ILCE-3000
  * SONY ILCE-7
  * SONY ILCE-7R
  * SONY NEX-5T
  * SONY SLT-A58

## v4.1.0~beta6
### Bug Fixes
* Corrected names for some RAW Tone Curves and Styles
* Suppressed creation of nested local cache dir
* MacOSX - Fixed crash when opening via right-click menu
* Decide max value for memory limit slider from -Xmx value
* Fixed crash with Tiled TIFF

### Improvements
* Updated DCRaw to v9.20 (1.460)
* Enabled up-resolution for edited image conversion
* Disabled check for update
* Added German translation (not completed yet)
* Windows - Updated bundled JRE to 1.7.0_51
* Linux - Added beta repository for Fedora_20

### Still need tests
*  On 32-bit Windows, Java VM fails to start. To attempt to fix this issue, different max heap size was set for 32 and 64-bit environment (commit c261a4).
* Crash during Save (#89)
* NPE with some 16-bit tiff images (#90)

## v4.1.0~beta5
### Bug Fixes
* RasterFormatException: Incorrect scanline stride (#99) -- This one was really hard. ;(
* NullPointerException in some tools (reported by Andreas)
* Build failure on Mac OS X 10.9 (#100). Also now it is possible to build on OS X on Travis CI. 
* On Windows 7 and 8, installer now uses "AppData" folder instead of "Application Data"

## v4.1.0~beta4
### Bug Fixes
* Aliasing artifact (#96)
* JAI bug that causes artifacts in over-exposed area (#86)
* Unsupported lossless-jpeg error on Canon .cr2 thumbnails/previews (#46)

## v4.1.0~beta3
(This version is only for Mac OS X.)

## v4.1.0~beta2
### Bug Fixes
* Wrong ISO speed 15 shown in some Canon cr2 files (#34)
* Metadata disappearing (#76)
* NPE while zooming with mouse wheel (#87)
* Artifacts in overexposed areas (#88)
* Changed the package versioning rule

## v4.1.0~beta1
* Add new Raw Tone Curves:
  * Canon:
                 EOS&nbsp;1D-X,
                 EOS&nbsp;6D,
                 EOS&nbsp;100D&nbsp;/&nbsp;SL1&nbsp;/&nbsp;X7,
                 EOS&nbsp;700D&nbsp;/&nbsp;T5i&nbsp;/&nbsp;X7i,
                 Powershot&nbsp;G12
  * Epson:
                 R-D1
  * Fujifilm: X100s
  * Nikon:
                 1&nbsp;S1,
                 1&nbsp;J3,
                 1&nbsp;V2,
                 Coolpix&nbsp;A,
                 D600,
                 D800,
                 D800E,
                 D5200,
                 D7100
  * Olympus:
                 E-P3,
                 E-PL1S,
                 E-PL2,
                 E-PL3,
                 E-PM1,
                 XZ-1,
                 XZ-2
   * Panasonic:
                 FZ200
   * Pentax:
                 K-5&nbsp;II,
                 K-5&nbsp;IIs
   * Samsung:
                 EX2F
   * Sony:
                 A99,
                 NEX-3N,
                 NEX-C3

## v4.0.0