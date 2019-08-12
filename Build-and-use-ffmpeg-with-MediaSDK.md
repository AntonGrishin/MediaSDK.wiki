_This build documentation was tested under clear Ubuntu 18.04 (with gcc-7.4.0) but it should work on another OS distributions with various versions of gcc and clang._
## Prepare environment and dependencies
### Install all required common packages:
* [Intel Media Driver for VAAPI (aka iHD)](https://github.com/intel/media-driver) (gmmlib and libva required)
* [Intel Media SDK](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Build-Media-SDK-on-Ubuntu)

After complete above guides, do not forget to export environment variables:
```
export LIBVA_DRIVERS_PATH=/path/to/iHD_driver
export LIBVA_DRIVER_NAME=iHD
export LD_LIBRARY_PATH=/path/to/msdk/lib
export PKG_CONFIG_PATH=/path/to/msdk/lib/pkgconfig
```
## Build FFmpeg
### Get ffmpeg sources
```
git clone github.com/ffmpeg/ffmpeg
```

### Configure and build FFmpeg install
Configure ffmpeg for use with vaapi and MediaSDK
```
./configure --arch=x86_64 --disable-yasm --enable-vaapi --enable-libmfx
make
```
Or if you need a debug version of ffmpeg you can try
```
./configure --arch=x86_64 --disable-yasm --enable-vaapi --enable-libmfx --enable-debug=3 --disable-stripping --extra-cflags=-gstabs+ --disable-optimizations
make
```
### If you want to install FFmpeg on you machine:
```
make install
```