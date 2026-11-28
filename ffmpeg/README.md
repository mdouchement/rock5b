# ffmpeg

It's based on https://github.com/Emiya173/rustpi-packages/blob/main/packages/ffmpeg/PKGBUILD with LibreELEC patches declared in https://github.com/LibreELEC/LibreELEC.tv/blob/master/packages/multimedia/ffmpeg/package.mk for Rockchip devices.

The LibreELEC patches (at least 9.0.2) allows to fallback to CPU decoding when the media is not supported by `v4l2request-copy`.
