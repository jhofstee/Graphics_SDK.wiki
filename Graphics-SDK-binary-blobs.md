# libpvrPVR2D_*.so
dlopened library for Window System support. WindowSystem in powervr.ini controls which shared object is loaded. At least for the fbdev case these are simply stubs, which looks like it can easily be written from scratch. 

### no Windowing System
* libpvrPVR2D_FRONTWSEGL.so (for direct writes to FrameBuffer - FRONT mode of operation - directly writes to FrameBuffer without waiting for vsync - fastest mode of operation)
* libpvrPVR2D_FLIPWSEGL.so (for VSync synchronised writes to Framebuffer - slower, but avoids tearing)
* libpvrPVR2D_BLITWSEGL.so (for direct writes to back-buffer, which later gets written to FrameBuffer with sync)

### QT4 [source](https://github.com/openwebos/qt/blob/master/src/plugins/gfxdrivers/powervr/QWSWSEGL/pvrqwswsegl.c#L415)
* libpvrQWSWSEGL.so (for integration with Qt/Embedded only - this library comes from the Qt/Embedded package)

### Old? X11
* libpvrPVR2D_X11WSEGL.so (for integration with X11/KDrive only)

### DRM
libpvrPVR2D_DRIWSEGL.so (for integration with X11/DRI/DRM drivers only)
For some reason this shared object depends on X11 libraries in the Graphics_SDK_4_09_00_01. Which seems like it is not worth looking into.