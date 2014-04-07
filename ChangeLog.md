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

## v4.0.0
