_This build documentation was tested under clear Ubuntu 18.04 (with gcc-7.4.0) and Ubuntu 19.04 (gcc-8.3.0) but it should work on another OS distributions with various versions of gcc and clang._

## Prepare environment and dependencies
### Install all required common packages:

1. Install Media Stack. 
You can get it in two ways:
* Build from sources:
  * [Intel Media Driver for VAAPI (aka iHD)](https://github.com/intel/media-driver) ([gmmlib](https://github.com/intel/gmmlib) and [LibVA](https://github.com/intel/libva) required)
  * [Intel Media SDK](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Build-Media-SDK-on-Ubuntu)
   
  do not forget to export environment variables:
  ```
  export LIBVA_DRIVERS_PATH=/path/to/iHD_driver
  export LIBVA_DRIVER_NAME=iHD
  export LD_LIBRARY_PATH=/path/to/msdk/lib
  export PKG_CONFIG_PATH=/path/to/msdk/lib/pkgconfig
  ```
* Starting from Ubuntu 19.04 Intel media stack components are available for installation via apt-get (see: [Intel media stack on Ubuntu](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Intel-media-stack-on-Ubuntu)).
  ```
  sudo apt-get install libva-dev libmfx-dev intel-media-va-driver-non-free
  export LIBVA_DRIVER_NAME=iHD
  ```
2. Install Gstreamer and plugins
   ```
    sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base        \
    gstreamer1.0-plugins-good gstreamer1.0-plugins-bad                      \
    gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc           \
    gstreamer1.0-tools libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev \
    libgstreamer-plugins-bad1.0-dev
 
   ``` 
   Export environment variable:
   ```
    export MFX_HOME=/path/to/mediasdk
   ```
## Build Gstreamer plugin for Media SDK
### Get gstreamer sources
```
git clone https://github.com/intel/gstreamer-media-SDK gstreamer
cd gstreamer
mkdir build && cd build
cmake ..
```
If you need a debug build:
```
cmake -DDEBUG=ON ..
```
### For install Gstreamer for Media SDK plugin on your machine:
```
make install
```