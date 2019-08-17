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
```

## Linux Kernel Build

``` bash
 $ ARCH=arm scripts/kconfig/merge_config.sh arch/arm/configs/bcm2709_defconfig kernel/configs/android-base.config kernel/configs/android-recommended.config
 $ ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make zImage
 $ ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make dtbs
``` 