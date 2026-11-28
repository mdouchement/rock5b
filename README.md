# Arch Linux ARM for Radxa ROCK 5 Model B

This repo turn a Rockchip RK3588 board into a multimedia host.\
It uses the Mainline kernel (e.g. `7.3.4-1-aarch64-ARCH`) which uses Collabora upstream patches https://gitlab.collabora.com/hardware-enablement/rockchip-3588/notes-for-rockchip-3588/-/blob/main/mainline-status.md instead of the "vendor" Kernel and its `rkmpp` media plateform.

The Mainline kernel allows to use `v4l2request-copy` for hardware decoding.\
The CPU is powerful enough to decode video files without hardware acceleration (H.264/AVC, H.265/HEVC, AV1 and so on).

## FFmpeg

FFmpeg does not include Rockchip support yet so we need to compile a patched version.\
You can check which version is used by taking a look to `ffmpeg/PKGBUILD` file.

```sh
cd ffmpeg/
paru -Bi .

# Verfy that v4l2request is listed:
ffmpeg -hide_banner -hwaccels
Hardware acceleration methods:
vdpau
cuda
vaapi
drm
opencl
vulkan
amf
v4l2request
```
> `paru` is used but you can use `yay` or whatever AUR tool you want.

⚠️ You may have to recompile the FFmpeg if you update its dependencies ⚠️
```sh
cd ffmpeg/
rm -rf ffmpeg/ src/ ffmpeg-*-aarch64.pkg.tar.xz
paru -Bi .
```

## mpv

The default Arch mpv package is compiled against the offical ffmpeg package, so it may need to be recompiled:
```sh
git clone https://gitlab.archlinux.org/archlinux/packaging/packages/mpv.git
cd mpv/
rm -rf mpv/ src/ mpv-*-aarch64.pkg.tar.xz
paru -Bi .

# Verfy that v4l2request-copy is listed:
mpv --hwdec=help | grep v4l2request
v4l2request (h264-v4l2request)
v4l2request (hevc-v4l2request)
v4l2request (mpeg2video-v4l2request)
v4l2request (vc1-v4l2request)
v4l2request (vp8-v4l2request)
v4l2request (vp9-v4l2request)
v4l2request (wmv3-v4l2request)
v4l2request (av1-v4l2request)
v4l2request-copy (h264-v4l2request-copy)
v4l2request-copy (hevc-v4l2request-copy)
v4l2request-copy (mpeg2video-v4l2request-copy)
v4l2request-copy (vc1-v4l2request-copy)
v4l2request-copy (vp8-v4l2request-copy)
v4l2request-copy (vp9-v4l2request-copy)
v4l2request-copy (wmv3-v4l2request-copy)
v4l2request-copy (av1-v4l2request-copy)
```
> It downloads the official ArchLinuxARM mpv package, compiles and installs it.

Example of `mpv.conf`:
```sh
#
# Some settings are borrowed from https://github.com/Tsubajashi/mpv-settings
#

# Possible settings can be listed with `mpv --list-options'

# hwdec=no
hwdec=v4l2request-copy # mpv --hwdec=help

# Mandatory params for Rockchip on wayland.
gpu-api=opengl
vo=gpu
gpu-context=wayland

# Nice to have options
video-sync=display-resample # -> Suttering
interpolation=yes
tscale=oversample
scale=oversample            # mpv --scale=help
cscale=oversample


pipewire-buffer=24 # quantum 1152 @ 48000 Hz (1050 @ 41 kHz)
autofit=85%x85% # Start mpv with a % smaller resolution of your screen
```
> It's an extracted version of my settings https://github.com/mdouchement/mpv
