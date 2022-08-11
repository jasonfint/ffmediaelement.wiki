https://github.com/BtbN/FFmpeg-Builds/releases
https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-n4.4-latest-win64-gpl-shared-4.4.zip
不同之处在于许可证类型，您应该根据您需要的使用类型来研究这一点。
gpl 包括所有依赖项，甚至那些需要完整 GPL 而不仅仅是 LGPL 的依赖项。
lgpl 缺少仅 GPL 的库。最突出的是 libx264 和 libx265。
gpl-shared 与 gpl 相同，但带有 libav* 系列共享库，而不是纯静态可执行文件。
lgpl-shared 再次相同，但具有 lgpl 依赖项集。

所依赖的环境