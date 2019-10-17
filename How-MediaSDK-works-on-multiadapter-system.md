*This documentation was tested under clear Ubuntu 19.04, but it should work on another OS distributions*

## Overview

This wiki-page describe how to work with Media SDK on multiadapter system.

### Introduction
If you are not sure that you have multi-GPU system, you can check this:

```
lspci -mnn | grep 0300

00:02.0 "VGA compatible controller [0300]" "Intel Corporation [8086]" "HD Graphics 630 [5912]" -r04 "ASRock Incorporation [1849]" "HD Graphics 630 [5912]"
01:00.0 "VGA compatible controller [0300]" "NVIDIA Corporation [10de]" "GP104 [GeForce GTX 1080] [1b80]" -ra1 "eVga.com. Corp. [3842]" "GP104 [GeForce GTX 1080] [5180]"
```

They can mapped to the different render nodes (`/dev/dri/renderD*` or `/dev/dri/card*`)
```
ls /dev/dri/
by-path  card0  card1  renderD128  renderD129
```

For simple check which of the renders vendored by Intel you can call:
```
sudo LIBVA_DRIVER_NAME=iHD LIBVA_DRIVERS_PATH=/opt/intel/mediasdk/lib64 \
/opt/intel/mediasdk/bin/vainfo --display drm --device /dev/dri/renderD128
```

In good case (`renderD128 == Intel GPU`) you must got something like:
```
libva info: VA-API version 1.4.1
libva info: va_getDriverName() returns 0
libva info: User requested driver 'iHD'
libva info: Trying to open /opt/intel/mediasdk/lib64/iHD_drv_video.so
libva info: Found init function __vaDriverInit_1_4
libva info: va_openDriver() returns 0
vainfo: VA-API version: 1.4 (libva 2.4.1)
vainfo: Driver version: Intel iHD driver - 19.1.0.git_42f6f23_2019-04-23
vainfo: Supported profile and entrypoints
      VAProfileNone                   :	VAEntrypointVideoProc
      VAProfileNone                   :	VAEntrypointStats
      VAProfileMPEG2Simple            :	VAEntrypointVLD
      VAProfileMPEG2Simple            :	VAEntrypointEncSlice
      VAProfileMPEG2Main              :	VAEntrypointVLD
      VAProfileMPEG2Main              :	VAEntrypointEncSlice
      VAProfileH264Main               :	VAEntrypointVLD
      VAProfileH264Main               :	VAEntrypointEncSlice
      VAProfileH264Main               :	VAEntrypointFEI
      VAProfileH264Main               :	VAEntrypointEncSliceLP
      VAProfileH264High               :	VAEntrypointVLD
      VAProfileH264High               :	VAEntrypointEncSlice
      VAProfileH264High               :	VAEntrypointFEI
      VAProfileH264High               :	VAEntrypointEncSliceLP
      VAProfileVC1Simple              :	VAEntrypointVLD
      VAProfileVC1Main                :	VAEntrypointVLD
      VAProfileVC1Advanced            :	VAEntrypointVLD
      VAProfileJPEGBaseline           :	VAEntrypointVLD
      VAProfileJPEGBaseline           :	VAEntrypointEncPicture
      VAProfileH264ConstrainedBaseline:	VAEntrypointVLD
      VAProfileH264ConstrainedBaseline:	VAEntrypointEncSlice
      VAProfileH264ConstrainedBaseline:	VAEntrypointFEI
      VAProfileH264ConstrainedBaseline:	VAEntrypointEncSliceLP
      VAProfileVP8Version0_3          :	VAEntrypointVLD
      VAProfileVP8Version0_3          :	VAEntrypointEncSlice
      VAProfileHEVCMain               :	VAEntrypointVLD
      VAProfileHEVCMain               :	VAEntrypointEncSlice
      VAProfileHEVCMain               :	VAEntrypointFEI
      VAProfileHEVCMain10             :	VAEntrypointVLD
      VAProfileHEVCMain10             :	VAEntrypointEncSlice
      VAProfileVP9Profile0            :	VAEntrypointVLD
      VAProfileVP9Profile2            :	VAEntrypointVLD
```

In another case:
```
libva info: VA-API version 1.4.1
libva info: va_getDriverName() returns -1
libva info: User requested driver 'iHD'
libva info: Trying to open /opt/intel/mediasdk/lib64/iHD_drv_video.so
libva info: Found init function __vaDriverInit_1_4
DRM_IOCTL_I915_GEM_APERTURE failed: Invalid argument
Assuming 131072kB available aperture size.
May lead to reduced performance or incorrect rendering.
get chip id failed: -1 [22]
param: 4, val: 0
libva error: /opt/intel/mediasdk/lib64/iHD_drv_video.so init failed
libva info: va_openDriver() returns 18
vaInitialize failed with error code 18 (invalid parameter),exit
```

## Usage

### Samples

Render node should choose on application side. By default sample tools would like to call card0 (renderD128). So if you system have a non-Intel VGA controller as the first \(primary\), sample may not function properly.

Currently (16 oct 2019), functionality for choose necessary adapter is WIP, but [MediaSDK#1566](https://github.com/Intel-Media-SDK/MediaSDK/pull/1566) may shed some light on the topic.

To workaround this issue you can swap names of DRI device files:

```
cd /dev/dri && mv card0 tmp && mv card1 card0 && mv tmp card1
```

and do the same for the files `renderD128/129`


### FFmpeg

In FFmpeg you can specify device via `-qsv_device`

```
ffmpeg -loglevel debug -qsv_device /dev/dri/renderD128 -init_hw_device qsv=hw \
-filter_hw_device hw -f rawvideo -pix_fmt yuv420p -s:v 176x144 -i AUD_MW.yuv \
-vf hwupload=extra_hw_frames=64,format=qsv -c:v h264_qsv -b:v 5M -frames:v 10 -y ./AUD_MW.h264
```

Or if you qsv device matched with `D129`
```
ffmpeg -loglevel debug -init_hw_device vaapi=va:/dev/dri/renderD129 \
-init_hw_device qsv=hw@va -filter_hw_device hw -f rawvideo -pix_fmt \
yuv420p -s:v 176x144 -i AUD_MW.yuv -vf hwupload=extra_hw_frames=64,format=qsv \
-c:v h264_qsv -b:v 5M -frames:v 10 -y output.h264
```


```
ffmpeg -hwaccel qsv -qsv_device /dev/dri/renderD129 -c:v h264_qsv \
 -i AUD_MW_E.264 -vf hwdownload,format=nv12 -pix_fmt yuv420p AUD_MW.yuv
```