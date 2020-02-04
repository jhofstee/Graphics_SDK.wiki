## TI Graphics SDK 4_09_00_01 for an am3517 with Linux 5.4

This project goal is to make the PowerVR sgx as found on a am3517 work with a mainline Linux version 5.4. An attempt to make a more general driver is at [linux_openpvrsgx](https://github.com/openpvrsgx-devgroup/linux_openpvrsgx). The patches for the linux driver will likely be included there as well. This is the whole SDK, just for reference. Mind it, this is old, 2013!

### DDK
Driver Development Kit as released by Imagination Technologies. This is only available for licensees. Version number looks like 1.9ED2188537.

### PSP
Platform Support Package. Released by TI with integration for their platform. Many repositories carry a version like 4_09_00_01.

### Graphics SDK
All packages needed for Graphics put together. TI doesn't maintain this, the last version for the am3517 is e.g. 4_09_00_01. Old versions are available for download [here](http://software-dl.ti.com/dsps/dsps_public_sw/sdo_sb/targetcontent/gfxsdk/). It includes the DDK as binary blobs + glue driver.

### TI AM3517SDK
Also [old](http://software-dl.ti.com/sitara_linux/esd/AM35xSDK/latest/index_FDS.html). Contains the Graphics SDK + BSP. Seems to have its own version numbering, latest supported version for the am3517 is 06.00.00.00.

### Processor SDK / TI SDK
Same as above, but for any processor?

### fbdev
[Linux framebuffer](https://en.wikipedia.org/wiki/Linux_framebuffer). Deprecated but still alive and working. Easy for testing. Uses /dev/fb0 + custom? ioctls. This is a compile option, FBDEV=yes. See [[Installing the fbdev version]].

### DRM
[Direct Rendering Manager](https://en.wikipedia.org/wiki/Direct_Rendering_Manager). Succesor of the fbdev. Since X was the only user at the time, the compile option is SUPPORT_XORG=1. Uses /dev/dri/cardX + ioctl. The pvr driver still uses [drm_legacy](https://github.com/openpvrsgx-devgroup/linux_openpvrsgx/blob/letux/pvrsrvkm-1.17.4948957/drivers/gpu/drm/pvrsgx/1.17.4948957/eurasia_km/services4/srvkm/env/linux/mmap.c#L71). libpvrDRMWSEGL.so is not yet included in this release though.

### DRI
[Direct Rendering Interface](https://en.wikipedia.org/wiki/Direct_Rendering_Infrastructure) 3d acceleration it seems. It doesn't seem to work with the X server in this SDK. Perhaps check what happens is SUPPORT_DRI_DRM is disabled? If it is only for 3d acceleration, it is perhaps possible to drop the drm legacy dependency? [dri3wsegl](https://github.com/TexasInstruments/dri3wsegl) might work but getting DDK 1.14 to work might be a prerequisite.

### EGL
[Khronos Native Platform Graphics Interface / Embedded-System Graphics Library](https://en.wikipedia.org/wiki/EGL_(API)). Platform abstraction, e.g. implemented by [mesa](https://en.wikipedia.org/wiki/Mesa_(computer_graphics)). Likely to query capabilities / requests certain context etc. Besides:

### GBM
[Generic Buffer Management](https://en.wikipedia.org/wiki/Mesa_(computer_graphics)#Generic_Buffer_Management). While mesa can provide this, it seems for the TI / sgx case a [specific version](https://git.ti.com/cgit/glsdk/libgbm/) needs to be used. No idea why.
