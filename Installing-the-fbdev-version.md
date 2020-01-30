### Installing the TI 4_09_00_01_hardfp Graphics SDK, fbdev version on linux 5.4 (deprecated)

Checkout linux next to this Graphics SDK and make sure some version of [this patch](https://patchwork.kernel.org/patch/11298369/) is applied and add the following to the dts:

```
&sgx {
    status = "okay";
};
```

For example the following CONFIGS should be enabled (as in not the DRM driver):
* CONFIG_RESET_TI_SYSCON
* CONFIG_FB_OMAP2
* CONFIG_FB_OMAP2_PANEL_DPI

These should exist:
```
ls /sys/devices/platform/68000000.ocp/50000014.target-module/50000000.sgx
ls /dev/fb0
```

### Manual build
Either build linux or do a make prepare. Make sure include/generated/utsrelease.h is the same as on the target. If not either edit it (but that will be reset every time), use LOCALVERSION or patch Linux not to create incompatible version strings.

make sure build.sh doesn't include X11 support, but only FB_DEV=yes and SUPPORT_XORG=0.
```
scp -r deploy/* user@target:/
ssh user@target
cd /opt/gfxlibraries/gfx_dbg_es3.x
./install.sh
depmod -a
modprobe omaplfb
pvrsrvctl --no-module --start
```
Thereafter run eglinfo or one of the demos.

## QT5 build
I let OE build qt5, but for this to work, GBM should not be enabled

check /etc/powervr.ini
```
[default]
WindowSystem=libpvrPVR2D_FRONTWSEGL.so
```

Before starting an QT5 app, adjust the ENV:
```
export QT_QPA_PLATFORM=eglfs
export QT_QPA_EGLFS_INTEGRATION=none
```
