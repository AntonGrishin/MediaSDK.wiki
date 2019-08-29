## Prepare environment and dependencies
### Install all required common packages:

* Complete guide ["Build and use ffmpeg with MediaSDK"](https://github.com/Intel-Media-SDK/MediaSDK/wiki/Build-and-use-ffmpeg-with-MediaSDK).
* Install packages for create local server
  ```
   sudo apt install nginx libnginx-mod-rtmp
  ```

* Configure nginx server for use with ffmpeg:
  * Open config file:
    ```
    nano /etc/nginx/nginx.conf
    ```

  * Add to config file next content:
    ```
    rtmp {
          server {
                  listen 1935;
                  chunk_size 4096;

                  application live {
                          allow play all;
                          live on;
                          record off;
                  }
          }
     }
     ```

   * Restart nginx server
     ```
     systemctl restart nginx.service
     ```
## Usage examples
 Use [x11grab](https://ffmpeg.org/ffmpeg-devices.html#x11grab) device as input.
 ```
  ffmpeg -init_hw_device qsv=hw -filter_hw_device hw       \
    -video_size 1920x1080 -f x11grab -framerate 30         \
    -i :0.0+0,0 -vf hwupload=extra_hw_frames=64,format=qsv \
    -c:v h264_qsv -f flv rtmp://localhost/live/msdk
 ```
 This grab the image from desktop with 1920x1080 width and height.
 You can also specify upper-left corner from which x11 grabs image by x and y in cmd, like:
 ```
 -i :0.0+x,y
 ```
 You can check stream by ffplay (which installed with ffmpeg)
 ```
 ffplay rtmp://localhost/live/msdk
 ```
 ffplay window opens and cmd output shall be like:
 ```
 Input #0, flv, from 'rtmp://localhost/live/msdk': sq=    0B f=0/0   
  Metadata:
    Server          : NGINX RTMP (github.com/arut/nginx-rtmp-module)
    displayWidth    : 1920
    displayHeight   : 1080
    fps             : 30
 ```

## Useful links
 * [FFmpeg: Capturing your Desktop](https://trac.ffmpeg.org/wiki/Capture/Desktop)
   * [#X11grab](https://ffmpeg.org/ffmpeg-devices.html#x11grab) 
 * [Getting started with nginx RTMP](https://github.com/arut/nginx-rtmp-module/wiki/Getting-started-with-nginx-rtmp)