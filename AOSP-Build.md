# Repo Setup
Reference : 
* https://source.android.com/setup/build/downloading
* https://github.com/android-rpi/local_manifests/tree/pie

``` bash

$ mkdir ~/bin
$ PATH=~/bin:$PATH
$ curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
$ chmod a+x ~/bin/repo
$ repo init -u https://android.googlesource.com/platform/manifest -b android-9.0.0_r45
$ git clone https://github.com/android-rpi/local_manifests .repo/local_manifests -b pie
$ repo sync
```

# Kernel Build
## Toolchain Setup

``` bash
$ sudo apt-get install gcc-arm-linux-gnueabihf 
$ sudo apt-get install g++-arm-linux-gnueabihf
$ sudo apt-get install python-mako
```

## Linux Kernel Build

``` bash
 $ ARCH=arm scripts/kconfig/merge_config.sh arch/arm/configs/bcm2709_defconfig kernel/configs/android-base.config kernel/configs/android-recommended.config
 $ ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make zImage
 $ ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make dtbs
``` 

# Android Pie patch for Android Pie
Reference : 
* https://github.com/android-rpi/device_brcm_rpi3/wiki/Pie-:-patch-framework-source


## Put delay in android.hardware.graphics.allocator

``` bash
$ vi ./hardware/interfaces/graphics/allocator/2.0/utils/hal/include/allocator-hal/2.0/Allocator.h
```
```
graphics/allocator/2.0/utils/hal/include/allocator-hal/2.0/Allocator.h
@@ line 66 @@ class AllocatorImpl : public Interface {
     hidl_vec<hidl_handle> hidlBuffers(buffers.cbegin(), buffers.cend());
     hidl_cb(Error::NONE, stride, hidlBuffers);
+    usleep(1000);
     // free the local handles
     mHal->freeBuffers(buffers);
```

## Limit SurfaceSize in com.android.server.wm.DisplayContent

``` bash
$ vi ./frameworks/base/services/core/java/com/android/server/wm/DisplayContent.java
```
```
services/core/java/com/android/server/wm/DisplayContent.java
@@ line 773 @@ class DisplayContent
     mSurfaceSize = Math.max(mBaseDisplayHeight, mBaseDisplayWidth) * 2;
+    if (mSurfaceSize > 2048) mSurfaceSize = 2048;
     final SurfaceControl.Builder b = mService.makeSurfaceBuilder(mSession)
```

## Use GuidedActionEditText for TvSettings password input
``` bash
$ vi ./packages/apps/TvSettings/Settings/res/layout/setup_password_item.xml
```
```
Settings/res/layout/setup_password_item.xml
@@ line 35
-   <EditText
+   <android.support.v17.leanback.widget.GuidedActionEditText
        android:id="@+id/guidedactions_item_title"
        style="@style/Setup.Action.TextInput"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:focusable="true"
        android:gravity="center_vertical"
        android:imeOptions="actionNext|flagNoExtractUi"
+       android:inputType="text" />
-       android:inputType="text">
-   </EditText>
```

# Build AOSP
Reference : 
* https://github.com/android-rpi/device_brcm_rpi3/tree/pie
* https://source.android.com/setup/build/building

``` bash
$ source build/envsetup.sh
$ lunch rpi3-eng
$ make ramdisk systemimage
```

# Prepare sd card
 Partitions of the card should be set-up like followings.
  p1 512MB for BOOT : Do fdisk : W95 FAT32(LBA) & Bootable, mkfs.vfat
  p2 512MB for /system : Do fdisk, new primary partition
  p3 remainings for /data : Do fdisk, mkfs.ext4
 Set volume label for /data partition as userdata
  : use -L option of mkfs.ext4, e2label command, or -n option of mkfs.vfat